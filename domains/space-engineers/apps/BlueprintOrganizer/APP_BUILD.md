# SE Blueprint Organizer — build policy

Use this on **every** change to the SE Blueprint Organizer app (repo `SEBlueprintOrganizer`, branch named in the task). It is the app counterpart of `Scripts/GROK_SE_BUILD.md`, which is for in-game scripts only and does not apply here.

Shared rules (git hygiene, task prompt vs policy): `MD files/Shared/COMMON_RULES.md`. Behaviour of the app (tags, manifest, recipes, duplicates, backups): `TESTING.md` and `RECIPES.md` in this folder.

---

## 1. C# and .NET

- Target **.NET Framework 4.8** (`net48`), C# **7.3** (`<LangVersion>7.3</LangVersion>`). No C# 8+ features (no `using var`, switch expressions, `??=`, ranges, nullable annotations).
- Solution layout: `SEBlueprintOrganizer.Core` (no UI types except what the shared code needs), `SEBlueprintOrganizer` (WinForms window plus the CLI, one exe; `bpo.exe` is a copy), `tests/SEBlueprintOrganizer.Core.Tests` (a console test exe, no test framework).
- SDK-style projects: new `.cs` files need no `.csproj` entry.
- Logic goes in Core so the unit tests and the CLI reach it; the WinForms layer only shows and wires.
- Do not use a class name that clashes with a `Control` member (a class named `Layout` clashes with `Control.Layout`).
- Files with non-ASCII characters are saved without a BOM; `.cs`, `.md`, `.ps1` and `.csproj` use CRLF.
- Never write to `Blueprints\local` outside a user action. Every write to a blueprint snapshots to `.history` first (`TESTING.md` section 12).

---

## 2. UI conventions

