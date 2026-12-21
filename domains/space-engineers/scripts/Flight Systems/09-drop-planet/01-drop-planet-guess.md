# Drop the planet guess

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `09/01 Drop the planet guess`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `09/01` prefix stays.

## What is wrong

`DetectPlanet` names a planet from its radius. That guess is wrong often enough that it is not worth keeping. LCD 1 prints the guess.

The guess also picks a gravity-well multiplier in `GetGravityRadius`. That choice decides whether Fly to GPS uses Orbit or Cruise. Do not delete that decision.

## Required behavior

Delete `PlanetType`, `DetectPlanet`, and `EnumLabels.PlanetKind`. Delete the `Planet:` line from LCD 1.

Keep the measured radius: distance from the planet center to the ship, minus sea level. `GetGravityRadius` returns that radius times `1.32` for every planet. No switch. Do not remove the planet center, sea level, or the arc-distance helpers. Those are not the guess.

Fly to GPS still goes to Orbit when the target is outside that radius and within 40 degrees of the far side. Otherwise it still goes to Cruise. A ship type of Interplanetary is unchanged.

## Check

- LCD 1 no longer shows a planet name or a radius.
- A GPS on the far side of a planet, outside the gravity well, still uses the orbit path.
- A GPS on the ground ahead still uses cruise.
