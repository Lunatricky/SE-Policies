# Grid Systems — Escort Drones logic reference

- New MDK2 project (2026-12-31), branch `refactor/consolidate-system-scripts`. Deploy folder `Escort Drones`, full minify.
- Plan, decisions and the layout measurements: `domains/space-engineers/scripts/Roadmaps/Escort Drones.md` (sections B and C). Planned layout (not built): Dock Pilot (drone) + Dock Control (mother) for docking, a multi-role Drone script (this project, escort role first), designators in TargetControl, escort carrier separate or merged into TargetControl (undecided).
- Shared: links `Shared/RepeatIgcSender.cs` (not used yet). Defines `const bool Yes/No` like AMS, because that file uses them.

## Current behavior (scaffold only)
1. `Program()` sets Update100 and builds the status text once.
2. `Main` only echoes the cached status: "Escort Drones / Scaffold: no behavior yet". It reads no arguments, blocks, Custom Data or Storage, and sends no IGC.
3. `UseCases/EscortMission.cs` is an empty placeholder for the planned Engaging / Patrol / Refuel / Dock states.
4. Size: 460 chars deployed.
