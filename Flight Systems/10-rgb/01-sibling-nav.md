# Back with C, siblings with Q and E

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `10/01 Back with C, siblings with Q and E`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `10/01` prefix stays.

## Required behavior

W and S move inside the page. A and D still change a value. Space still selects.

C goes back one level. From the home list, C closes the menu. The row that goes back says `Back (C)`, from one const string. The home list still ends with Close. Confirm and Cancel stay Confirm and Cancel.

Q and E open the sibling page at the same depth. They do not move the highlight, and they do not go back.

| You are on | Q and E |
|---|---|
| Flight, Toggles, Numbers, Colors, Dock blocks, or Screens | The section beside it |
| A dock-block list | The other dock-block lists |
| A screen's surface list | The other screen slots |
| Home, or a Yes/No page | Nothing |

If C closes the menu, the seat stays locked until C is released. Same rule as Space.

## Check

- Flight ends with `Back (C)`. C returns to the home list. The menu stays open.
- E from Flight opens Toggles. Q from Flight opens Screens.
- C from home closes the menu. Holding C does not thrust down. Thrust starts only after C is released.
- Q on a Yes/No page does not change the page.
