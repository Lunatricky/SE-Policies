# Grid Systems — Flight Systems logic reference

Behavior reference for the Flight Systems copy in Grid Systems. Describes the imported code, not plans.

- Repo: Lunatricky/SE-script-GridSystems, branch refactor/consolidate-system-scripts
- Copied from Lunatricky/FlightSystems branch size-cleanup-dock-gps, commit f146108
- Grid Systems commit that added it: 6d15155
- Original repo left unchanged
- Shared/: compiles `Shared/SeatHold.cs` (menu seat hold shared with AMSM and TargetControl). No other Shared file.

## Layout
- Program.cs: fields, constructor, Main. Main lowercases the argument and dispatches commands.
- Domain/: grid scan, Custom Data / ini, GPS store, surface snapshots, physics, player input, helpers (Hlp and others).
- Enums/: states and label maps.
- Features/: LCD and menu drawing (Sprites, Lcd1Display, Lcd2Display, MenuScreens, GpsMenu), plus logic moved out of Program.cs: Display, FlightLoop, Docking, FlightModes, Climb, Reload, MenuHold, Landing.
- UseCases/: Command, CommandParam, RenameSubgrids, StaticConnectorStamp.

The move out of Program.cs is a partial-class split. Non-blank lines of the original Program.cs are all still present.

## Commands seen in Main
Argument text is trimmed and lowercased. Ini parameter arguments use name:value. dock, dock confirm, dock cancel, text, and menu / fs menu are handled in Main. Other flight commands continue through the existing command handling.

## Menu seat hold
- Shared code: `Shared/SeatHold.cs`, rules in categories/coding/domains/space-engineers/scripts/menu.md. `Features/MenuHold.cs` wires it: `TickHold` (every tick, also during reload phases), `CloseMenu` (the one close path for the argument, C, Space and an emptied seat), `SaveSnaps` (Storage = surface snapshots `S|` + hold `H|` lines).
- `menu` / `fs menu` opens only from an occupied seat and only when another cockpit or remote on the construct can fly the ship and no other script's menu holds a seat; otherwise the PB info shows `FS menu: <reason>`. Being docked no longer lets the menu open without another controller.
- The hold is reapplied every tick while the menu is open and during the key wait. Closing keeps it until the menu seat has no move or roll input; an empty or removed menu seat releases at once and closes the menu. Menu keys read the held seat.
- Dock warning: with more than one cockpit the warning uses the same hold (it takes over the open menu's hold or a key wait on the same seat). Leaving the warning is a close path. A menu closed while the warning shows leaves the release to the warning.
- Constructor: loads `H|` lines and releases the saved hold (the menu starts closed), then removes this PB's leftover `[MenuHold]` flags. `GridContext.Setup` no longer clears Main Cockpit on every controller at reload (it still turns Control Thrusters on for every controller, as before).
- Analog throttle does nothing while this script holds a seat (menu or key wait) or while the piloted seat has a live `[MenuHold]` flag from any script.

## Notes
- Namespaces that were IngameScript.Domain, .Enums, .Physics, .UseCases and .Utils are now IngameScript, matching AMSM/AMSW. This removes MDK03 warnings.
- Release build runs strip-deploy-newlines.ps1 after MDK pack, same as the source repo.
- Deployed script after this import: 97,985 characters. After the shared seat hold: 99,360 characters. To fit, unused code was removed and repeated code merged without changing behavior: `PlayerInCockpit` (unused), the unused `ICockpitSpriteSlots` / `IBlockIniSync` interfaces, the enum label `Try*` parsers (now a scan over the enum range), duplicated slot reads in `CockpitSpriteIni`, the dock connector group fills (`FillDockLists`), the line scanner in `StaticConnectorStamp` (`LineEnd`), redundant tag checks before `Hlp.Has`, and the seat-occupied loops (`OccupiedSeat`). The ini parameter argument now uses `double.TryParse` instead of `double.Parse` in a try/catch. Task label `ResetControllers` is now `CloseMenu`.