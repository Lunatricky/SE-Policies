# Git and sessions

A practical, lightweight Git standard built around **GitHub Flow** — avoiding enterprise bureaucracy (like multi-branch GitFlow) while keeping `main` always safe and parallel bot sessions isolated.

## Branching (GitHub Flow)
- **Keep `main` always buildable and green.** Tests, `vet`/lint, and target-platform compile checks must pass before merging to `main`.
- **Never develop new features or refactors directly on `main`.** Create a short-lived branch per change or pass:
  - `feat/<slug>` — new feature
  - `fix/<slug>` — bug fix
  - `refactor/<slug>` — structural change without behavior change
  - `pass-<n>` — multi-item pass brief
- **Direct commits to `main`** are acceptable only for tiny, zero-risk doc or typo fixes on solo repos.
- Keep branches short-lived (hours to a couple of days), merge to `main` once the [Definition of Done](definition-of-done.md) is met, and delete the merged branch.
- **Skip GitFlow** (`develop` / `release` / `hotfix` branches) unless a project actively maintains multiple shipped major versions at once.

## Cheap branch check (start of session)
On the **first edit** of a session (skip if the user already named or confirmed the branch):
```sh
git branch --show-current
git log -1 --format='%ci %s'
```
If the current branch doesn't match the task (or is stale), **stop and ask** in one sentence rather than silently switching or committing to the wrong branch.

## Parallel bots: use `git worktree`
When two bots or sessions touch the same repo at the same time:
- Give each session its own **worktree and branch** from fresh `main`:
  `git worktree add ../<repo>-<slug> -b feat/<slug> main`
- Worktrees share Git objects but **not** runtime state — isolate ports, temp sockets (e.g. `--leader-socket`), and local env/cache files per worktree.
- Remove finished worktrees with `git worktree remove <path>` after merging.

## Commits & diff hygiene
- **Small, atomic commits** — one logical item per commit, with clear prefixed messages:
  `feat: add filter chips to Local Ports`, `fix: handle unelevated WMI fallback`, `A3: run scans on background worker`.
- **Don't mix refactors or whole-file reformatting with behavior changes.** Keep diffs reviewable.
- **Commit before any big refactor** or risky change (file splits, module moves, dependency upgrades) so rollback is one command.
- **Checkpoint at the end of every session:** tick off the pass brief, add "Next steps", commit, and push when requested.

## Repo hygiene (`.gitignore`, `.gitattributes`, tags)
- **`.gitignore` before the first commit:** build outputs (`dist/`, `target/`, `bin/`, `node_modules/`), local DBs/WAL files, temp files, `.env`, OS junk (`Thumbs.db`, `.DS_Store`).
  - *Watch out:* don't accidentally ignore embedded source assets that the build requires (e.g. `ui/index.html` or intentionally committed assets).
- **`.gitattributes` for cross-platform repos (Windows + Linux):** normalize text line endings (`* text=auto`, `*.sh text eol=lf`, `*.ps1 text eol=crlf`) so diffs aren't polluted by CRLF/LF flips.
- **Semantic version tags** (`v1.2.0`) on `main` for meaningful releases so builds and regressions are easy to trace.

## Safety
- **Never rewrite published history** (`git push --force`, amending, or rebasing pushed commits) without the user's explicit OK.
- **Never commit secrets.** If one slips in, rotate it immediately — removing it from Git history is not enough.

## Project-type applicability

| Project type | Branching | Commits & tags | Worktrees |
|---|---|---|---|
| **Solo / personal tool** | Short `feat/` / `fix/` branches; tiny doc typos ok on `main` | Small clear commits; tag major releases (`v1.0.0`) | Only if running parallel bots |
| **Multi-bot active app** (e.g. NetVigil) | Strict feature/pass branches; `main` always green | Atomic prefixed commits; semver tag each shipped build | **Required** when >1 bot edits concurrently |
| **Open-source / shared repo** | Feature branches + PR review; never push directly to `main` | Conventional Commits + changelog + semver tags | Recommended for parallel PRs |
| **Game mod / script** | Branch named in task prompt; never commit on `master`/`main` unasked | Small diffs; never mix style reformats with logic fixes | Optional |
