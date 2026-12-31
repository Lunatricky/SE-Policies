# grok-bridge

Go wrapper around the Grok Build CLI (`grok.exe`) so the user's bots can start, resume, and read coding sessions cleanly and safely in parallel.

- **Repo:** `Lunatricky/grok-bridge`
- **Local path:** `C:\Users\[UserName]\source\repos\grok-bridge`
- **Read:** [`../../universal/`](../../universal/README.md), [`../../categories/coding/domains/desktop-cli/`](../../categories/coding/domains/desktop-cli/README.md)

## Key project conventions

- **Per-run socket isolation:** auto-isolate `--leader-socket` per run so parallel bots never collide on a shared Grok Build leader socket.
- **Default timeout:** use a **25-minute** default timeout for phased coding runs.
- **Strict repo-folder scoping:** only ever invoke Grok Build / `grok-bridge` inside the target repository or project/sub-project folder — never in a root, home, or unrelated directory.
- **CLI contract:** single Go binary (`grok-bridge.exe` / `grok-bridge`), structured exit codes and output, synced to the user's PC and pushed to GitHub on every release.
