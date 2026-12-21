# Security and safety

## Least privilege
- Grant only the permissions that are used. For Tauri apps:
  - narrow **capabilities** per window;
  - a strict **CSP** (no `csp: null`), with a looser one only for dev;
  - an **asset scope** limited to the app's own cache folder (never `**`).
- Remove permissions for plugins the frontend doesn't call directly.

## No shelling out with user strings
- Never build `cmd /C`, `sh -c` or PowerShell command lines from paths, file names or other user input. Use OS APIs or vetted plugins (e.g. an "opener" plugin) and pass arguments as data.
- **"Open" actions refuse executables and scripts** by default: `exe`, `com`, `bat`, `cmd`, `ps1`, `vbs`, `js`, `msi`, `lnk`, `scr`, `hta`, `jar`, `reg`, `url`, `sh`, `desktop`, files with the executable bit, and so on. Offer "Reveal in folder" instead.

## Secrets
- No secrets in the repo. Keep them in `.env` (or the OS keychain). `.env` is in `.gitignore`, and a `.env.example` without values documents the keys.
- Don't log secrets or paste them into issues or reports.

## Destructive file operations
- Deletes and overwrites go to a **recovery** location with **undo**, never straight to permanent deletion. Recovery has a size cap and expiry, and never removes recent items.
- A move across devices is **copy → verify (hash) → delete source**. If the source changed during the copy, keep both copies. Same-device moves are atomic renames.
- A failed replace puts the old version back. Cancelling or a crash never loses data, and interrupted jobs are offered resume or rollback.
- Tests use fake data only and include failure paths (disk full, cancel, crash, cross-device).

## Isolation
- Servers and anything exposed to the network or to untrusted code run in **Docker**: non-root user, read-only filesystem where possible, only the needed ports, resource limits, no host mounts beyond data folders. This is Daniel's standing preference for protection against remote code execution.
