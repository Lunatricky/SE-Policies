# Security and safety

## Least privilege
- Grant only the permissions and scopes the app actually needs; remove unused plugins, capabilities, and broad filesystem globs.
- For webviews / desktop shells (e.g. Tauri, Electron, embedded web UIs):
  - narrow capabilities per window;
  - enforce a strict **CSP** (never `csp: null` in production);
  - restrict asset/file scopes to the app's own folder (never `**`).

## No shelling out with user strings
- Never build `cmd /C`, `sh -c`, or PowerShell command lines by interpolating paths, file names, or user input. Use native OS APIs or pass arguments as a structured array (`shell: false`), and validate inputs against strict allowlists.
- **"Open" actions refuse executables and scripts** by default: `exe`, `com`, `bat`, `cmd`, `ps1`, `vbs`, `js`, `msi`, `lnk`, `scr`, `hta`, `jar`, `reg`, `url`, `sh`, `desktop`, and files with the executable bit. Offer "Reveal in folder" instead.

## Secrets
- No secrets in the repo. Keep them in `.env` or the OS keychain. `.env` stays in `.gitignore`, with a value-free `.env.example` documenting required keys.
- Never log secrets or paste them into issues, commits, or reports.

## No personal usernames in repos
- Never hardcode a personal OS username (like `C:\Users\<real-name>\...`) in committed repo files, docs, placeholders, or tests. Use `C:\Users\[UserName]\...`, or Windows environment shortcuts (`%USERPROFILE%`, `%APPDATA%`, `%LOCALAPPDATA%`) when the path is Windows-only.
- Bots reading `[UserName]` in a path must substitute the local user's username (`%USERNAME%`) automatically.

## Destructive file operations
- Deletes and overwrites go to a **recovery** location with **undo**, never straight to permanent deletion. Recovery has a size cap and expiry, and never removes recent items.
- A move across devices is **copy → verify (hash) → delete source**. If the source changed during the copy, keep both copies. Same-device moves are atomic renames.
- A failed replace restores the previous version. Cancellation or a crash never loses data, and interrupted jobs offer resume or rollback.
- Tests use fake data only and include failure paths (disk full, cancel, crash, cross-device).

## Isolation
- Servers and anything exposed to the network or to untrusted code run in **Docker**: non-root user, read-only filesystem where possible, only the needed ports, resource limits, and no host mounts beyond data folders. This is Daniel's standing preference for protection against remote code execution.