- **Head gap.** On every tab and dialog, a head row (title, buttons, filters) is separated from the table or content below it by at least `UiLayout.HeadGap` (12 px), measured from the bottom of the head's controls to the top of the table. Use the shared `HeadLayout` helper; don't hard-code margins or docks per tab. A head that wraps or grows (more buttons, longer text) pushes the table down; it never overlaps. A new tab or dialog must add a gap check to the GUI-shot pass, and the check fails below the constant.
- **Controls in a head row (v12c).** Buttons share the same top and height. Shorter controls in the row (the search box, the removable filter labels, combo boxes, check boxes) are vertically centred on the buttons. The shared `HeadLayout` helper does this for every head row (`HeadLayout.Head` / `FitHead` call `AlignRows`), so a button placed right after the search box (such as **Filters…**) never sits lower than the other buttons. Check: `bpo dialog-audit` builds the organizer window without showing it and checks the Duplicates, History and Projections head rows, with and without filter labels: all buttons share Top and Height, and the search box and filter labels are centred within ±1 px. The selftest runs it.
- **Spacing inside a head row (v12f).** Neighbouring controls in a head button row (buttons, the search box, the Filters button, filter labels) keep `UiLayout.ControlGap` (8 px) between them, horizontally; when the row wraps, the next line keeps the same 8 px under the line above. The search box to "Filters…" gap is the same 8 px as between buttons. The shared `HeadLayout.AlignRow` sets this for every tab's head row (Library, Duplicates, History, Projections), so no row sets its own margins. `bpo dialog-audit` checks it on the wide and on a narrow (wrapping) window.
- **ComboBox borders (v12f).** An editable ComboBox (DropDown, you can type in it) with `FlatStyle.Flat` has its own top border line covered by the edit control inside it, and repaints when its list drops down (flicker). Put it in a `ComboFrame` with `ComboFrame.Wrap(combo)`: the frame draws a 1 px border (`Theme.BtnLine`) on all four sides in its non-client area, outside the ComboBox, and the ComboBox's own border is clipped away. Used by "Merge into family", the recipe setup combo and the Move folder combo. `bpo dialog-audit` flags an editable ComboBox without a frame.
- **Kept versions (v12d).** Wherever the app decides what to keep (snapshot retention in `.history`, Families keep-newest / delete-older, "Show only kept", the "Newest" labels, the Duplicates tab's newest version, the Compare preselect), a "Part of" subgrid part never counts as the newest version. The kept set of a family is: the canonical version + the newest FULL blueprint + the newest one overall when that is a part. The family is the resolved one (grid identity); a "Docked in" blueprint keeps its own family and is never touched because of the bigger build. Snapshots go to the resolved family's `.history` folder; older snapshots in a part's own-family folder are left as they are. One shared helper does this: `KeptContext` / `KeptFamily` (Core\Organizer\KeptVersions.cs).
- **Manual families and "Possible family" suggestions (v12e).** A family can be set by hand: "Merge into family…" (pick an existing family or type a new name; Library right-click and Duplicates) and "Remove from family" (back to the automatic family). It is stored in the blueprint's notes file (`familyOverride`, optional, older versions ignore it), snapshotted first, and the original family is kept so it is fully reversible. The override is applied after grid identity (`FamilyResolver` Manual), so retention, keep-newest, older-than, Show only kept and the Duplicates tab all follow it. Suggestions never merge anything by themselves: the Duplicates tab lists "Possible family" groups (name stems match after stripping tags/prefixes AND block-type overlap of at least 60 % between every pair - complete linkage, so a bridge blueprint cannot chain two groups - AND not built around different propulsion: ion vs atmospheric vs hydrogen is never suggested together). Each group has Merge and Dismiss; dismissals are stored in the notes files. A merged family disappears from the suggestions. CLI: `bpo family merge|unmerge|suggest`. The merge dialog has Cancel like every dialog (checked by `bpo dialog-audit`).
- **Wording.** The UI says **select / selected**, never "tick / ticked" (code identifiers and old shot file names may still contain the word).
- **Theming.** All colors, fonts and buttons come from `Theme` (dark theme). New controls use `Theme.Button`, `Theme.Panel`, `Theme.Txt`; no hard-coded system colors.
- **Back.** Backspace and Esc go back from the details page to the library. Backspace does not go back while a text box has focus and text (the rule is `BackKeyApplies`).
- **Search boxes** use the shared `SearchBox` (a ✕ clear button inside the border, at least the inset away from the edge). Do not add a plain `TextBox` for searching.
- **Tables** are multi-select, full-row: Ctrl-click, Shift-range and Ctrl+A work, and actions act on the selection (a right-click on an unselected row selects it first). Where a table also has a check box column, the check box still toggles on its own.
- Families, versions and duplicates are presented the same way in every table (the library table is the reference). One shared grouping path feeds the library and Duplicates tables.
- A button that does something to the data names what it does; destructive ones say "snapshot first" and really snapshot first.
- **Cancel on every choice dialog (v12).** Every dialog that offers actions has an explicit **Cancel** button that does nothing and returns. It sits at the right end of the button row (the app's button bars flow right to left, first added = rightmost; that is the existing order) or, where a dialog already puts it there, left of the action buttons. Esc and the title-bar ✕ are Cancel (set `CancelButton` to the Cancel button). Cancel is never the default (blue / Enter) button, unless the action is destructive: then Cancel is the default so Enter deletes nothing. Yes/No, OK/Cancel and Yes/No/Cancel message boxes are not used for choices; use `ChoiceDialog` (`ChoiceDialog.Ask`, `YesCancel`, `OkCancel`), which always adds Cancel. A window that only shows results and has nothing to cancel may keep a single **Close**. Check: `bpo dialog-audit` builds every dialog (never shown, dummy data in `%TEMP%\bpo-dialog-audit`) and fails if one has no Cancel, has no `CancelButton`, or makes Cancel the default while offering a non-destructive action; the selftest runs it and also fails if a choice message box comes back.
- **Abort on batch actions (v12).** A batch that changes several blueprints (batch delete, clearing nested projections) runs on a background worker with progress "n of m" and shows an **Abort** button in the status strip (the Families dialog has its own Abort). Abort stops after the blueprint being worked on finishes; each blueprint is snapshot-then-write, all or nothing, so nothing is left half-written or without a snapshot. At the end a summary says done, skipped and not started. The CLI does the same with Ctrl+C (`CliStop`), exit code 3 when stopped.
- **"Docked in X" (v12b).** A subgrid part whose own family differs from the bigger build's own family, and whose resolved library family (grid identity) also differs, is shown as **Docked in X**. It stays in its own family, is never offered for deletion and is never auto-selected. A same-family part (for example "Turret 4 railgun hinge part") stays **Part of X**, with the full blueprint kept. Wherever a part or a docked blueprint is listed in a family, the full blueprint is listed with it as a companion "full" row (status **Full blueprint (kept)**).
- **Filters… on Duplicates, History and Projections (v12b).** A **Filters…** button (showing "Filters… (n)") sits right after the tab's search box. Active filters show as removable labels ("Action: delete   ✕") on the same row, right after the button; clicking a label removes that filter. The 12 px gap from the head row to the table stays. Filters combine with each other and with the search text. Duplicates: Type (exact, near, older version, part of, docked in), Matched by (grid / blocks), Folder (local / Workshop), Selected only. History: Action (edit, delete, move, notes, restore), date range, Blueprint no longer exists. Projections: Nesting depth (1, 2, 3 or more), Projectors (1, 2–5, 6 or more), Projected grid size (Small, Large, Mixed), Folder. Code: `TabFilters.cs` (core), `FilterBar.cs` (window).

---

## 3. Tests and the sandbox

- Tests run only in the `%TEMP%` sandbox (`%TEMP%\bpo-sandbox`, built by `tools\bpo-selftest.ps1`). Never the real `Blueprints\local`, never `Tools\SETest`.
- Three checks, all must pass before a commit that changes behavior:
  1. Unit tests: `tests\SEBlueprintOrganizer.Core.Tests\bin\<Config>\SEBlueprintOrganizer.Core.Tests.exe` (pass/fail count printed).
  2. Selftest: `tools\bpo-selftest.ps1`.
  3. GUI-shot pass: `tools\bpo-gui-shots.ps1 -Out <dir>`. It runs off-screen, in-process, against the sandbox copy of the app and takes numbered shots. Every new visible feature adds checks and shots; new shots are numbered after the last one.
- Run builds and tests from a private copy of the tree when the Debug exe is running (it locks `bin\Debug`).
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

- Shared rules: `MD files/Shared/COMMON_RULES.md`.
- In-game script rules: `MD files/Scripts/`.
- App rules, tests spec, recipes, design notes: this folder.
