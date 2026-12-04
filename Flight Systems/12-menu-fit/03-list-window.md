# Scroll the rows that do not fit

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `12/03 Scroll the rows that do not fit`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `12/03` prefix stays.

Run this after `02-fixed-row-size.md`. Do not change the text scale.

## Required behavior

W and S move through every item. The screen draws only the rows that fit at the pitch from the previous file. The count is how many fit, not a fixed 3 or 6. The next file is the check that a tall screen fills. This file makes the selection move.

The window follows the selection, so the highlighted row stays visible. The title stays on the first line. `Back (C)` or Close stays on the last line. Those two do not scroll away. Do not rename them.

Use this for the GPS list and for every block list already in the menu: screens, landing gears, and connectors. If one of those pages is not in the code, skip it. Do not build the page.

A short list draws the rows it has. It does not invent blank items, and moving the highlight does not change the size of the text.

## Check

- A list longer than the screen starts at the top. S moves the highlight down, and the names that were below scroll up. W scrolls back. Every name can be highlighted.
- The title and `Back (C)` stay on screen while the names move.
- The text size does not change while scrolling.
