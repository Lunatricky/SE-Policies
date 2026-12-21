# Hold above a grid while landing

Do not run this file again. `16-grid-descent/01-same-descent.md` replaces the hold. The downward cast stays.

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `14/01 Hold above a grid while landing`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `14/01` prefix stays.

One ray downward. No search pattern and no creep. The downward camera uses the same tag as the forward camera. Do not echo.

## Required behavior

Land and suicide burn use the planet altitude only. A platform or another ship is invisible, so the ship flies into it.

During those two descents, cast from a second camera that uses the same ray tag. Pick the tagged camera whose facing is within `RaycastConeLimit` of gravity. Cast along that camera's forward. Do not pitch the forward camera down. A forward camera cannot see straight down, and a downward camera cannot see ahead.

Ignore a miss, a voxel, and the ship's own grid. A foreign grid that is closer than the planet altitude becomes the altitude the stop check already uses. The ship holds on that distance. It does not steer forward and it does not try to leave the platform.

The downward cast uses the same recharge gap as the forward terrain ray. Do not cast on a tick when that camera cannot scan. Until a scan returns, keep the planet altitude.

A GPS descent uses that same altitude. The grid under it is the ground it settles on.

No downward camera keeps today's landing. Do not add a second tag. Do not add an echo.

## Check

- The obfuscated script is under 100,000 characters.
- Land over open ground still reaches the ground and locks the gears.
- Land toward a platform holds above it and does not steer off it.
- With no downward camera, Land behaves as it does now, and the programmable block does not gain an echo.
