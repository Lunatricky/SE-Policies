# Grid Systems — Combat Drone logic reference

- MDK2 project (created as Escort Drones in `9e356aa`, renamed in `22c5138`), branch `refactor/consolidate-system-scripts`. Deploy folder `Combat Drone`, full minify, **27,033 chars** deployed (per-axis hull box `1a88cc2`). Escort role v1: Grid Systems `7601297`; runtime readout `cbf200e` (31 Dec 2026).
- Plan and decisions: `domains/space-engineers/scripts/Roadmaps/Combat Drone.md` (sections B, H). Partners: `Dock Pilot.md` (docking and launch on this ship), `Dock Control.md` (carrier: docking, escort registry, commands). TargetControl hub later.
- Shared: `Common`, `Mini`, `ScriptIni`, `RepeatIgcSender`, `CopyStamp`, `FleetMsg`, `GridGeom`, `CappedLidar`, `DockProtocol`, `EscortProtocol`, `FlightMath`, `RunStats` (see `Shared.md`).
- Layout: `Program.cs` wires; `Domain/` Settings, Blocks (scan, grid AI setup), State (states, clock, storage, commands); `Features/` Comms, Targets, Supply, Flight, LookAhead, DockHandoff, StatusEcho; `UseCases/EscortMission.cs` the state machine.

## Setup
One PB on the drone with this script, one PB with Dock Pilot, a connector, thrusters on all six sides, gyros, a remote control (else any controller), power. Optional: Offensive AI + Flight AI blocks (grid AI flies in combat), turrets / custom turret controllers, forward cameras (look-ahead). All blocks from the drone's own construct. Space only.

