# Connect the trigger connectors on landing

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/09 Connect the trigger connectors on landing`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/09` prefix stays.

Run this after `08-leave-the-seat.md`.

## What is wrong

Landing locks every gear and never tells a connector to connect.

## Required behavior

Keep locking every gear as it does now. On that same landing step, connect only the connectors that carry the dock-trigger mark. Do not connect the other connectors. Do not call the dock command from landing.

Dock Mode still comes from the check that already watches those blocks. If a marked gear locks or a marked connector connects, that existing check may enter Dock Mode. Landing itself does not force it.

## Check

- Land with a dock-trigger connector in range. It connects. An unmarked connector on the same ship does not.
- A marked gear that locks on that landing can still enter Dock Mode through the existing check. A landing with no marked block stays out of Dock Mode.
