# v18 handoff: Guided library cleanup (for Grok Build)

Self-contained brief for building v18 of SE Blueprint Organizer. Written 2026-12-17. Read it fully before starting.

## 1. Goal and source of truth

Build the guided library cleanup exactly as planned in **MD files\BlueprintOrganizer\APP_BUILD.md, section 6 "Planned v18: Guided library cleanup (story flow)"**. Section 6 wins over this brief if they differ.

Read these policy files first. They all apply:
- C:\Users\[UserName]\source\repos\MD files\BlueprintOrganizer\APP_BUILD.md: the whole file, especially section 2 (UI conventions, including every v13–v17 dialog rule), section 3 (tests), section 4 (git).
- C:\Users\[UserName]\source\repos\MD files\Shared\COMMON_RULES.md: shared rules.
- C:\Users\[UserName]\source\repos\MD files\BlueprintOrganizer\TESTING.md: library, tags and .history contract (section 12 covers snapshots).
- C:\Users\[UserName]\source\repos\MD files\BlueprintOrganizer\RECIPES.md: only if you touch recipes (you should not).

Reference prototype (read-only JavaScript, run against the real library) in **%TEMP%\bpo-rootrules\**:
- rules.js: roots, never-root list, variants, keepers. Mode "P" (= A+ in the notes) is the agreed rule set. The 80% guard is already removed.
- ids_extract2.js and ids2.js: grid EntityIds per bp.sbc. These cover mechanical subgrids (TopBlockId of rotor, piston, hinge or wheel) vs loose grids (connector, landing gear, merge), main grid = largest grid of the core, and projections excluded.
- Expected-output references:
  - compare_beluga_bentus_warthog.csv: v17 vs new per blueprint.
  - P_rows.csv and P_families.csv: the agreed rules, with columns status, reason, id_match_keeper and id_group.
  - id_pairs.csv: every pair that shares a grid ID.
  - subgrid_rule_cases.csv: the 43 "most complete" keepers.
  - noid_dups_P.csv: duplicates with no ID match.
- The prototype differs from section 6 where section 6 adds rules: shortest-member family name, lone trailing "I", the narrower multi-family flag, date ties fall back to completeness, and the SHS host-base skip. Implement section 6. Don't expect identical numbers, but Beluga, Bentus and Warthog should come out as one family each, with the keepers shown in the CSV.

## 2. Repo

- C:\Users\[UserName]\source\repos\SE-app-BlueprintOrganizer, branch **guided-cleanup** (made from bp-organizer and pushed on Dec 17; work only on this branch, commit locally, never push). Start from the current HEAD (9d87c30 "v17 I: …"). net48, C# 7.3, WinForms. Solution: SEBlueprintOrganizer.sln.
- Projects:
  - src\SEBlueprintOrganizer.Core: logic, no UI.
  - src\SEBlueprintOrganizer: WinForms app plus CLI. The build copies the exe to bpo.exe.
  - tests\SEBlueprintOrganizer.Core.Tests: console test runner. Add a ProgramV18.cs and register it in Program.cs, the same way as ProgramV17.cs.
