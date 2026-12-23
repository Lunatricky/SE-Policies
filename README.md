# MD files: rules and specs for all bots and projects

All of Daniel's bots follow what lives here when building or changing apps and code.

## Paths and `[UserName]`

`[UserName]` in any path here (e.g. `C:\Users\[UserName]\source\repos\<repo>`) is a placeholder. Bots must automatically substitute the local user's actual Windows username (`%USERNAME%`) when running commands or reading local paths, and prefer Windows environment shortcuts (`%USERPROFILE%`, `%APPDATA%`, `%LOCALAPPDATA%`) for Windows-only paths. Never commit a real username.

## Inheritance (top-down)

1. **`policies/`** — universal rules for every bot and every project:
   - [`agent-workflow.md`](policies/agent-workflow.md) — files as source of truth, passes, review loop, honest reports, target-repo delivery
   - [`git-and-sessions.md`](policies/git-and-sessions.md) — branching (GitHub Flow), worktrees for parallel bots, atomic commits, tags, project-type table
   - [`testing-and-quality.md`](policies/testing-and-quality.md) — practical test pyramid, static checks, smoke tests, safety-guard verification
   - [`definition-of-done.md`](policies/definition-of-done.md) — completion checklist across project types
   - [`security-and-safety.md`](policies/security-and-safety.md) — least privilege, no shell injection, secrets, safe file ops, Docker isolation
   - [`async-performance.md`](policies/async-performance.md) — responsive UI, cancellation, bounded caches, throttling, measuring
2. **`domains/`** — stack or layer rules; apply every domain that fits:
   - [`frontend/`](domains/frontend/README.md) — UI design, immediate click feedback, progress, XSS/MIME hygiene, filterable views
   - [`backend/`](domains/backend/README.md) — local-first APIs, CSRF/Origin checks, batched OS/IO queries, atomic persistence, graceful shutdown
   - [`desktop-cli/`](domains/desktop-cli/README.md) — cross-platform Windows/Linux builds, CLI conventions, graceful elevation, reversible OS controls
   - [`space-engineers/`](domains/space-engineers/README.md) — Space Engineers rules (`apps/`, `scripts/`, `plugins/`, `mods/`) and [`KNOWN_ISSUES.md`](domains/space-engineers/KNOWN_ISSUES.md)
3. **`projects/`** — specs for general (non-SE) apps ([NetVigil](projects/netvigil.md), [grok-bridge](projects/grok-bridge.md)). SE projects live inside `domains/space-engineers/`.

**docs/** — behavior references (docs/<Project>/LOGIC.md), not rules. See [docs/README.md](docs/README.md).

Lower levels add detail and may override higher ones for their scope. Safety rules are never relaxed. Skip a rule only where it clearly does not apply, and say why.

## Which practices fit which project?

Not every project needs the same ceremony. See the **Project-Type Applicability** tables in [`policies/git-and-sessions.md`](policies/git-and-sessions.md) and [`policies/testing-and-quality.md`](policies/testing-and-quality.md) to match branching, tagging, and testing depth to the project (solo tool vs. multi-bot app vs. open-source repo vs. game mod/script).

## Friend / new machine setup

Setting this up for yourself or on a new computer? Start with [setup/README.md](setup/README.md); your Grok Bot follows [setup/GROK_BOT_RECIPE.md](setup/GROK_BOT_RECIPE.md) to install the rules, the `grok-bridge-cli` skill and two specialist bots.

The structure can grow: add a domain or project file/folder and link it here.
