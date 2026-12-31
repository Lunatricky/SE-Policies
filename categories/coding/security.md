# Coding security

Extends [`../../universal/safety-and-privacy.md`](../../universal/safety-and-privacy.md) for software.

## Least privilege in apps
- Grant only the permissions and scopes the app actually needs.
- For webviews / desktop shells (e.g. Tauri, Electron): narrow capabilities per window; enforce a strict CSP (never `csp: null` in production); restrict asset/file scopes to the app's own folder.

## No shelling out with user strings
- Never build `cmd /C`, `sh -c`, or PowerShell command lines by interpolating paths, file names, or user input. Use native OS APIs or pass arguments as a structured array (`shell: false`), and validate inputs against strict allowlists.
- **Open** actions refuse executables and scripts by default (`exe`, `com`, `bat`, `cmd`, `ps1`, `vbs`, `js`, `msi`, `lnk`, `scr`, `hta`, `jar`, `reg`, `url`, `sh`, `desktop`, and files with the executable bit). Offer "Reveal in folder" instead.

## Secrets in repos
- Keep secrets in `.env` or the OS keychain. `.env` stays in `.gitignore`, with a value-free `.env.example`.
- Never commit secrets. If one slips in, rotate it immediately.

## Destructive file operations
- Deletes and overwrites go to a recovery location with undo, never straight to permanent deletion. Recovery has a size cap and expiry.
- A move across devices is copy → verify (hash) → delete source. If the source changed during the copy, keep both copies.
- Tests use fake data only and include failure paths.

## Isolation
Servers and anything exposed to the network or to untrusted code run in Docker: non-root user, read-only filesystem where possible, only the needed ports, resource limits, and no host mounts beyond data folders.
