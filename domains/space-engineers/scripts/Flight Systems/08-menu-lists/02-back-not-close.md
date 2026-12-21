# Nested pages say Back

Do not run this file. `10-rgb/01-sibling-nav.md` replaces it. The back row says `Back (C)`, not `Back`.

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Nested pages say Back`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

## Required behavior

A row that returns to the page above it says `Back`. This includes Flight, Toggles, Numbers, the GPS pages, and any screen, connector, or landing-gear page already in the code. Q on those pages still goes up one level.

The home list is the only page whose last row says `Close`. That row leaves the menu.

The color page stays `Confirm` and `Cancel`. The dock warning stays `Confirm` and `Cancel`. Do not rename those to Back.

## Check

- Flight, Toggles, and Numbers end with Back. Back returns to the home list and does not close the menu.
- The home list ends with Close. Close leaves the menu.
- The color page still ends with Confirm and Cancel.