- Key files:
  - v17 name rules: Core\Organizer\FamilyNames.cs (Clean, BaseClean, Stem, GameDefaults, GridKind) and FamilyRules.cs (ignore, split and kept-together lists).
  - v17 suggestions: Core\Organizer\FamilyProposals.cs (Build, NumberedSeries, OneClick, DeclinedEntries) and FamilyRulesPreview.cs. Possible copies are in FamilySuggest.cs. Families are in UserFamilies.cs and Families.cs.
  - Notes and declines: Core\PusherNotes.cs (AddToFamily, RemoveFromFamily, DeclineFamilySuggestions, MigrateFamilyDeclines) and Core\Sidecar.cs (bpo-notes.json: userFamily, noFamilySuggestion, keptSeparateFrom).
  - Index: Core\BlueprintIndex.cs (BpEntry: Name, Path, SbcTicks, GridSize, Grids, Blocks, GridIds, IdCount; cached in data\bpindex.json).
  - Subgrid parts: Core\Organizer\SubgridParts.cs. Exact and near duplicates: Core\Organizer\DupFamilies.cs.
  - Kill and the bin: Core\Organizer\HistoryStore.cs (BinDays = 30, .history\.bin).
  - Settings: Core\AppSettings.cs (data\settings.json). Remembered window sizes: Core\UiPlaces.cs and UiLayout.cs.
  - UI:
    - src\SEBlueprintOrganizer\Organizer\OrganizerForm.cs is the main window, with the Tools menu around line 277 and the Kill confirm around line 1367. It is a partial class split across OrganizerViews.cs, OrganizerFamilies.cs, OrganizerBulk.cs and OrganizerV2.cs.
    - Duplicates tab: OrganizerViews.cs (BuildDuplicates() at about line 351, RebuildDups() at about line 702, the Duplicates right-click menu).
    - Family dialogs: OrganizerFamilies.cs (ShowSuggestedFamilies(auto), CreateSuggestedFamilies, ShowFamilyRules), SuggestedFamiliesDialog.cs and FamilyRulesDialog.cs.
  - Dialog plumbing:
    - src\SEBlueprintOrganizer\QuietForm.cs is the base class for every popup.
    - Organizer\OrganizerDialogs.cs holds the Dlg helpers (Dlg.Sizable(form, w, h), Dlg.Title, Dlg.Note).
    - DialogLayout.cs, BusyCursor.cs, TaskbarFlash.cs, Theme.cs, ChoiceDialog.cs.
  - CLI: Cli.cs, CliMore.cs (FamilyCmd, case "propose" around line 349), CliOrganizer.cs. DialogAudit.cs holds the window-less audits: dialog-audit, layout-audit, popup-audit and cursor-audit. Add every new dialog to them.
  - Tools: tools\bpo-selftest.ps1 (sandbox integration checks), tools\bpo-gui-shots.ps1 (GUI pass; add checks but never run it), tools\publish.ps1 (never run it).
- Commit message convention: `v18 <letter>: <what and why in one line>`, for example `v18 A: root rules in Core …`. Use one letter per small commit (A, B, C …, with a suffix such as A2 for follow-ups).

## 3. Stages

Make each stage a set of small commits that can be reverted on their own. **Stop after each stage** and summarise what was done: commits (hash and subject), test counts, anything doubtful. Wait for the user before going on.

1. **Rules engine and CLI (Core).**
   - Add a new class, for example Core\Organizer\RootFamilies.cs. Keep the v17 code in place until stage 3 replaces its callers.
   - It covers:
     - roots, the editable never-root list (defaults per section 6, saved in AppSettings, missing = defaults) and the editable prefix-tag list;
     - digit-led and bracket tokens are never roots;
     - two-word roots for wide families;
     - SHS, TORCH and MOC ignored;
     - variants, including the lone trailing "I";
     - keepers: newest AND most complete (more subgrids, blocks as the tie-break, no 80% guard), with date ties falling back to completeness;
     - possible duplicates;
     - the different-grid and 5x notes;
     - the numbered-series note;
     - single-blueprint roots are only offered to join an existing family;
     - game default names, including 小型网格, 大型网格 and 静态网格.
   - Grid IDs:
     - Read the core grid set from bp.sbc: main grid plus mechanically attached subgrids, linked through TopBlockId. Grids held by a connector, landing gear or merge block are loose. Ignore projections.
     - A shared core ID means the same build: a merge suggestion and a round-1 sure case.
     - A shared loose grid only gets the note "carries the same docked grid".
     - Skip a shared host or base when it is the largest grid and the name points to a smaller grid, as with the SHS base.
     - No shared ID proves nothing.
     - Cache the IDs in the index when you can; don't reread every bp.sbc on each scan.
   - Multi-family flag: only when the other root is the blueprint's own first word or that family has 3 or more members. The main family wins.
   - Add a read-only CLI command, for example `bpo family plan`, in the style of `bpo family propose`: families, variants, keepers with their reason, duplicates, ID matches, flags. It writes nothing.
   - Add unit tests in ProgramV18.cs for every rule, using real names from the CSVs (Beluga, Bentus, Warthog, "2 seater … rover", "[SIM] …", "Pike I", "Missile 1"/"Missile1", the SHS base). Add selftest checks for the CLI.
2. **Duplicates tab grouped by family plus right-click actions.**
   - Possible duplicates are grouped by family, with collapsible headers.
   - Right-click actions: Make separate family, Move to family (picker: matching roots first, plus search), Rename family, Kill all older copies in this family.
   - Kill goes through HistoryStore to the 30-day .history\.bin, with the existing confirm. A row made into its own family shows its duplicates under the new family.
   - Add selftest and audit checks, and GUI-pass checks and shots (written, not run).
3. **The guided window.**
   - A new QuietForm, for example Organizer\GuidedCleanupDialog.cs. It opens on first run and has a reopen button (Tools menu and a button on the main window). Its rows and actions call the stage 1 and 2 code.
   - Progress is saved in AppSettings, so the player can stop, resume and skip any step. Later runs show only what is new since the last run.
   - The six steps of section 6, with two rounds each for families and duplicates.
   - Screens of about 25 rows. Families are packed in order of certainty until the next one doesn't fit, with no reshuffling. A family bigger than the cap gets its own screen, showing each variant's keeper with its older copies folded under it.
   - One short reason per row.
   - The existing tabs and the Suggested families popup stay as the expert view.
   - Add audit and selftest checks, and GUI-pass checks and shots (written, not run).
4. **Docs.**
   - Add short bullets to APP_BUILD.md section 2 for what was built, in the existing bold-lead style.
   - Mark section 6 items as built.
   - Don't commit in the MD files repo; list the changes.

## 4. Hard rules

- Never push or open PRs. Commit only in the Organizer repo.
- Leave others' untracked and uncommitted files alone: src\SEBlueprintOrganizer\README- publish.txt, src\SEBlueprintOrganizer.7z, and the Missiles *.json files (in C:\Users\[UserName]\source\repos\SE-script-Missiles). Never reset, never check out working files, never touch the git stash (stash@{0} is the user's).
- The real %APPDATA%\SpaceEngineers\Blueprints\local is read-only for you. Every write test runs in the %TEMP% sandbox (%TEMP%\bpo-sandbox, built by bpo-selftest.ps1). Don't run the app against the real data\ folder.
- Never launch the GUI or take screenshots. The window-less audits in the selftest are fine. Never run tools\bpo-gui-shots.ps1.
- Never close or kill running Organizer instances (the Tools copy or the Debug one) or Visual Studio. The Debug exe may be running and lock bin\Debug, so build Release.
- Never overwrite C:\Users\[UserName]\Tools\SEBlueprintOrganizer or C:\Users\[UserName]\Tools\SETest. Don't publish and don't make a zip.
- Wording: always "select" and "selected", never "tick", in UI text, notes, tooltips and docs.
- Every popup derives from QuietForm and follows the dialog rules in APP_BUILD.md section 2:
  - resizable, with Maximize;
  - tables follow the window, with splitters between stacked tables;
  - sizes are remembered (UiPlaces);
  - centred on the owner, or on its restore position when the owner is minimized;
  - wheel scroll of at most visible rows − 1;
  - long notes wrap, with a tooltip;
  - the busy cursor is reset;
  - the taskbar flashes on jobs of 5 s or more.
- Possible duplicates are never deleted automatically. Kill goes to the 30-day .history\.bin.
- Saving rules never changes existing families. Declines live in each blueprint's bpo-notes.json (noFamilySuggestion), never in settings.json.

## 5. How to test (all must pass before every stage commit; report the counts)

Run from the repo root in PowerShell:

```
& 'C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe' SEBlueprintOrganizer.sln /t:Build /p:Configuration=Release /m /v:m /nologo
& tests\SEBlueprintOrganizer.Core.Tests\bin\Release\SEBlueprintOrganizer.Core.Tests.exe
powershell -NoProfile -ExecutionPolicy Bypass -File tools\bpo-selftest.ps1 -Exe src\SEBlueprintOrganizer\bin\Release\SEBlueprintOrganizer.exe
```

- Baseline at HEAD 9d87c30: **1106 unit tests passed, 0 failed; selftest 236 passed, 0 failed**. The counts should only go up.
- The selftest takes about 4–5 minutes and rebuilds %TEMP%\bpo-sandbox from the exe you give it. Always pass -Exe with bin\Release. The default is the stale bin\Debug build, which fails about 18 checks with "Unknown command".
- A read-only check against the real library is allowed: `src\SEBlueprintOrganizer\bin\Release\bpo.exe family plan` (or whatever you name it). Compare Beluga, Bentus and Warthog with compare_beluga_bentus_warthog.csv. Don't run commands that write.
