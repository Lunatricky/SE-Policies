# Hold the seat until every pressed key is up

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/06 Hold the seat until every pressed key is up`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/06` prefix stays.

Run this after `05-aim-before-thrust.md`.

## What is wrong

Closing the menu remembers only the key that closed it. W or Space can still be down when C is released. The seat then gets the ship back and those keys move it.

## Required behavior

When the menu closes, remember every control key that is down: W, A, S, D, Q, E, C, and Space. The spare cockpit stays main until all of those are up. Then clear the main flag and give the occupied seat its thrusters back.

A key that was not down at the close does not extend the hold. The dock warning uses the same rule when it returns the seat.

## Check

- Hold W and press C to leave the menu. The ship does not move forward. Release W. The seat has the ship again.
- Press only C, then release it. The seat returns as soon as C is up.
