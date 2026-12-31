# Grid Systems — Combat Drone logic reference

- New MDK2 project (2026-12-31), created as Escort Drones and renamed to Combat Drone the same day (multi-role drone; Escort is its first role). Branch `refactor/consolidate-system-scripts`. Deploy folder `Combat Drone`, full minify.
- Plan, decisions and the layout measurements: `domains/space-engineers/scripts/Roadmaps/Combat Drone.md` (sections B and C). Layout: Dock Pilot (drone) + Dock Control (mother) for docking (built, first slice: `Dock Pilot.md`, `Dock Control.md`), this multi-role script (Escort role first), and TargetControl as the combined-arms targeting hub (carrier logic, designators, rock list). Current AMS stays; AMS v2 later.
- Shared: links `Shared/Common.cs`, `RepeatIgcSender.cs`, `CopyStamp.cs`, `FleetMsg.cs`, `GridGeom.cs`, `CappedLidar.cs`, `DockProtocol.cs` (see `Shared.md`); unused ones are dropped by the minifier.

## Current behavior (dock hand-off only, no mission yet)
1. `Program()` sets Update100, registers the unicast message callback and builds the status text.
2. **Arguments**:
   - `dock` — find the Dock Pilot PB on this ship (same construct, Custom Data starting `[Dock Pilot:`), turn it on and run it with `dock` (retried each run until it takes). Dock Pilot now flies the ship.
   - `launched` / `dockfail` — sent by Dock Pilot when it hands the ship back (after a launch, or after a failed/aborted dock). Back in control.
3. **Watchdog**: while Dock Pilot holds the ship this script runs at Update10 and reads Dock Pilot's heartbeat (DPHB unicast, tag `DockPilot`, only from that PB). More than 10 s without one (time counted per run, capped at 2 s per run so the off time while docked does not count) → take the ship back: Dock Pilot PB off, thruster and gyro overrides cleared, dampeners on.
4. **On/off chain**: once docked, Dock Pilot turns this PB off and then itself; at launch Dock Control turns Dock Pilot on, and Dock Pilot turns this PB back on and runs `launched` after clearing the carrier.
5. `UseCases/EscortMission.cs` is still an empty placeholder for the planned Engaging / Patrol / Refuel / Dock states.
6. Size: 2,933 chars deployed.
