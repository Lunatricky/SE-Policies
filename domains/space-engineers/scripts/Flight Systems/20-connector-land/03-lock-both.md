# Lock the gear and the connector

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `20/03 Lock the gear and the connector`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `20/03` prefix stays.

Run this after `02-connector-arrives.md`.

## Required behavior

When the home approach is stopped on the GPS point, try both. Call the existing gear lock. Call `Connect` once on the tagged connector if it is `Connectable`. Do not call `Connect` every tick. Do not call it on a different connector.

A missing gear still allows the connector. A connector that is not `Connectable` still allows the gear. If neither locks, hold there. Thrusters and dampeners stay on.

Do not turn dock mode on. A normal Land and a normal Fly to GPS do not call `Connect`.

## Check

- The obfuscated script is under 100,000 characters.
- A home arrival with a gear and a connector in range locks the gear and connects. Dock mode stays off. The thrusters stay on.
- Remove the gear. The connector still connects.
- Stop out of connector range. The gear still locks, `Connect` is not called, and the ship holds.
- A normal Land does not connect anything.
