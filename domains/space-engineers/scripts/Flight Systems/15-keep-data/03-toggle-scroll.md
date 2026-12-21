# Scroll the toggle rows

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `15/03 Scroll the toggle rows`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `15/03` prefix stays.

## Required behavior

The Toggles page has more rows than fit, so `Back (C)` is pushed off the screen. Use the same window the screen list already uses. Do not write a second scroller.

The title stays on the first line. `Back (C)` stays on the last line. W and S scroll the toggles between them. A and D still change the highlighted toggle. The text size does not change.

## Check

- Open Toggles. The title and `Back (C)` are on screen.
- S moves through every toggle, including one that started below the window.
- A or D still flips the highlighted toggle.
