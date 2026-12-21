# Policies (level 1): rules for all bots and all projects

Generic rules that every project and every bot follows. They are written for **coding agents** (e.g. Grok Build) and for the **reviewing assistant** that checks their work. Nothing in here is specific to one project or stack.

## Inheritance
Rules are read top-down: **`policies/` → matching `domains/<domain>/` → `projects/<project>/`** (or the project's own folder inside its domain). Lower levels add detail and may override higher ones for their scope; safety rules are never relaxed. Skip a rule only where it clearly doesn't apply, and say why.

## How a project opts in
Add one line near the top of the project's `AGENTS.md` (or its `rules/README.md`):

> Read `MD files/policies/` and the matching `MD files/domains/` folders first. Project rules override them.

Order of precedence: **project safety docs > project rules and docs > domain rules > policies**. If a project needs to deviate, it writes that down in its own rules. It doesn't edit policies for one project.

## Index
| File | Covers |
|---|---|
| `agent-workflow.md` | Context in files, passes with a `PASS-N.md` brief, sessions, review loop, honest reports |
| `definition-of-done.md` | When a pass or task really counts as done |
| `security-and-safety.md` | Least privilege, no shelling out with user input, secrets, safe file operations, isolation |
| `async-performance.md` | Responsive UI, cancellation, priorities, bounded caches, throttling, virtualization |
| `git-and-sessions.md` | Gitignore, commits, branches, checkpoints |

UI rules (mockup as visual reference, calm UI, consistent actions, standard shortcuts, click feedback and progress) moved to `../domains/frontend/ui-design.md`.

Keep these files short. Add to policies only when a rule applies to most projects.