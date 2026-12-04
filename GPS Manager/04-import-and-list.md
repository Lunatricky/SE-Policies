# GPS Manager — import and list

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `28/04 Import and list`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `28/04` prefix stays.

Run this after `03-name-from-menu.md`.

## What is wrong

There is no way to bring in a GPS line from chat or from another ship except by hand-editing Storage. The list does not show distance, so the player cannot tell which point is nearest without flying.

## Required behavior

**Import**

- Argument `gps import` (or a menu row “Import from argument”) reads the remainder of the argument as one or more vanilla GPS lines.
- Add every valid line. Skip a line that fails to parse or that is within 1 m of an existing point.
- Names that do not match the allowed pattern are still stored; they appear as Custom in the rename wizard.
- Echo how many were added and how many were skipped.

**List**

- The GPS list shows the name and, when the ship has a position, the distance in km (one decimal) or m if under 1 km.
- Sort by name by default. A menu toggle (or A/D on the header) switches to sort by distance.
- Create here and Import stay at the bottom of the list.

Do not scan Custom Data for `GPS:` lines. Import only from the explicit argument or the menu action.

## Check

- `gps import GPS:Base EarthLike:1:2:3:#FF75C9F1:` adds the point. A second identical position is skipped.
- The list shows distance. Switching sort reorders the names.
- A pasted line with a free-form name still loads and can be renamed through the wizard.
- Fly, Delete, and Rename still work after an import.
