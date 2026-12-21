# Testing scripts and blueprints (SE Blueprint Organizer)

SE Blueprint Organizer organizes the local blueprint library, updates scripts in those blueprints, and checks that a grid matches a script's recipe. Testing is a filtered view over the same library, not a separate set of folders or names. The current published folder is still `C:\Users\[UserName]\Tools\SETest` and the repo is still `source\repos\SETest` until the rename lands; the current command is still `setest`. The window title is SE Blueprint Organizer. New work goes on the `bp-organizer` branch; `legacy-test-runner` keeps the current test-only app. This file is the contract between the scripts, their blueprints and the app. It applies to every script project (FS, CS, HS, GPS, SM, RG).

## 1. Blueprints and tags

- There is no required blueprint name and no dedicated test folder. Any blueprint under `%APPDATA%\SpaceEngineers\Blueprints\local` can be used with a script or a group.
- Matching uses exact project codes on programmable blocks, for example `[FS]`. That is the project's `pbTag` (default `[<code>]`).
- Free-form tags such as `missile` or `verified` may sit alongside the project codes on the sidecar. They are for display only, so a person can recognize a script or a ship; they are not used for matching.
- A blueprint with a sidecar lists the project codes it belongs to. A blueprint with no sidecar still appears for a project if it contains a programmable block tagged with that project's exact code, and the app offers to add the tag to a sidecar.
- Update scripts (section 11) pushes into a blueprint from the window, from the script view, or with `setest push FS --blueprint <name>`. Blueprints for several scripts at once belong to a group (section 7). The watcher updates blueprints that carry the project's exact code (in a sidecar or on a tagged programmable block).
- Blueprints stay in `%APPDATA%\SpaceEngineers\Blueprints\local`. Every write snapshots to `.history` first (section 12). The indexer skips `Blueprints\.history` and any leftover `_setest-backup` folders.
- Folders still named `TEST-…`, and any leftover `_setest-backup` folder or 30-day deleted list, stay on disk. There is no migration; delete them by hand if you no longer want them.

## 2. PB tag

- The programmable block that runs the script has the project's `pbTag` in its name. Default `[<code>]`, so `PB [FS]`. Set another with `pbTag` in the project manifest (section 3).
- The first push to a blueprint without a tagged block asks which block to use and appends the tag. After that the block is found by the exact project code.
- In-game feature-test auto checks (section 6) run against the PB whose name contains that tag.

## 3. Project manifest (`blueprint-organizer.json`)

One file per script project, at the MDK project root next to the `.csproj`. SE Blueprint Organizer's `settings.json` only lists project folders; everything about a script lives here.

**Project manifest file name (decided 2026-12-07).** The file is named `blueprint-organizer.json` (`sbp.json` was rejected). Until the app switches, the file is still `setest.json` and this document uses that name for current commands and paths. The blueprint sidecar stays `setest-bp.json`.

| Field | Meaning |
| --- | --- |
| `code` | Short script code (`FS`). Unique among open projects. |
| `name` | Display name. |
| `pbTag` | PB name tag, default `[<code>]`. This exact project code is what the app matches on. |
| `deploy` | Folder under `%APPDATA%\SpaceEngineers\IngameScripts\local` that holds `script.cs` after an MDK deploy, or a full path to the file. |
| `repo` | Optional. Git root used for the stamp. Default: the manifest folder or its git root. |
| `customData` | INI section names or `*`/`?` patterns this script owns in Custom Data (`"Flight Systems"`, `"FS_*"`). |
| `ownsWholePbCustomData` | Optional. The script's PB Custom Data is not sectioned. Clearing empties the target PB only. |
| `blockTags` | Optional. Name tags the script looks for on other blocks. Informational. |
| `testsDir` | Optional. Folder with test specs (`Tests/<code>` in MD files). |

Add or close projects in the SE Blueprint Organizer window (**Add project…**, **Close project**) or with `setest project add|remove|list`. Closing never deletes files.

## 4. Custom Data rule

A script keeps everything it stores in Custom Data inside its own named INI sections (`[Flight Systems]`, `[GPS Library]`) and lists them in `customData`. A block can carry several scripts' data. Each script may clear only its own owned sections; other scripts' sections are never cleared. Static test (section 10) flags foreign sections for manual review and does not remove them.

