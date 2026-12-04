# Project the thrust that is coming

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `22/02 Project the thrust that is coming`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `22/02` prefix stays.

Run this after `01-match-descent.md`. Do not add a planet name. Do not change the home-connector hold.

## What is wrong

The speed from `01` uses the thrust the ship has now. On a world where the air thickens only near the ground, that number is still the thin-air value when the burn has to be chosen, so the ship brakes too early. The orbit abort in `SuicideBurn` and `AutoLand` uses that same thin-air decel, so a mixed ship is sent to orbit before the thick air arrives. An atmo ship already skips that abort.

## Required behavior

Remember the last altitude and the last upward net decel. When the altitude has fallen and the decel has risen, project that rise down to the ground. Suicide burn may add half of the projected rise to the current decel, and no more. If the altitude rose, or the decel fell, the projection is the current decel.

Land's speed target stays on the current decel from `01`.

Both orbit aborts use this projected decel. Keep the existing margins, `0.5` for suicide burn and `0.25` for land. An atmo ship still skips the abort.

## Check

- The obfuscated script is under 100,000 characters.
- Start a suicide burn high, where atmo thrust is weak and rising as the ship descends. It does not stop in the thin air, and it does not free-fall through the thick air.
- Land at the same place still slows earlier than suicide burn.
- A mixed ship is not sent to orbit while the projected decel is still above the existing margin.
- A home approach is unchanged.
