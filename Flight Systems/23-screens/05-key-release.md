# Release the cockpit after the keys

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/05 Release the cockpit after the keys`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/05` prefix stays.

Run this after `04-dock-points.md`.

## What is wrong

The unsafe-dock warning returns the player's cockpit as soon as Space confirms or cancels. Space is still down, so the ship climbs. The menu already waits, but only for Space and C.

## Required behavior

Leaving any screen that reads cockpit keys keeps the player's cockpit off the main seat until every control key that was down has been released. Then return the seat, the same way the menu does today. Do not return it on the press that closes the screen.

The unsafe-dock warning uses that wait for confirm and for cancel. Extend the menu's existing wait from Space and C to every key that was down. A single cockpit still does not take the menu keys, as it does now.

## Check

- The obfuscated script is under 100,000 characters.
- With two cockpits, open the unsafe-dock warning and hold Space on confirm. The ship does not climb. It can climb only after Space is released.
- Hold Space on cancel. Same result.
- Hold C to leave the menu. Thrust starts only after C is released.
- A ship with one cockpit does not use the warning's Space row, as it does now.