How a push writes Custom Data, including the save-and-restore path and the open reset-own-sections question, is in section 11. What a recipe may list, and that INI defaults are validated only on a fresh install, is in `RECIPES.md`.

A script that cannot stay in named sections sets `ownsWholePbCustomData` and may only use its own PB's Custom Data. New data goes in a new section name that is added to `customData` in the same change.

## 5. Build stamp

Every push writes one line at the top of the script:

```text
// <code> <shortsha> <branch>[ +dirty]
```

Example: `// FS 41af58e size-cleanup-dock-gps +dirty`. It comes from git in the script's repo. `+dirty` means uncommitted changes (an untracked project manifest, currently `setest.json`, or an untracked `recipe.json` doesn't count). A test result is only about the commit in the stamp, so run checks clean when you can. The app shows the stamp for each programmable block in the push picker and in the Scripts column of the blueprint picker. An older stamp line is replaced on the next push.

## 6. Test spec format

Specs live in `MD files/Tests/<code>/<Feature>.md`. One file per feature, one `##` heading per test. These are formal in-game feature tests a person runs; they are not Static check, Static test, or the on-demand Runtime test (section 10). The ID is `<code>.<Feature>.<Case>`, for example `FS.DockGps.StaticSave`. The same ID goes in the `Tests:` line of the commit that changes the feature (`Tests: FS.DockGps.StaticSave, FS.DockGps.SkipShip`). The same line ends with `recipe updated` or `recipe N/A` (section 9, `RECIPES.md`).

```text
## FS.DockGps.StaticSave
requires:
- <ID of a test that must pass first>          (omit the list or write "none")
setup:
- blueprint: DockShip                           (blueprint, push options, and the world conditions)
- world: ...
steps:
1. numbered in-game actions
auto checks:
- gps-exists name="Pad A"                       (one check per line, read literally)
manual checks:
- Yes/no question for the person running the test?
notes:                                          (optional, free text, not read by the runner)
```

Rules:

- `requires:` lists IDs. A test is not run (or its result is not trusted) until each ID passed. A feature's "base" test comes first and the others require it.
- `setup:` names the blueprints and the exact world state at the start, including Custom Data that must be present or absent. There is no required blueprint name.
- `steps:` are things a person does in game, numbered, each short. Include the wait times the script needs.
- `auto checks:` run on the saved world after the steps, so the last step must be "save the world". Each `- ` line is one check; no backticks. Values are `key=value`, strings in double quotes. These checks are part of the formal feature test, not Static test.
- `manual checks:` are yes/no questions about what automation can't see (HUD, menus, behavior).
- A test passes when every auto check is true and every manual check is answered yes.

Check lines (they act on the PB whose name contains the project's pbTag; add `pb="name"` to pick another):

| Check | True when |
| --- | --- |
| `gps-exists name="X"` | the PB's `[GPS Library]` has a point named exactly X (case-sensitive) |
| `gps-absent name="X"` | no point has that name |
| `gps-count name="X" eq=N` | N points have that name (`lt=`, `le=`, `gt=`, `ge=` also work) |
| `gps-total eq=N` | the book has N points that parse (`GPS:name:x:y:z:` with no `:` in the name) |
| `gps-at name="X" x=.. y=.. z=.. within=M` | point X is within M metres of the coordinates |
| `gps-at-block name="X" block="Block name" within=M` | point X is within M metres of that block in the saved world |
| `customdata-has section="S"` / `customdata-lacks section="S"` | the PB's Custom Data has / has not the INI section S |
| `block-name-contains tag="[FS]"` | some programmable block name contains the tag (the script was pushed to this world) |

Add new check kinds here when a feature needs one.

## 7. Groups

- Scripts tested or updated together form a group, defined in the app's `settings.json` (window: **Add group…**; CLI: `setest group add MSL --name "Missile launch" --members MS,MG,TC`). Group codes are 1 to 6 letters or digits and never a project code.
- A blueprint belongs to the group when its sidecar lists the group or a member, or when it contains a programmable block tagged with a member's exact project code (and the app offers to add the tag if there is no sidecar).
- `setest push MSL` gives each member's PB (found by that member's `pbTag`) its own script, in the group's blueprints and in blueprints tagged for a member. Members already at the same clean commit are skipped as current; `--again` pushes anyway.
- The watcher pushes a member's new deploy into its groups' blueprints too.

