# Mark the selected text row

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `21/01 Mark the selected text row`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `21/01` prefix stays.

## What is wrong

Text mode paints every menu row the same. The selected row has no color there, so the player cannot see it. Sprite mode already shows it with color.

## Required behavior

Store one string, `"-"`. In the text writer, append it before and after the selected line only. Do not build a format string, and do not build a new string per row. The other lines are unchanged.

Sprite menus stay on color. Do not add the marks there. A flight screen is not a menu. Its text gets no marks.

The toggle list, the block list, and the screen list already record the selected row. Home, Warnings, Flight, Numbers, Colors, the color channels, the dock kinds, and the screen slots do not. Record it the same way, or the mark has nothing to point at. The title line is not a choice.

## Check

- The obfuscated script is under 100,000 characters.
- With text panels on, the selected row on Home is wrapped in `-`. Move down. The marks move with it. The other rows have none.
- Flight, Numbers, Colors, and a long block list do the same.
- Turn text panels off. The menu is color again, with no `-` added to the words.
- The flight screens show no marks.
