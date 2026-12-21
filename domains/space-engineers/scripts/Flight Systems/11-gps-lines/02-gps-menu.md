# GPS menu is fly, delete, or create

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `11/02 GPS menu is fly, delete, or create`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `11/02` prefix stays.

Run this after `01-gps-block.md`. There is no edit page.

## Required behavior

The GPS list shows the saved names, then `Create here`, then Back. Space on a name opens Fly, Delete, and Back. There is no Edit row and no type or tag page.

Fly starts Fly to GPS at that position, as it does now.

Delete removes that one line from the marker block. The other lines stay as the player typed them, including names and spacing.

`Create here` appends one line. The position is the cockpit, rounded to the nearest meter. The name is `Mark`, then `Mark 2`, and so on. The color is `#FF75C9F1`. Do not add a second line within 1 m of an existing point. The player renames it in custom data.

## Check

- Space on a point offers Fly, Delete, and Back. Edit is not there.
- Create here adds `GPS:Mark:x:y:z:#FF75C9F1:` with whole-meter numbers. Create here again does not add another point until the ship moves.
- Delete removes only the chosen line. A name the player edited in custom data is still there on the other lines.
- Fly still goes to the point.