## 8. Blueprint sidecar: `setest-bp.json`

- The app writes `setest-bp.json` next to `bp.sbc` on copy and push: family, version, canonical, scripts (exact project codes used for matching), free-form tags (display only), source, notes, and per script the last push (sha, branch, dirty, time, tested). The sidecar name stays `setest-bp.json`.
- `source` is a folder path relative to `Blueprints\local`, not just a name, so two blueprints with the same name in different folders stay distinct.
- Mark a result with `setest sidecar set <bp> --tested FS=true` (or the sidecar editor); the next push resets it to unknown.
- The game may drop the file when a blueprint is re-saved (Ctrl+B). The app notices and offers to restore it from its index or from a `.history` snapshot (section 12).

## 9. Recipes: `recipe.json`

- A `recipe.json` next to the project manifest is optional. If the file is there, it is used. If it is missing, every recipe-only step is skipped without an error: recipe checks, Apply recipe, and setup selection. Update scripts, INI defaults and Static test still run. The file may stay untracked; it doesn't make the stamp `+dirty`.
- Setups are **Minimal**, **Full**, and named setups (for example `Docking`), which add optional items on top of Minimal. There is no recipe `"runtime"` section; Static test uses the required and optional items already in the file. Item format, `tagIn`, why-notes and the same-commit rule: `RECIPES.md`.
- When a recipe exists, **Check setup** (`setest check-setup <blueprint> --setup NAME`) is the recipe part of Static check (section 10). **Apply recipe** (`setest apply-setup ...`) never builds blocks: it snapshots to `.history` first (section 12), then tags the PB, writes missing owned Custom Data keys (section 11) and updates the sidecar. Missing blocks are built in game.
- A test spec's `setup:` lines and the recipe should describe the same blueprint; the recipe is the checkable version. The FS Dock test beds `DockShip`, `DockStation` and `DockTarget` are described in `Tests/FS/DockGps.md`.
- Recipes exist for FS, MS, MG, TC and the MSL group file; see the table in `RECIPES.md`.

## 10. Static check, Static test, and Runtime test

These are three separate actions. Static check and Static test do not launch the game. They are not merged.

- **Static check** is the pre-push smoke check already in these docs. It looks at the blueprint without requiring a push: tagged programmable blocks, required groups, missing blocks against the recipe when one exists, and Custom Data. `check-setup` is the current command for the recipe part. Apply recipe can write tags, missing owned keys and the sidecar, but never creates blocks.
- **Static test** (the file check these docs used to call Verify) is a read-only inspection of the blueprint files on disk after a push: names, tags, structure, the build stamp, script content, recipe items when a recipe exists, the sidecar, projected grids, and a round-trip integrity check. It flags other scripts' Custom Data sections for manual review. It only reports problems; it never restores a backup and never clears or wipes Custom Data.
- **Runtime test** (name undecided) is manual and on demand: a person launches the game, loads the blueprint, runs the script, then the game files or a newly saved blueprint are checked. It is not automated and is not a gate on every push. It is a sanity check before publishing a blueprint. Formal in-game feature specs stay in section 6.

## 11. Update scripts

Update scripts is the push: write the current script into the matching programmable blocks. Every write snapshots to `.history` first (section 12).

- Before the push, the app saves the script's owned Custom Data sections. If the push's own checks fail, that saved copy is the Custom Data restore source; the `.history` snapshot is the blueprint restore.
- The push merges Custom Data by filling only missing owned keys with the INI default. Existing player values are never overwritten. Previous key order is kept and new keys are appended, for readability only.
- Owned-section clearing and the optional full wipe live here, not in Static test. A script still clears only its own sections (section 4).
- **OPEN:** an optional "clear the script's own Custom Data sections before writing" step conflicts with the merge rule that keeps player values. Undecided: drop it, or keep it as an explicit reset-to-defaults toggle.
- From the script view, selecting a script lists every blueprint that carries its exact project code, with an **Update all** action. A checkbox per grid, all ticked by default, lets the user exclude any. Each grid is processed independently: its own `.history` snapshot, its own Custom Data merge, recipe steps skipped where it has no `recipe.json`, and a per-grid result summary.

