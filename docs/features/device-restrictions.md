# Device restrictions

Platform-specific hardware and system restrictions configured per **device mapping** in the admin UI.

## Linux (`sync_linux_device_policy`)

Polkit rules, Bluetooth rfkill, and terminal exec blocking apply to the **active seat0 session user**. Network isolation, SMB blocking, AppImage blocking, and portable-app blocking apply to **each mapped Linux account independently of the active session**.

| Category | Examples |
|----------|----------|
| Polkit | Block software install/uninstall, removable media, account changes, power actions, pkexec |
| Connectivity | Bluetooth disabled |
| Exec | Terminal/shell blocking via process monitor; AppImage and user-writable/removable portable ELF blocking |
| Network isolation | `direct_network_access_disabled`: no direct internet/LAN/DNS/inbound traffic for the protected account; only the Guardian-managed browser reaches a local filtered egress proxy |
| SMB | `smb_access_disabled`: block standard SMB/NetBIOS TCP/UDP ports 137–139 and 445, including server responses |

Catalog stored in `/var/lib/guardian-agent/linux-device-policy.json`. See [Linux agent](../platforms/linux-agent.md). For browser-specific security policies (like Incognito blocking and YouTube restricted mode), see [Browser restrictions](browser-restrictions.md).

### Network isolation and the managed browser

Direct-network isolation is **default-deny at the OS/network level**, not P2P traffic classification:

- The mapped account's `user-<uid>.slice` gets `IPAddressDeny=any`, and an nftables table (`inet guardian_network_control`) rejects output owned by the UID except traffic from that account's `guardian-browser-<uid>` cgroup.
- A root-owned local HTTP proxy listens on a per-account loopback address (`127.64.x.y:31280`). Only the account's `guardian-browser-<uid>` cgroup can reach that proxy address/port; nftables input rules also drop unsolicited inbound traffic to the browser cgroup. Arbitrary apps cannot use the proxy.
- The proxy accepts web traffic only: `CONNECT` to public port 443, plain HTTP to public port 80. It rejects IP literals, local/private destinations, and hostnames blocked by the account's domain policies, and re-validates every resolved IP to block SSRF/DNS-rebinding to LAN/loopback addresses.
- `guardian-browser` asks the root agent to launch Chrome/Chromium/Brave/Edge as the mapped user inside `guardian-browser-<uid>`, forced through the proxy with QUIC, DoH, and non-proxied WebRTC disabled by Chrome policy and command-line flags.
- The installer adds a **Guardian Browser** desktop entry, and the agent sets it as the isolated account's default HTTP/HTTPS/HTML handler in `~/.config/mimeapps.list` so links clicked in other apps open the managed browser. The previous handlers are saved and restored when isolation is disabled. For unrestricted accounts the launcher opens the normal installed browser.
- If the proxy cannot bind, firewall rules fail, or systemd enforcement fails, the sync command fails rather than reporting success; the server keeps the policy in sync-pending/error state.
- P2P, SMB, custom encrypted apps, and arbitrary ports all have no route because direct network access is absent. The managed browser remains normal web browsing and can still use web applications.

This requires a modern Linux host with systemd (user-slice cgroup v2 IP access filters), nftables with `socket cgroupv2` support, a unified cgroup v2 mount at `/sys/fs/cgroup`, and a supported non-Snap Chromium-family browser. It is not available on Windows or Android yet. See [Linux agent](../platforms/linux-agent.md) for limitations, including the post-exec AppImage/portable blocking race.

The new Linux toggles default to **off** in policy presets (`direct_network_access_disabled`, `smb_access_disabled`, `appimage_execution_disabled`, `portable_app_execution_disabled`).

## Android (`sync_android_device_policy`)

AMAPI-aligned fields pushed to Device Owner agents:

- Camera, microphone, screen capture
- App install/uninstall, factory reset protection
- Bluetooth, USB data transfer, developer settings
- Custom short/long support messages

!!! warning
    Device-admin-only Android installs show a UI warning and skip most restrictions. Package suspension and lockout also require Device Owner or profile owner.

See [Android agent](../platforms/android-agent.md).

## Windows

Process and DNS enforcement cover most parental scenarios; dedicated device-policy UI parity with Linux is limited.

## Cloud consoles

No hardware restriction sync for Nintendo/Xbox.

## Related

- [Browser restrictions](browser-restrictions.md)
- [Policy matrix](../reference/policy-matrix.md)
- [Policy assignment](../workflows/policy-assignment.md)
