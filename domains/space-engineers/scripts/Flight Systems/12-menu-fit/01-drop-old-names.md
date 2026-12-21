# Drop the old settings names

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `12/01 Drop the old settings names`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `12/01` prefix stays.

Run this after folder 11. The script is not public. Do not keep a migration that still accepts the old tag. Do not rename blocks. The player will retag old ships. Private variable names can stay.

## Required behavior

The menu tag is `[FS_menu]`. The ini key is `Menu`. A block whose name contains `[FS_LCD_SETTINGS]` is not a menu surface. The ini key `LCD Menu` is not read. The argument `settings` does not open the menu. `menu` still does.

The same for the other old defaults. `[FS_LCD1]`, `[FS_LCD2]`, `[FS_COCKPIT]`, and `[FS_RAY]` do not match. Do not rewrite them to the lowercase tags. The keys stay `LCD 1`, `LCD 2`, `Cockpit`, and `Ray`, and their defaults stay `[FS_lcd1]`, `[FS_lcd2]`, `[FS_cockpit]`, and `[FS_ray]`.

A custom data value the player already changed to something else is kept. Only the old defaults stop working.

## Check

- A block named with `[FS_LCD_SETTINGS]` is not used as the menu. One named with `[FS_menu]` is.
- Running `settings` does not open the menu. Running `menu` does.
- A block named with `[FS_LCD1]` is not an LCD 1 surface.
