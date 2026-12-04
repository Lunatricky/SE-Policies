# Start the home flight

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Start the home flight`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `01-save-home.md`. Do not change the descent. Do not call `Connect`. Do not turn dock mode on.

## Required behavior

Add argument `home` and a Flight row `Fly home` after `Fly to GPS`. Include that row in the closed-list highlight and in the row chosen when Flight opens. It highlights only while this command is running.

If `Home` has no position, do not start. Echo `No home`.

If the saved position is not on a planet, do not start. Echo `Home is in space`.

Otherwise start the existing GPS state machine. The target is the saved connector position plus the saved offset. Set a flag on the command so this run is a home approach.

On a home approach, the arrival check uses a standoff of 0 plus `StopZDist`. Do not write the menu value `Distance to GPS`. A normal Fly to GPS still uses that value. The same standoff applies to the cruise arrival and the orbit arrival.

Reaching the arrival distance on a home approach must not start Land yet. Stop the forward thrust and stay in the GPS command. The next file owns the descent.

## Check

- `home` with no saved point does nothing and Echo says `No home`.
- A home point in space does nothing and Echo says `Home is in space`.
- A home point on a planet starts the GPS flight toward the cockpit target, not toward the raw connector.
- The menu `Distance to GPS` is unchanged after the flight starts.
- Fly home highlights while it is running. Fly to GPS does not.
