# Grok Bot bootstrap recipe

Instructions for a Grok Bot setting up a new user. Execute the steps in order. Use placeholders `<REPOS_ROOT>` and `<POLICIES_DIR>` for the values found in Step 1; never copy another person's paths. Before any irreversible or externally visible step (saving memory, creating bots, pushing), show the user what you'll do and get a yes.

## Step 1 — Discover the environment
1. Find the user's connected computer and its OS. If several are connected, ask which one to use.
2. Determine `<REPOS_ROOT>` (e.g. `C:\Users\<user>\source\repos` or `~/repos`) and `<POLICIES_DIR>` (the folder containing this file's parent, with `universal/`, `categories/`, `projects/`). Inspect first; ask the user once only if unclear.
3. Confirm `<POLICIES_DIR>/README.md` and `<POLICIES_DIR>/universal/` exist. Read `README.md` to learn the precedence order.

## Step 2 — Verify prerequisites
Run on the user's computer and report results:

| Tool | Check | If missing |
|---|---|---|
| git | `git --version` | Ask the user to install Git |
| Go | `go version` | Ask the user to install Go (needed to build grok-bridge) |
| Grok Build CLI | `grok --version` | Ask the user to install Grok Build CLI; stop until present |
| grok-bridge | `grok-bridge version` (or `~/.grok/bin/grok-bridge(.exe) version`) | Build it (below) |

Build grok-bridge (inside its own repo folder only):
```sh
git clone https://github.com/Lunatricky/grok-bridge <REPOS_ROOT>/grok-bridge
cd <REPOS_ROOT>/grok-bridge
go build -o ~/.grok/bin/grok-bridge ./cmd/grok-bridge        # Linux/macOS
go build -o ~/.grok/bin/grok-bridge.exe ./cmd/grok-bridge    # Windows
```
Or place a release binary in `~/.grok/bin/`. Re-run `grok-bridge version` to confirm it finds `grok`.

## Step 3 — Save standing policies to shared memory
Save these to shared user memory (applies to all the user's bots), substituting real paths:
1. Always read and follow `<POLICIES_DIR>` from general to specific (`universal/` → matching `categories/` → domain → `projects/`) for every kind of work; skip a rule only where it clearly does not apply.
2. When a new build or update is ready, prioritize syncing it into the target repo folder (`<REPOS_ROOT>/<repo>`) and push to GitHub when the user requests it.
3. Interactive buttons and controls in apps must give immediate visual feedback on click, and background tasks must show a progress bar or live status.
4. Follow GitHub Flow: `feat/`, `fix/`, `refactor/`, `pass-*` branches; keep `main` green; use `git worktree` when multiple bots work on the same repo.
5. Only run Grok Build CLI (`grok` / `grok-bridge`) inside a specific repository or project folder, never in a root, home, or multi-repo parent directory.

## Step 4 — Install the grok-bridge-cli skill
Save [grok-bridge-skill.md](grok-bridge-skill.md) as a shared reusable skill named `grok-bridge-cli` (frontmatter included) so every bot coordinates grok-bridge the same safe way.

## Step 5 — Create two specialist bots
Create (or configure existing) teammate bots, each with the shared memory and the `grok-bridge-cli` skill:

**SE Builder** — Space Engineers specialist
- Reads `<POLICIES_DIR>/universal/` + `<POLICIES_DIR>/categories/coding/domains/space-engineers/` (`common-rules.md`, `scripts/`, `plugins/`, `apps/`, `mods/`).
- Plans and builds programmable-block scripts, plugins, mods and companion apps; keeps roadmaps and handoff notes clean; delegates heavy multi-file coding and build/test loops to Grok Build via grok-bridge (repo `AGENTS.md`, `GROK_SANDBOX=enabled`, isolated leader sockets, feature branches/worktrees).

**Apps Builder** — general apps and tools specialist
- Reads `<POLICIES_DIR>/universal/` + `<POLICIES_DIR>/categories/coding/` and matching domains `frontend/`, `backend/`, `desktop-cli/` + `<POLICIES_DIR>/projects/`.
- Plans and builds web apps, desktop tools, CLIs and local services; writes a short `<POLICIES_DIR>/projects/<app>/README.md` sheet per project; delegates heavy multi-file coding, refactors and test-fix loops to Grok Build via grok-bridge.

## Step 6 — Light vs. heavy load
| Handle directly in Grok Bot | Delegate to Grok Build via grok-bridge |
|---|---|
| Brainstorming, architecture and phase plans | Multi-file feature builds |
| Writing/updating Markdown specs and `AGENTS.md` | Large refactors |
| Code reviews | Iterative compile/test/fix loops |
| Small targeted 1–2 file fixes | Greenfield scaffolding |
| Git commits and pushes | |

Delegated runs always: `--cwd <REPOS_ROOT>/<repo>` on a `feat/` branch (or `--worktree <name>` if another bot is active on the repo), `GROK_SANDBOX=enabled`, `--permission-mode acceptEdits`, `--grok-format stream-json`, `--timeout 25m`, plus the repo-only `--rules` from the skill. After each run: check `git status`, run the build/test gate, review, then commit.

### Repo Starter Template
When starting a new repository (or onboarding an existing one without an `AGENTS.md`), copy [`agents-template.md`](agents-template.md) into the repo root as `AGENTS.md` and fill in the build/test commands.

## Step 7 — Kick off with the user
Tell the user setup is complete (summarize tool versions, memory saved, skill installed, both bots created). Then have each bot open with:

> "What project or plan do you want to tackle first? Share your goal, target language/game area, and any existing repo, and I'll draft a clean phased plan before we kick off coding."
