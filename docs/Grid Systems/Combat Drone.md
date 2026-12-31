# Grid Systems — Combat Drone logic reference

- New MDK2 project (2026-12-31), created as Escort Drones and renamed to Combat Drone the same day (multi-role drone; Escort is its first role). Branch `refactor/consolidate-system-scripts`. Deploy folder `Combat Drone`, full minify.
- Plan, decisions and the layout measurements: `domains/space-engineers/scripts/Roadmaps/Combat Drone.md` (sections B and C). Planned layout (not built): Dock Pilot (drone) + Dock Control (mother) for docking, this multi-role script (Escort role first), and TargetControl as the combined-arms targeting hub (carrier logic, designators, rock list). Current AMS stays; AMS v2 later.
- Shared: links `Shared/Common.cs`, `RepeatIgcSender.cs`, `CopyStamp.cs`, `FleetMsg.cs`, `GridGeom.cs`, `CappedLidar.cs` (see `Shared.md`); none is used yet, so the minifier drops them.

## Current behavior (scaffold only)
1. `Program()` sets Update100 and builds the status text once.
2. `Main` only echoes the cached status: "Combat Drone / Scaffold: no behavior yet". It reads no arguments, blocks, Custom Data or Storage, and sends no IGC.
3. `UseCases/EscortMission.cs` is an empty placeholder for the planned Engaging / Patrol / Refuel / Dock states.
4. Size: 488 chars deployed.
