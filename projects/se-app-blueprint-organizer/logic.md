# SE-app-BlueprintOrganizer — Logic reference

Behavior reference for **SE Blueprint Organizer** (`SEBlueprintOrganizer.exe` / `bpo.exe`, .NET Framework 4.8 WinForms app + CLI). Describes what the code currently does, not plans or style rules (see [`../../categories/coding/logic-docs.md`](../../categories/coding/logic-docs.md)).

- Repo: `Lunatricky/SE-app-BlueprintOrganizer` (`C:\Users\[UserName]\source\repos\SE-app-BlueprintOrganizer`)
- Verified against commit: **9095cfe** (`guided-cleanup`, includes the blueprint app icon), plus uncommitted working-tree changes (the Library tab fixes below, and `tools/bpo-selftest.ps1`)

## 1. Startup, paths, icon & runtime layout
(`Program.cs` → `Main`, `AppPaths.cs` → `Init`, `QuietForm.cs` → `LoadAppIcon` / `OnLoad`, `SEBlueprintOrganizer.csproj`)
- **Single binary for GUI and CLI:** Built as `OutputType=Exe` (`SEBlueprintOrganizer.exe`); post-build target `CliAliases` copies it to `bpo.exe`.
  - With CLI arguments: runs `Cli.Run(args, settings)` and returns its exit code.
  - With no arguments: releases the console if Explorer started it (`GetConsoleProcessList <= 1` → `FreeConsole`) and opens `OrganizerForm`.
  - `--no-activate` (test-only switch): sets `Program.NoActivate = true` so `QuietForm` windows open without stealing focus (`ShowWithoutActivation`).
