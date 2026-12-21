---
name: grok-bridge-cli
description: Use when coordinating phased coding work on a repository via the grok-bridge Go wrapper around Grok Build CLI, strictly confining edits to that repo and isolating parallel bot runs.
---

# Grok Bridge CLI (Repo-Scoped Coordination)

Use `grok-bridge` (the Go wrapper around `grok` / Grok Build CLI) to start, list, read, and continue coding sessions on a target repository while strictly confining edits to that repository and avoiding collisions when multiple bots run at once.

## Binary Lookup
- `grok-bridge` resolves `grok` via `--grok-bin` > `GROK_BIN` > `PATH` > `~/.grok/bin/grok(.exe)`.
- On Windows, `grok-bridge.exe` lives in `~/.grok/bin/grok-bridge.exe` (or on `PATH`).

## Mandatory Repo-Only Confinement
Always enforce all five guardrails when coordinating work on a repo:
1. **Scope working directory:** Always pass `--cwd "<repo-root>"` (or a specific sub-project folder inside it). `grok-bridge` refuses roots, home/Desktop/Documents/Downloads/AppData, temp/system folders, and non-project folders with exit code `3`. Never pass `--add-dir` or point `--cwd` at a parent folder containing multiple repos.
2. **Enable sandbox:** Set `GROK_SANDBOX=enabled` in the environment before invoking `grok-bridge` (`$env:GROK_SANDBOX = "enabled"` on PowerShell, `GROK_SANDBOX=enabled` on Linux/macOS).
3. **Safe permission mode:** Use `--permission-mode acceptEdits` (or `plan` for read-only planning). Never use `--always-approve` or `--permission-mode bypassPermissions`. If a headless coding task needs specific build/test commands (e.g. `dotnet build`, `go test`), pass explicit `--allow` rules or supply inspection context directly in the prompt so headless runs do not stall on shell approval.
4. **Explicit boundary rule:** Always pass `--rules` stating that no file may be created, edited, moved, or deleted outside `<repo-root>` (read-only reference to external policy/doc repos is allowed), external app/tool configs must not be modified, and `git push` is forbidden unless explicitly requested.
5. **Repo-local `AGENTS.md`:** Ensure the target repo has an `AGENTS.md` at its root repeating the repo-only boundary, build/test gate, and read-only links to any external policy docs.

## Parallel-Bot Safety & Timeout Hygiene
1. **Isolated leader socket (automatic):** By default, `grok-bridge` automatically passes a unique per-run `--leader-socket` (`~/.grok/leader-bridge-<id>.sock`) and cleans it up on exit so multiple bots running concurrently never collide on `~/.grok/leader.sock`. Pass `--shared-leader` only if you deliberately want the default shared leader.
2. **Explicit session IDs:** Never use `--continue` (`-c`) when multiple bots may run. Capture `session_id` from `grok-bridge new` and pass `--session <id>` on follow-ups.
3. **Separate repos or worktrees:** If two bots work on the **same** repository at the same time, each must use its own `--worktree <name>` so they do not fight over `.git/index.lock` or overwrite each other's files.
4. **Timeout & streaming:** Default `--timeout` is `25m` (override with `--timeout <duration>` for larger tasks). For long multi-step edits, prefer `--grok-format stream-json` so partial progress is flushed incrementally instead of waiting for a single end-of-run JSON blob (which is lost if a run times out).

## Commands
| Command | Purpose |
|---|---|
| `grok-bridge new [flags] [PROMPT\|-]` | Start a new session (auto-generates UUID unless `--session-id` is set). |
| `grok-bridge send --session <ID\|TITLE> [--fork] [flags] [PROMPT\|-]` | Continue an existing session (prefer explicit `--session` over `--continue`). |
| `grok-bridge sessions [--query TEXT] [--limit 20] [--all]` | List or search prior sessions. |
| `grok-bridge read --session <ID>` (alias `export`) | Read a session transcript (`--raw` for plain output). |
| `grok-bridge version` | Print `grok-bridge` and `grok` CLI versions. |

Common flags: `--cwd`, `--permission-mode`, `--rules`, `--allow`, `--deny`, `--system-prompt`, `--worktree`, `--worktree-ref`, `--agent`, `--model`, `--max-turns`, `--prompt-file`, `--stdin` / `-`, `--grok-format` (`json` | `stream-json` | `plain`), `--leader-socket` / `--shared-leader`, `--timeout` (default `25m`), `--raw`.

## Canonical Workflow (Phased Development)
1. **Before launching:** Verify `git status` in `<repo-root>` and keep the phase scope focused on one deliverable or sub-phase.
2. **Start a phase session (PowerShell example):**
   ```powershell
   $env:GROK_SANDBOX = "enabled"
   grok-bridge.exe new `
     --cwd "<repo-root>" `
     --permission-mode acceptEdits `
     --grok-format stream-json `
     --timeout 25m `
     --rules "REPO-ONLY CONFINEMENT: Never create, edit, move, or delete any file outside <repo-root>. External policy docs are read-only reference only. Follow AGENTS.md. Never git push." `
     --prompt-file "<phase-brief.txt>"
   ```
3. **Inspect & continue:** Parse the returned JSON for `session_id`, check `git status` and build/test gates, and use `grok-bridge send --session <id>` for follow-ups or fixes.
4. **Commit cleanly:** Make one logical local commit per completed sub-phase after the build/test gate passes with 0 errors. Never push unless the user asks.
