# Common rules (scripts and SE Blueprint Organizer)

These rules apply to every repo and every chat that edits one: the in-game scripts (`MD files/domains/space-engineers/scripts/`) and the SE Blueprint Organizer app (`MD files/domains/space-engineers/apps/BlueprintOrganizer/`). The script policy (`Scripts/GROK_SE_BUILD.md`) and the app policy (`BlueprintOrganizer/APP_BUILD.md`) add rules for their own code; they do not override this file.

---

## 1. Git hygiene

- Work on the branch named in the task prompt. Do not commit on `master` unless asked.
- Small diffs. Do not mix a refactor or a file move with a behavior change.
- Do not edit sibling repos, or deploy copies (for example `$(APPDATA)/.../script.cs`, or a published app folder), unless that is the compile or publish output.
- Do not reformat a whole file "for style" in the same change as a fix.

### Branch check (cheap)

On the **first edit** of a session only (skip if the user already named or confirmed the branch this chat):

```
git branch --show-current
git log -1 --format='%ci %s'
```

Compare that name to the task. If they differ, or the task names a branch you know is stale, **stop and ask**. One sentence: current branch + why it might be wrong.

Do **not** dump every remote tip or call the GitHub API unless the user asks "which branch is newest." Do not silently switch.

---

## 2. Task prompt vs the policy file

The task prompt wins on **scope** (which files, which behavior).

The policy file wins on **how** (for scripts: enums, INI, partials, tick cost; for the app: .NET 4.8, UI conventions, tests, publish).

If those conflict, stop and ask rather than "just implementing."
