# Drop the old dock-tag memory

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `24/05 Drop the old dock-tag memory`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `24/05` prefix stays.

Run this after `04-clear-command.md`.

## What is wrong

`Dock Trigger Tag` and `Landing Pad Tag` are stored a second time under `Restore`. Nothing reads those copies, and nothing strips an old tag off a block when the player renames one. The script is not published, so that compatibility is unused weight. `ReadMoved` also accepts the same keys from the old `Names & Tags` section.

## Required behavior

Delete `dockTriggerRestore`, `landingPadRestore`, both setters, and both `Restore` keys. Do not write them back.

Read the dock group, the trigger group, the landing-pad group, the trigger tag, and the pad tag from their own sections only. A missing key uses the code default. Do not look in `Names & Tags` for them. Delete `ReadMoved` if nothing else calls it.

Changing a tag does not hunt for the old text. The player retags the blocks.

Keep the flight-systems value in `Restore`. A static grid still turns flight off and still puts that value back when the grid is a ship again. Dock Mode stays as it is.

## Check

- The obfuscated script is under 100,000 characters.
- Recompile. `Restore` has no `Dock Trigger Tag` and no `Landing Pad Tag`. The flight-systems key is still there on a static grid.
- Dock Mode still toggles. The Dock blocks page still lists the trigger and the landing pad.
- A trigger tag that exists only under `Names & Tags` is ignored. The script uses its default.
