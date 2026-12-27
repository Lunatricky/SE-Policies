# Grid Systems — Flight Systems logic reference

Behavior reference for the Flight Systems copy in Grid Systems. Describes the imported code, not plans.

- Repo: Lunatricky/SE-script-GridSystems, branch refactor/consolidate-system-scripts
- Copied from Lunatricky/FlightSystems branch size-cleanup-dock-gps, commit f146108
- Grid Systems commit that added it: 6d15155
- Original repo left unchanged
- Shared/: this script does not compile any Shared file. Shared still contains only AMS classes.

## Layout
- Program.cs: fields, constructor, Main. Main lowercases the argument and dispatches commands.
- Domain/: grid scan, Custom Data / ini, GPS store, surface snapshots, physics, player input, helpers (Hlp and others).
- Enums/: states and label maps.
- Features/: LCD and menu drawing (Sprites, Lcd1Display, Lcd2Display, MenuScreens, GpsMenu), plus logic moved out of Program.cs: Display, FlightLoop, Docking, FlightModes, Climb, Reload, MenuHold, Landing.
- UseCases/: Command, CommandParam, RenameSubgrids, StaticConnectorStamp.

The move out of Program.cs is a partial-class split. Non-blank lines of the original Program.cs are all still present.

## Commands seen in Main
Argument text is trimmed and lowercased. Ini parameter arguments use name:value. dock, dock confirm, dock cancel, text, and menu / fs menu are handled in Main. Other flight commands continue through the existing command handling.

## Notes
- Namespaces that were IngameScript.Domain, .Enums, .Physics, .UseCases and .Utils are now IngameScript, matching AMSM/AMSW. This removes MDK03 warnings.
- Release build runs strip-deploy-newlines.ps1 after MDK pack, same as the source repo.
- Deployed script after this import: 97,985 characters.