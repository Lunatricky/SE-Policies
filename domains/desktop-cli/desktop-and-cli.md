# Desktop and CLI apps

## Cross-platform hygiene (Windows & Linux)
- Support Windows and Linux unless the spec says otherwise; prefer a **single self-contained binary**.
- Isolate OS-specific code behind build tags (e.g. `_windows.go` / `_linux.go`) or thin platform adapters.
- Always build paths with OS path APIs (`filepath.Join`), handle CRLF/LF cleanly, and verify cross-compilation for every target OS before merging.

## Predictable CLI UX
- **Standard flags & commands:** `--help` on every command, a `version` command, `--json` for machine-readable output, and `--quiet` to silence progress lines.
- **Streams:** send primary data/results to `stdout`; send errors, warnings, and progress lines to `stderr`.
- **Clear exit codes:** `0` on success, non-zero on failure with documented categories (e.g. `1` runtime error, `2` invalid usage/flags, `3` permission/elevation required).
- **Non-destructive defaults:** read-only or dry-run by default; destructive actions require an explicit flag or confirmation and state exactly what will change.
- **Progress:** long operations print live progress or step status to `stderr` (silenced with `--quiet`).

## Graceful elevation (Windows & Linux)
- **Never crash or refuse to open when unelevated.** Run all read-only inspection that works without Admin/root, and degrade unavailable fields cleanly.
- **Clear Admin hints:** when unelevated, surface a concise banner or note explaining what requires elevation, include a copyable Admin launch command (using the current executable path), and mark individual elevated actions clearly.

## OS-native, reversible system changes
- **Work with the OS, not against it:** when disabling or toggling an OS feature (Windows services, built-in firewall groups, `systemd` units), use the OS's official settings, service controls, or firewall groups rather than ad-hoc kills or stacked rules that the OS will revert.
- **Keep a revert history:** record every system modification (firewall rule, service toggle, suspended process) in an append-only per-user change log (e.g. `~/.<app>/changes.jsonl`) and provide a one-click or one-command **Revert** path.
- **Guard critical OS targets:** block destructive or suspend actions against critical system PIDs/services.

## Config, storage & delivery
- Keep config and state in one documented per-user folder; write config/state files atomically (same-dir temp file + `fsync` + rename, with short Windows retry on `EPERM`/`EBUSY`).
- Sync finished binaries and source updates to `C:\Users\[UserName]\source\repos\<repo>` on Mainframe and push to GitHub (see [`../../policies/agent-workflow.md`](../../policies/agent-workflow.md)).