## Arguments (plain)
1. `dock` / `recall` — go dock now (Dock Pilot flies).
2. `patrol` — clear a local recall and return to the slot (the carrier's `recall` mode wins on its next message).
3. `forget` — unbind from the carrier. `scan` — rescan blocks and the hull.
4. `launched [carrier PB id]` / `dockfail` — sent by Dock Pilot when it hands the ship back; `launched <id>` also binds to that carrier.

## Custom Data (`[Combat Drone: <PB id> ]`, read on compile)
- **Comms**: `ChannelTag` (DOCK; same as Dock Control and Dock Pilot), `TxTicks` (12), `StatusSec` (2).
- **Escort**: `PatrolDist` (1000 m), `Leash` (3000 m), `PatrolSpeed` (40 m/s), `DeadBand` (40 m), `LostSec` (10).
- **Supply**: `FuelPct` (10), `AmmoPct` (10; 0 = never).
- **Targets**: `TargetTag` (MSL; the carrier's MotherShip/TargetControl target broadcasts; empty = off).
- **LookAhead**: `Camera` (name part; empty = every forward camera), `ScanRange` (3000 m), `SpeedLimit` (100 m/s).

## States (Echo)
Unbound → Patrol (on station, coasting) / Intercept / Engage / To last known / Docking; No controller.

## Behavior
1. **Clock and rates**: ticks follow game time. Update1 while our own flight is active or a message repeats; Update10 otherwise (coasting, grid AI engaged, docking hand-off, unbound).
2. **Binding** (isolated): `launched <Dock Control PB id>` from Dock Pilot, or the first carrier call (ECAL) heard while unbound. Bound: only that Dock Control's MSTA unicasts are read. Storage: `I|` copy stamp + `B|carrier PB|carrier grid|last known position`; a pasted copy starts unbound.
3. **Fleet status**: ESTA broadcast every StatusSec (carrier PB id, grid, name, intent = state, position, velocity, fuel %, ammo %), repeated back to back.
4. **Targets**: own locks (turrets, custom turret controllers, the Offensive block's FoundEnemyId with the Flight block waypoint as position), other escorts' EENY, the carrier's target broadcasts on TargetTag (`SALVO|TGT|pos[|vel]`, `GPS|pos`, the LAMP homing tuple on `IGC_MSL_HOM_MSG`). Never this ship or the carrier. Kept 5 s (10 s without velocity). Pick = nearest to the drone whose position is within Leash of the carrier. While it has its own lock the drone broadcasts EENY once a second (the one open report).
5. **Patrol**: slot = carrier position (extrapolated) + Fibonacci sphere direction × PatrolDist. Directions: z = 1 − (2i+1)/n, golden angle i × 2.39996, in a world-fixed frame around the pole Dock Control sends (her travel direction; re-tilted only after a ~30° change held 5 s). Slot index i = order of the drone's grid EntityId among the carrier's escorts, n = escort count. Inside DeadBand with relative speed < 0.5 m/s → coast: overrides and gyros released, dampeners off (no fuel while matching her velocity); leaves the coast beyond 2 × DeadBand or 2 m/s. Otherwise fly to the slot at up to PatrolSpeed relative to her (FlightMath approach velocity, nose along legs longer than 200 m).
6. **Engage** (grid AI drones): the Offensive block searches all the time (Closest priority, enemies only, collision avoidance on in the Flight block); the Flight block is switched on only while the Offensive block has a lock, the drone is inside the leash and the locked target (when known) is inside the leash. Our overrides are released while the AI flies.
7. **Intercept** (grid AI drones): no lock yet but a target inside the leash → fly to 300 m short of it (its velocity matched) until the Offensive block locks. Turret-only drones never manoeuvre for targets: they stay on patrol and their turrets fire on their own.
8. **Leash**: drone farther than Leash from the carrier → Flight AI off, back to the slot.
9. **Supply / recall**: fuel (lower of battery charge and H2 fill) < FuelPct, ammo (weapon inventory volume vs capacity) < AmmoPct, or the carrier's recall (MSTA mode R) → Flight AI off, overrides off, run Dock Pilot with `dock` (watchdog in DockHandoff; retried every 30 s after a `dockfail`). After `launched` there is 10 s of grace before supply/recall can send it back.
10. **Carrier lost**: no MSTA for LostSec (or none since a reload) → fly to her last known position + own slot offset, brake there, wait.
11. **Look-ahead** (plan B.11): forward cameras, one raycast per tick at most, only while our own flight is active. Straight path (heading within 3°): long scans at ScanRange on a rotating golden-angle cone (our hull's half-size along each ray's offset + 10 m, widening 1 % with distance); curving: short fanned scans (200–800 m); every 5th ray a hull-edge ray (600 m). A miss confirms the path clear to that distance; the clear distance shrinks as we fly. Voxel hits are kept as rocks (bounding box, avoided whole by a detour point); grid hits only shorten the clear distance. Safety net: speed capped only when the clear distance is less than stopping distance + 50 m. Camera charge capped at ScanRange + 200 m (`CappedLidar`), off when not flying.
12. **Hull**: the construct's bounding box used per axis (`GridGeom.HalfAlong`): look-ahead ring offsets and rock-detour pads use the half-size along that direction. Echo `Hull box W x H x L m`.
13. **Dock hand-off and on/off chain** (unchanged): see `Dock Pilot.md`; while Dock Pilot holds the ship the DPHB heartbeat must arrive (10 s quiet → take the ship back).
14. **Runtime readout** (`Shared/RunStats.cs`, Flight Systems' format, Grid Systems `cbf200e`): appended to the cached Echo:
```
Local Max
Task: <state at the peak>
Runtime: 0.1234 Ms
Instructions: 1234

Average
Runtime: 0.0456 Ms
Instructions: 567
```
Runtime = `Runtime.LastRunTimeMs` (the previous run), instructions = this run at the end of Main. Average: rolling, 1/32 per run. Peak: the higher of the current and the previous 200-run window (decays after at most 400 runs). No allocation per run; the text is written only when the Echo is rebuilt. Task = the mission state. Echo rebuilt once a second.

## Not built yet
Rock list from TargetControl; avoiding AMSM's job volume; better target choice than nearest; offensive and S&D roles; planets/gravity; hangars.
