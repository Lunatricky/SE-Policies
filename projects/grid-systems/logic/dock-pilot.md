# Grid Systems — Dock Pilot logic reference

- New MDK2 project (2026-12-31), Grid Systems `cda4d9c`, step 3 finished in `e40a0b0`, branch `refactor/consolidate-system-scripts`. Deploy folder `Dock Pilot`, full minify, **42,363 chars** deployed (Grid Systems `1a88cc2`: per-axis hull box).
- Drone side of docking and launch, copy-adapted from AMSW `DockingOps.cs`, `MiningOps.cs` (undock), `FlightControl.cs` (point flight, docked power mode); current AMSW keeps its own. Partner: `dock-control.md`. Drone script hand-off: `combat-drone.md`.
- Shared: `Common`, `Mini`, `DockAxes`, `ScriptIni`, `RepeatIgcSender`, `CopyStamp`, `FleetMsg`, `GridGeom`, `DockProtocol`, `FlightMath`, `RunStats` (see `shared.md`).

## Setup
Put it on a PB on the drone. Blocks come from the drone's own construct (never the carrier): a remote control first (else any controller), a connector named "Dock" first (else the first non-ejector, or the connected one), thrusters, gyros, batteries, hydrogen tanks, the first sensor (optional; without one the path is not watched), and the drone script PB (Custom Data starting `[<DroneScript>:`). Hull = the construct's bounding box (`GridGeom.ConstructBox`, mechanical subgrids included) used **per axis**: its half-size along any direction (width, height, length), never one radius (`Half`, `Reach`, `Grow`, `ConnFront` in `Domain/Blocks.cs`). Recomputed on every block scan (10 s). Echo: `Hull box W x H x L m (W x H x L, connector axis)`. The real-block hull walk (ladder trim, subgrids, budget fallback) was removed in Grid Systems `1a88cc2`; hangar landings may need real blocks again later.

## Arguments
1. `dock` — ask for a connector and dock (the drone script sends this). Already connected: go straight to Docked.
2. `launch` — undock and back out (Dock Control sends this after turning the PB on).
3. `stop` — abort and hand the ship back to the drone script.

