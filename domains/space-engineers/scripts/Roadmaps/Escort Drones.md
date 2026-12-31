# Escort Drones (31 Dec 2026, updated 15:40)

Plan for the escort drones and the scripts around them, in Grid Systems (branch `refactor/consolidate-system-scripts`). Only the Escort Drones scaffold exists; nothing below is built until you approve it. Layout can change later once the scripts are solid; section C gives the numbers to choose with now. Reply by section and number.

## A. What exists now

1. **Scaffold** (Grid Systems `Escort Drones/`, commit `9e356aa`): MDK2 project (C# 6, full minify, `interactive=DoNothing`), `Program.cs` wires only, `UseCases/EscortMission.cs` placeholder, `Features/StatusEcho.cs` cached Echo, link to `Shared/RepeatIgcSender.cs`. Deployed 460 chars.
2. **Hive Systems (SmartGridAI)**, reused as knowledge only: one `Program.cs` (15,038 chars, minify none): blocks by fixed names, turret lock beats IGC targets, open `TARGET_COORDS` / `HOME_COORDS` broadcasts, RC autopilot to target or home, AI Flight behavior toggling. No formation, patrol, docking, binding or repeated IGC sends. Unmerged branches `Drone_Distribution` (state-machine refactor start) and `radar_logic` (radar IGC; "Burst IGC no longer works"), both Apr 2026.
3. **Design notes** (`research/02-combat-hive-prompt.md`, not built): Formation / Stance / Mission axes, AI intercept pipeline then lidar/turret lock, bind to first mother packet. Formation/Stance/Mission belong to the later offensive and S&D roles.

## B. Decisions

1. **AMS lessons**: port all except stuck logic (no stuck alarm or unstuck probes for now).
2. **Mission**: escort the mother only. Top states **Engaging, Patrol, Refuel, Dock** with substates (fly to approach point, return to patrol point after target lost, …). State survives recall-style interruptions (saved and resumed).
3. **Engaging** works with AI blocks (Offensive AI + Flight AI) **or turrets only**.
4. **Designators** (lidar on rotor/hinge mounts) on the **mother only** for now.
5. **Refuel at 10 %** battery or H2 (defensive drones).
6. **Docking split**:
   - **Dock Pilot** (drone PB): docking **and** undocking/launch.
   - **Dock Control** (mother PB, own script): connectors, connector sharing, corridor locks, dock beacons, later hangars. Shared by AMSM, escorts and future roles.
   - Carrier never drops a drone: a gone or busy connector gets a free one assigned, or the drone hovers and shares a connector with another drone for refuel.
7. **Drone script**: possibly one multi-role script (escort now, offensive and S&D later) once docking moves out.
8. **Carrier logic**: undecided between a separate **Escort Carrier** and merging it into a TargetControl-based fleet/targeting script (designators are mother-only). Numbers in C.
9. **Performance**:
   - Idle scripts use `UpdateFrequency.None` and wake on IGC or arguments, or are turned off.
   - Dock Pilot turns the Drone script off once docked, then itself. Dock Control enables Dock Pilot at launch through the connector. Dock Pilot re-enables the Drone script after clearing the mother.
   - Heavy work spread across ticks; each script has a tick budget (instructions and ms shown in Echo).
10. **Fleet awareness**: every role broadcasts position, velocity and intent at a low rate; Dock Control corridor locks for refuel traffic; AMSM shares the mining job volume so escorts keep out of it.
11. **Asteroid look-ahead**:
    - No rough speed cap; only a safety-net slowdown when scans fall behind.
    - Straight paths: long scans (3 km+) along a rotating golden-angle cone (hull bounding radius + margin, widening with distance), tracking the remaining **confirmed clear distance**. Fewer raycasts, early steering at full speed, works with speed mods and after a jump.
    - Curving paths: short, frequent fanned scans. Hull-edge rays.
    - The mother keeps a shared known-rock list. Grid AI collision avoidance gives no data.
12. **Autonomous drones**: no LCDs or tags; short cached Echo plus status to the carrier.
13. **Hull from real blocks** (AMS ladder lesson), kept for hangar landings.
14. **Shared code** in Grid Systems `Shared/` when it makes sense (like `SeatHold.cs`).
15. **Offensive and S&D** later (as roles in the Drone script or separate scripts, by size).
16. **Test harness** later; its first item: do camera raycasts hit asteroids at 0.5 / 1 / 2 / 3 km, in single player and on a server.

## C. Layout options and measurements

### C.1 How measured
1. **Whole scripts**: deployed `script.cs` length. TargetControl, MotherShip, MissileGuidance and Combat Systems deploy with minify none, so they were also built with real MDK2 **full** minify in a temp copy (temp output folder; repo and in-game scripts untouched), then the newline strip.
2. **Feature areas** (estimates, about ±25 %): each area's methods were measured in source with comments and whitespace stripped by a script, then scaled by the project's measured ratio (full-minify chars ÷ stripped source chars): AMSW 0.47, AMSM 0.58, TargetControl 0.81, MotherShip 0.80, MissileGuidance 0.80, Flight Systems 0.54. Mixed methods (e.g. one big IGC handler) were split by judgment (marked ~).

### C.2 Whole scripts (chars)
| Script | Deployed now | Minify | Full minify |
|---|---|---|---|
| AMSW | 97,995 | full | 97,995 |
| AMSM | 95,544 | full | 95,544 |
| Flight Systems | 99,347 | full | 99,347 |
| TargetControl | 71,363 | none | **36,012** |
| MissileGuidance | 59,507 | none | **32,051** |
| MotherShip | 54,407 | none | **28,735** |
| Combat Systems | 13,627 | none | **4,190** (working tree, includes your staged changes) |
| Railgun GAU | 62,070 | none | not built |
| SmartGridAI (Hive) | 15,038 | none | not built |
| GimbalCockpit | 7,582 | full | 7,582 |
| Escort Drones | 460 | full | 460 |

### C.3 Feature areas (full-minify chars, estimated)
| Area | Source (where) | Est. |
|---|---|---|
| AMSW dock approach, final descent, hover hold, route around mother | `DockingOps.cs` (minus asteroid hold) | ~11,000 |
| AMSW undock / launch | `MiningOps.cs` undock methods | ~3,000 |
| AMSW docked power mode | `FlightControl.cs` Enter/ExitDockedPowerMode | ~900 |
| AMSW dock IGC, dock states, dock settings, approach/travel sensor boxes | share of `Comms.cs`, `Program.cs`, `Settings.cs`, `Blocks.cs` | ~3,800 |
| **AMSW docking total** | | **~18,700** |
| AMSW hull profile (ladder check, trim) | `Blocks.cs` | ~2,500 |
| AMSW point flight / transit avoidance | `FlightControl.cs` / `CollisionAvoidance.cs` | ~1,900 / ~1,800 |
| AMSW binding | `Comms.cs` Listen/Bind/TakeBind/AcceptOrder + ~share of the IGC handler | ~1,400 |
| Shared FlightMath / AmsProtocol (as built into AMSW) | `Shared/` | ~4,900 / ~7,900 (geometry ~2,800) |
| AMSM dock beacons + bind | `DockBeacon.cs` (+ ~share of the IGC handler) | ~3,500 |
| AMSM connector assign, sharing, dock grants, launch | `MiningCoord.cs` | ~3,200 |
| AMSM hover/wait spots (dock share) | `MiningCoord.cs` | ~1,400 |
| AMSM connector helpers, dock settings, recall | `Blocks.cs`, `Settings.cs`, `Dispatch.cs` | ~2,000 |
| **AMSM docking/connector/beacon/recall total** | | **~10,100** |
| TargetControl designator + forward scan (lidar) | `Designate.cs`, `TargetStore.Scan` | ~2,100 |
| TargetControl target store (incl. Flight-AI read) | `TargetStore.cs` | ~4,300 |
| TargetControl UI (menu, draw, screens, surface snap) | `Features/` | ~16,300 |
| TargetControl seat hold / rest | `Shared/SeatHold.cs` / blocks, settings, tally, program | ~3,900 / ~9,400 |
| MissileGuidance AI pickup (SetupAi, FlightAi, Locked, lock change) | `Blocks.cs`, `Flight.cs` | ~1,200 |
| MissileGuidance lidar aim / re-acquire | `Guidance.cs` LidarAim, GoodHit, SetAimFromHit, RandInBox, Track | ~2,200 |
| MotherShip fire + salvo / paint / draw | `Features/` | ~8,200 / ~1,300 / ~4,900 |
| Flight Systems docking / landing / connector stamp (player-oriented, little reuse) | `Features/Docking.cs`, `Landing.cs`, `UseCases/StaticConnectorStamp.cs` | ~6,600 / ~2,100 / ~2,700 |
| Combat Systems turret target pick | `Targeting.cs` | ~1,500 |
| Railgun GAU rotors (angle set, not a tracking loop) | `GauRotors.cs` | ~1,100 (designator aim is new code) |

### C.4 What moving docking out frees
1. **AMSW**: ~18,700 docking minus ~1,500 for the hand-off to Dock Pilot → **~17,000 freed** (range 14–21k) → about 81k.
2. **AMSM**: ~10,100 minus ~1,000 hand-off to Dock Control → **~9,000 freed** (range 7–12k) → about 86–87k.

### C.5 Proposed scripts (full minify, estimated)
| Script | Now | Later | Main uncertainty |
|---|---|---|---|
| **Dock Pilot** (drone) | **30–40k** | +8–15k hangars | how much AMSW dock code is mining-specific; generic beacon protocol |
| **Dock Control** (mother) | **20–30k** | +8–12k hangars | generic ship registry, corridor locks, known-rock list (new code) |
| **Drone** (escort role) | **30–40k** | 55–80k with offensive + S&D | turrets-only engage flight, look-ahead, later roles unknown |
| **Fleet/targeting** = TargetControl + designators + escort carrier | **50–60k** full minify | | at minify none ≈ 95–110k: over the limit unless TargetControl switches to full minify |
| TargetControl + designators only | 42–46k (≈ 80–85k at none) | | designator aim loop is new |
| **Escort Carrier** (separate) | **12–18k** | | registry/slots size |

## D. Recommendation

1. **Docking**: Dock Pilot + Dock Control as decided. Build them new by copy-adapting AMS docking code and prove them with escorts first; move AMSW/AMSM onto them later in one pass with an in-game docking retest. Freed space: ~17k AMSW, ~9k AMSM.
2. **Drone**: one multi-role **Drone** script, escort role first. Escort alone is ~30–40k, so offensive and S&D fit as roles at first; split a role out only if it passes ~85k. Renaming the project from Escort Drones to Drone is free now (scaffold only).
   > Reply:
3. **Carrier**: designators go into **TargetControl** (targeting, mother-only, fits at minify none). The escort carrier goes into a separate small **Escort Carrier** (12–18k) for now. Reasons:
   - The merged fleet script fits only if TargetControl switches to full minify; its ini says it stays readable.
   - Small scripts can idle on their own.
   - Merging Escort Carrier into TargetControl later is a file move (same partial-class Features pattern); splitting a merged script later is harder.
   Options: 1 separate Escort Carrier (recommended). 2 merge now and switch TargetControl to full minify.
   > Reply:
4. **Dock Control stays role-agnostic** (no escort logic in it), since AMSM and future roles share it.
5. **Ease of change later**: script boundaries are cheap to move while the code is partial-class feature files; the **IGC protocols** (Dock Pilot ↔ Dock Control, Drone ↔ carrier, fleet broadcast) are what's costly to change once AMS uses them, so they get versioned message kinds from the start.

### D.1 PBs running per ship (Update rates are planned)
| Ship / state | Docked | Launch / dock | Patrol | Combat |
|---|---|---|---|---|
| Drone | **0** (Drone off, Dock Pilot off) | 1 (Dock Pilot) | 1 (Drone, Update10 + short Update1 scan bursts) | 1 (Drone, Update1 while engaging) |
| Mother, escort fleet | Dock Control idle (None) + TargetControl + Escort Carrier at low rate | + Dock Control active (beacons Update10) | TargetControl + Escort Carrier | TargetControl + designators (Update1 aim) + Escort Carrier (+ MotherShip if missiles) |
Plus Flight Systems for the pilot and AMSM when mining. Merging Escort Carrier into TargetControl saves one PB but not the per-tick work; instructions per tick matter more than PB count.

## E. Build order

1. **Test harness item 1**: camera raycasts vs asteroids at 0.5 / 1 / 2 / 3 km, single player and server (decides the look-ahead design).
2. **Low-risk Shared prep**: `Shared/Common.cs` (Yes/No), copy stamp, grid geometry, capped lidar charge. No AMS behavior change; check AMS sizes after.
3. **Dock Control + Dock Pilot** (copy-adapted): beacons, connector assign/share/reassign, corridor locks, launch chain (Dock Control enables Dock Pilot through the connector; Dock Pilot toggles the Drone script and itself).
4. **Drone, escort role**: binding/IGC, patrol slots, refuel at 10 % via Dock Pilot, engaging with AI blocks or turrets only, fleet broadcast, asteroid look-ahead.
5. **Escort Carrier**: drone registry, slots, recall/launch through Dock Control, enemy-report relay, status.
6. **Designators in TargetControl**: rotor/hinge lidar lock, capped charge, scan budget, tracks to Escort Carrier and drones.
7. **Move AMSW/AMSM onto Dock Pilot/Dock Control** (frees ~17k / ~9k) with in-game regression; AMSM shares its job volume. Move this before step 4 if AMS needs new features soon (AMSW has ~2k left).
8. **Later**: hangars, offensive and S&D roles, rest of the test harness.
   > Reply:

## F. Phase details

### F.1 Foundation (every new script)
1. Block scan without tags; heavy reload spread over ticks with a phase counter.
2. Custom Data under `[<Script>: <PB id>]` with topic sections; rewrite keeps player values and other scripts' sections.
3. Storage line 1 is the `I|<EntityId>` copy stamp: pasted or projected copies start fresh.
4. Cached Echo every tick; tick budget shown (instructions, ms).
5. Size check each phase.

### F.2 Binding and IGC
1. `ChannelTag` is the fleet separator; the listener follows it on reload.
2. A free drone binds when the carrier calls on its channel; binding saved, freed on ChannelTag change or `reset`.
3. Unicast tag filter; orders from other carriers ignored.
4. Only true fleet broadcasts are open: enemy reports, and the low-rate position/velocity/intent broadcast.
5. Every send repeats on back-to-back ticks (`RepeatIgcSender`) with sequence dedup (`IgcDedup`).

### F.3 Dock Control (mother)
1. Registers docking ships of any role; assigns connectors; sends dock beacons (pose, velocity, turn share, accel).
2. Never drops a ship: reassign a free connector, or hover and share a connector in a refuel queue.
3. Corridor locks for approach/launch lanes; hover spots spaced by hull.
4. Enables Dock Pilot at launch through the connector; idles (None) when there is no dock traffic.
5. Later: hangars; the shared known-rock list may live here or in the carrier.

### F.4 Dock Pilot (drone)
1. Acceleration-based retreat vs hold (`DockAccelPct` style).
2. Direct dock from a cone; co-moving grids in the mother's box ignored; hold on a beacon jump and slide back onto the axis.
3. Undock/launch: clear the mother, re-enable the Drone script, then turn itself off.
4. Docked: power mode, then turn off the Drone script and itself.
5. Hull from real blocks (also used for hangars later).

### F.5 Drone, escort role
1. Patrol slots around the mother; follow with velocity feedforward; route around her box.
2. Engaging with AI blocks (MissileGuidance `SetupAi` / `Locked` pattern; target from the Flight AI waypoint like TargetControl `ScanFlightAi`) or turrets only (turret target → own flight); leash to the mother; reject self/mother locks.
3. Target lost → return to patrol point. Refuel at 10 % battery/H2 → Dock Pilot. State saved and resumed after recall/refuel/dock.
4. Asteroid look-ahead as in B.11; keep out of AMSM's job volume.

### F.6 Designators (TargetControl, mother)
1. Camera on a script-driven rotor (azimuth) + hinge (elevation); aims at the grid AI's or a turret's target, confirms with a raycast (same entity id), then keeps the lock on the predicted position beyond grid-AI range.
2. Re-acquire like MissileGuidance `LidarAim` (estimate, then random points in the last bounding box, `GoodHit` filter); after N misses fall back to the AI/turret pickup.
3. Charge capped (AMSM `MotherLidar.TickCharge` pattern): `EnableRaycast` off at the cap.
4. Scan budget: scans/s ≤ cameras × 2000 ÷ distance (× RaycastTimeMultiplier); round-robin cameras.
5. Note: TargetControl's current designator cameras keep `EnableRaycast` on all the time; fix with the shared capped-charge helper.

### F.7 Shared code candidates (risk to AMS)
1. `RepeatIgcSender` + `IgcDedup` (already shared): move `Yes`/`No` to `Shared/Common.cs`. Risk none.
2. Copy stamp (`CopiedStore`): `I|` check to `Shared/CopyStamp.cs`; old-save `C|` fallback stays in AMS. Risk low.
3. Fleet binding (AMSW `Comms.cs` / AMSM `DockBeacon.cs` bind parts): binding class with message kinds passed in. Risk medium (AMS wire format and `K|`/`M|` lines must stay identical).
4. Dock beacon sender and dock client: become **Dock Control** and **Dock Pilot** rather than Shared files. Risk high when AMS moves over (step E.7).
5. Point flight (`WorkerFlight`), transit avoidance: Shared once decoupled from AMSW blocks. Risk low-medium.
6. Hull profile: reference point as a parameter; drill-cut fields stay in AMSW. Risk medium.
7. Grid geometry (`ComputeGridBounds`, `ComputeConstructBox`, `ComputeClearApproachDist`, cardinal axes): `Shared/GridGeom.cs`. Risk low.
8. Capped lidar charge (AMSM `MotherLidar`, MotherShip `Paint.cs`, TargetControl `Scan`/`Designate`): small helper. Risk low.
9. Size watch: any shared layer that adds characters to AMSW/AMSM before docking moves out is a blocker.

## G. Open questions

1. Rename the Escort Drones project to Drone now (D.2)?
   > Reply:
2. Carrier option (D.3): separate Escort Carrier, or merge into TargetControl with full minify?
   > Reply:
3. Build order (E): run AMS migration (E.7) before the escort role?
   > Reply:
4. Where the shared known-rock list lives: Dock Control or the carrier/TargetControl?
   > Reply:
