# Leave the seat and release the ship

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/08 Leave the seat and release the ship`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/08` prefix stays.

Run this after `07-close-row.md`.

## What is wrong

Opening the menu with nobody in a cockpit calls the seat hold on a null controller and throws. Standing up does not leave the menu, and the spare cockpit can stay main, so the ship is not free for the next person.

## Required behavior

This is the wanted behavior. If the player leaves the cockpit while the menu is open, close the menu and clear the main flag on every cockpit and remote. Any cockpit can then fly the ship.

If nobody is in a cockpit, do not call the seat hold and do not throw. The menu argument does not open the lock with an empty seat. A menu that was already open closes on the tick the seat becomes empty.

Do not change the lock while someone is sitting. The spare cockpit still becomes main for menu keys, and it is still cleared by the key hold when they close the menu from the seat.

## Check

- Sit, open the menu, and stand up. The menu closes. No cockpit and no remote is main. Sit in the other cockpit and the ship flies.
- Run the menu argument with every seat empty. The script does not throw.