- **Portable data folder (`AppPaths.Init`):** Uses `data\` next to the exe for `settings.json`, `bpindex.json`, `workshop-titles.json`, and `bpo.log`. If the exe folder is not writable, falls back to `%LOCALAPPDATA%\SEBlueprintOrganizer` (`UsedFallback = true`). On first run in a writable exe folder, moves any legacy copies of those four files from the exe root into `data\` (existing files in `data\` win). `bpo migrate` skips auto-moves (`leaveFilesAlone = true`) and handles migration itself.
- **Window base & icon (`QuietForm.cs`):** Every window inherits `QuietForm`. `SEBlueprintOrganizer.csproj` sets `<ApplicationIcon>Assets\app.ico</ApplicationIcon>` and embeds `Assets\app.ico` as manifest resource `SEBlueprintOrganizer.Assets.app.ico`; `QuietForm` loads it once into a static `Icon` and assigns it to every form. `DialogLayout` restores/saves window sizes, maximized state, and splitter positions (`settings.json` `DialogPlaces`), keeps dialogs on-screen, and centers dialogs over a minimized owner's restore position.
- **Startup background tasks (`OrganizerForm` constructor / `RefreshIndex`):**
  - Purges expired recycle-bin entries asynchronously (`Cli.PurgeBinOnStart` → `HistoryStore.PurgeBin`).
  - Refreshes the blueprint index (`RefreshIndex`).
  - On first interactive run (when `GuidedCleanup.OpenOnFirstRun(S.Guided)` is true, library is non-empty, not `--no-activate`, and `BPO_NO_PROMPT != "1"`), auto-opens **Guided cleanup**. **Suggested families** waits until that first Guided cleanup opening is done.

## 2. Main window, views & Push/Watch window
(`OrganizerForm.cs`, `OrganizerViews.cs`, `MainForm.cs`, `DeployWatcher.cs`, `SearchBox.cs`)
- **Top bar:** `Guided cleanup…` button on the left, then five tabs: **Library** (`lib`), **Duplicates** (`dup`), **Projections** (`proj`), **History** (`hist`), **Publish** (`work`).
- **Menus:**
  - **File:** Refresh library (`F5`), Open local blueprints folder, Open `.history` folder, Exit.
  - **Tools:** Push and watch window… (`MainForm`), Show hidden Workshop scripts (shows count, disabled at 0), Suggested families…, Guided cleanup…, Family rules…, Open `settings.json` (Notepad), Open log (`bpo.log`).
  - **Help:** About (shows git build info, library path, snapshot store path/format/retention).
- **Library tab:**
  - Left: folder tree (`All blueprints` + subfolders under `BlueprintsDir`); clicking a folder filters to it and clears the script filter. A **Search folders** box sits right above the tree, under the explanation text (`OrganizerForm.BuildLibrary`). It filters the tree by folder name (case-insensitive substring, 200 ms debounce): a folder stays when its own name matches, and the tree shows "no folder matches …" when nothing does. It only changes which folders the tree shows; it does not change the blueprint list or the selected folder. The tree currently lists top-level folders only, so parents of nested matches matter only if deeper folders are listed later (`FolderSearch.VisibleFolders`, core).
  - Middle: blueprints grouped by family with status, scripts, and optional thumbnails. The blueprint search box (**Search name, family, tag, code, folder**) sits directly above the blueprint list, in the list head under the title, subtitle and (when a local script filters) the script update bar, with a **Rescan library** button at the right end of the same row (`PlaceLibrarySearch`, `OrganizerListFixes.cs`). **Rescan library** does the same as File > Refresh library and `F5` (`RefreshIndex`); while the library is being read the button is disabled and reads "Rescanning…", the banner and status bar show the load progress, and the button comes back when the load finishes or fails (`LoadDone` / `LoadFailed` → `RescanLibraryDone`). Double-click opens the **Details** view (`OrganizerViews.cs` → `ShowDetail`, `SaveSidecar`, `ApplyRecipe`) for editing `bpo-notes.json`, viewing script status, and running per-blueprint actions.
  - Right: **Scripts** panel (`OrganizerScripts.cs`) with **All / Local / Workshop** filter, sort (`name` / `count` / `date`), and **All of them** (AND, default) vs **Any** (OR) matching. Selecting a script's checkbox filters the library immediately; clicking the row text only highlights it for actions (`Find blueprints`, `Update linked blueprints`, `Remove from list`). The list allows several selected rows (`SelectionMode.MultiExtended`): Ctrl-click adds or removes a row, Shift-click selects a range, Ctrl+A, while that list has focus, highlights every script row the list holds under its current filter and search, skipping section headers and leaving the filter checkboxes unchanged (`SelectAllScripts`); in other controls, such as search boxes, Ctrl+A keeps its normal behavior. A plain click selects one row; a plain click on a row that is part of a multi-selection narrows to that row on release. A right-click inside the multi-selection keeps it, and outside it selects only that row. The multi-selection is kept when the list is rebuilt (`RebuildSidebar`). **Remove from list** (button and right-click menu) acts on every selected row: one selected row keeps the old single confirmation; several rows get one confirmation listing them (`ScriptListRemoval.ConfirmText`), then local projects are removed from `settings.json` and Workshop scripts are hidden (Tools > Show hidden Workshop scripts brings them back); nothing on disk is deleted (`CloseProject` → `RemoveScripts`). With several rows selected the menu item reads "Remove N selected from list…". The buttons under the list are full width (`LayoutScriptButtons`, `ScriptButtonLayout`): "Find blueprints using it…", "Find blueprints for all Workshop scripts…", "Update titles from Workshop" and "Rescan Workshop folder" each span the panel content width, and "Add project…" / "Remove from list" split that width with an 8 px gap, so their outer edges line up; the widths follow the panel when it is resized.
- **Search boxes (`SearchBox.cs`):** Shared control with an inline clear button (`✕`, shown when non-empty) and `Esc` to clear. Library search debounces and switches to the Library tab.
- **Status bar Abort button:** Stops a running batch after the current blueprint finishes (snapshot + verify still complete for the in-progress blueprint).
- **Push and watch window (`MainForm.cs`, `DeployWatcher.cs`):** Separate window for `TEST-<code>-*` workflows. `DeployWatcher` watches `IngameScriptsDir` for `script.cs` changes, waits `StableMs` (default `1500` ms) after the last write, and pushes to matching `TEST-<code>-*` blueprints with tagged PBs. `CustomData` mode is `None` or `Manifest` — the watcher never runs a full Custom Data wipe unattended.

## 3. Library indexing, `bp.sbc` parsing & `bp.sbcB5`
(`BlueprintIndex.cs`, `Blueprint.cs`, `CoreGrids.cs`, `B5.cs`, `Library.cs`)
- **Discovery:** Walks `BlueprintsDir` recursively at any depth, skipping `.history`. A folder containing `bp.sbc` is treated as a blueprint and its subfolders are not scanned.
- **Incremental cache (`bpindex.json`):** Each `BpEntry` is reused while relative path, `bp.sbc` mtime, and `bp.sbc` byte size are unchanged (re-read if `ScriptMatch.Version` or `CoreGrids.Version` bumped). Stores metadata, grid hash (excludes block names, ownership, entity IDs, grid position), real grid EntityIds, bottom-k block EntityId sketch (`K = 256`), projected & nested-projected block counts, PB fingerprints (`ScriptMatch.Version = 3`), and core-grid data (`CoreGrids.Version = 2`).
- **Core vs loose grids (`CoreGrids.cs` → `Acc`, `Apply`):** Distinguishes the build's own core grids (main grid + rotor/piston/hinge/wheel subgrids linked via `TopBlockId`) from loose grids held by connectors, landing gear, or merge blocks. Stores `CoreGridIds`, `LooseGridIds`, `MainGridId`, and `CoreBlocks`.
- **`bp.sbc` XML preservation (`Blueprint.cs` → `BlueprintFile.Load`):** Loads XML with whitespace preserved (supports gzipped `bp.sbc`), keeping edits minimal. Custom Data is stored under `MyModStorageComponent` key `74de02b3-27f9-4960-b1c4-27351f2b06d1`.
- **`bp.sbcB5` handling (`B5.cs`):** Flags missing or stale (older than `bp.sbc`) `bp.sbcB5` files. Every `GuardedWrite` deletes `bp.sbcB5` after saving `bp.sbc` so Space Engineers rebuilds the binary cache.

## 4. Families, rules & user-made groups
(`FamilyNames.cs`, `FamilyRules.cs`, `FamilyResolver.cs`, `UserFamilies.cs`, `RootRules.cs`, `RootFamilies.cs`, `Sidecar.cs`)
- **Two grouping layers:**
  - **Automatic copies group (`Sidecar.cs` / `FamilyNames.cs`):** Derived from notes-file `family`, else by stripping trailing version/copy suffixes (`_2`, `(3)`, `- Copy`, `v2`, etc.) iteratively (up to 8 passes) while the shorter stem exists or is shared by ≥ 2 blueprints. Manual override via `familyOverride` in `bpo-notes.json` (`Merge into family` / `Remove from family`).
  - **User-made family (`userFamily` in `bpo-notes.json`, `UserFamilies.cs`):** Groups related but distinct builds; members are never offered as near/possible copies (exact and `_1` / `(2)` copies still are).
- **Family rules (`FamilyRules.cs`, `FamilyRulesDialog.cs`):** Stored in `settings.json` (`FamilyIgnoreWords`, `FamilySplitWords`, `FamilyKeepTogether`; `null` = defaults, empty list stays empty). Saving rules never alters existing families; they affect suggestions and name comparison only.
  - Default ignore words: `SHS`, `TOG`, `TORCH`, `MOC`, `ANYX`, `ETC`, `ETD`.
  - Default split words: `Mini`, `Drone`, `Escort`, `Station`, `Base`, `Rover`, `Miner`, `Fighter`, `Turret`, `Printer`, `Module`. (Never ignored; keep-together pairs differing in a split word are refused.)
- **Root rules for Guided cleanup (`RootRules.cs`, `RootFamilies.cs`):**
  - Uses `FamilyIgnoreWords`, plus `RootNeverWords` (default: the 11 split words + `Heavy`, `Light`, `Small`, `Large`, `Big`, `Ship`, `Grid`, `Vanilla`) and `RootPrefixTags` (default: `GAU`, `UEA` → two-word root).
  - **Wide-root expansion:** A root with `>= 6` members (`WideMinMembers`) where `>= 60%` (`WideVariety = 0.6`) differ in the first word after the root widens to two-word roots.
  - **Keeper selection per variant (`RootFamilies.Build`):** Selects both the newest copy and the most complete copy (more core grids; `CoreBlocks` as tie-breaker, date tie falls back to completeness). Different grid size or block count ≥ 5× off the main variant joins unselected with a note. `AttachIds` annotates shared core-grid IDs (same build) vs shared docked-grid IDs.

## 5. Duplicates & Guided cleanup
(`NearDuplicates.cs`, `DupFamilies.cs`, `RootDupGroups.cs`, `GuidedCleanup.cs`, `GuidedCleanupDialog.cs`)
- **Exact duplicates:** Matching grid hash (`BlueprintIndex.cs`).
- **Near duplicates (`NearDuplicates.cs`):** Two blueprints match when:
  1. Smaller blueprint has `>= 50%` (`MinBlockCountRatio = 0.50`) of the larger blueprint's block count, **and**
  2. They share `>= 1` real grid EntityId (`MinSharedGridIds = 1`), **or** at least `30%` (`MinSharedBlockFraction = 0.30`) and `>= 3` (`MinSharedBlockIds = 3`, or all blocks if smaller) of the smaller blueprint's block EntityIds (estimated via bottom-k sketch, `BlockIdSketch.K = 256`).
- **Duplicates tab (`OrganizerViews.cs`, `RootDupGroups.cs`):** Lists possible duplicate groups; clicking a family checkbox selects all duplicates in it (or clears if all are already selected). **Kill all** skips flagged copies (e.g., numbered series or older copies with more blocks) and confirms when rows were left for manual review.
- **Guided cleanup (`GuidedCleanup.cs` → `Build`, `GuidedCleanupDialog.cs`):**
  - Six-step flow (`StepCount = 6`), packed into screens of `RowsPerScreen = 25` rows (a family that exceeds the cap gets its own screen):
    1. `Meet your library` (overview counts)
    2. `Families, round 1` (strong roots)
    3. `Duplicates, round 1` (older copies of confirmed round-1 families)
    4. `Families, round 2` (wide/prefix roots, leftovers offered to existing families, core-grid merges)
    5. `Duplicates, round 2`
    6. `Wrap-up`
  - Progress is saved in `settings.json` `Guided` (`CurrentStep`, `LeaveAlone` keys, `Seen` blueprint keys, `RunsCompleted`, `Delta`, `FullPass`). Subsequent runs default to delta mode (unseen blueprints only) unless a full pass is requested. **Save & stop** persists current progress and exits mid-flow.

## 6. Script matching, local updates, Workshop scripts & projections
(`ScriptMatch.cs`, `ScriptUpdate.cs`, `WorkshopScripts.cs`, `WorkshopUpdate.cs`, `Projections.cs`, `Pusher.cs`)
- **Build stamp (`Blueprint.cs` → `PbBlock.StampRx`):** First-line comment `// <CODE> <sha|nogit> ...`, where `CODE` is 2–4 letters.
- **Content matching (`ScriptMatch.cs` → `Compute`, `Compare`):**
  - `Exact`: SHA hash after stripping the stamp line and collapsing whitespace (`ExactHash`).
  - `Stamp`: matching build stamp code.
  - `Similar`: MinHash Jaccard over 5-token shingles (`K = 64`, `ShingleLen = 5`), identifier similarity, and string-literal similarity. Thresholds: **Likely** `>= 0.50` (`Likely = 0.5`), **Possible** `>= 0.30` (`Possible = 0.3`).
