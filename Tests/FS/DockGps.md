# FS dock GPS: save the station connector as a GPS point

Feature: when Flight Systems is docked, the connector it is docked to is saved as a GPS point in the PB's Custom Data.

Spec format and the check lines are described in `BlueprintOrganizer/TESTING.md` (section 6). Code read on branch `size-cleanup-dock-gps` (commit 41af58e, feature commit eb4833b "Save docked static connector as GPS").

## What the code does (confirmed in the source)

- `Program.cs`, `SaveDockGps()` is called inside `if (tickCount % 50 == 1)`. FS runs at `Update1`, so about once per second.
- It looks at every connector of the grid that is `Connected` with an `OtherConnector`; the last one found is the dock. Its `EntityId` is compared with `gpsDockId`. Nothing happens unless that id changed, so a dock is looked at once per connection (and once after a script restart while already docked, because `gpsDockId` starts at 0). Undocking sets the id to 0, so the next dock is looked at again.
- It stops unless `other.CubeGrid.IsStatic` (a station). A ship, even docked, never saves.
- Name: the other connector's `CustomName` with the first "connector" removed (case-insensitive), then trimmed. If the result is empty or its first character is not a letter, the name is the other connector's grid `CustomName`. Then every `:` becomes a space (`Replace(':', ' ')`). Only the first "connector" is removed and inner spaces are not collapsed.
- `IniContext.AddGps(position, name)` rounds x, y, z to 0.1 m. It does nothing when `gps.HasName(name)` (exact, case-sensitive) or `gps.Near(...)` (another point closer than 1 m, tested with the exact and the rounded position). A skipped dock is not retried until the connection changes.
- Where the book lives: the PB's own Custom Data (`gc.Me.CustomData`), INI section `[GPS Library]`. Lines are `Count=<n>` and `<key>=GPS:<name>:<x>:<y>:<z>:#FF75C9F1:`, key 1, 2, 3... (`GpsStore.AddPoint`). Nothing is written to Storage. The section is created on the first saved point.
- `[GPS Library]` is in FS's manifest `customData`, so `setest push FS --clear-customdata` removes it. The GPS Manager may take ownership of this section later.

## Blueprints (create once, in a creative test world; save as these names)

- `TEST-FS-DockShip`: large-grid ship, one connector facing forward (name it `Ship Connector`), a cockpit, a PB named `PB [FS]`. Nothing else is needed.
- `TEST-FS-DockStation`: large-grid station saved as a station (static) with two connectors well apart (at least 10 m), named `Pad A Connector` and `Pad B Connector`, each with room to dock the ship. Grid name `Test Station`.
- `TEST-FS-DockTarget`: large-grid ship (not a station) with one connector named `Target Connector` and no PB. Used to dock to a non-static grid.

## Common setup (every test)

- Push the current build: `setest push FS --blueprint TEST-FS-DockShip --clear-customdata`. This leaves the PB without a `[GPS Library]` section. Check the stamp line has the commit you mean to test.
- Start a creative world with no other blocks. Paste `TEST-FS-DockShip` as a ship, and `TEST-FS-DockStation` as a station (paste it as saved; if it comes in as a ship, use Terminal > Info > Convert to Station). Keep them at least 50 m apart at the start.
- FS is running on `PB [FS]` (not stopped, no error on the PB). Every test begins with no `[GPS Library]` in the PB Custom Data unless the test says otherwise.
- "Dock" means: fly or use the ship's connector to lock with the named station connector, until the ship connector shows Connected in the terminal. "Wait" lines are real seconds. Wait 5 s after every dock (more than three 50-tick passes) before you look at anything.
- "Save the world" is the last step of every test.

---

## FS.DockGps.StaticSave
requires:
- none
setup:
- blueprint: TEST-FS-DockShip pushed with --clear-customdata, pasted as a ship
- blueprint: TEST-FS-DockStation pasted as a station, connectors still named `Pad A Connector` and `Pad B Connector`
- world: PB Custom Data has no [GPS Library] section
steps:
1. Check that the PB name shows [FS] and the station's grid is static (the terminal Info tab offers "Convert to Ship").
2. Dock the ship's connector to `Pad A Connector`.
3. Wait 5 seconds.
4. Open the PB's Custom Data in the terminal and look at the end of the text.
5. Save the world.
auto checks:
- block-name-contains tag="[FS]"
- customdata-has section="GPS Library"
- gps-exists name="Pad A"
- gps-count name="Pad A" eq=1
- gps-total eq=1
- gps-at-block name="Pad A" block="Pad A Connector" within=0.2
- gps-absent name="Pad A Connector"
manual checks:
- Does the PB Custom Data end with a [GPS Library] section that has Count=1 and one line starting with 1=GPS:Pad A: ?
- Is the rest of the PB Custom Data (the other FS sections) still there and unchanged?
- Does the FS GPS library (if the FS menu shows it) list "Pad A"?

