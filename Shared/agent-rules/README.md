# Shared rules for all projects

Generic rules that every project in this repo can use. They are written for **coding agents** (e.g. Grok Build) and for the **reviewing assistant** that checks their work. Nothing in here is specific to one project.

## How a project opts in
Add one line near the top of the project's `AGENTS.md` (or its `rules/README.md`):

> Read `../Shared/` first. Project rules override Shared.

Order of precedence: **project safety docs > project rules and docs > Shared**. If a project needs to deviate from Shared, it writes that down in its own rules. It doesn't edit Shared for one project.

## Index
| File | Covers |
|---|---|
| `agent-workflow.md` | Context in files, passes with a `PASS-N.md` brief, sessions, review loop, honest reports |
| `definition-of-done.md` | When a pass or task really counts as done |
| `ui-design.md` | Mockup as visual reference, calm UI, consistent actions, standard shortcuts |
| `security-and-safety.md` | Least privilege, no shelling out with user input, secrets, safe file operations, isolation |
| `async-performance.md` | Responsive UI, cancellation, priorities, bounded caches, throttling, virtualization |
| `git-and-sessions.md` | Gitignore, commits, branches, checkpoints |

Keep these files short. Add to Shared only when a rule applies to most projects.
