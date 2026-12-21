# Land from orbit the same way cruise does

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/10 Land from orbit the same way cruise does`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/10` prefix stays.

Run this after `09-connect-on-land.md`.

## What is wrong

Reaching the GPS during the orbit step aborts and returns. It never starts Land. The cruise step already does.

## Required behavior

Use the same arrival as cruise. In gravity, start Land and clear the GPS flight flag. In space, stop short and do not land. Do not only soft-abort.

## Check

- The obfuscated script is under 100,000 characters.
- Fly to a planet GPS that passes through the orbit step. On arrival in gravity the ship starts Land.
- Arrive at a GPS in space during that step. The ship stops and does not try to land.