## FS.DockGps.NameStripsConnector
requires:
- FS.DockGps.StaticSave
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata) and TEST-FS-DockStation, as in the common setup
- world: no [GPS Library] in the PB. In the terminal rename `Pad A Connector` to `Hangar Bay 2 CONNECTOR` and `Pad B Connector` to `connector Alpha Dock`
steps:
1. Dock to `Hangar Bay 2 CONNECTOR`. Wait 5 seconds.
2. Undock and fly to `connector Alpha Dock`. Dock. Wait 5 seconds.
3. Save the world.
auto checks:
- gps-exists name="Hangar Bay 2"
- gps-exists name="Alpha Dock"
- gps-absent name="Hangar Bay 2 CONNECTOR"
- gps-absent name="connector Alpha Dock"
- gps-absent name=" Alpha Dock"
- gps-total eq=2
- gps-at-block name="Hangar Bay 2" block="Hangar Bay 2 CONNECTOR" within=0.2
- gps-at-block name="Alpha Dock" block="connector Alpha Dock" within=0.2
manual checks:
- Does neither new name contain the word "connector" in any letter case?
- Do both names have no space at the start or the end?

## FS.DockGps.GridNameFallback
requires:
- FS.DockGps.StaticSave
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata) and TEST-FS-DockStation, as in the common setup
- world: no [GPS Library] in the PB. Rename the station grid to `Orbital Depot` (Terminal > Info > name, or the grid name box). Rename `Pad A Connector` to `Connector` (nothing left after removing the word) and `Pad B Connector` to `7 Connector` (left with `7`, which does not start with a letter)
steps:
1. Dock to the connector named `Connector`. Wait 5 seconds.
2. Undock.
3. Rename the station grid to `Outer Depot`. (A second fallback with the same grid name would be skipped as a duplicate name, so the grid name must differ.)
4. Dock to `7 Connector`. Wait 5 seconds.
5. Save the world.
auto checks:
- gps-exists name="Orbital Depot"
- gps-exists name="Outer Depot"
- gps-absent name="Connector"
- gps-absent name="7"
- gps-total eq=2
- gps-at-block name="Orbital Depot" block="Connector" within=0.2
- gps-at-block name="Outer Depot" block="7 Connector" within=0.2
manual checks:
- Did the first dock create a point named after the station grid, not an empty name?
- Did the second dock create a point named after the (new) grid name and not "7"?

## FS.DockGps.ColonReplaced
requires:
- FS.DockGps.StaticSave
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata) and TEST-FS-DockStation, as in the common setup
- world: no [GPS Library] in the PB. Rename `Pad A Connector` to `Bay: North Connector`. Rename `Pad B Connector` to `Connector` and the station grid to `Dock:7`
steps:
1. Dock to `Bay: North Connector`. Wait 5 seconds.
2. Undock and dock to the connector named `Connector` (grid name `Dock:7`). Wait 5 seconds.
3. Save the world.
auto checks:
- gps-exists name="Bay  North"
- gps-exists name="Dock 7"
- gps-absent name="Bay: North"
- gps-absent name="Dock:7"
- gps-total eq=2
manual checks:
- Does the first name show two spaces between Bay and North (the colon became a space, the space after it stayed)?
- Does the PB Custom Data list both points as lines of the form N=GPS:name:x:y:z:#FF75C9F1: with no extra colon inside the name?

## FS.DockGps.SkipShip
requires:
- FS.DockGps.StaticSave
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata), TEST-FS-DockStation and TEST-FS-DockTarget
- world: no [GPS Library] in the PB. Paste `TEST-FS-DockTarget` as a ship (it must stay a ship: the Info tab offers "Convert to Station")
steps:
1. Dock to `Target Connector` on the target ship. Wait 5 seconds.
2. Open the PB Custom Data. There must be no [GPS Library] section yet.
3. Undock. Dock to `Pad A Connector` on the station. Wait 5 seconds.
4. Save the world.
auto checks:
- gps-absent name="Target Connector"
- gps-absent name="Pad A Connector"
- gps-exists name="Pad A"
- gps-total eq=1
manual checks:
- After step 1, was there no [GPS Library] section in the PB Custom Data (before docking to the station)?
- Was the ship able to dock to a non-static grid at all (Connected shown)? If not the test did not run.
notes:
- The runner only sees the final save, so the manual check on step 2 is what proves "no point right after the ship dock". The auto checks prove that the target ship never produced a point and that FS was alive (it saved the station).

