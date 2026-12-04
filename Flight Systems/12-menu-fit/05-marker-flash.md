# Keep the screen marker off the other LCDs

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `12/05 Keep the screen marker off the other LCDs`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `12/05` prefix stays.

## What is wrong

Scrolling the screen list flashes a blue panel with a square above the center. It shows on LCD 1 and LCD 2, then disappears.

`DrawPlainMarker` passes a top-left into `MakeRectSprite`, and that helper treats the point as the center, so the square sits high. `ClearFrame` draws an empty script frame, which is the default blue. The next HUD paint then covers the marker, so it only lasts a moment. LCD 1 and LCD 2 are in the list, so the flash lands on them.

## Required behavior

The marker is one centered square on the selected surface only. Fill that surface with the menu color first, then draw the square in the font color, so the default blue never shows. The square's center is the center of the visible area.

Do not call `ClearFrame`. When the highlight leaves a surface, paint what that surface normally shows: the flight HUD if it is LCD 1 or LCD 2, the menu if it is the menu, and nothing new on a surface that is neither.

The HUD paint must not cover the marked surface, and it must not clear the other flight screens. The marker stays until the highlight moves or the page closes. Closing the page restores every surface that was marked.

## Check

- Scroll the screen list. LCD 1 and LCD 2 do not flash blue.
- The selected screen shows a centered square and keeps it while that row stays highlighted.
- Move to the next row. The previous screen returns to what it showed before. The new one shows the square.
- Leave the screen list. No square remains.
