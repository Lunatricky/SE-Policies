# Escort Drones (31 Dec 2026)

Plan for the Escort Drones scripts in Grid Systems (branch `refactor/consolidate-system-scripts`). Only the scaffold exists; nothing below is built until you approve it. Reply by section and number.

## A. What exists now

1. **Scaffold** (Grid Systems `Escort Drones/`): `Escort Drones.csproj` (MDK2, C# 6, deploy folder `Escort Drones`, newline strip after deploy), `Escort Drones.mdk.ini` / local ini with `interactive=DoNothing`, `Program.cs` (wires only; placeholder Main that echoes), `UseCases/EscortMission.cs` (empty placeholder), `Features/StatusEcho.cs` (cached Echo), link to `Shared/RepeatIgcSender.cs`. Solution entry in `GridSystems.sln`. Deployed size 460 chars.
2. **Hive Systems (SmartGridAI) is what we reuse knowledge from, not code.** Grid Systems `SmartGridAI/` (copied from Lunatricky/SmartGridAI master `509afa5`, 15,038 chars) is one `Program.cs`: blocks found by fixed names (Remote Control, `AI Offensive (Combat)`, `AI Flight (Move)`), turret lock beats IGC targets, targets relayed on the open `TARGET_COORDS` broadcast and home on `HOME_COORDS` (home set by a GPS argument), 5 s cooldowns, 1 km home radius, RC autopilot to the target or home, AI Flight behavior toggled when turrets lock. It has **no** formation, patrol pattern, docking, binding, escort slots or repeated IGC sends (one send per run). `CombatBroadcast.cs` is unused.
3. **Unmerged Hive branches** in Lunatricky/SmartGridAI: `Drone_Distribution` (Apr 2026, start of a modular refactor: DroneState, DroneStateMachine, DroneLogic, VectorServices, WorldCoordinates) and `radar_logic` (Apr 2026, radar IGC + BurstBroadcast; last commit "Burst IGC no longer works"). Lunatricky/FlightSystems has no Hive code.
4. **Design notes** (`research/02-combat-hive-prompt.md`, a research prompt, not built): independent Formation / Stance / Mission axes, the AI Offensive intercept pipeline (predicted intercept as threat point, then prefer a live lidar/turret lock), bind to the first mother packet, ammo check, orphan minefield. Escort Drones keeps only what fits the escort-only mission (B).

## B. Decisions already made (from your answers)

1. Port all AMS lessons **except** stuck logic (no stuck alarm or unstuck probes for now).
2. Carrier never drops a drone: if its connector is gone or busy it assigns a free connector, or the drone hovers and shares a connector with another drone for refuel.
3. Mission is only escorting the mother. Top states: **Engaging, Patrol, Refuel, Dock**, each with substates.
4. Autonomous drones: no LCDs, no block tags, a short cached Echo plus status sent to the carrier.
5. Hull measured from real blocks (AMS ladder lesson); kept for later hangar landings.
6. Shared code in Grid Systems `Shared/` when it makes sense (like `SeatHold.cs`).
7. Offensive / search-and-destroy later as separate scripts, to stay under the character limit.

## C. Project layout (recommendation; your call)

1. **Two scripts: Escort Drones (drone PB, scaffolded now) + a small carrier-side script** (e.g. `Escort Carrier`, a new MDK2 project next to it, scaffolded once you agree). I'd go with this.
   - AMSM is at 95,544 chars, so carrier logic cannot fit there.
   - MotherShip (missile mother, 54,407) has room, but that would tie missile and drone code and budgets together; a carrier that is also an AMS mother or a missile mother just runs one more PB.
   - Options: 1 separate carrier script (recommended). 2 carrier inside MotherShip. 3 one script with a Role=Drone/Carrier switch (simplest setup, but both halves share one 100k budget).
   > Reply:
2. Project name and deploy folder stay `Escort Drones` (with a space, like `Flight Systems`). Plain PB arguments (`dock`, `patrol`, `reset` …), no prefixes.
   > Reply:

## D. Phases

### Phase 1 — Foundation (drone)
1. Block scan without tags: controller (remote/cockpit facing forward), connector(s), thrusters, gyros, batteries/tanks, antenna, sensor, AI Offensive + AI Flight blocks, cameras. Spread heavy reload over a few ticks (phase counter).
2. Custom Data under a header `[Escort Drones: <PB id>]` with topic sections (Flight, Docking, Patrol, Engage, Comms); rewrite keeps player values and other scripts' sections.
3. Storage with the `I|<EntityId>` copy stamp as line 1: a pasted or projected copy starts fresh (no binding, no state).
4. **Hull from real blocks**: measure the construct from its block cells (subgrids included), ladder check and add-on trim as in AMSW, reported as left/right/up/down/front/back extents from the controller and from the connector. Used for docking clearance, patrol slot spacing and (later) hangars.
5. Cached Echo every tick (state, substate, bound carrier, fuel, last note); no LCD output.
6. Size check each phase; target a comfortable margin under 100k.

### Phase 2 — Binding and IGC
1. `ChannelTag` is the fleet separator; the broadcast listener follows it on reload.
2. A free drone binds when the carrier calls on its channel (recall/claim, like AMS RCL/BND); binding (carrier PB, grid, channel) is saved and freed when ChannelTag changes or on `reset`.
3. Unicast tag filter: a unicast whose tag is not this ChannelTag is dropped; orders from other carriers are ignored.
4. Only true fleet broadcasts are open (enemy report: id, position, velocity, time); everything else is unicast or channel-bound.
5. Every send repeats on back-to-back ticks (`RepeatIgcSender`) with sequence-number dedup (`IgcDedup`).
6. Status to the carrier: state, substate, fuel %, ammo flag, target id, position.

### Phase 3 — Carrier side (connectors and beacons)
1. Carrier registers drones, assigns connectors, and sends dock beacons (connector pose, velocity, turn share, accel) like AMSM `DockBeacon`.
2. **Never drop a drone**: if a drone's connector is destroyed, removed or busy, assign another free connector; if none, the drone hovers on a hover spot and shares a connector with another drone in a refuel queue (dock clearance, like AMS shared connectors and dock queue).
3. Hover spots spread around the carrier using each drone's hull, so hovering drones don't collide.
4. Carrier Echo/status only (no LCD unless you ask later).

### Phase 4 — Dock and Refuel
1. Acceleration-based retreat vs hold (`DockAccelPct` style): back off only when connector accel (hull accel + turn at the connector) exceeds a share of the drone's weakest-axis thrust accel; hold from half of it.
2. Direct dock from a cone in front of the connector (no hover-point settle when already lined up).
3. Ignore co-moving grids inside the carrier's box (subgrids, docked drones) in the dock path check; real crossing ships still count.
4. Hold on a beacon jump and slide back onto the connector axis while closing (final-descent geometry from AMSW).
5. Refuel: dock, charge/fill to a threshold, undock, return to the interrupted state.

### Phase 5 — Patrol (escort)
1. Patrol slots around the mother from hull sizes and drone count; follow her with velocity feedforward.
2. Substates: fly to slot, hold slot, return to patrol point after a target is lost, avoid the mother's box (route around it).
3. **State survives recall-style interruptions**: a recall, refuel or dock saves the top state + substate + slot; afterwards the drone resumes it (Storage, survives save/load).

### Phase 6 — Engaging with the grid AI (Offensive AI + Flight AI)
1. Pickup the way MissileGuidance does it (`Domain/Blocks.cs` → `SetupAi`): Offensive AI on, TargetPriority, `UpdateTargetInterval = 0`, `SearchEnemyComponent.TargetingLockOptions = Enemy`, Intercept attack pattern with `GuidanceType.Basic`, `ActivateBehavior` on; Flight AI on, CollisionAvoidance off, SpeedLimit.
2. Lock test as in MissileGuidance `Flight.cs` (`Locked`: combat block working, `FoundEnemyId` has a value); a new enemy id resets the track; reject locks on self or the carrier (as `Fuse.cs` does).
3. Target position/velocity from the Flight AI's `CurrentWaypoint` (TargetControl `TargetStore.ScanFlightAi`: read-only, only when exactly one enemy id, velocity from consecutive waypoints).
4. Leash: engage only within a set distance of the mother; on target lost go to "return to patrol point".
5. Enemy report is the one open fleet broadcast.

### Phase 7 — Designators: hand AI pickup to a lidar lock (keep the lock beyond grid-AI range)
1. **Designator** = camera on a custom rotor (azimuth) + hinge (elevation) turret, driven by the script. Vanilla turrets and Custom Turret Controllers only track within their own range, so a script-driven mount is needed beyond it.
2. Handoff: when the AI locks (Phase 6), aim the designators at the AI's target point, raycast to confirm (same entity id), then keep the lock by raycasting the predicted position (pos + vel x dt) and refreshing position/velocity from each hit.
3. Re-acquire like MissileGuidance `Guidance.cs` → `LidarAim`: raycast the estimate, then random points inside the last bounding box, accept only a good hit on the same id (`GoodHit`). Lost after N misses: fall back to the AI pickup.
4. **Charge capped** (never-unbounded rule, AMSM `MotherLidar.TickCharge` pattern): each designator camera charges only up to a cap (e.g. 2 x lock range), `EnableRaycast` off at the cap, on only to top up.
5. **Scan-rate budget**: a scan to distance d costs d metres of charge and a camera regains about 2 km/s (x RaycastTimeMultiplier), so scans per second <= cameras x 2000 / d. Pick the scan period from the target distance and camera count, round-robin cameras, and show "charging Ns" like TargetControl.
6. Rotor/hinge aim references to read first: Railgun GAU `Features/GauRotors.cs` and GimbalCockpit (rotor control), Auto CTC Setup (CTC wiring). There is no shared rotor-aim code in Grid Systems yet.
7. Shared-code candidates: a capped-charge helper (D Phase 8 item 10), a small target track (TargetControl `TargetStore` Note/Get/Expire with source bits), the hit filter.

### Phase 8 — Shared code (only when it makes sense; each item lists what it needs and the risk to AMS)
1. **`RepeatIgcSender` + `IgcDedup`** (already in Shared). Needs: the `Yes`/`No` consts come from `AmsProtocol.cs`; move them to a tiny `Shared/Common.cs` (Escort Drones defines its own for now). Risk: none (no behavior change; AMS links one more file).
2. **Copy stamp** (`CopiedStore` in `AmsProtocol.cs`). Needs: split the `I|` check into `Shared/CopyStamp.cs`; the old-save `C|` fallback stays AMS-only. Risk: low; AMS old saves must still load.
3. **Fleet binding** (AMSW `Comms.cs` → `Listen`, `Bind`, `TakeBind`, `AcceptOrder`; AMSM `DockBeacon.cs` → `Listen`, `ClaimWorker`, `SendBind`). Needs: a binding class (ChannelTag, bound PB/grid, Storage line, tag filter) with the message kinds passed in, not hard-coded AMS kinds. Risk: medium; Comms mixes binding with job/hover handling and the AMS wire format and `K|`/`M|` Storage lines must stay identical.
4. **Dock beacon sender** (AMSM `DockBeacon.cs` → `TickDockBeacons`, `CaptureMotherDockFrame`, `ResolveMotherDockPose`, `SendDockBeaconNow`). Needs: replace `WorkerEntry` with a minimal "drone + connector" record; the beacon encoder moves out of AMS protocol. Risk: medium.
5. **Dock client** (AMSW `DockingOps.cs` → `OnDockBeaconReceived`, `ConnVel`, `EstimateMotherConnPos`, `MotherDockState`, `TryDirectDock`, `InDockCone`, `TickFinalDocking`, `TickApproachingOrShadowing`, `ComputeHoverDist`, `FindTravelObstacle`, `TickDockPathHold`). Needs: a dock context (controller, connector, thrusters, gyros, settings DockAccelPct/SpeedLimit/InsideObbMaxSpeed/radius) and callbacks instead of AMSW fields (`_state`, `_cfg`, `_blocks`, notes, stuck exemptions); asteroid parts (`IsClearOfAsteroid`, `HoldClearOfDockRock`) stay in AMSW. Risk: **high**: biggest and most recently tuned AMSW code. I'd go with: copy-adapt into Escort Drones first, unify into Shared only after both work, in one pass with an AMS in-game docking retest.
6. **Point flight** (AMSW `FlightControl.cs` → `WorkerFlight`; `Shared/FlightMath.cs` is already shared). Needs: decouple from `WorkerBlocks`. Risk: medium-low.
7. **Transit avoidance** (AMSW `CollisionAvoidance.cs` → `TransitAvoidance`). Needs: drop mining-specific inputs. Risk: low-medium.
8. **Hull profile** (AMSW `Domain/Blocks.cs`: cell profile, ladder check, `TrimHull`, hull extents). Needs: reference point as a parameter (AMSW uses the drill centre and drill-facing controller; drones use controller/connector); the drill-cut fields (`InL`…`WideB`) stay in AMSW. Risk: medium (AMS shaft spacing depends on it).
9. **Grid geometry** (`AmsProtocol.cs` → `ComputeGridBounds`, `ComputeConstructBox`, `ComputeClearApproachDist`, cardinal-axis helpers). Needs: move pure helpers to `Shared/GridGeom.cs`. Risk: low.
10. **Capped lidar charge** (AMSM `MotherLidar.ChargeCap`/`TickCharge` and the "charging Ns" formula repeated in MotherShip `Paint.cs`, TargetControl `Scan`/`Designate`, AMSM `Lidar.cs`). Needs: a small helper class. Risk: low. Note: TargetControl keeps its designator cameras' `EnableRaycast` on all the time (`Domain/Blocks.cs`), which breaks the capped-charge rule; worth fixing when this helper lands.
11. **Size watch**: AMSW is at 97,995 and AMSM at 95,544. Any generalising layer that adds characters to AMS is a blocker for that item.
   > Reply:

### Phase 9 — Later
1. Hangar landings using the measured hull.
2. Offensive and search-and-destroy as separate scripts (Formation/Stance/Mission ideas from the Hive design notes live there).
3. **Test harness**: a separate test world, maybe a headless (Torch/dedicated) server, scripted scenarios; tests run only when you ask.
4. No stuck alarm for now; revisit after in-game tests.

## E. Open questions

1. Carrier script (C.1): separate `Escort Carrier` project, inside MotherShip, or one script with a role switch?
   > Reply:
2. Do drones carry their own Offensive AI + Flight AI blocks (Phase 6), or should engage also work with turrets only?
   > Reply:
3. Designators (Phase 7): on the drones, on the carrier sharing tracks with the drones, or both?
   > Reply:
4. Refuel threshold and what counts as "fuel" (battery %, hydrogen %, both)?
   > Reply:
