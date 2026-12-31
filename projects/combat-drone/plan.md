# Combat Drone (31 Dec 2026, updated 19:30)

Plan for the Combat Drone script (first role: Escort) and the scripts around it, in Grid Systems (branch `refactor/consolidate-system-scripts`). Build steps 1–4 are built (status in section E; Escort role v1 decisions in section H). Test guide: `projects/combat-drone/test-guide.md`. Layout can change later once the scripts are solid; section C gives the numbers to choose with now. Reply by section and number.

## A. What exists now

1. **Scaffold** (Grid Systems `Combat Drone/`, created as Escort Drones in `9e356aa`, renamed in `22c5138`; deploy folder `Combat Drone`): MDK2 project (C# 6, full minify, `interactive=DoNothing`), `Program.cs` wires only, `UseCases/EscortMission.cs` placeholder, `Features/StatusEcho.cs` cached Echo, link to `Shared/RepeatIgcSender.cs`. Deployed 488 chars.
2. **Hive Systems (SmartGridAI)**, reused as knowledge only: one `Program.cs` (15,038 chars, minify none): blocks by fixed names, turret lock beats IGC targets, open `TARGET_COORDS` / `HOME_COORDS` broadcasts, RC autopilot to target or home, AI Flight behavior toggling. No formation, patrol, docking, binding or repeated IGC sends. Unmerged branches `Drone_Distribution` (state-machine refactor start) and `radar_logic` (radar IGC; "Burst IGC no longer works"), both Apr 2026.
3. **Design notes** (`archive/research/02-combat-hive-prompt.md`, not built): Formation / Stance / Mission axes, AI intercept pipeline then lidar/turret lock, bind to first mother packet. Formation/Stance/Mission belong to the later offensive and S&D roles.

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
7. **Combat Drone** is the one multi-role drone script: **Escort** is its first role; offensive and S&D come later as roles (split out only if size demands).
8. **Carrier logic merges into TargetControl**, which becomes the combined-arms targeting hub: shares target information across scripts and grids (drones, missiles, designators). TargetControl switches to **full minify** when the merge happens. No separate Escort Carrier.
9. **Performance**:
   - Idle scripts use `UpdateFrequency.None` and wake on IGC or arguments, or are turned off.
   - Dock Pilot turns the Combat Drone script off once docked, then itself. Dock Control enables Dock Pilot at launch through the connector. Dock Pilot re-enables the Combat Drone script after clearing the mother.
   - Heavy work spread across ticks; each script has a tick budget (instructions and ms shown in Echo).
10. **Fleet awareness**: every role broadcasts position, velocity and intent at a low rate; Dock Control corridor locks for refuel traffic; AMSM shares the mining job volume so escorts keep out of it.
11. **Asteroid look-ahead**:
    - No rough speed cap; only a safety-net slowdown when scans fall behind.
    - Straight paths: long scans (3 km+) along a rotating golden-angle cone (hull bounding radius + margin, widening with distance), tracking the remaining **confirmed clear distance**. Fewer raycasts, early steering at full speed, works with speed mods and after a jump.
    - Curving paths: short, frequent fanned scans. Hull-edge rays.
    - **Rock list** lives in TargetControl (carrier side): each asteroid is stored as its **bounding box only** and the whole box is avoided; no hit-point refinement. Grid AI collision avoidance gives no data.
12. **Autonomous drones**: no LCDs or tags; short cached Echo plus status to the carrier.
13. **Hull = the construct's bounding box used per axis** (width, height, length along the connector axis; decided 31 Dec, 22:45, replacing the real-block walk). Hangar landings may need real blocks later.
14. **Shared code** in Grid Systems `Shared/` when it makes sense (like `SeatHold.cs`).
15. **Offensive and S&D** later, as Combat Drone roles (separate scripts only if size demands).
16. **Test harness** later; its first item: do camera raycasts hit asteroids at 0.5 / 1 / 2 / 3 km, in single player and on a server.
17. **AMS stays as it is.** A docking-free AMS (AMSW/AMSM v2 on Dock Pilot/Dock Control) will be new projects later; old and new are maintained side by side.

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
| Combat Drone (was Escort Drones) | 488 | full | 488 |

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

### C.4 What moving docking out frees (for the later AMS v2 projects; current AMS stays as is)
1. **AMSW**: ~18,700 docking minus ~1,500 for the hand-off to Dock Pilot → **~17,000 freed** (range 14–21k) → about 81k.
2. **AMSM**: ~10,100 minus ~1,000 hand-off to Dock Control → **~9,000 freed** (range 7–12k) → about 86–87k.

### C.5 Proposed scripts (full minify, estimated)
| Script | Now | Later | Main uncertainty |
|---|---|---|---|
| **Dock Pilot** (drone) | **30–40k** | +8–15k hangars | how much AMSW dock code is mining-specific; generic beacon protocol |
| **Dock Control** (mother) | **20–30k** | +8–12k hangars | generic ship registry, corridor locks, known-rock list (new code) |
| **Combat Drone** (Escort role) | **30–40k** | 55–80k with offensive + S&D | turrets-only engage flight, look-ahead, later roles unknown |
| **TargetControl hub** (chosen) = TargetControl + designators + carrier logic + rock list | **50–60k** full minify | | needs full minify (≈ 95–110k at none); rock boxes are small |

## D. Layout (decided 31 Dec)

1. **Docking**: **Dock Pilot** (drone PB, docking and undocking/launch) + **Dock Control** (mother PB, role-agnostic: connectors, sharing, corridor locks, beacons, later hangars). Built new by copy-adapting AMS docking code and proven with Combat Drone first. Current AMSW/AMSM keep their own docking.
2. **Combat Drone**: one multi-role drone script, **Escort** role first; offensive and S&D later as roles; split a role out only if it passes ~85k.
3. **TargetControl hub**: carrier logic (drone registry, slots, recall/launch through Dock Control, status), designators and the rock list merge into TargetControl, the combined-arms targeting hub sharing targets across scripts and grids, missiles included. TargetControl switches to full minify then (36k now at full minify; ~50–60k after).
4. **AMS v2 later**: docking-free AMSW/AMSM v2 as new projects using Dock Pilot/Dock Control; current AMS maintained side by side.
5. **Ease of change later**: script boundaries are cheap to move while the code is partial-class feature files; the **IGC protocols** (Dock Pilot ↔ Dock Control, Combat Drone ↔ TargetControl, fleet broadcast) get versioned message kinds from the start, because those are costly to change once several scripts use them.

### D.1 PBs running per ship (Update rates are planned)
| Ship / state | Docked | Launch / dock | Patrol | Combat |
|---|---|---|---|---|
| Combat Drone ship | **0** (Combat Drone off, Dock Pilot off) | 1 (Dock Pilot) | 1 (Combat Drone, Update10 + short Update1 scan bursts) | 1 (Combat Drone, Update1 while engaging) |
| Mother | Dock Control idle (None) + TargetControl at low rate | + Dock Control active (beacons Update10) | TargetControl | TargetControl with designators (Update1 aim) (+ MotherShip if missiles) |
Plus Flight Systems for the pilot and AMSM when mining.

## E. Build order

1. **Test harness item 1**: camera raycasts vs asteroids at 0.5 / 1 / 2 / 3 km, single player and server.
2. **Low-risk Shared prep**: `Shared/Common.cs` (Yes/No), copy stamp, grid geometry, capped lidar charge. No AMS behavior change; check AMS sizes after.
3. **Dock Control + Dock Pilot** (copy-adapted): beacons, connector assign/share/reassign, corridor locks, launch chain (Dock Control enables Dock Pilot through the connector; Dock Pilot toggles Combat Drone and itself). **Status:** built 2026-12-31: first slice Grid Systems cda4d9c; rest (turning-carrier undock frame, transit avoidance and mother dodge, asteroid hold near the dock) e40a0b0; hull = construct bounding box per axis 1a88cc2 (the real-block walk from e40a0b0 was removed). Hangars stay for later. Logic in projects/grid-systems/logic/dock-control.md and projects/grid-systems/logic/dock-pilot.md.
4. **Combat Drone, Escort role** (v1 decisions in H): binding/IGC, patrol slots, refuel at 10 % via Dock Pilot, engaging with AI blocks or turrets only, fleet broadcast, asteroid look-ahead. **Status:** v1 built 2026-12-31 (Grid Systems 7601297; logic in projects/grid-systems/logic/combat-drone.md, carrier side in projects/grid-systems/logic/dock-control.md).
5. **TargetControl hub**: switch to full minify; carrier logic (drone registry, slots, recall/launch through Dock Control, status, enemy-report relay); rock list (asteroid bounding boxes).
6. **Designators in TargetControl**: rotor/hinge lidar lock, capped charge, scan budget; tracks shared with Combat Drone and missiles.
7. **New AMS v2 projects later** (AMSW/AMSM v2 on Dock Pilot/Dock Control); current AMS stays and is maintained side by side.
8. **Later**: hangars, offensive and S&D roles, rest of the test harness.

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
5. Later: hangars. (The rock list lives in TargetControl.)

### F.4 Dock Pilot (drone)
1. Acceleration-based retreat vs hold (`DockAccelPct` style).
2. Direct dock from a cone; co-moving grids in the mother's box ignored; hold on a beacon jump and slide back onto the axis.
3. Undock/launch: clear the mother, re-enable Combat Drone, then turn itself off.
4. Docked: power mode, then turn off Combat Drone and itself.
5. Hull = construct bounding box per axis (real blocks maybe later for hangars).

### F.5 Combat Drone, Escort role
1. Patrol slots around the mother; follow with velocity feedforward; route around her box.
2. Engaging with AI blocks (MissileGuidance `SetupAi` / `Locked` pattern; target from the Flight AI waypoint like TargetControl `ScanFlightAi`) or turrets only (turret target → own flight); leash to the mother; reject self/mother locks.
3. Target lost → return to patrol point. Refuel at 10 % battery/H2 → Dock Pilot. State saved and resumed after recall/refuel/dock.
4. Asteroid look-ahead as in B.11 (rock boxes from TargetControl avoided whole); keep out of AMSM's job volume.

### F.6 TargetControl hub and designators (mother)
0. Hub: drone registry and patrol slots, recall/launch through Dock Control, status from drones, enemy-report relay, target sharing with Combat Drone and missiles, rock list as asteroid bounding boxes.
1. Camera on a script-driven rotor (azimuth) + hinge (elevation); aims at the grid AI's or a turret's target, confirms with a raycast (same entity id), then keeps the lock on the predicted position beyond grid-AI range.
2. Re-acquire like MissileGuidance `LidarAim` (estimate, then random points in the last bounding box, `GoodHit` filter); after N misses fall back to the AI/turret pickup.
3. Charge capped (AMSM `MotherLidar.TickCharge` pattern): `EnableRaycast` off at the cap.
4. Scan budget: scans/s ≤ cameras × 2000 ÷ distance (× RaycastTimeMultiplier); round-robin cameras.
5. Note: TargetControl's current designator cameras keep `EnableRaycast` on all the time; fix with the shared capped-charge helper.

### F.7 Shared code candidates (risk to AMS)
1. `RepeatIgcSender` + `IgcDedup` (already shared): move `Yes`/`No` to `Shared/Common.cs`. Risk none.
2. Copy stamp (`CopiedStore`): `I|` check to `Shared/CopyStamp.cs`; old-save `C|` fallback stays in AMS. Risk low.
3. Fleet binding (AMSW `Comms.cs` / AMSM `DockBeacon.cs` bind parts): binding class with message kinds passed in. Risk medium (AMS wire format and `K|`/`M|` lines must stay identical).
4. Dock beacon sender and dock client: become **Dock Control** and **Dock Pilot** rather than Shared files. No risk to current AMS (it keeps its own docking); AMS v2 uses them.
5. Point flight (`WorkerFlight`), transit avoidance: Shared once decoupled from AMSW blocks. Risk low-medium.
6. Hull profile: reference point as a parameter; drill-cut fields stay in AMSW. Risk medium.
7. Grid geometry (`ComputeGridBounds`, `ComputeConstructBox`, `ComputeClearApproachDist`, cardinal axes): `Shared/GridGeom.cs`. Risk low.
8. Capped lidar charge (AMSM `MotherLidar`, MotherShip `Paint.cs`, TargetControl `Scan`/`Designate`): small helper. Risk low.
9. Size watch: current AMSW/AMSM are near the limit, so a Shared change goes into them only if it adds no characters; otherwise only the new scripts use the shared version.

## G. Answered (31 Dec, 18:08)

1. Project renamed to **Combat Drone** (Escort is its first role).
2. Carrier logic merges into **TargetControl** (combined-arms targeting hub, full minify then); no separate Escort Carrier.
3. Current AMS stays; **AMS v2** later as new projects, maintained side by side.
4. Rock list: asteroid **bounding box only**, avoided entirely; lives in TargetControl.

## H. Escort v1 decisions (31 Dec, 18:57, all decided)

### H.1 Patrol
1. Hover **1 km** from the mother, spread evenly on all sides: **Fibonacci sphere** slots, **world-fixed** (not tied to her facing, so her turning costs the drones no fuel).
2. Slot index = position of the drone's EntityId in the sorted list of known escorts of the same mother; slot count = escort count.
3. **Tilt toward the direction of travel**: the sphere's pole follows her travel direction, re-tilted only after a **~30° sustained heading change** (hysteresis), so small course changes do not move every slot.
4. **Minimum fuel**: match her velocity and coast; correct only outside a small dead band.

### H.2 Engage
1. Engage on the drone's **own AI-block / turret lock** or **TargetControl's shared target** (the existing broadcast, when usable; TargetControl itself is not changed now).
2. **3 km leash** from the mother; **nearest target** for now (better choice later).
3. Grid AI (Offensive + Flight blocks) flies in combat; turrets-only drones stay on patrol and let the turrets fire without manoeuvring.

### H.3 Return, commands, loss
1. Return to dock through Dock Pilot at **10 % ammo** (weapon inventories vs capacity) or **10 % fuel** (battery / H2).
2. Commands: **launch**, **recall**, **patrol**.
3. Mother jumped or lost → fly to her **last known position**. **Space only** for v1.
4. Asteroid look-ahead as in B.11 with capped camera charge; no stuck logic.

### H.4 How v1 was built (31 Dec, 19:30)
1. **Commands from the carrier go through Dock Control** (smallest clean option): it already has a PB on the carrier, the dock channel tag and the launch command, so it got `call`, `recall [name]` and `patrol [name]`, plus an escort registry. They move to the TargetControl hub when that is built.
2. **Messages** (`Shared/EscortProtocol.cs`, versioned, back-to-back repeats): ECAL carrier call (broadcast), ESTA escort status (broadcast, carries the carrier's PB id), MSTA carrier → escort once a second (her centre, velocity, radius, patrol pole, slot, slot count, mode), EENY enemy report (open).
3. **The carrier computes the pole and the slots** (sorted escort grid EntityIds) so every escort uses the same frame at the same time.
4. **Binding**: Dock Pilot's hand-back is now `launched <Dock Control PB id>`; an unbound drone also binds to the first carrier call.
5. **Shared targets**: TargetControl is not changed; the drone reads MotherShip's existing broadcasts on the MSL tag (`SALVO|TGT`, `GPS`, homing tuple) and other escorts' EENY.
6. **Not in v1**: rock list from TargetControl, AMSM job volume, better target choice, planets.
