# AGENTS.md — Repo Guardrails & Build Gate

> Copy this file to the root of each new repository and fill in the `<placeholders>`.

## Repository Boundary (Mandatory)
- **Repo-only confinement:** Never create, edit, move, or delete any file outside this repository root.
- **External policy docs:** Policy and domain docs in `<POLICIES_DIR>` are **read-only reference** — do not modify them during project work unless explicitly asked.
- **No external config edits:** Do not modify system-wide tool configs, IDE settings, or other repositories.
- **Git safety:** Never run `git push`, `git push --force`, or rewrite pushed history unless the user explicitly asks.

## Rules to read
Read and follow from general to specific before making changes:
1. `<POLICIES_DIR>/universal/` (communication, work style, safety and privacy)
2. `<POLICIES_DIR>/categories/coding/` and matching domains under `categories/coding/domains/` (e.g. `frontend/`, `backend/`, `desktop-cli/`, or `space-engineers/`)
3. `<POLICIES_DIR>/projects/<this-project>/README.md` (if present)

## Build & Test Gate
Run and pass with 0 errors before every commit:
- **Build:** `<e.g. go build ./... | dotnet build | npm run build>`
- **Lint / Vet:** `<e.g. go vet ./... | npm run lint>`
- **Tests:** `<e.g. go test -count=1 ./... | dotnet test | npm test>`

## Working Conventions
- Develop on a short-lived branch (`feat/<slug>`, `fix/<slug>`, `refactor/<slug>`, or `pass-<n>`); keep `main` green.
- If multiple bots or sessions work on this repo concurrently, each must use its own `git worktree` and isolated ports/sockets.
- Interactive buttons/controls must give immediate visual feedback on click, and background tasks must show a progress bar or live status.
