# IGC & GPS Research Prompt

Agent: Ship Systems Oversight (Architecture Synthesizer)

## Goal
Research IGC messaging patterns and GPS book / Storage vs Custom Data, plus public IGC and waypoint scripts. Produce a short findings summary and a list of interesting workshop scripts whose code is only available in-game.

## Project context
- GPS waypoint book must use PB Storage (or tagged [FS_GPS] block), never PB Custom Data / INI.
- GPS Manager tasks: Storage book, constrained name parts (Type/Planet/Ore/Suffix), menu wizard, import + distance list. Notes in MD files/Flight Systems/28-gps-manager/.
- ParseIni must not wipe on bad data. Echo "Bad custom data".
- IGC is used for fleet (transponder, mother binding, etc.). Same-grid uses TryRun / arguments.
- System Manager will send arguments to Flight Systems, Combat Systems, Hive Systems, GPS Manager based on threat level, mission, ship conditions.
- Global rules same as other scripts (C# 6, enums, performance, etc.).

## What to do
1. Review our GPS Manager notes and IGC usage in Hive Systems.
2. Search public SE IGC messaging, transponder, and GPS/waypoint book scripts for patterns (message format, Storage usage, argument protocols).
3. List interesting workshop scripts that need in-game code (name + link).
4. Write a short findings summary (message formats, Storage patterns, what System Manager should send).

## Output
- Findings summary.
- Workshop list (name + link).
- Save notes under MD files/domains/space-engineers/research/ if possible.