## 12. Backups and deletes

- The single backup policy is a snapshot to `Blueprints\.history` (beside `local`) before every write: Update scripts, Apply recipe, and any other blueprint edit. The game never lists that folder. The indexer skips it and any leftover `_setest-backup` folders.
- Snapshots are compressed with 7-Zip if `7z.exe` is present, otherwise Zip.
- Retention is per family: keep the 1–2 most recent snapshots per family, not per blueprint.
- Delete guards are dropped: canonical, source and last-of-family blueprints are not protected. A delete still snapshots first. Per-family snapshots keep at least one copy of the grid; the aim is to preserve the build's look, not specific settings.

## 13. Duplicates

- An exact duplicate is the same grid hash. The hash ignores names, ownership and position: copies that differ only in those count as exact duplicates.
- A near-duplicate is two different grids that share EntityIds, whatever the blueprints are called: any shared grid EntityId, or at least 30 % of the smaller blueprint's block EntityIds (and at least 3), and only when the smaller blueprint has at least 50 % of the larger one's blocks (half-size cut). The old rule (similar names after stripping versions, dates, "copy", `_1` / `_2`) only groups blueprints into a family now; `bpo dupes --compare-old` compares the two.
- **Subgrid parts (v12).** A blueprint whose grids are a subset of another blueprint's grids (or, when the other one has more grids and at least 1.1 times the blocks, at least 80 % of its block ids are in the other one) is a **part** of the fuller blueprint, not a duplicate. Example: "Turret 4 railgun hinge part" is only the top subgrid of "Turret 4 railgun" (1 of 3 grids). The fuller blueprint is always kept, even if it is older; the part is marked **Part of X** in its own colour, Why "only the subgrid(s) of X (n of m grids)", and is never selected by "Select all duplicates". If a duplicate group's baseline would be a part, the baseline moves to the full blueprint. `bpo dupes --parts` lists every part with its full blueprint.

- **"Docked in X" (v12b).** A part inside a bigger build of a different family (own family and grid-identity family both differ) is **Docked in X**: listed in its own family, never offered for deletion, never auto-selected. A same-family part stays **Part of X**. The full blueprint must be listed alongside (companion "full" row). The selftest sandbox has `DockTest\Big base carrier` and `DockTest\Tiny miner` (Tiny miner = DOCK, Big base carrier listed alongside) and checks the `dupes --parts` counts. On the real library (1422 blueprints): 25 part links, 21 blueprints, 4 "Part of", 17 "Docked in".
- **Filters (v12b).** Unit tests cover the Duplicates filters (type, matched by, selected only, folder, label text), History (action mapping, date range, no longer exists) and the Projections buckets. The GUI-shot pass checks the Filters button after the search box, the removable labels, filters combined with search, the drop-downs, the Abort button mid-batch, the end summary after Abort, and the Cancel buttons of choice dialogs (shots 88–101). Test-only environment variables for the GUI-shot pass: `BPO_NO_PROMPT=1` (set by the selftest; also skips the delete confirmation and shows the batch summary modeless) and `BPO_BATCH_DELAY_MS` (slows each batch item, at most 10000 ms, so the Abort button can be caught mid-batch).
## 14. Workshop preparation

Workshop preparation writes thumbnails, version stamps and a ready folder. It does not upload to Steam.

## 15. Projectors

- PBs inside a projector's stored projection (a missile a ship prints, a drone a printer builds) are pushed like live PBs: everything carrying the tag is updated, live and projected, and picking a live PB also takes the projected PBs of the same name. The app lists them as `Projector "<name>" > grid <grid> > PB`.
- Recipe `blocks`, `grids` and `groups` items count only built grids unless the item says `"inProjection": true`.
- In game, paste the blueprint again after a push: a projector already in the world keeps the projection it loaded, so it keeps printing the old script. Check the printed grid's PB stamp to confirm.
