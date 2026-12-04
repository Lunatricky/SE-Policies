# Raise the landing zero

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/06 Raise the landing zero`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/06` prefix stays.

Run this after `05-key-release.md`. Do not remove Suicide burn in this file. It still lands, and it uses this same zero until the next file deletes it.

## What is wrong

Land treats the remote's altitude as the ground. On a slope or a grid the gear meets the surface while the remote still reads several metres, so the ship is still at about 5 m/s or more.

## Required behavior

The remote stays the only altitude source. A connector and a gear cannot report elevation.

While a descent runs, keep one number: the distance along gravity from the remote down to the block that will touch first. A connector tagged `[FS_home]` wins. Otherwise use the lowest gear. With neither, the number is zero. Recompute it while the descent runs. Do not write it to custom data or onto a GPS line.

The ship is at the surface when the remote's altitude equals that number. From there, command 2 m/s. Start that command early enough to already be at 2 m/s when the block arrives. The early distance is how far the current descent speed needs, at the current net accel, to fall to 2 m/s. It is never less than a quarter of the ship height. Do not add corner rays.

A home arrival that connects still connects. This changes the zero it descends to, not the decision to connect.

## Check

- The obfuscated script is under 100,000 characters.
- Land over open ground still reaches the ground and locks the gears, near 2 m/s for the last part.
- Land toward a sloped platform or a grid does not meet it at 5 m/s. The gear or the tagged connector is what arrives, not the remote.
- A weak ship starts the 2 m/s command higher than a strong one. The early distance is never under a quarter of the ship height.
- Nothing about this distance is written into custom data.
