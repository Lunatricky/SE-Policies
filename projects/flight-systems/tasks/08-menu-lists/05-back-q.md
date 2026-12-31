# Label Back with Q

Do not run this file. `10-rgb/01-sibling-nav.md` replaces it. Back is C, not Q.

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `08/05 Label Back with Q`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `08/05` prefix stays.

## Required behavior

The text `Back (Q)` is one const string. Every Back row uses that const. Do not paste the literal in each page.

The home row stays `Close`. Confirm and Cancel stay as they are. Do not add `(Q)` to those.

## Check

- The screen list, the GPS list, and Flight end with `Back (Q)`.
- Q from a highlighted name in the middle of the screen list returns to the page above. The highlight does not have to be on Back.
- The home list still ends with Close.