## FS.DockGps.SkipDuplicateName
requires:
- FS.DockGps.StaticSave
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata) and TEST-FS-DockStation, as in the common setup
- world: PB Custom Data holds a point called "Pad A" that is far from the station. Paste these three lines at the end of the PB Custom Data, keeping the line breaks, then wait 10 seconds:
    [GPS Library]
    Count=1
    1=GPS:Pad A:100000.0:100000.0:100000.0:#FF75C9F1:
steps:
1. Check the PB Custom Data still has the pasted [GPS Library] section.
2. Dock to `Pad A Connector` (the name that becomes "Pad A"). Wait 5 seconds.
3. Save the world.
auto checks:
- gps-count name="Pad A" eq=1
- gps-total eq=1
- gps-at name="Pad A" x=100000.0 y=100000.0 z=100000.0 within=0.1
manual checks:
- Is there still exactly one point named "Pad A" and is its position still 100000.0 (not moved to the station)?
- Did Count= stay at 1?
notes:
- The name check is exact and case-sensitive (`GpsStore.HasName` uses ==). A seeded "pad a" would not block by name; it would be added unless a point is within 1 m.

## FS.DockGps.SkipNearPoint
requires:
- FS.DockGps.StaticSave
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata) and TEST-FS-DockStation, as in the common setup
- world: no [GPS Library] in the PB
steps:
1. Dock to `Pad A Connector`. Wait 5 seconds. The PB Custom Data now has the point "Pad A".
2. Undock.
3. In the PB Custom Data, change only the name of that point: `1=GPS:Pad A:...` becomes `1=GPS:Old Pad:...`. Leave the numbers as they are. Wait 10 seconds so FS reloads it.
4. Dock to `Pad A Connector` again. Wait 5 seconds.
5. Save the world.
auto checks:
- gps-exists name="Old Pad"
- gps-absent name="Pad A"
- gps-total eq=1
- gps-at-block name="Old Pad" block="Pad A Connector" within=0.2
manual checks:
- Is the PB Custom Data [GPS Library] still Count=1 with only the "Old Pad" line?
notes:
- "Pad A" is not in the book any more, so the name rule does not stop the save. Only the 1 m rule does.

## FS.DockGps.Station
requires:
- FS.DockGps.StaticSave
- FS.DockGps.NameStripsConnector
- FS.DockGps.GridNameFallback
- FS.DockGps.ColonReplaced
- FS.DockGps.SkipShip
- FS.DockGps.SkipDuplicateName
- FS.DockGps.SkipNearPoint
setup:
- blueprint: TEST-FS-DockShip (pushed with --clear-customdata) and TEST-FS-DockStation, connectors named `Pad A Connector` and `Pad B Connector`
- world: no [GPS Library] in the PB. Real station use: station in place, the ship flying to it as in normal play
steps:
1. Fly the ship to the station and dock at `Pad A Connector`. Wait 5 seconds.
2. Undock, move away, dock at `Pad A Connector` again. Wait 5 seconds.
3. Undock, dock at `Pad B Connector`. Wait 5 seconds.
4. Undock, dock at `Pad A Connector` again. Wait 5 seconds.
5. While docked at Pad A, save the world and reload it. Wait 10 seconds after loading (FS restarts and `gpsDockId` is 0 again).
6. Undock, dock at `Pad B Connector`. Wait 5 seconds.
7. Save the world.
auto checks:
- gps-exists name="Pad A"
- gps-exists name="Pad B"
- gps-count name="Pad A" eq=1
- gps-count name="Pad B" eq=1
- gps-total eq=2
- gps-at-block name="Pad A" block="Pad A Connector" within=0.2
- gps-at-block name="Pad B" block="Pad B Connector" within=0.2
manual checks:
- After the reload while docked, was there still one point per pad (no duplicate after the script restarted)?
- Select "Pad A" as an FS destination, if the FS menu offers it: does the marker sit on the Pad A connector?
- Does the rest of the PB Custom Data (FS sections) look the same as before the test?