- **Local script updates (`ScriptUpdate.cs`, `Pusher.cs`, `UpdateDialog.cs`):**
  - Discovers scripts on a blueprint via PB tags, build stamps, `bpo-notes.json` `scripts`, and untagged PBs matching an open project.
  - Default PB selection: tagged PBs, exact/stamp/likely matches (never PBs carrying another project's tag unless forced). Possible matches and projected copies of the ship's main grid are listed unselected.
  - Enforces `MaxScriptChars` (default `100000`).
  - **Nested projections (`Projections.cs`):** By default, Update scripts strips nested projections (projectors inside projections, depth ≥ 2) after taking the snapshot so only live and first-level projected PBs are updated (`--keep-nested` skips stripping). The Projections tab and `bpo clean-projections` also clean nested, all, or specific projector slots.
- **Workshop scripts (`WorkshopScripts.cs`, `WorkshopUpdate.cs`):**
  - Discovered from `WorkshopContentDirs` if set, else Steam registry (`HKCU\Software\Valve\Steam\SteamPath` or `Program Files (x86)\Steam`) → `steamapps\libraryfolders.vdf` → libraries with app `244850` → `steamapps\workshop\content\244850\<id>\Script.cs` (or `Script.cs` inside `*_legacy.bin` zip). Subscribed state is read from `appworkshop_244850.acf`.
  - Titles: `workshop-titles.json` cache (populated on demand via Steam Web API, sending IDs only), else first comment line of `Script.cs`, else the Workshop ID.
  - Links are stored per PB in `bpo-notes.json` `workshopLinks` (matched by PB `EntityId` / grid position). Hidden Workshop IDs live in `settings.json` `HiddenWorkshop` (UI-only hide; nothing deleted).

## 7. Custom Data editing & recipes
(`CdEdits.cs`, `CdTabStrip.cs`, `UpdateDialog.cs`, `Recipe.cs`, `StaticTest.cs`, `IniSections.cs`)
- **Custom Data merge during Update scripts (`UpdateDialog.cs`, `CdEdits.cs`, `CdTabStrip.cs`):**
  - When a project has `recipe.json`, Update scripts fills only missing owned Custom Data keys by default (or resets owned sections with `--reset-own`; `--wipe-all-customdata` empties every block's Custom Data).
  - `UpdateDialog` shows a merge preview with one tab per tagged PB (`CdTabStrip`; projected PBs share their script's live PB tab). Users can edit the **Result** column inline (boolean dropdown for switches, text otherwise); invalid values are highlighted and block the update. Edits live only for that dialog session, apply only to that PB of that blueprint, and are never persisted as defaults.
- **Recipes & static checks (`Recipe.cs`, `StaticTest.cs`):**
  - `recipe.json` sits beside `blueprint-organizer.json` and defines named setups (`blocks`, `groups`, `grids`, `pbTags`, `customData`, `absentSections`, `sidecar`).
  - `check-setup` / `static-test` verify requirements read-only (exit `0` ok, `2` missing/failed).
  - `apply-setup` writes PB tags, owned Custom Data sections, and `bpo-notes.json` after one snapshot, then re-checks. It never creates blocks.

## 8. CLI (`bpo.exe`)
(`Cli.cs`, `CliMore.cs`, `CliOrganizer.cs`, `CliOrganizerV2.cs`, `CliFind.cs`, `Migration.cs`)
- **Exit codes:** `0` ok, `1` error, `2` needs confirmation/disambiguation (`--pick`, `--all`, `--force`, `--yes`, or check failed), `3` no blueprints matched.
- **Core commands:**
  - Library & index: `list` (TEST-* or full table with `--name`, `--since`, `--sort`, `--has-pb`, `--tagged`, `--family`, `--tag`), `lib`, `index [--rebuild]`, `b5 check | delete-stale`, `roundtrip`, `config`, `migrate`.
  - Scripts & projects: `push`, `copy`, `watch`, `update`, `pbs`, `tag`, `project list | add | remove | find`, `find-blueprints` (local, `ws:<id>`, or `--all-workshop`), `workshop [links | link | unlink | update-linked]`.
  - Notes & recipes: `notes show | set | missing | restore | forget`, `check-setup`, `apply-setup`, `static-test`.
  - Families & duplicates: `family list | show | canonical | tag | merge | unmerge | suggest | add | remove | candidates | propose | plan [--guided] | rules | migrate-declines | migrate | keep-newest | keep | delete-older`, `dupes`.
  - Projections, compare, thumbnails & maintenance: `projections`, `clean-projections`, `compare`, `thumb`, `snapshot`, `history`, `restore`, `move`, `delete`, `deleted list | restore`, `bin list | purge | restore`.
  - Internal GUI/layout audit helpers: `dialog-audit`, `update-dialog-audit`, `cursor-audit`, `layout-audit`, `projection-head-audit`, `popup-audit`, `combo-audit`.

## 9. Safety, undo, snapshots & recycle bin
(`GuardedWrite.cs`, `HistoryStore.cs`, `Pusher.cs`)
- **Guarded write pattern (`GuardedWrite.Run`):** Serialized under `ScriptUpdater.WriteLock`. Sequence: load `bp.sbc` → apply DOM edit → snapshot folder to `HistoryRoot` → save `bp.sbc` → delete `bp.sbcB5` → run optional `afterSave` (notes) → re-read `bp.sbc` and run `verify` (also asserts `bp.sbcB5` is absent). Any exception after the write restores the snapshot automatically.
- **Snapshot store (`HistoryStore.cs`):** Default location is `.history` beside `BlueprintsDir` (`Blueprints\.history`, overridden by `HistoryDir`). Uses 7-Zip (`7z.exe -mx=5`, auto-discovered in Program Files or `PATH`, or `SevenZipExe`) when `SnapshotFormat` is `auto` or `7z`, else `.zip`; verifies archive integrity after creation.
- **Per-family retention:** Keeps `SnapshotsPerFamily` snapshots (`1` or `2`, default `2`), preserving the latest snapshot of the family's newest full blueprint.
- **Recycle bin (`HistoryStore.SnapshotToBin`, `PurgeBin`):** Deleted ("killed") blueprints are archived into `Blueprints\.history\.bin` with a **30-day** retention (`BinDays = 30`), exempt from family retention. Expired entries are purged on app/CLI startup (except `help`, `config`, `migrate`) and via `bpo bin purge`.
- **Deletion guards:** `family keep-newest` / `keep` / `delete-older` never delete canonical blueprints or blueprints referenced as another blueprint's `source`. Notes-file edits and `move` are the only mutations that do not take a snapshot.

## 10. Settings & persistence
(`AppSettings.cs`, `AppPaths.cs`, `Sidecar.cs`, `Manifest.cs`, `UiPlaces.cs`)
- **`data\settings.json` (`AppSettings`):** Portable JSON (no registry writes). Key defaults:
  - `BlueprintsDir`: `%APPDATA%\SpaceEngineers\Blueprints\local`
  - `IngameScriptsDir`: `%APPDATA%\SpaceEngineers\IngameScripts\local`
  - `TestPrefix`: `"TEST-"`, `StableMs`: `1500`, `MaxScriptChars`: `100000`, `WatcherCustomData`: `"none"`, `GitExe`: `"git"`, `WatcherOnWithWindow`: `true`
  - `SnapshotsPerFamily`: `2` (clamped to `1..2`), `SnapshotFormat`: `"auto"`
  - `DefaultProjectFolders`: `%USERPROFILE%\source\repos\` → `FlightSystems\Flight Systems`, `Combat Systems\Combat Systems`, `SmartGridAI\SmartGridAI`, `Railgun-GAU`
  - Also stores `WorkshopContentDirs`, `ScriptsShow`, `ScriptsSort`, `HiddenWorkshop`, `DialogPlaces`, `FamilySuggestShown`, `FamilyIgnoreWords`, `FamilySplitWords`, `FamilyKeepTogether`, `RootNeverWords`, `RootPrefixTags`, `Guided`.
- **`data\bpindex.json` (`BlueprintIndex`):** Incremental library cache; also retains last-seen `bpo-notes.json` content so missing notes files can be restored.
- **`data\workshop-titles.json`:** Cached Steam Workshop script titles.
- **`data\bpo.log`:** Runtime log (legacy `setest.log` renamed by `bpo migrate`).
- **`<blueprint>\bpo-notes.json` (`Sidecar`):** Per-blueprint metadata: `family`, `version`, `canonical`, `scripts`, `tags`, `notes`, `created`, `source`, `lastPushed`, `workshopLinks`, `familyOverride`, `dismissedFamilySuggestions`, `userFamily`, `noFamilySuggestion`.
- **`<project>\blueprint-organizer.json` (`Manifest`):** Per-project manifest (code, name, PB tag, deploy path, owned Custom Data sections, `ownsPbData`). Optional `recipe.json` sits beside it.
