# Tag one home connector

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `20/01 Tag one home connector`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `20/01` prefix stays.

Do not copy the dock connector list. Do not fly anywhere. Do not call `Connect`. Do not turn dock mode on.

## What is wrong

A ship can have more than one connector. Fly to GPS aims the remote. Nothing records which connector should be the one that arrives.

## Required behavior

Add one single-select choice on the dock connector list that already exists. Choosing a connector writes one home tag on it and removes that tag from the other connectors. Choosing it again clears the tag. The script does not add or remove a block from a terminal group.

The trigger tag and the pad tag are unchanged. A connector can carry the home tag and one of those.

Create GPS here, while a home connector is tagged, stores that connector's position. Whole meters, in the existing GPS block. The line is a normal GPS line. No offset and no direction are stored. A pasted line is left as the player wrote it. With no home tag, Create GPS here stays as it is.

## Check

- The obfuscated script is under 100,000 characters.
- Pick a connector. It has the home tag. The other connectors do not.
- Pick it again. The tag is gone.
- Create GPS here with that tag on. The new line is the connector's position, in whole meters.
- Create GPS here with no home tag. The line is still the remote's position.
