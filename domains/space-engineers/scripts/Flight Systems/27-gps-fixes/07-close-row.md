# Space on Close leaves the menu

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/07 Space on Close leaves the menu`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/07` prefix stays.

Run this after `06-hold-every-key.md`.

## What is wrong

The home page draws `Close (C)` on the last row. Space on that row returns without closing. C still closes because the view is home, not because the row was selected.

## Required behavior

Space on `Close (C)` closes the menu the same way C does. The seat hold from the previous file still applies, so Space does not thrust when the seat comes back. The other home rows still open their pages.

## Check

- Highlight `Close (C)` and press Space. The menu closes. The ship does not thrust up while Space is held.
- Highlight Flight and press Space. The flight page opens. The menu does not close.
