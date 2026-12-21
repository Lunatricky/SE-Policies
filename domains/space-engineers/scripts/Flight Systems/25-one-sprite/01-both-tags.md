# Share a screen only when it is both LCDs

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `25/01 Share a screen only when it is both LCDs`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `25/01` prefix stays.

## What is wrong

A wide surface draws the LCD 1 sprite and the LCD 2 sprite side by side. The center cockpit screen is wide, so LCD 2 is squeezed into half of it and the text is cut off. Width is not a reason to merge them.

## Required behavior

Draw both sprites on one surface only when that surface is in the LCD 1 list and the LCD 2 list, and it is still wide enough for two columns.

A normal block is in both lists when its name contains both the LCD 1 tag and the LCD 2 tag. A cockpit surface is in both lists when the cockpit custom data sets LCD 1 and LCD 2 to the same surface number. Any other surface gets one sprite, at the full width. An LCD 2 screen shows only LCD 2. An LCD 1 screen shows only LCD 1.

Do not change the menu, the tags, or the cockpit slot keys.

## Check

- The obfuscated script is under 100,000 characters.
- The wide center screen, assigned only to LCD 2, shows LCD 2 across the whole screen. StopZ and the velocities are readable. LCD 1 is not drawn on it.
- The narrow LCD 1 screen still shows only LCD 1.
- Put both tags on one wide text panel. It shows LCD 1 and LCD 2 side by side.
- On a cockpit, set LCD 1 and LCD 2 to the same surface number. That surface shows both when it is wide. A surface named by only one slot shows one sprite.
