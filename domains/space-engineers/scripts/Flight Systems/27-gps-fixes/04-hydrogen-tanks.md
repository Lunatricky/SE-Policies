# Count each hydrogen tank once

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/04 Count each hydrogen tank once`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/04` prefix stays.

Run this after `03-dock-rows.md`.

## What is wrong

`ReloadH2Tanks` fills `Tanks` from scratch, then adds hydrogen tanks into `H2Tanks` without clearing `H2Tanks`. Every reload stacks the same tanks, so the hydrogen readout grows.

## Required behavior

Clear `H2Tanks` before filling it. After a reload, each hydrogen tank is in the list once. Batteries and the other tank list stay as they are.

## Check

- Recompile twice on a ship with hydrogen tanks. The H2 percent and time do not double.
