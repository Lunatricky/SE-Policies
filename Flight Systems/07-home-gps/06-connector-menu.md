# Select, edit, or delete a saved connector

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Select, edit, or delete a saved connector`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `05-save-docked.md`. There is no keyboard text entry. Do not invent one.

## Required behavior

Add a `Connectors` row to the home list, above Close. Space opens the saved list, then a Back row. Q or Back returns to the home list.

Space on an entry opens four rows:

| Row | What it does |
|---|---|
| Select | Copy that entry into the `Home` section. Fly home and the `home` argument then use it. Stay in the menu. Echo the name. |
| Edit | The same tag editor the GPS edit uses. A and D change the tags. Saving rebuilds the name. Position, offset, and forward stay. |
| Delete | Ask Yes or No. Yes removes that entry and closes the gap in the numbering. |
| Back | Return to the list. |

Q from any of these returns one level. Delete No returns to the four rows.

An empty list shows only Back.

## Check

- Select on the second connector. The `Home` section matches that entry. The flight does not start.
- Edit changes the name through the tags. The position does not change.
- Delete Yes removes the entry. The later entries keep their data under the new numbers.
- Q from the list returns to the home list.