## Custom Data (`[Dock Pilot: <PB id> ]`, read on compile; defaults from AMSW)
- **Comms**: `ChannelTag` (DOCK), `TxTicks` (12).
- **Blocks**: `Controller`, `Connector`, `Sensor` (name parts; empty = auto), `SensorMargin` (4 m).
- **Handoff**: `DroneScript` (Combat Drone), `DockTimeoutSec` (60).
- **Docking**: `DockAccelPct` (50), `SpeedLimit` (100), `MaxBeaconJump` (2.5 m), `DockSettleTicks` (120), `HoverClearance` (25 m), `ApproachDist` (50 m), `ShadowMinClearance` (40) / `ShadowMaxClearance` (150), `InsideObbMaxSpeed` (3.5 m/s), `HullMargin` (5 m).
- **Transit**: `CruiseSpeed` (20 m/s; near the carrier or rocks, lowered by the sensor's stopping distance), `DeepSpaceSpeed` (100 m/s; more than 2 km from the carrier with no rock for 20 s, capped by SpeedLimit).
- **Launch**: `UndockDist` (14 m, minimum).

## States
Idle → Requesting → Waiting (spot n) / Approaching → Final descent → Docked; Docked → Launching → Idle. Update1 only while active (and while finishing the hand-off); otherwise None, and the PB turns itself off at the end of the chain.

## Behavior
1. **Request / binding**: DREQ (grid, largest half-size (legacy), name, half-sizes in the connector frame and in the controller frame) is broadcast on the tag while unbound; the first offer binds (a DSTA unicast confirms it) and only that Dock Control's unicasts are read afterwards. DREQ repeats every 2.5 s while nothing was heard for 4 s; a bound carrier silent for 10 s is unbound and everyone on the tag is asked again. Nothing heard (no grant, no beacon) for DockTimeoutSec → hand back with `dockfail`.
2. **Grant**: slot n > 0 → Waiting; slot 0 with a connector → Approaching. A new connector drops the old beacon; in Final descent it goes back to Approaching ("Connector reassigned").
3. **Waiting**: flies the controller to the box-local spot (moves and turns with her), routed around her box, max(8, her speed + 8) m/s, InsideObbMaxSpeed inside her box, aligned to her forward/up, sensor path hold.
4. **Beacon estimate** (AMSW, unchanged): connector accel `_mAcc` = running average of |hull accel| + (w² + |dw|/dt)·r; `_mAccV`; rotation share of the connector velocity capped at |w|·r·1.2; beacon jump error vs the predicted spot; beacon age clamped 0–2.5 s; predicted connector position and velocity.
5. **Dock state** (AMSW `MotherDockState`): retreat (2) when the beacon is older than 192 ticks, the connector is not ready, she is within 5 m/s of SpeedLimit, or `_mAcc` > our weakest braking × DockAccelPct %; hold (1) above half of that or a beacon jump > MaxBeaconJump; else go (0).
6. **Transit (way in, AMSW `TickTransitToMother`)**: a sub-phase of Approaching (protocol state 3, so Dock Control is unchanged), set when the grant moves the ship from Requesting/Waiting to Approaching. Flies straight to the hover point, bent only by the route around her box and transit avoidance; nose along the travel direction while farther than 10 × hull length (kept until 3 m); direct dock when the cone allows; within 6 m of the hover point (not detouring) → the dock approach below. Speed: InsideObbMaxSpeed inside her box; DeepSpaceSpeed beyond 2 km without a recent rock; otherwise the safe transit speed = √(2 × forward braking × 0.65 × max(10, sensor reach − 4)), clamped to [min(8, CruiseSpeed), CruiseSpeed] (no sensor: min(CruiseSpeed, 10)). No ready beacon → transit ends.
7. **Transit avoidance** (AMSW `CollisionAvoidance`, `Features/Avoidance.cs`): nearest sensor contact ahead (not her grid, nor non-voxel grids within her radius + 8 m of her centre) → brake forward speed and sidestep away; after 4 s on one side try the next; once clear keep sliding 8.5 m or 1.5 s. Runs in transit, in Waiting beyond 60 m from the spot, and while shadowing. A voxel threat starts the rock cooldown.
8. **Mother dodge** (AMSW `TickMotherDodge`): every tick in Waiting/Approaching with a fresh beacon: if she closes faster than 3 m/s (1.5 m/s once dodging) and her box grown per axis by our half width/height/length along her axes + HullMargin + 8 m (+6 while dodging) would reach us within the brake horizon (2.5–12 s), fly sideways (perpendicular to her relative velocity; head-on: along her thinnest box axis) at 1.25 × closing speed, 18–45 m/s.
9. **Asteroid near the dock** (AMSW `HoldClearOfDockRock`): a voxel in the sensor path during the dock approach/final descent is not treated like a grid: the connector is held 2 m away from the rock's hit point (1.5 m/s) instead of waiting for the path to clear, and the cluster rock cooldown starts (1200 ticks): speeds near the spot and on the approach are capped to the safe transit speed and the deep-space speed is not used.
10. **Approaching**: retreat → shadow point (HoverClearance + our stopping distance at her speed + her turn × lever × 2.5, clamped to the shadow limits, outside her box along the approach axis); go/hold → hover point (her box extent along the axis + our hull ahead of the connector face along its axis + HoverClearance; the shadow point the same way). Route around her box (AMSW two-tier detour with a kept waypoint; her box grown per axis by our half-sizes along her axes + HullMargin, tight tier + 2 m). Sensor path hold. Connector flown to the point (controller while detouring), aligned to the connector frame. Hold on small disturbances. **Direct dock** when in the cone (sideways ≤ 3.5 + 0.364 × along), 1 < along < 150 m, relative speed ≤ max(3, 0.15 × along), alignment ≤ 0.2 rad, and (beyond the hover point + 5 m) the line to the hover point misses her box + radius. Otherwise settle at the hover point (< 2.2 m, < 0.08 rad, < 1.2 m/s) for DockSettleTicks → Final descent.
11. **Final descent** (AMSW, unchanged): connect when Connectable. Retreat state → Approaching. Behind the connector plane or about twice the cone off the line → Approaching. Path blocked or she maneuvers → hold the offset saved when the hold began; off the cone → slide back onto the axis at this distance; 1800 ticks of holds → Approaching. Close speeds by distance: up to min(25, 0.3 × along) beyond 18 m, 2.5 / 1.0 / 0.45 m/s closer, InsideObbMaxSpeed inside her box; aims at the axis about 2.75 × the sideways error out.
12. **Path watch**: the sensor is shaped into a box along the travel direction (reach ≤ 50 m, side faces just past the hull box from the sensor + SensorMargin; only changed when off by 0.25 m); voxels, players and grids within the corridor ahead count (corridor per axis: our half-size along the sideways offset to the contact + 3 m, voxels + 1.5 m). Ignored: own grid, her grid, and grids whose box centre is inside her box grown by our per-axis half-sizes **and** that move within 2 m/s of her (her subgrids and ships docked on her).
13. **Docked**: capture the connector frame, power mode (overrides cleared, batteries Recharge, hydrogen tanks Stockpile), DREL D; after the repeats the drone script PB is turned off, then this PB.
14. **Launching** (full AMSW undock frame port): leave power mode (batteries Auto, tanks off Stockpile, thrusters and gyros on, overrides cleared); while still connected her box is sampled (construct box of the other grid) and the docked frame stored in her local axes (`StoreUndockLocal`); 10-tick warm-up, disconnect. The undock frame (anchor, axis, forward/up) is rotated every tick by her angular velocity (`RotateByAngVel`) and corrected by her beacon only when the beacon is for the same dock (`UpdateUndockFrame`); the target is anchor + axis × max(UndockDist, her box extent along the axis + our hull ahead of the connector + HoverClearance), flown with her velocity at our position (`UndockMotherVelAt`, includes her turn), so a turning or accelerating carrier is tracked. Speed InsideObbMaxSpeed inside her stored box, 6.5 m/s past 6 m. Blocked path holds; a voxel ahead after 4 m hands back early. Within 2 m of the target (or 60 s) → hand back with `launched`.
15. **Hand-back**: overrides cleared, dampeners on, DREL (L launched / A aborted), drone script PB turned on and run with the argument (`launched <Dock Control PB id>` after a launch, so Combat Drone binds to this carrier; retried each tick up to 1 s), then this PB turns itself off after the repeats.
16. **Heartbeat**: DSTA to Dock Control and DPHB to the drone script PB (tag `DockPilot`) every second while active.
17. **Storage**: `I|` copy stamp + `P|state|carrier|connector|frame|axis|up axis`. A reload mid-flight asks again; a reload mid-launch restarts as Idle.
18. **Runtime readout** (`Shared/RunStats.cs`, Flight Systems' format, Grid Systems `cbf200e`): appended to the cached Echo:
```
Local Max
Task: <state at the peak>
Runtime: 0.1234 Ms
Instructions: 1234

Average
Runtime: 0.0456 Ms
Instructions: 567
```
Runtime = `Runtime.LastRunTimeMs` (the previous run), instructions = this run at the end of Main. Average: rolling, 1/32 per run. Peak: the higher of the current and the previous 200-run window (decays after at most 400 runs). No allocation per run; the text is written only when the Echo is rebuilt. Echo rebuilt twice a second while active (frozen while the PB idles).

## Not built yet
Hangars; recall by the carrier (Combat Drone asks Dock Pilot to dock); hangar landings may need a real-block hull later.

