# Add a screen picker menu

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Add a screen picker menu`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `03-dock-blocks.md` and after `05-tag-sections`. The third slot is the ini key `Menu` and the tag `[FS_menu]`. Do not look for `LCD Settings` or `[FS_LCD_SETTINGS]`.

## Required behavior

Add a Screens row to the home list, above Close. Space opens three rows, then Close:

- LCD 1
- LCD 2
- Menu

Space on a slot opens every text surface on this construct. A row shows the block name and the surface number. W and S move. The surface under the highlight draws one plain marker, and the previously highlighted surface loses it. Q or Close clears the marker and goes back one level.

Space on a row assigns that surface to the slot that was opened.

- On a text panel, add that slot's tag to the block name if it is missing. Do not replace the rest of the name. Remove that same tag from any other block that had it for this slot.
- On a cockpit, write the surface index into that cockpit's `Flight Systems` custom data. The keys are `LCD1`, `LCD2`, and `LCDSettings`. `LCDSettings` is the Menu slot. Do not rename the cockpit for this.

The programmable block surface that is always on the menu list stays. Assigning a cockpit screen does not remove it.

Q from the surface list returns to the three slots. Q from there returns home. The marker is gone on both.

## Check

- Home shows Screens above Close.
- Moving the highlight moves the marker to that surface and clears the previous one.
- Space on a text panel for LCD 1 puts `[FS_lcd1]` into its name and removes that tag from the previous panel.
- Space on cockpit surface 0 for Menu sets `LCDSettings=0` in that cockpit's custom data.
- Q clears the marker and returns to the three slots.
