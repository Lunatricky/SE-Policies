# Land on the home connector height

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Land on the home connector height`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `02-start-home.md`. Do not call `Connect`. Do not turn dock mode on. A normal Land and a normal Fly to GPS still use the voxel surface and the menu distance.

## Required behavior

When a home approach reaches its arrival distance, descend. Do not hand off to the normal Land command.

The height target is the saved connector position along gravity, not `TryGetPlanetElevation` surface. Time-to-impact uses the height above that point.

During the descent, hold the ship over the cockpit target. Do not drop straight down from wherever the cruise stopped. Match the saved forward, projected onto the gravity plane. Gravity up stays what the normal land uses. Do not change the pitch logic.

When the ship is stopped at that height, over the point, and facing the saved forward, the descent is finished. Hold there. Thrusters and dampeners stay on.

## Check

- A home approach stops using the connector height. It does not continue down to the voxel.
- The ship is over the cockpit target when it stops, not a braking-length short of it and off to one side.
- The nose matches the saved forward.
- A normal Land still descends to the voxel surface.
