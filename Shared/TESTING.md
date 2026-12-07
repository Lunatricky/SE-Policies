# Testing scripts in game (SETest)

SETest (`C:\Users\Morto\Tools\SETest`, repo `source\repos\SETest`) pushes a script into a test blueprint, checks the saved world and reports. This file is the contract between the scripts, their blueprints and SETest. It applies to every script project (FS, CS, HS, GPS, SM, RG).

## 1. Test blueprints: `TEST-<code>-<setup>`

- A blueprint named `TEST-<code>-<setup>` belongs to the script with that code. Examples: `TEST-FS-DockShip`, `TEST-FS-DockStation`, `TEST-CS-Turrets`.
- `<code>` is the manifest `code` (FS, CS, HS, GPS, SM, RG). `<setup>` is a short CamelCase or hyphenated name for the ship or station.
- Push into one with `setest push FS --blueprint TEST-FS-DockShip` (or the window). Blueprints for several scripts at once are named after a group (section 7). Any other blueprint can be chosen too, but only `TEST-` ones are offered by default and the watcher only touches `TEST-<code>-*`.
- Blueprints stay in `%APPDATA%\SpaceEngineers\Blueprints\local`. SETest backs up `bp.sbc` before every change.

## 2. PB tag

- The programmable block that runs the script has the project's `pbTag` in its name. Default `[<code>]`, so `PB [FS]`. Set another with `pbTag` in `setest.json`.
- The first push to a blueprint without a tagged block asks which block to use and appends the tag. After that the block is found by tag.
- Auto checks (section 6) run against the PB whose name contains the tag.

## 3. `setest.json` (project manifest)

One file per script project, at the MDK project root next to the `.csproj`. SETest's `settings.json` only lists project folders; everything about a script lives here.

| Field | Meaning |
| --- | --- |
| `code` | Short script code (`FS`). Unique among open projects. |
| `name` | Display name. |
| `pbTag` | PB name tag, default `[<code>]`. |
| `deploy` | Folder under `%APPDATA%\SpaceEngineers\IngameScripts\local` that holds `script.cs` after an MDK deploy, or a full path to the file. |
| `repo` | Optional. Git root used for the stamp. Default: the manifest folder or its git root. |
| `customData` | INI section names or `*`/`?` patterns this script owns in Custom Data (`"Flight Systems"`, `"FS_*"`). |
| `ownsWholePbCustomData` | Optional. The script's PB Custom Data is not sectioned. Clearing empties the target PB only. |
| `blockTags` | Optional. Name tags the script looks for on other blocks. Informational. |
| `testsDir` | Optional. Folder with test specs (`Tests/<code>` in MD files). |

Add or close projects in the SETest window (**Add project…**, **Close project**) or with `setest project add|remove|list`. Closing never deletes files.

## 4. Custom Data rule

A script keeps everything it stores in Custom Data inside its own named INI sections (`[Flight Systems]`, `[GPS Library]`) and lists them in `customData`. A block can carry several scripts' data, and "clear Custom Data" must only remove the pushed script's sections: SETest parses the text as INI, drops only the listed sections, and leaves other sections, a non-INI preamble and all other text byte for byte. A script that cannot do this sets `ownsWholePbCustomData` and may only use its own PB's Custom Data. New data goes in a new section name that is added to `customData` in the same change.

## 5. Build stamp

Every push writes one line at the top of the script:

```text
// <code> <shortsha> <branch>[ +dirty]
```

Example: `// FS 41af58e size-cleanup-dock-gps +dirty`. It comes from git in the script's repo. `+dirty` means uncommitted changes (an untracked `setest.json` doesn't count). A test result is only about the commit in the stamp, so run tests clean when you can. SETest shows the stamp for each programmable block in the push picker and in the Scripts column of the blueprint picker. An older stamp line is replaced on the next push.

## 6. Test spec format

Specs live in `MD files/Tests/<code>/<Feature>.md`. One file per feature, one `##` heading per test. The ID is `<code>.<Feature>.<Case>`, for example `FS.DockGps.StaticSave`. The same ID goes in the `Tests:` line of the commit that changes the feature (`Tests: FS.DockGps.StaticSave, FS.DockGps.SkipShip`). The same line ends with `recipe updated` or `recipe N/A` (section 9, `Shared/RECIPES.md`).

