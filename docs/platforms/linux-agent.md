# Linux agent

The Rust agent connects outbound to the Guardian server over WebSocket, enforces AppArmor policies, domain blocklists via local DNS, and reports usage/alerts.

## Access approvals (app launch + domains)

When a child profile uses approval modes on the server, the Linux agent consumes the same additive sync fields as the Android agent.

### App launch (`sync_apparmor_policy`)

When `app_launch_mode` is `allowlist` or `blocklist`, the server includes:

```json
{
  "policies": [ ... ],
  "approval_policy": {
    "app_launch_mode": "allowlist",
    "approved_packages": ["/usr/bin/firefox", "$HOME/Games/**"],
    "blocked_packages": ["/usr/bin/steam"]
  }
}
```

On Linux, `approved_packages` and `blocked_packages` hold **executable paths** and **home path patterns** (`$HOME/.../**`), not Android package IDs.

The agent enforces the server-precomputed `blocked_packages` set (minus `approved_packages`) at process exec time via the netlink monitor (SIGKILL). When `approval_policy` is omitted (`open` mode), only static `blocked` rules from `policies` apply (AppArmor profiles + path rules).

On blocked launch under an approval overlay, the agent emits:

- `access_requested` with `target_kind: executable`
- `app_blocked` with `reason: not_approved` (server ingest fallback)

Alerts are rate-limited per target (5-minute cooldown).

### Domain access (`update_domain_policy_manifest`)

Per-UID manifest entries may include:

```json
{
  "linux_username": "child",
  "source_ids": ["1"],
  "domain_access_mode": "approval_on_block",
  "allowed_domains": ["wikipedia.org"]
}
```

Granted domains bypass the local DNS sinkhole. When `domain_access_mode` is `approval_on_block`, a blocked DNS query:

1. Auto-emits a deduped `access_requested` alert (`target_kind: domain`)
2. Shows a desktop notification via `notify-send` (requires a user session with D-Bus notifications)

## Device restrictions (`sync_linux_device_policy`)

Per Linux device mapping, the admin UI can configure polkit-backed system privileges and terminal access control. The server pushes them via `sync_linux_device_policy` (on save, and again when the agent reconnects after a `policy_sync_check` cycle).

Payload shape:

```json
{
  "device_policy": {
    "polkit": {
      "installSoftwareDisabled": false,
      "uninstallSoftwareDisabled": false,
      "mountRemovableMediaDisabled": false,
      "modifyAccountsDisabled": false,
      "systemPowerActionsDisabled": false,
      "pkexecElevationDisabled": false,
      "flatpakInstallDisabled": false,
      "snapInstallDisabled": false
    },
    "connectivity": {
      "bluetoothDisabled": false
    },
    "exec": {
      "terminalAccessDisabled": false,
      "appimageExecutionDisabled": false,
      "portableAppExecutionDisabled": false
    },
    "network": {
      "directNetworkAccessDisabled": false,
      "smbAccessDisabled": false
    },
    "supportMessage": "This setting is managed by your parent through TimeKpr."
  }
}
```

### Network isolation, SMB, and portable execution

`network.directNetworkAccessDisabled` turns the mapped account into a default-deny endpoint:

- `systemd` drop-in `/etc/systemd/system/user-<uid>.slice.d/50-guardian-network.conf` sets `IPAddressDeny=any` for the account slice (and the live slice is updated with `systemctl set-property --runtime` when present).
- The nftables table `inet guardian_network_control` rejects all output owned by the UID except IPv4 traffic from the root-owned `guardian-browser-<uid>` cgroup to that account's local proxy address/port. An input chain allows only the proxy's reply and drops other inbound traffic to that cgroup. This catches processes launched by system services outside the user slice too.
- The agent creates `/sys/fs/cgroup/guardian-browser-<uid>` on the unified cgroup v2 hierarchy. The directory is kept across browser launches so its nftables cgroupv2 match stays valid, and is removed when no longer needed and empty.
- The agent runs a per-account HTTP egress proxy on `127.64.<uid hi>.<uid lo>:31280` (for example UID 1000 → `127.64.3.232:31280`). It allows only public-destination port 443 `CONNECT` and port 80 plain HTTP, validates DNS answers and resolved IPs, applies the account's domain blocklist/allow rules, and strips proxy/hop-by-hop headers. Private, loopback, link-local, CGNAT, and IP-literal targets are rejected.
- A managed browser is opened through `/usr/local/bin/guardian-browser` (installed by the install script, which runs `guardian-agent --managed-browser`). The installer also adds `/usr/share/applications/guardian-browser.desktop` so **Guardian Browser** appears in the application menu and can handle HTTP/HTTPS links. The wrapper sends an authenticated peer-UID IPC request to the root agent, which spawns the browser, moves it into `guardian-browser-<uid>`, drops supplementary groups and switches to the child UID/GID, then starts it with fixed proxy flags, `--disable-quic`, and non-proxied WebRTC restrictions. Chrome policy also writes fixed proxy, QUIC-off, DoH-off, and WebRTC-off settings while an isolated session is active.
- For accounts with `directNetworkAccessDisabled`, the agent saves the existing XDG default handlers to `/var/lib/guardian-agent/browser-defaults/<uid>.json` and sets `guardian-browser.desktop` as the default for HTTP, HTTPS, HTML, and XHTML in the user's `~/.config/mimeapps.list`. The edit is performed by a helper subprocess dropped to the target UID, so the root agent never writes into an untrusted home directory. When isolation is disabled or the agent is unenrolled, the previous handlers are restored (only where the current handler is still `guardian-browser.desktop`). For accounts without direct-network isolation, the launcher opens the installed browser normally as that user, so the desktop entry is safe to use for parents and other unrestricted accounts.
- `network.smbAccessDisabled` blocks TCP/UDP ports 137, 138, 139, and 445 in both directions for the UID via the same nftables table, covering client connections and server responses when full isolation is not enabled. Standard SMB uses privileged port 445 for servers, but strict isolation is still recommended to stop SMB and all other protocols on every port.
- `exec.appimageExecutionDisabled` detects AppImage ELF magic (`AI\x01`/`AI\x02` at offset 8) or `.AppImage`/`.appimage` names and blocks execution via the netlink exec monitor. `exec.portableAppExecutionDisabled` blocks ELF executables under user-writable/removable locations (home outside installed-app roots, `/tmp`, `/var/tmp`, `/dev/shm`, `/media`, `/run/media`, `/mnt`). Both controls apply to every mapped username in the catalog, not only the active seat0 session.

Sync returns an error (and the server keeps the policy unsynced) if the proxy cannot bind, nftables rules fail, or systemd enforcement fails. `directNetworkAccessDisabled` does **not** rely on signatures, DPI, ports, or AppImage names for P2P; custom apps have no direct network path at all. Known limitations:

- Linux only; requires systemd cgroup v2 IP filtering for user slices, a unified cgroup v2 mount at `/sys/fs/cgroup`, nftables with `socket cgroupv2` support, and a non-Snap Chrome/Chromium/Brave/Edge binary. Snap-confined browsers are skipped because snap-confine wrapper confinement is not compatible with the managed browser cgroup.
- The managed browser still reaches normal public web content through ports 80/443. It is not a P2P classifier, so browser-based web apps and HTTPS relays remain web traffic; QUIC/DoH/direct WebRTC are disabled.
- AppImage and portable-app kill happens on exec notification (the same post-exec race as terminal/AppArmor exec rules). Direct-network isolation removes network access before launch; local execution blocking is a best-effort local control.
- Portable classification covers ELF executables; interpreted scripts run by shells/interpreters are governed by terminal/app policies. Installed Flatpak/Snap/Steam directories under the home directory are excluded.
- SMB blocking is limited to the standard SMB/NetBIOS TCP/UDP ports; use direct-network isolation for complete protocol isolation. Nftables owner rules do not change host firewall policy for other users.
- Default-browser integration relies on XDG `mimeapps.list` handling in the desktop environment. If the user's home directory is not writable or the desktop ignores XDG defaults, users can still launch `/usr/local/bin/guardian-browser` manually; failures are logged without undoing network isolation.

### Catalog vs active-session enforcement

