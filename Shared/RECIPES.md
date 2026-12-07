# Script recipes (`recipe.json`)

A recipe says what a script needs on the grid: the blocks it looks up, the names and tags it matches, the block groups, the Custom Data it reads, the IGC contract and the screens. SETest checks it against a blueprint (`setest check-setup`) and can write the Custom Data part (`setest apply-setup`). The recipe is the checkable version of what the code does, so it must change when the code does.

Commands and file format: `SETest/README.md` (section Recipes) and `Shared/TESTING.md` section 9. This file is the rule.

---

## 1. The rule

Every script project has a `recipe.json` next to its `setest.json`.

A commit that does any of these updates `recipe.json` **in the same commit**:

- adds, removes or renames a block lookup (`GetBlocksOfType<T>`, a subtype, a "is it a ..." check)
- adds, removes or renames a name or tag match (`[FS_home]`, `Contains("[Mother]")`, a name prefix)
- adds, removes or renames a block group name (`GetBlockGroupWithName`, `Missile N`)
- adds, removes or renames a Custom Data section, a key, or changes a default
- adds, removes or renames an IGC tag, or changes the arguments or message format another script depends on
- adds, removes or moves an LCD or cockpit surface the script draws on
- adds or removes a projection requirement (a block that must be in the projector's stored grid, `inProjection`)

When one of those changes a Custom Data **section**, the `customData` list in `setest.json` changes in the same commit too (section 4 of `TESTING.md`).

A commit that touches none of these says so: `recipe N/A`.

## 2. Required and optional

Every item says why it is there, and whether the script can do without it.

- **Required** (no `"required"` key): the script fails, stops, or the feature the setup is named for cannot work without it. Example: no Remote Control and FS stops with `ControllerErrorMessage`.
- **Optional** (`"required": false`): a feature-specific block, tag or key. The script runs without it and loses that feature. Example: the `[FS_ray]` camera for AutoLand.

Put the reason in the item's `note`: one sentence, starting with the class or method that decides it (`MG.Scan()`, `GridContext ctor`, `MS.TxReady()`) and what happens when it is missing. The note is shown next to every check result, so a reader can see why a block is on the list without opening the code.

SETest cannot say "one of these". If a script needs any one of several blocks (TC needs a turret, a custom turret controller, a sensor or Flight AI), mark each optional and say so in the setup `description`.

## 3. Custom Data

- A `customData` item writes only a section the script owns in its `setest.json` `customData` list. SETest refuses to write any other section.
- Put the script's own defaults in the item, copied from the code that writes them (`Load()` / `ParseIni`). Keys already present are never changed (use `apply-setup --replace-customdata` to overwrite).
- A key the script reads but does not write itself (for example MG's `ReportHit`, written by TC) goes in its own optional item with a note that says who writes it.
- Runtime state (`[Command]`, learned `[Missile N]` recipes, GPS libraries) is not in the recipe. List the section in `customData` so `--clear-customdata` removes it, and say in the setup `notes` that the recipe leaves it out.

## 4. Group recipes

A group (`setest group add MSL ...`) uses its members' same-named setups combined, or its own recipe file passed with `--recipe`. A group recipe file is named `<something>recipe.json` (for example `Missiles/MSL.recipe.json`) so an untracked copy does not make the build stamp `+dirty`.

When a member changes the IGC tag, the group name it shares with another script, or the arguments another member sends or reads, update the group recipe in the same commit. The shared values (`IgcTag`, `MissileGroupTag`, `FireControlGroup`) are written for each member's section in the group recipe, so a mismatch shows up in one place.

## 5. Writing items

- Block `type` is the short name: `PB`, `Remote`, `Gyro`, `Thruster`, `Warhead`, `Camera`, `LCD`, `Cockpit`, `Projector`, `Welder`, `Battery`, `Tank`, `AIFlight`, `AIOffensive`, `TurretControl`. A plain `Connector` or `Antenna` also matches `ConveyorConnector` and `LaserAntenna` (the matcher falls back to "type ends with"), so write `ShipConnector` and `RadioAntenna`.
- `group` and `tag` are matched as the code matches them (group name equal, tag contained in the block name).
- `inProjection: true` also looks inside projector projections. Use it on every item of a script that lives in a printed grid (MG `PrintedMissile`) and on the group a printer builds.
- Setup names: letters, digits and dashes (they become `TEST-<code>-<setup>`). Existing names: FS `Minimal` `Docking` `Full` `DockShip` `DockStation` `DockTarget`; MS `MinimalLaunch` `PrinterSalvo`; MG `Missile` `PrintedMissile`; TC `Minimal` `FullMenu`; group MSL `Launch` `Printer`.
- SETest cannot check thruster or camera direction, a block's Custom Data content, or that a key is absent. Say so in the `note` when the code depends on it.

## 6. Before the commit

1. Update `recipe.json` (and `setest.json` `customData` if a section changed).
2. Run `setest check-setup <blueprint> --code <code> --setup <setup>` against a real blueprint that matches the setup. Every required item you did not change must still be OK; the items you changed must show what you meant. For a printer or missile change use a blueprint with a projector (`TEST-MS-Nau`, `Missile rack 1-6 projection`).
3. The commit's `Tests:` line ends with `recipe updated` or `recipe N/A` (see `TESTING.md` section 6 for the line). The review checklist asks the same question.

## 7. Current recipes

| Project | File | Setups |
| --- | --- | --- |
| FS | `Flight Systems/recipe.json` | `Minimal`, `Docking`, `Full`, `DockShip`, `DockStation`, `DockTarget` |
| MS | `Missiles/MotherShip/recipe.json` | `MinimalLaunch`, `PrinterSalvo` |
| MG | `Missiles/MissileGuidance/recipe.json` | `Missile`, `PrintedMissile` |
| TC | `Missiles/TargetControl/recipe.json` | `Minimal`, `FullMenu` |
| group MSL (MS + MG + TC) | `Missiles/MSL.recipe.json` | `Launch`, `Printer` (add the group with `setest group add MSL --name "Missile launch" --members MS,MG,TC --recipe <path>`) |

Projects without a recipe yet: Combat Systems (CS), Hive Systems (HS), Railgun-GAU (RG). The first commit that touches a block lookup, tag, group, Custom Data section, IGC tag or surface in one of them adds its `recipe.json`.
