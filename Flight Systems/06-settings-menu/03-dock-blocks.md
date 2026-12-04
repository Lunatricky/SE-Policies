# Add a dock block menu

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Add a dock block menu`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `02-colors.md` and after `05-tag-sections`. Use the group names from `Groups` and the lines from `Script Tags`. Do not hardcode `[FS_pad]` or `[FS_trigger]`. Do not use `Dock Port` or `Mothership`.

## Required behavior

Add a Dock blocks row to the home list, above Close. Space opens a list of three rows, then Close:

- Dock trigger gears
- Dock trigger connectors
- Landing pad connectors

Space on one of those opens the blocks of that type on this construct. The row shows the block name. A block that has that screen's line, or that is in that screen's group, is marked. W and S move. Q or Close goes back one level, from a block list to the three rows, then to the home list.

The programmable block cannot add or remove a terminal group member. Do not invent that call. Space toggles the script's line in that block's custom data.

- Dock trigger gears and Dock trigger connectors toggle Dock Trigger Tag.
- Landing pad connectors toggle Landing Pad Tag.
- A connector that receives the pad line loses the trigger line. Pad wins.
- A connector that loses the pad line and is still in the Dock trigger group gets the trigger line back.

The 100-tick group sync must not undo this. It still writes the line onto a block that joined a group, and it still removes the line from a block that left a group. It must not remove a line from a block that was never in that group. A block that leaves the group loses the line even if this menu had also written it.

Ignored blocks are not in the list. This screen does not ask the player to type a group name.

## Check

- Space on a gear that is not in Dock trigger writes the trigger line. The next 100-tick pass leaves that line in place.
- Space on it again removes the line.
- Remove a gear from the Dock trigger group. The next 100-tick pass removes the trigger line.
- Space on a connector in the pad list writes the pad line and removes the trigger line.
- Q from a block list returns to the three rows. Q from there returns home.