The agent keeps two layers of state:

1. **Policy catalog** — one entry per managed Linux username, updated whenever the server sends `sync_linux_device_policy`. Stored in `/var/lib/guardian-agent/linux-device-policy.json` (fallback `/etc/guardian-agent/`).
2. **Active-session enforcement** — polkit rules, Bluetooth rfkill, and terminal exec blocking are applied only for the user signed into the **primary desktop session** (logind seat0 active session). When that session changes, the agent reconciles: remove all `50-timekpr-*.rules`, unblock Bluetooth, then apply restrictions for the new active user if they have a catalog entry.

This mirrors AppArmor’s logind session hooks: syncing policy does not immediately lock down every mapped user on the device.

On agent startup and on logind `SessionNew` / `SessionRemoved` events, the agent re-queries seat0 and reconciles. **Unenroll** clears the catalog and removes all enforcement.

### Enforcement

| Field | Mechanism |
|-------|-----------|
| Polkit toggles | Rules in `/etc/polkit-1/rules.d/50-timekpr-<username>.rules` (only when that user is the active seat0 session) |
| `terminalAccessDisabled` | Netlink exec monitor kills common shells and terminal emulators for the active session user only |
| `bluetoothDisabled` | `rfkill block bluetooth` when the active session user’s policy disables it (device-wide; hardware switches may override) |
| `appimageExecutionDisabled` | Netlink exec monitor kills AppImage ELF magic/extension matches for every mapped user |
| `portableAppExecutionDisabled` | Netlink exec monitor kills ELF executables in user-writable/removable portable locations for every mapped user |
| `network.directNetworkAccessDisabled` | Default-deny user slice BPF + UID firewall; root local proxy and managed browser scope only |
| `network.smbAccessDisabled` | UID firewall rejects TCP/UDP 137–139 and 445 outbound and server-response traffic |

Terminal blocking covers common paths such as `/usr/bin/bash`, `/bin/sh`, `/usr/bin/konsole`, and `/usr/bin/gnome-terminal`. Custom shells or interpreters are not blocked in v1.

Because Bluetooth rfkill is device-wide, a parent session may still see Bluetooth disabled while a child’s session is active. The admin UI notes this limitation.

**Browser managed policies** (Chromium extension force-installation) are supported to enforce the combined Web & Video history monitoring extension. See [Web & Video History](../features/web-video-history.md) for architecture.

## Manual E2E checklist

1. Connect a Linux device with the Rust agent; link a child profile with allowlist app launch mode.
2. Assign an App Policy with Firefox `allowed`; leave Steam unapproved.
3. Launch Steam as the child — process is killed; a pending approval appears in the server UI.
4. Approve Steam from the child profile **Installed Apps** list (Linux paths use `target_kind: executable`).
5. Re-launch Steam — it should start normally.
6. Assign a domain blocklist with `approval_on_block`; visit a blocked site.
7. Confirm a desktop notification and pending domain request; approve the domain grant; site resolves.
8. Enable **Block direct network access** for a mapped Linux child, sync, and confirm `curl`/DNS from that account fail directly while clicking an HTTP/HTTPS link opens the managed browser through the filtered proxy and a blocked domain is refused. Confirm the application menu entry **Guardian Browser** opens the managed browser and that disabling the toggle restores the previous default handlers.
9. Toggle **Block SMB**, **Block AppImages**, and **Block portable apps** individually and verify standard SMB ports, an `.AppImage`, and an ELF under `~/Downloads` are stopped while package-installed apps remain available.

## Auto-update integrity

When the server reports a version mismatch, the agent automatically downloads the matching GitHub release tarball (`.tar.gz`) along with its companion `.sha256` checksum file.

Before applying the update, the agent calculates the SHA-256 hash of the downloaded archive and compares it with the hash stored in the `.sha256` file to ensure the integrity of the download. If the hashes do not match, the update is rejected and the active binary remains unchanged.

The `.sha256` files are automatically generated during release builds in the GitHub Actions CI workflow, eliminating the need to manage secret signing keys in repository settings.

## Build and test

```bash
cd agent && cargo build --release
cargo test
```
