# Script recipes (`recipe.json`)

A recipe says what a script needs on the grid: the blocks it looks up, the names and tags it matches, the block groups, the Custom Data it reads, the IGC contract and the screens. SE Blueprint Organizer checks it against a blueprint (`setest check-setup`, Static check) and can write the Custom Data part (`setest apply-setup`). The recipe is the checkable version of what the code does, so it must change when the code does.

Commands and file format: the app's README (section Recipes; currently `SETest/README.md`) and `Shared/TESTING.md` sections 9 and 10. This file is the rule.

---

## 1. The rule

Every script project has a `recipe.json` next to its project manifest (currently `setest.json`; the new manifest name is TBD, candidates `sbp.json` and `blueprint-organizer.json`).

A commit that does any of these updates `recipe.json` **in the same commit**:

- adds, removes or renames a block lookup (`GetBlocksOfType<T>`, a subtype, a "is it a ..." check)
- adds, removes or renames a name or tag match (`[FS_home]`, `Contains("[Mother]")`, a name prefix), or moves a tag between the block name and its Custom Data (`tagIn`, section 5a)
- adds, removes or renames a block group name (`GetBlockGroupWithName`, `Missile N`)
- adds, removes or renames a Custom Data section, a key, or changes a default
- adds, removes or renames an IGC tag, or changes the arguments or message format another script depends on
- adds, removes or moves an LCD or cockpit surface the script draws on
- adds or removes a projection requirement (a block that must be in the projector's stored grid, `inProjection`)

When one of those changes a Custom Data **section**, the `customData` list in the project manifest (currently `setest.json`) changes in the same commit too (section 4 of `TESTING.md`).

A commit that touches none of these says so: `recipe N/A`.

## 2. Required and optional

Every item says why it is there, and whether the script can do without it.

- **Required** (no `"required"` key): the script fails, stops, or the feature the setup is named for cannot work without it. Example: no Remote Control and FS stops with `ControllerErrorMessage`.
- **Optional** (`"required": false`): a feature-specific block, tag or key. The script runs without it and loses that feature. Example: the `[FS_ray]` camera for AutoLand.

Put the reason in the item's `note`: one sentence, starting with the class or method that decides it (`MG.Scan()`, `GridContext ctor`, `MS.TxReady()`) and what happens when it is missing. The note is shown next to every check result, so a reader can see why a block is on the list without opening the code.

The app cannot say "one of these". If a script needs any one of several blocks (TC needs a turret, a custom turret controller, a sensor or Flight AI), mark each optional and say so in the setup `description`.

## 3. Custom Data

- A `customData` item writes only a section the script owns in its project manifest `customData` list. The app refuses to write any other section.
- Put the script's own defaults in the item, copied from the code that writes them (`Load()` / `ParseIni`). Keys already present are never changed (use `apply-setup --replace-customdata` to overwrite).
- A key the script reads but does not write itself (for example MG's `ReportHit`, written by TC) goes in its own optional item with a note that says who writes it.
- Runtime state (`[Command]`, learned `[Missile N]` recipes, GPS libraries) is not in the recipe. List the section in `customData` so `--clear-customdata` removes it, and say in the setup `notes` that the recipe leaves it out.

## 4. Group recipes

A group (`setest group add MSL ...`) uses its members' same-named setups combined, or its own recipe file passed with `--recipe`. A group recipe file is named `<something>recipe.json` (for example `Missiles/MSL.recipe.json`) so an untracked copy does not make the build stamp `+dirty`.

When a member changes the IGC tag, the group name it shares with another script, or the arguments another member sends or reads, update the group recipe in the same commit. The shared values (`IgcTag`, `MissileGroupTag`, `FireControlGroup`) are written for each member's section in the group recipe, so a mismatch shows up in one place.

## 5. Writing items

- Block `type` is the short name: `PB`, `Remote`, `Gyro`, `Thruster`, `Warhead`, `Camera`, `LCD`, `Cockpit`, `Projector`, `Welder`, `Battery`, `Tank`, `AIFlight`, `AIOffensive`, `TurretControl`. A plain `Connector` or `Antenna` also matches `ConveyorConnector` and `LaserAntenna` (the matcher falls back to "type ends with"), so write `ShipConnector` and `RadioAntenna`.
- `group` is matched as the code matches it (group name equal). `tag` is looked for where the code reads it: the block name, a Custom Data line, either, or both (`tagIn`, section 5a). Every item that has a `tag` also has a `tagIn` field. A tag the script never reads (the app's own `[FS]`, `[MG]`, `[MS]` push tags) is a `pbTags` item, not a block `tag`.
- `inProjection: true` also looks inside projector projections. Use it on every item of a script that lives in a printed grid (MG `PrintedMissile`) and on the group a printer builds.
- Setup names: letters, digits and dashes. They name the recipe setup (`--setup Docking`), not the blueprint folder. Existing names: FS `Minimal` `Docking` `Full` `DockShip` `DockStation` `DockTarget`; MS `MinimalLaunch` `PrinterSalvo`; MG `Missile` `PrintedMissile`; TC `Minimal` `FullMenu`; group MSL `Launch` `Printer`.
- The app cannot check thruster or camera direction, a block's Custom Data content (other than a tag line, section 5a), or that a key is absent. Say so in the `note` when the code depends on it.

## 5a. Where a tag is read (`tagIn`)

**Rule: match where the script reads it.** Open the code that tests the tag and copy what it does. Do not copy the comment, the README or the default `[Grid tags]` text; those say "tag" and do not say where. Every tag item has a `tagIn` field.

The voice call listed three values: `name`, `customData` and `either`. The implemented field also has `both`, plus `tagPrefer` (where `either` is written) and `cdMatch` (`line` or `contains`). Document and use all of them. Omitting `tagIn` still defaults to `name`, so older recipes keep working.

| What the script does | Item |
| --- | --- |
| name only: `CustomName.Contains(tag)`, `IndexOf(tag)` | `"tagIn": "name"` (also the default if `tagIn` is omitted) |
| one exact Custom Data line: `StaticConnectorStamp.HasExactLine(block.CustomData, tag)` | `"tagIn": "customData"` |
| Custom Data text anywhere: `block.CustomData.Contains(tag)` | `"tagIn": "customData", "cdMatch": "contains"` |
| name or Custom Data, either one is enough (`CustomName.Contains(t) \|\| CustomData.Contains(t)`) | `"tagIn": "either", "cdMatch": "contains"` |
| name and Custom Data both required | `"tagIn": "both"` |

What each setting checks:

- `name`: the tag is in the block name (case-insensitive contains).
- `customData`: the tag is a whole line of the Custom Data. Same as FS `HasExactLine`: split on `\n`, drop a trailing `\r`, compare ordinal (case-sensitive), nothing trimmed from the Custom Data line (`[FS_home] ` with a trailing space does not count). With `"cdMatch": "contains"` it is `string.Contains` instead.
- `either`: name or Custom Data passes. `both`: both must pass. `check-setup` says which place is missing: `tag in name: yes; line in Custom Data: no`.
- A projector block's own Custom Data is not scanned, so a Custom Data tag on a projector is reported as missing.
- An exact `name` plus a `tag` still matches after the tag was added to the name (`Foo` finds `Foo [X]`).

What `apply-setup` writes (only when the item sets `tagIn` and is required):

- Into blocks that exist, never new blocks, also inside a projector's projection when the item has `inProjection` (the live block and its printed copy both get it).
- Name: ` TAG` is appended to the existing custom name. A block with no custom name is not renamed (the report says so).
- Custom Data: the tag becomes a new last line; existing text is kept byte for byte (an existing text without a final newline gets one `\n` first). A tag already there is never added twice, so running it again changes nothing.
- `either`: written to `tagPrefer` (`name` by default, or `customData`), and to the other place only if the preferred one cannot take it. `both`: only the missing place is written.
- Only when the app can tell which blocks: the item must leave exactly as many candidate blocks as it still needs (narrow it with `name`, `nameContains`, `group` or `grid`). Otherwise it reports `will not guess` and writes nothing.
- Optional items and items without `tagIn` are checked and never written.

Examples from the current recipes: FS `[FS_home]`, `[FS_trigger]` (connector and landing gear) and `[FS_pad]` are exact Custom Data lines, so `customData` (`IniContext.HomeConnector`, `Program.ConnectorIsTrigger`, `GearDocking`, `ConnectorIsPad`). FS `[FS_reference]`, `[FS_cockpit]`, `[FS_lcd1]`, `[FS_lcd2]`, `[FS_menu]`, `[FS_ray]`, `[FS_backup]` and TC `[TC]`, `[TC_menu]` are read from the name only. TC finds the mother by `[Mother]` in a PB's Custom Data (`string.Contains`), so that item is `customData` with `cdMatch: contains`. FS `[FS_ignore]` and `[FS_override]` are read from name or Custom Data (`Contains`), so `either` if an item is ever added for them.

## 6. Before the commit

1. Update `recipe.json` (and the project manifest `customData` list if a section changed).
2. Run Static check (`setest check-setup <blueprint> --code <code> --setup <setup>`) against a real blueprint that matches the setup. Every required item you did not change must still be OK; the items you changed must show what you meant. For a printer or missile change use a blueprint with a projector (`Missile rack 1-6 projection`, or a Nau that prints missiles).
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
