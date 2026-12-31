# Blueprint Organizer runtime, tests, and publish

## 1. C# and .NET

- Target **.NET Framework 4.8** (`net48`), C# **7.3** (`<LangVersion>7.3</LangVersion>`). No C# 8+ features (no `using var`, switch expressions, `??=`, ranges, nullable annotations).
- Solution layout: `SEBlueprintOrganizer.Core` (no UI types except what the shared code needs), `SEBlueprintOrganizer` (WinForms window plus the CLI, one exe; `bpo.exe` is a copy), `tests/SEBlueprintOrganizer.Core.Tests` (a console test exe, no test framework).
- SDK-style projects: new `.cs` files need no `.csproj` entry.
- Logic goes in Core so the unit tests and the CLI reach it; the WinForms layer only shows and wires.
- Do not use a class name that clashes with a `Control` member (a class named `Layout` clashes with `Control.Layout`).
- Files with non-ASCII characters are saved without a BOM; `.cs`, `.md`, `.ps1` and `.csproj` use CRLF.
- Never write to `Blueprints\local` outside a user action. Every write to a blueprint snapshots to `.history` first (`TESTING.md` section 12).

---

## 3. Tests and the sandbox

- Tests run only in the `%TEMP%` sandbox (`%TEMP%\bpo-sandbox`, built by `tools\bpo-selftest.ps1`). Never the real `Blueprints\local`, never `Tools\SETest`.
- Three checks, all must pass before a commit that changes behavior:
  1. Unit tests: `tests\SEBlueprintOrganizer.Core.Tests\bin\<Config>\SEBlueprintOrganizer.Core.Tests.exe` (pass/fail count printed).
  2. Selftest: `tools\bpo-selftest.ps1`.
  3. GUI-shot pass: `tools\bpo-gui-shots.ps1 -Out <dir>`. It runs off-screen, in-process, against the sandbox copy of the app and takes numbered shots. Every new visible feature adds checks and shots; new shots are numbered after the last one.
- Run builds and tests from a private copy of the tree when the Debug exe is running (it locks `bin\Debug`).
- `tools\bpo-selftest.ps1 -NoDialogs` skips the `dialog-audit` checks (they create window handles off-screen). Use it while the user is working at the PC; run the full selftest and the GUI-shot pass before publishing.
- A new rule in these MD files is not done until a test or a GUI check pins it.

---

## 4. Publish and git

- Commits are **local**. Never push unless the user says to.
- Logical commits (core, UI, tools), message says what and why; the unit tests pass at each publish.
- `tools\publish.ps1` builds Release, runs the unit tests, and deploys to `Tools\SEBlueprintOrganizer` (its `data\` is never overwritten). If the published app is running, close it with `CloseMainWindow` (never kill it) and reopen it from `Tools\SEBlueprintOrganizer` after.
- Never close Visual Studio. Never overwrite or modify `Tools\SETest`.
- The release **zip** (`publish\SEBlueprintOrganizer-<version>-<date>.zip`) is made on request only; do not hand it out or upload it unasked.
- MD files repos and script repos are not committed by an app task unless the user asks; list the changes instead.

---

## 5. Where things live

- Shared rules: `MD files/categories/coding/domains/space-engineers/common-rules.md`.
- In-game script rules: `MD files/categories/coding/domains/space-engineers/scripts/`.
- App rules, tests spec, recipes, design notes: this folder.

---
