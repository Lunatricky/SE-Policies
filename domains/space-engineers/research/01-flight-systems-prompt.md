# Flight Systems Research Prompt

Agent: Ship Systems Oversight (Architecture Synthesizer)

## Goal
Research existing Flight Systems work and public Space Engineers flight/autopilot/GPS scripts. Produce a short findings summary and a list of interesting workshop scripts whose code is only available in-game.

## Project context
- All scripts live in the Lunatricky/FlightSystems repo as separate MDK projects.
- Global rules (see also MD files/domains/space-engineers/scripts/00-guidelines.md and MD files/domains/space-engineers/scripts/GROK_SE_BUILD.md):
  - C# 6 only. No System.Globalization. Use TryParse.
  - Enums survive minify. No enum.ToString() or Enum.Parse on player/LCD/argument text. Use explicit label maps.
  - No LINQ on tick. Reuse List fields. GridTerminalSystem scans rare (constructor, N ticks, or refresh).
  - GPS waypoint book lives in PB Storage (or tagged [FS_GPS] block). Never Custom Data / INI for the book.
  - ParseIni must not clear last good copy until new text parses. Echo "Bad custom data" on failure.
  - MP LCD sprite blank/blue: periodic empty MySprite() at start of draw frame.
  - Lessons: do not invent a new mode/store/screen before the last test is accepted. One task file, then the user flies it. Build minified only at end of folder. Obfuscated script under ~100k characters.
- Flight Systems covers human flight, dock/land, GPS display, settings menu, sprites.
- GPS Manager tasks are under MD files/Flight Systems/28-gps-manager/.
- Hive Systems (ex-SmartGridAI) is the autonomous drone fleet. Combat Systems is reserved for human-piloted ship combat.
- System Manager will oversee via arguments (same-grid TryRun + IGC for fleet).

## What to do
1. Review our Flight Systems notes and patterns (MD files/Flight Systems/, especially GPS Storage move, dock groups, settings menu, sprite/LCD rules).
2. Search public SE flight, autopilot, and GPS scripts (GitHub, workshop descriptions) for useful patterns around Storage vs Custom Data, LCD handling, argument protocols, and performance.
3. For any interesting script whose full code is only available in-game, list: script name + workshop link (or ID).
4. Write a short findings summary (patterns worth keeping, things to avoid, gaps).

## Output
- Findings summary.
- Workshop list (name + link) for in-game code.
- Save notes under MD files/domains/space-engineers/research/ if possible.