```text
## FS.DockGps.StaticSave
requires:
- <ID of a test that must pass first>          (omit the list or write "none")
setup:
- blueprint: TEST-FS-...                        (blueprint, push options, and the world conditions)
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
- `setup:` names the `TEST-<code>-<setup>` blueprints and the exact world state at the start, including Custom Data that must be present or absent.
- `steps:` are things a person does in game, numbered, each short. Include the wait times the script needs.
- `auto checks:` run on the saved world after the steps, so the last step must be "save the world". Each `- ` line is one check; no backticks. Values are `key=value`, strings in double quotes.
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

## 7. Groups: `TEST-<group>-<setup>`

- Scripts tested together form a group, defined in SETest's `settings.json` (window: **Add group…**; CLI: `setest group add MSL --name "Missile launch" --members MS,MG,TC`). Group codes are 1 to 6 letters or digits and never a project code.
- `TEST-MSL-Launch` belongs to the group. `setest push MSL` gives each member's PB (found by that member's `pbTag`) its own script, in the group's blueprints and in the members' own `TEST-<code>-*` blueprints. Members already at the same clean commit are skipped as current; `--again` pushes anyway.
- The watcher pushes a member's new deploy into its groups' blueprints too.

## 8. Blueprint sidecar: `setest-bp.json`

- SETest writes `setest-bp.json` next to `bp.sbc` on copy and push: family, version, canonical, scripts, tags, source, notes, and per script the last push (sha, branch, dirty, time, tested). Mark a result with `setest sidecar set <bp> --tested FS=true` (or the sidecar editor); the next push resets it to unknown.
- The game may drop the file when a blueprint is re-saved (Ctrl+B). SETest notices and offers to restore it from its index or from the backup under `_setest-backup`.
- Old versions of a blueprint can be cleaned up by family (keep newest, keep selected, delete older than). Deleted folders are zipped to `_setest-backup\_deleted` first and kept 30 days (`DeletedBackupDays`).

## 9. Recipes: `recipe.json`

- A project may keep `recipe.json` next to `setest.json` (it may stay untracked; it doesn't make the stamp `+dirty`). Per setup name it lists what `TEST-<code>-<setup>` needs: grids (name, station or ship), blocks (type, subtype, name, tag, group, count), block groups, the PB to tag (`pbTags`), Custom Data sections to write (only sections the project owns in `customData`), sections that must be absent, and sidecar family and tags. Items are required unless `"required": false`.
- **Check setup** (`setest check-setup TEST-FS-DockShip`) is read-only and reports each item as OK, MISSING or WRITE. **Apply setup** (`setest apply-setup ...`) never builds blocks: it tags the PB, writes the missing Custom Data sections or keys, and updates the sidecar, after a backup. Missing blocks are built in game.
- A test spec's `setup:` lines and the recipe should describe the same blueprint; the recipe is the checkable version. The FS Dock test beds `DockShip`, `DockStation` and `DockTarget` are described in `Tests/FS/DockGps.md`.
- **Every script keeps its recipe current.** A commit that changes a block lookup, a name or tag match, a group, a Custom Data section or key, an IGC tag or argument, a surface or a projection requirement updates `recipe.json` (and the `customData` list above) in the same commit, and its `Tests:` line ends with `recipe updated` or `recipe N/A`. Required and optional items, notes, group recipes and the validation step: `Shared/RECIPES.md`.
- Recipes now exist for FS (`Minimal`, `Docking`, `Full` and the three Dock test beds), MS, MG, TC and the MSL group; see the table in `Shared/RECIPES.md`.

## 10. Projectors

- PBs inside a projector's stored projection (a missile a ship prints, a drone a printer builds) are pushed like live PBs: everything carrying the tag is updated, live and projected, and picking a live PB also takes the projected PBs of the same name. SETest lists them as `Projector "<name>" > grid <grid> > PB`.
- Recipe `blocks`, `grids` and `groups` items count only built grids unless the item says `"inProjection": true`.
- In game, paste the blueprint again after a push: a projector already in the world keeps the projection it loaded, so it keeps printing the old script. Check the printed grid's PB stamp to confirm.
