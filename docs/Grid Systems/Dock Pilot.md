# Grid Systems — Dock Pilot logic reference

- New MDK2 project (2026-12-31), Grid Systems `cda4d9c`, branch `refactor/consolidate-system-scripts`. Deploy folder `Dock Pilot`, full minify, **32,671 chars** deployed.
- Drone side of docking and launch, copy-adapted from AMSW `DockingOps.cs`, `MiningOps.cs` (undock), `FlightControl.cs` (point flight, docked power mode); current AMSW keeps its own. Partner: `Dock Control.md`. Drone script hand-off: `Combat Drone.md`.
- Shared: `Common`, `Mini`, `DockAxes`, `ScriptIni`, `RepeatIgcSender`, `CopyStamp`, `FleetMsg`, `GridGeom`, `DockProtocol`, `FlightMath` (see `Shared.md`).

## Setup
Put it on a PB on the drone. Blocks come from the drone's own construct (never the carrier): a remote control first (else any controller), a connector named "Dock" first (else the first non-ejector, or the connected one), thrusters, gyros, batteries, hydrogen tanks, the first sensor (optional; without one the path is not watched), and the drone script PB (Custom Data starting `[<DroneScript>:`). Hull radius = half-diagonal of the construct box.

## Arguments
1. `dock` — ask for a connector and dock (the drone script sends this). Already connected: go straight to Docked.
2. `launch` — undock and back out (Dock Control sends this after turning the PB on).
3. `stop` — abort and hand the ship back to the drone script.

## Custom Data (`[Dock Pilot: <PB id> ]`, read on compile; defaults from AMSW)
- **Comms**: `ChannelTag` (DOCK), `TxTicks` (12).
- **Blocks**: `Controller`, `Connector`, `Sensor` (name parts; empty = auto), `SensorMargin` (4 m).
- **Handoff**: `DroneScript` (Combat Drone), `DockTimeoutSec` (60).
- **Docking**: `DockAccelPct` (50), `SpeedLimit` (100), `MaxBeaconJump` (2.5 m), `DockSettleTicks` (120), `HoverClearance` (25 m), `ApproachDist` (50 m), `ShadowMinClearance` (40) / `ShadowMaxClearance` (150), `InsideObbMaxSpeed` (3.5 m/s), `HullMargin` (5 m).
- **Launch**: `UndockDist` (14 m, minimum).

## States
Idle → Requesting → Waiting (spot n) / Approaching → Final descent → Docked; Docked → Launching → Idle. Update1 only while active (and while finishing the hand-off); otherwise None, and the PB turns itself off at the end of the chain.

## Behavior
1. **Request / binding**: DREQ (grid, radius, name) is broadcast on the tag while unbound; the first offer binds (a DSTA unicast confirms it) and only that Dock Control's unicasts are read afterwards. DREQ repeats every 2.5 s while nothing was heard for 4 s; a bound carrier silent for 10 s is unbound and everyone on the tag is asked again. Nothing heard (no grant, no beacon) for DockTimeoutSec → hand back with `dockfail`.
2. **Grant**: slot n > 0 → Waiting; slot 0 with a connector → Approaching. A new connector drops the old beacon; in Final descent it goes back to Approaching ("Connector reassigned").
3. **Waiting**: flies the controller to the box-local spot (moves and turns with her), routed around her box, max(8, her speed + 8) m/s, InsideObbMaxSpeed inside her box, aligned to her forward/up, sensor path hold.
4. **Beacon estimate** (AMSW, unchanged): connector accel `_mAcc` = running average of |hull accel| + (w² + |dw|/dt)·r; `_mAccV`; rotation share of the connector velocity capped at |w|·r·1.2; beacon jump error vs the predicted spot; beacon age clamped 0–2.5 s; predicted connector position and velocity.
5. **Dock state** (AMSW `MotherDockState`): retreat (2) when the beacon is older than 192 ticks, the connector is not ready, she is within 5 m/s of SpeedLimit, or `_mAcc` > our weakest braking × DockAccelPct %; hold (1) above half of that or a beacon jump > MaxBeaconJump; else go (0).
6. **Approaching**: retreat → shadow point (HoverClearance + our stopping distance at her speed + her turn × lever × 2.5, clamped to the shadow limits, outside her box along the approach axis); go/hold → hover point (her box extent along the axis + radius + HoverClearance). Route around her box (AMSW two-tier detour with a kept waypoint). Sensor path hold. Connector flown to the point (controller while detouring), aligned to the connector frame. Hold on small disturbances. **Direct dock** when in the cone (sideways ≤ 3.5 + 0.364 × along), 1 < along < 150 m, relative speed ≤ max(3, 0.15 × along), alignment ≤ 0.2 rad, and (beyond the hover point + 5 m) the line to the hover point misses her box + radius. Otherwise settle at the hover point (< 2.2 m, < 0.08 rad, < 1.2 m/s) for DockSettleTicks → Final descent.
7. **Final descent** (AMSW, unchanged): connect when Connectable. Retreat state → Approaching. Behind the connector plane or about twice the cone off the line → Approaching. Path blocked or she maneuvers → hold the offset saved when the hold began; off the cone → slide back onto the axis at this distance; 1800 ticks of holds → Approaching. Close speeds by distance: up to min(25, 0.3 × along) beyond 18 m, 2.5 / 1.0 / 0.45 m/s closer, InsideObbMaxSpeed inside her box; aims at the axis about 2.75 × the sideways error out.
8. **Path watch**: the sensor is shaped into a box along the travel direction (reach ≤ 50 m, sideways radius + SensorMargin; only changed when off by 0.25 m); voxels, players and grids within the corridor ahead count. Ignored: own grid, her grid, and grids whose box centre is inside her box + our radius **and** that move within 2 m/s of her (her subgrids and ships docked on her).
9. **Docked**: capture the connector frame, power mode (overrides cleared, batteries Recharge, hydrogen tanks Stockpile), DREL D; after the repeats the drone script PB is turned off, then this PB.
10. **Launching** (adapted from AMSW undock): leave power mode (batteries Auto, tanks off Stockpile, thrusters and gyros on, overrides cleared), 10-tick warm-up, disconnect, back straight out to max(UndockDist, her box extent along the axis + radius + HoverClearance). With a fresh beacon the connector is measured and flown relative to her connector (axis and velocity follow her); without one, her velocity at undock is carried on. Speed InsideObbMaxSpeed until 6 m out, then 6.5 m/s. Blocked path holds; a voxel ahead after 4 m hands back early. Done (or 60 s) → hand back with `launched`.
11. **Hand-back**: overrides cleared, dampeners on, DREL (L launched / A aborted), drone script PB turned on and run with the argument (retried each tick up to 1 s), then this PB turns itself off after the repeats.
12. **Heartbeat**: DSTA to Dock Control and DPHB to the drone script PB (tag `DockPilot`) every second while active.
13. **Storage**: `I|` copy stamp + `P|state|carrier|connector|frame|axis|up axis`. A reload mid-flight asks again; a reload mid-launch restarts as Idle.

## Not built yet
Full undock frame tracking of a turning carrier (AMSW `UpdateUndockFrame`); transit avoidance on the way in; hull radius from real blocks (the construct box is used); voxel-specific dock hold.
