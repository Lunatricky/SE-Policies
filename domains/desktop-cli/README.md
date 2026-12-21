# Desktop / CLI domain

Applies to command-line tools and local desktop apps. Inherits `../../policies/`.

- **Cross-platform:** Windows and Linux unless the spec says otherwise; prefer a single self-contained binary; isolate OS-specific code behind build tags or adapters.
- **Non-destructive defaults:** read-only or dry-run by default; destructive actions need an explicit flag or confirmation, and say exactly what they will change.
- **Clean exit codes:** `0` success, non-zero for errors (document the codes); errors go to stderr, results to stdout; offer `--json` where machine-readable output helps.
- **Predictable config:** one per-user config/data folder, `--help` on every command, a `version` command.
- **Progress:** long operations print progress or status lines (silenced with `--quiet`).