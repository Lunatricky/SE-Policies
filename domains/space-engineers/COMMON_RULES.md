# Common rules (Space Engineers scripts and Blueprint Organizer)

Inherits [`../../policies/`](../../policies/README.md) (including Git branching, session branch checks, small atomic diffs, and task-vs-policy precedence in `git-and-sessions.md` and `agent-workflow.md`).

These Space Engineers–specific rules apply to every repo and chat that edits the in-game scripts (`domains/space-engineers/scripts/`) or the SE Blueprint Organizer app (`domains/space-engineers/apps/BlueprintOrganizer/`). The script policy (`GROK_SE_BUILD.md`) and app policy (`APP_BUILD.md`) add rules for their own code; they do not override this file.

---

## 1. SE repo & deploy boundaries

- Work on the branch named in the task prompt. Do not commit on `master`/`main` unless asked.
- Do not edit sibling repos, or SE deploy copies (for example `$(APPDATA)/.../script.cs` or a published app folder), unless that is the compile or publish output.
- Do not dump every remote tip or call the GitHub API unless the user explicitly asks "which branch is newest."

---

## 2. SE policy scope ("how")

Per [`../../policies/agent-workflow.md`](../../policies/agent-workflow.md), the task prompt wins on **scope** and the policy file wins on **how**:

- **For PB scripts:** C# 6 only, obfuscation-safe enums, `MyIni` / Custom Data keys, partials, and per-tick instruction cost.
- **For Blueprint Organizer:** .NET 4.8 target, UI conventions, tests, and publish layout.

If the task prompt and an SE policy conflict, stop and ask rather than "just implementing."
