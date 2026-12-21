# Fly from space to a planet GPS

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `26/02 Fly from space to a planet GPS`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `26/02` prefix stays.

Run this after `01-reference-remote.md`.

## What is wrong

In space the ground altitude stays 0, because it is only measured while gravity is above 0. Fly to GPS treats that 0 as below the safe altitude and enters the climb, which waits for a gravity alignment that never comes. The space alignment also points along the ship's position minus the GPS, which is away from the point.

## Required behavior

While gravity is 0, fly in a straight line toward the GPS. The nose points along the GPS position minus the ship's position. Do not climb, do not align to gravity, and do not land.

When gravity becomes greater than 0, use the planet steps that already exist. A low altitude starts the climb only while there is gravity. A GPS in space still stops short of the point and does not land.

## Check

- The obfuscated script is under 100,000 characters.
- From space, start Fly to GPS on a planet. The ship points at the planet and keeps flying until it reaches gravity. It does not sit still aligning.
- Once in gravity, it follows the normal planet flight and can land when it arrives.
- A GPS in space still ends in space. It does not try to land.
