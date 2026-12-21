# Replace the settings pages with a home list

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Replace the settings pages with a home list`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `05-tag-sections`. Do not run `04-settings-menu.md` or `04.1-settings-key-edge.md`. Do not patch `de5c22f`. That commit was reverted. Do not change sprite layout.

## Required behavior

The open menu is one home list. Q and E no longer change pages. There is no page 1, 2, or 3.

| Row | Space |
|---|---|
| Flight | The command list that is page 1 today. A command still starts and closes the menu. Fly to GPS still opens the GPS menu. An atmosphere ship still has no Fly to orbit row. |
| Toggles | The on/off list that is page 2 today. A and D still flip the highlighted value. |
| Numbers | The value list that is page 3 today. A and D still change the highlighted value. |
| Close | Leave the menu and give the occupied seat its thrust control back. |

Do not add Colors, Dock blocks, or Screens in this file.

W and S move the highlight. On the home list, W from the first row wraps to Close and S from Close wraps to the first row. The same wrap applies inside Flight, Toggles, and Numbers. Each of those lists ends with a Close row. Space on that row, or Q, returns to the home list. Q on the home list does nothing. Q inside the GPS menu still goes back one GPS step, and from the GPS book it returns to Flight.

Row 0 is no longer an exit. Space on a row that is not a command and is not Close does not close the menu.

While the menu is closed, the settings surfaces still show the flight-command list with no Close row.

Do not lock gyros. The occupied seat is the keyboard. `OcupiedController` marks the other cockpit main, and `PrepareController` turns thrust off on the occupied seat only. Do not call `PrepareController` on `gc.Controller`. That remote keeps thrust and dampeners for CNav and the other flight modes while this menu is open.

If a reload runs while the menu is still open, run that same pair again before the next key. `Setup` turns thrust back on for every cockpit. Do not close the menu because an ini value changed.

## Check

- Opening the menu shows Flight, Toggles, Numbers, and Close. E does not change the screen.
- Space on Flight shows the command list. Q returns home. Space on a command starts it and closes the menu.
- Space on Close from home returns thrust control to the occupied seat.
- Changing a toggle leaves the menu open. The ship does not start flying.
- With the menu closed, the settings surfaces show the flight-command list and no Close row.
