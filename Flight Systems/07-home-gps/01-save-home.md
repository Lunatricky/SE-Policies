# Remember the connector when undocking

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Remember the connector when undocking`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

This is planet home, stage 1. Do not fly anywhere. Do not call `Connect`. Do not turn dock mode on. Space, IGC, and a moving station are not this stage.

## Required behavior

When a connector on this ship changes from `Connected` to not connected, save one home. Replace the previous home. Save only if the ship is stopped. A disconnect while moving must not move the point.

Save these, in the programmable block custom data, in a section named `Home`:

- The other connector's world position. Not the cockpit.
- The offset from the cockpit position to this ship's connector position at that moment.
- The cockpit forward.
- Whether that position is on a planet. Use gravity at the ship. A disconnect in space still saves, and the later command will refuse it.

Do not add a GPS entry. Do not change `Distance to GPS`. A gear unlock with no connector does not save a home.

The controller target used later is the other connector's position plus that offset, so this ship's connector returns to the same place.

## Check

- Disconnect a stopped ship. The `Home` section has the other connector's position, the offset, and the forward.
- Disconnect while the ship is moving. The saved position does not change.
- Unlock a landing gear with no connector. The `Home` section does not appear.
