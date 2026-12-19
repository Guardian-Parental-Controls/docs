# File browser

The **Files** tab on a Linux, Windows, or Android device page lets household
administrators browse storage, preview files, search, upload files, and download
files from the web console. Xbox and Nintendo Switch devices show a clear
"not available" message instead.

Only browsing and transfers are supported. Rename, move, delete, editing,
permission changes, and on-device archive extraction are intentionally not
exposed.

## Permissions

File access is granted per device and per action:

| Permission | Allows |
| --- | --- |
| Browse files | List folders, open previews, and run searches |
| Download files | Preview and download files |
| Upload files | Send files to a writable folder |

Household owners and administrators with access to the device get all three
permissions by default. Other parents need explicit `can_browse_files`,
`can_download_files`, and/or `can_upload_files` flags on their household
membership for that device. Access to a child's device through a parent-child
mapping does not grant file access to that device.

## How transfers work

Agents keep an outbound-only connection. The web console sends short control
commands over the existing device WebSocket and polls job status through the
session API. File contents never travel over the WebSocket and are never stored
in the database:

1. The server creates a short-lived job and sends a one-time, hashed bearer
   token to the agent in the start command.
2. The agent performs the work in a bounded background task so time-sensitive
   policy commands stay responsive.
3. For previews and downloads, the agent streams chunks to a temporary server
   staging file. Uploads stream in chunks from the server's temporary staging
   file to the device.
4. The server verifies size and SHA-256 checksums, then serves completed
   previews/downloads to the browser. Transfers can be canceled and retried;
   retries resume from the partial content when available.

Temporary transfer files live outside the database in a protected directory
(`GUARDIAN_FILE_TRANSFER_DIR`, defaulting to the Flask instance directory).
Jobs expire automatically. Browser sessions cannot access staging files
directly, and tokens are cleared as soon as a job completes, fails, is
canceled, or expires.

Upload conflicts never overwrite silently. The uploader chooses one of:

- **Keep both** (default): saves with a numbered name such as `report (1).pdf`.
- **Don't upload**: fails if the name already exists.
- **Replace**: explicitly overwrites the existing file.

If the source file changes during a download or preview, the transfer stops
with an error instead of serving mixed content.

## Device-specific notes

### Linux

The agent exposes the filesystem root and enforces a protected-path policy for
virtual filesystems and Guardian/system locations such as `/proc`, `/sys`,
`/dev`, `/run`, `/etc`, `/boot`, `/root`, `/var/lib`, `/var/log`, and Guardian
installation paths. Symlinks are resolved and checked before every operation.

### Windows

The agent lists available drive letters. Windows system directories, the
Guardian configuration directory under `ProgramData`, and the Recycle Bin /
System Volume Information folders are protected.

### Android

Browsing shared storage on Android 11 and newer requires **All files access**
(`MANAGE_EXTERNAL_STORAGE`), which is a special access the user grants in
Android Settings. Being Device Owner does not grant it automatically. If access
has not been granted, the Files tab explains the requirement and offers an
**Open Android settings** button that takes the user to the correct screen.

Even with all-files access granted, Android does not allow one app to read other
apps' private directories inside `Android/data` and `Android/obb`. Those folders
are hidden/blocked, and the agent only reports accessible storage volumes. The
Guardian agent's own private data is protected as well.

The manifest also declares legacy storage permissions for Android 10 and older
devices. On those versions, users grant Storage permission from the app's
system settings screen.

## Configuration

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `GUARDIAN_FILE_TRANSFER_DIR` | `<Flask instance>/file-transfers` | Temporary staging directory outside the database |
| `GUARDIAN_FILE_TRANSFER_MAX_BYTES` | 2 GiB | Maximum download/upload size (1 MiB – 16 GiB) |
| `GUARDIAN_FILE_PREVIEW_MAX_BYTES` | 25 MiB | Maximum file size eligible for inline preview |
| `GUARDIAN_FILE_BROWSE_JOB_TTL_SECONDS` | 180 | Lifetime of browse/search job results |
| `GUARDIAN_FILE_TRANSFER_JOB_TTL_SECONDS` | 1800 | Lifetime of completed transfer results and content |

Invalid or legacy agent versions without file support show an update-required
message rather than breaking normal device commands.
