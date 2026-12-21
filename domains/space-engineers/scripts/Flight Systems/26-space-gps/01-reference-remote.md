# Use the tagged remote

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `26/01 Use the tagged remote`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `26/01` prefix stays.

## What is wrong

The reference tag is lowercased and the remote's name is not. `[FS_reference]` does not match a block named with `[FS_reference]`. The script then takes the first remote the terminal returns. A ship with a forward remote and a rear parking remote flies backward when the rear one comes first. The tag in the remote's custom data is not a match. The name is.

## Required behavior

The reference remote is the one whose name contains the reference tag, compared without caring about case. Do not change the tag text before comparing it. If several names contain it, use the first of those. If none contain it, keep the old fallback: the first remote. Do not add a menu page.

Thrusters, gyros, and the flight direction follow that remote. The rear remote is not used while the forward one carries the tag.

## Check

- Name the forward remote with the reference tag and leave the rear one untagged. Recompile. The ship flies the way the forward remote faces.
- Change the tag's letters to the other case. It still selects the forward remote.
- Remove the tag from every remote. The script still picks a remote and still flies.
