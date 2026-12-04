# Save each connector you dock to

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Save each connector you dock to`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `04-home-connect.md`. Do not start a flight. Do not turn dock mode on. Space and IGC are not this stage. The single `Home` section from `01-save-home.md` stays the target Fly home uses.

## Required behavior

When a connector on this ship becomes `Connected`, add that place to a list. Save the same facts as `Home`: the other connector's position, the cockpit offset, the cockpit forward, and whether the ship is on a planet. The name is the other grid's name.

Store the list in the programmable block custom data, in sections `Connectors.1`, `Connectors.2`, and so on, with a count. This list is not the GPS list and it is not the `Home` section.

If a saved position is within 1 m of the other connector, refresh that entry's offset, forward, name, and planet flag. Do not add a second copy.

Connecting does not change which entry Fly home uses. Undocking still updates `Home` as `01-save-home.md` already does.

## Check

- Connect to a station. A new `Connectors.1` entry has that connector's position and the other grid's name.
- Connect to it again. There is still one entry, and the offset matches this docking.
- Connect to a second station. `Connectors.2` appears. `Connectors.1` is unchanged.
- The `Home` section is not replaced by the connect.
