# Descend to a grid the same as voxel

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `16/01 Descend to a grid the same as voxel`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `16/01` prefix stays.

This replaces the hold added by `14/01`. Keep the downward cast. Do not add a camera, a tag, or an echo.

## What is wrong

When the downward cast hits a grid, Land and suicide burn set vertical speed to 0 and never reach the lock step. The ship hovers. A voxel descent does not do that.

## Required behavior

A foreign grid that is closer than the planet altitude is the altitude. Voxel and planet altitude are not used while that hit is valid. Until a scan returns, keep the planet altitude, as now.

Land and suicide burn then run the same descent they use for voxel, with that altitude. Delete the branch that holds vertical speed at 0 and returns before the lock step. Do not add a horizontal steer. A grid does not cause a hover, and it does not abort the descent.

No downward camera keeps today's voxel landing.

## Check

- The obfuscated script is under 100,000 characters.
- Land over open ground still reaches the ground and locks the gears.
- Land toward a platform uses the distance to the platform and continues into the lock step. It does not sit at zero vertical speed.
- Suicide burn toward a platform does the same. It does not hover and it does not hand off early.
