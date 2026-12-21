# Keep a GPS edit

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/01 Keep a GPS edit`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/01` prefix stays.

## What is wrong

Create here and Delete write the programmable block's custom data, then leave the in-memory ini on the old text. The next command or step change rebuilds custom data from that old copy. The new point disappears, or the deleted point comes back.

## Required behavior

At the start of `SaveCommand`, read the current custom data into `ini` when it parses. The snapshot used for the rewrite then includes the GPS library as it is on the block. A point added or removed since the last parse stays added or removed.

Do not rebuild from a stale copy. Do not change the GPS line format.

## Check

- Create here, then start Fly to GPS on that point without recompiling. The point is still in custom data after the flight starts.
- Delete a point, then change a flight step. The point stays deleted.
