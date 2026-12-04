# Trigger list is the group plus the menu tags

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `17/01 Trigger list is the group plus the menu tags`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `17/01` prefix stays.

The script cannot add or remove a block from a terminal group. Do not try.

## What is wrong

The menu writes the trigger tag, and the group sync writes it too. Each one puts back what the other removed. The menu also shows blocks that are already in the group, so the player can toggle a block the script cannot take out of the group.

## Required behavior

A trigger block is a block in the Dock trigger group, or a block that is not in that group and has the trigger tag. Same for the landing-pad group and the pad tag. A block in both groups stays on the pad list only.

The menu list hides every block that is in the matching group. The menu only writes or removes the tag on a block that is not in the group. It never changes group membership.

Stop the sync that stamps the group onto the tags and the sync that strips a tag because the block is not in the group. A group block is a trigger with or without the tag. Removing it from the group drops it, unless the menu tag is still there.

Dock mode from a gear uses this list. A locked gear counts only when it is on the list. A gear that is only in the terminal group is on the list. A gear that only has the menu tag is on the list. A locked gear with neither is not.

## Check

- The obfuscated script is under 100,000 characters.
- A gear in the Dock trigger group is not on the menu list. Locking it enters dock mode while the toggle is already on.
- A gear that is not in the group can be tagged from the menu. Locking that gear enters dock mode. Removing the tag and locking it does not.
- Take a tagged gear out of the group. Recompile. The tag is still there, and the group sync has not removed it.
