# Aim at the GPS before thrusting in space

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/05 Aim at the GPS before thrusting in space`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/05` prefix stays.

Run this after `04-hydrogen-tanks.md`.

## What is wrong

In zero gravity, Fly to GPS calls the aim and the cruise thrust on the same tick. The ship thrusts while the nose is still turning toward the GPS.

## Required behavior

While gravity is 0, do not run cruise thrust until the nose is lined up with the GPS. The aim already uses `VectorAlignedOverride`. Use its result. Thrust starts on the tick that reports lined up, and not before.

In gravity, keep the planet steps as they are. Do not wait on this aim before the horizon alignment.

## Check

- From space, start Fly to GPS with the nose pointing away from it. The ship turns first. Forward thrust starts only once it is facing the GPS.
- The same flight in gravity still aligns to gravity, then aims, then cruises.
