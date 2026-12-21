# Split script tags and groups into their own ini sections

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Split script tags and groups into their own ini sections`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Do not run `04-settings-menu.md` or `04.1-settings-key-edge.md`. Do not change the settings menu. Do not rename `settingsToggle` or `SettingsScreens`.

## Scope

Player name tags stay in `Names & Tags`. The lines this script writes on gears and connectors move to a `Script Tags` section. Group names move to a `Groups` section. `Static=true` stays the hardcoded connector flag. It is not a player tag.

## Defaults

In `Names & Tags`, change only these defaults. A value the player already changed stays as they wrote it.

| Key | Old default | New default |
|---|---|---|
| LCD 1 | `[FS_LCD1]` | `[FS_lcd1]` |
| LCD 2 | `[FS_LCD2]` | `[FS_lcd2]` |
| LCD Settings | `[FS_LCD_SETTINGS]` | key renamed to `Menu`, value `[FS_menu]` |
| Cockpit | `[FS_COCKPIT]` | `[FS_cockpit]` |
| Ray Camera | `[FS_RAY]` | `[FS_ray]` |

`[FS_reference]`, `[FS_override]`, `[FS_ignore]`, and `[FS_backup]` are already lower case. Leave them.

If the saved value is exactly the old default, write the new default. Then replace that old token in block names, once. Do not replace a token the player has customized. Do not scan again after the ini holds the new value.

## Script Tags

New section `Script Tags`.

| Key | Default |
|---|---|
| Dock Trigger Tag | `[FS_trigger]` |
| Landing Pad Tag | `[FS_pad]` |

Read the old `Names & Tags` key when the new key is missing, then delete the old key. The pad line is no longer the hardcoded `PadLine` constant. Both ships compare the other connector with their own Landing Pad Tag. Different spellings do not match. That is intended.

Changing either value removes the previous exact line and writes the new one, on the blocks that already have it. Use `[Restore]` for the previous pad value the same way the trigger tag already does. A block in both groups still keeps the pad line and drops the trigger line. If the two values are equal, the pad line wins and the trigger line is not also written.

## Groups

New section `Groups`.

| Key | Default |
|---|---|
| Dock Group | `Flight Systems` |
| Dock Trigger Group | `Dock trigger` |
| Landing Pad Group | `Landing pad` |

These are terminal group names, not lines written on a block. Read the old `Names & Tags` keys when the new keys are missing, then delete the old keys. Landing Pad Group is already a setting. This only moves it.

## Check

- A new programmable block shows `Menu=[FS_menu]`, `LCD 1=[FS_lcd1]`, and the other lower-case defaults above.
- `Script Tags` shows the trigger and pad lines. `Groups` shows the three group names. Those keys are gone from `Names & Tags`.
- A gear or connector that had `[FS_trigger]` or `[FS_pad]` still has that line when the ini value did not change.
- Editing Landing Pad Tag removes the old exact line and writes the new one. The other ship enters dock mode only when its own Landing Pad Tag matches that line.
- `Static=true` is unchanged.
