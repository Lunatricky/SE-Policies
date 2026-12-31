# Common rules (Space Engineers scripts and Blueprint Organizer)

These Space Engineers–specific rules apply to every repo and chat that edits in-game scripts or the SE Blueprint Organizer app. Script rules and the app build policy add detail for their own code.

## 1. SE repo and deploy boundaries

- Work on the branch named in the task prompt. Do not commit on `master`/`main` unless asked.
- Do not edit sibling repos, or SE deploy copies (for example `$(APPDATA)/.../script.cs` or a published app folder), unless that is the compile or publish output.
- Do not dump every remote tip or call the GitHub API unless the user explicitly asks "which branch is newest."

## 2. SE policy scope

The task prompt wins on **scope**. These files win on **how**:

- **For PB scripts:** C# 6 only, obfuscation-safe enums, `MyIni` / Custom Data keys, partials, and per-tick instruction cost. See [`scripts/`](scripts/README.md).
- **For Blueprint Organizer:** .NET 4.8 target, UI conventions, tests, and publish layout. See [`../../../../projects/se-app-blueprint-organizer/app-build.md`](../../../../projects/se-app-blueprint-organizer/app-build.md).

If the task prompt and an SE policy conflict, stop and ask rather than implementing a guess.
