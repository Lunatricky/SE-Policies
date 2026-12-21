# Fit the list window to the screen

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `12/04 Fit the list window to the screen`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `12/04` prefix stays.

Run this after `03-list-window.md`. Do not change the text scale.

## What is wrong

A list can stop after a few names and leave the bottom empty. The window must be how many rows fit on that menu surface.

## Required behavior

The number of item rows is how many fit on the shortest menu surface at the current row pitch, after the title line and the `Back (C)` line. A tall menu screen shows more names. A short cockpit screen shows fewer. There is no constant 3 and no constant 6.

W and S still scroll every name through that window. The title stays. `Back (C)` stays. Empty space under a short list is fine. Empty space under a long list is not.

Use the same fit for GPS, screens, landing gears, and connectors. If one of those pages is not in the code, skip it.

## Check

- The screen list on a tall menu LCD fills the screen with names. It does not stop early and leave the bottom blank.
- A short cockpit menu shows fewer names, still with the title and `Back (C)`, and the text stays readable.
- S reaches a name that started below the window.
