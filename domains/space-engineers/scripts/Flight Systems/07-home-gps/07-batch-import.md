# Import GPS lines for connectors and for Fly to GPS

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Import GPS lines for connectors and for Fly to GPS`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `06-connector-menu.md`. One parser serves both lists. Do not scan the whole custom data for `GPS:` lines. `GpsStore.LoadPasted` does that today. Move it off that path so a GPS string stored on a waypoint is not imported again.

## Required behavior

Read an `Import` section in the programmable block custom data when the ini is parsed. Each value that contains `GPS:` is one entry. Use the existing GPS parser for the name and the position.

A line that contains `#connector` is a connector. Any other line is a Fly to GPS waypoint.

Skip a position that is already in the list it belongs to, within 1 m. Add the rest.

A connector imported this way stores the GPS position as the other connector's position. The offset is zero and the forward is up until a real docking refreshes that entry. The planet flag uses the same planet test Fly to GPS already uses. The name is the GPS name.

A waypoint imported this way is a normal GPS entry. It shows in the Fly to GPS list.

Leave the `Import` lines in custom data. Importing must not delete them, and running it again must not duplicate the entries.

## Check

- An `Import` line `GPS:Pad:1:2:3:#connector` creates one connector named Pad. Parsing again does not create a second.
- An `Import` line `GPS:Ore:4:5:6:` creates one Fly to GPS waypoint named Ore and does not create a connector.
- A `GPS:` string inside a saved waypoint section does not create another waypoint.
