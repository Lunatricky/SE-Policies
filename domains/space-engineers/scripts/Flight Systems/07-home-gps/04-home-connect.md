# Connect the home connector

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Connect the home connector`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `03-home-land.md`. Dock mode stays off. Do not disable thrusters. Space, IGC, and a moving station are not this stage.

## Required behavior

When the home descent has finished and a connector on this ship reports `Connectable`, call `Connect` once on that connector. Do not call it every tick.

If the status becomes `Connected`, stop trying. If it never becomes `Connectable`, stay holding. Echo `Not in range` once. Do not turn dock mode on.

A normal landing does not call `Connect`.

## Check

- After a home descent onto a station connector, that connector becomes `Connected` and dock mode stays off. The ship can still use its thrusters.
- A home descent that stops out of range holds and Echo says `Not in range`. Dock mode stays off.
- A normal Land does not connect anything.
