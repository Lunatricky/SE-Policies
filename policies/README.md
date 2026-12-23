# Policies (level 1): rules for all bots and all projects

Universal rules that every project and every bot follows. They are written for **coding agents** (e.g. Grok Build) and for the **reviewing assistant** that checks their work. Nothing in `policies/` is specific to one project, game, or stack.

## Inheritance

Rules are read top-down: **`policies/` → matching `domains/<domain>/` → `projects/<project>`** (or the project's folder inside its domain). Lower levels add detail and may override higher ones for their scope; safety rules are never relaxed. Skip a rule only where it clearly doesn't apply, and say why.

## How a project opts in

Add one line near the top of the project's `AGENTS.md` (or its `rules/README.md`):

> Read `MD files/policies/` and the matching `MD files/domains/` folders first. Project rules override them.

Order of precedence: **project safety docs > project rules and docs > domain rules > policies**. If a project needs to deviate, it writes that down in its own rules instead of editing `policies/`.

## Index

| File | Covers |
|---|---|
| [`agent-workflow.md`](agent-workflow.md) | Context in files, passes, task-vs-policy precedence, review loop, honest reports, target-repo delivery |
| [`git-and-sessions.md`](git-and-sessions.md) | GitHub Flow branching, `git worktree` for parallel bots, atomic commits, `.gitignore`/`.gitattributes`, semver tags, project-type table |
| [`testing-and-quality.md`](testing-and-quality.md) | Practical test pyramid, static/cross-platform checks, live smoke tests, safety-guard tests |
| [`definition-of-done.md`](definition-of-done.md) | When a pass or task really counts as done |
| [`security-and-safety.md`](security-and-safety.md) | Least privilege, no shelling out with user input, secrets, safe file operations, Docker isolation |
| [`async-performance.md`](async-performance.md) | Responsive UI, cancellation, priorities, bounded caches, throttling, virtualization |
| [logic-docs.md](logic-docs.md) | Per-project LOGIC.md behavior reference in docs/, updated with every behavior change |

UI rules live in [`../domains/frontend/ui-design.md`](../domains/frontend/ui-design.md). Keep `policies/` concise — add a rule here only when it applies to most projects.
