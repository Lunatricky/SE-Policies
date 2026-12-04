# Fly the home connector to the GPS

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `20/02 Fly the home connector to the GPS`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `20/02` prefix stays.

Run this after `01-home-connector.md`. Do not call `Connect`. Do not lock a gear. Do not turn dock mode on.

## Required behavior

Fly to GPS with no home tag is unchanged. It still aims the remote and still uses `Distance to GPS`.

When a home connector is tagged and the selected GPS exists, that same flight runs, and the tagged connector is what must arrive. Each tick the target is moved so the connector, not the remote, reaches the GPS point. Do not write `Distance to GPS`. The arrival standoff is 0.

The existing aim helper points the connector at the point. Do not save a direction.

The descent stops on the GPS height, not the voxel. A normal Fly to GPS still uses the voxel.

## Check

- The obfuscated script is under 100,000 characters.
- Fly to GPS with no home tag still stops at `Distance to GPS` and still aims the remote. That menu value is unchanged.
- With a home tag, the connector reaches the GPS point, not the remote. The stop is at the point's height.
- The ship does not need a saved heading to arrive.
