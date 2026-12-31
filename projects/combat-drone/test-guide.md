# Combat Drone — Test Guide (31 Dec 2026)

How to test what is built so far (updated 31 Dec, 23:00: test 3.10 per-axis hull box, 3.21 runtime load): Raycast Test, docking (Dock Pilot + Dock Control) and the Combat Drone Escort role v1. Grid Systems branch `refactor/consolidate-system-scripts` (commits up to `1a88cc2`). The full logic of each script is in `projects/grid-systems/logic/` (see section 4).

---

## 1. Project context

### 1.1 Why this exists
1. **AMS lessons**: AMSW/AMSM (mining) taught a lot about docking a drone on a moving carrier: beacons with prediction, retreat/hold when the carrier manoeuvres, a cone for direct docking, routing around the carrier, the hull size (the ladder lesson; now the construct's bounding box per axis), holding clear of asteroids near the dock, tracking a turning carrier while undocking. Those lessons are reused here, without the stuck logic.
2. **Hive replaced**: the old Hive Systems (SmartGridAI) escort script is replaced by Combat Drone. Hive is knowledge only (open broadcasts, fixed names, no docking).
3. **Docking split out to save characters**: AMSW and AMSM sit near the 100k limit. Docking now lives in two separate scripts (Dock Pilot on the drone, Dock Control on the carrier), so drone roles and a later AMS v2 do not each carry it.

### 1.2 Script layout
| Script | Where | What |
|---|---|---|
| **Combat Drone** | drone PB | Multi-role drone script. Role 1: **Escort** (built, v1). Offensive and S&D roles later. |
| **Dock Pilot** | drone PB (second PB) | Flies docking and launch. On only while docking or launching. |
| **Dock Control** | carrier PB | Connectors, queue, corridor locks, dock beacons, launch, refuel sharing; escort registry and the commands `call` / `recall` / `patrol`. |
| **TargetControl hub** | carrier | Later: drone registry, recall/launch, rock list, designators. The current TargetControl is not changed. |
| **Raycast Test** | any PB | Test harness item 1: do camera raycasts hit asteroids at 0.5–3 km. |
| **AMSW / AMSM** | miners / carrier | Untouched (deployed output byte-identical). A docking-free AMS v2 comes later as new projects. |

### 1.3 How they talk
1. **Channel**: one tag, `ChannelTag` = `DOCK` by default, the same on Dock Control, Dock Pilot and Combat Drone. Change it on all three to separate two fleets completely.
2. **Binding**: Dock Pilot's first dock request is a broadcast; the first Dock Control that answers is bound and from then on everything is unicast between those two PBs. Combat Drone binds to its carrier when Dock Pilot hands it back after a launch (`launched <Dock Control PB id>`), or when unbound and the carrier runs `call`.
3. **Versioned messages**: every message is `KIND|1|seq|fields`; a script ignores kinds or versions it does not know. Dock kinds: DREQ, DGNT, DBCN, DSTA, DREL, DPHB. Escort kinds: ECAL, ESTA, MSTA, EENY.
4. **Repeats**: every send repeats on back-to-back ticks (`TxTicks`, 12) because SE only delivers a broadcast after enough consecutive ticks.
5. **Isolation**: all docking and carrier-to-escort traffic is unicast or ID-filtered. Open: escort fleet status (ESTA; the carrier keeps only its own escorts) and enemy reports (EENY). The drone also reads MotherShip's target broadcasts on the `MSL` tag.
6. **On/off chain**: Combat Drone runs Dock Pilot with `dock` → Dock Pilot flies → once docked it turns Combat Drone off, then itself. At launch Dock Control turns Dock Pilot on and runs `launch` → Dock Pilot backs out → turns Combat Drone on and runs `launched <id>` → turns itself off.

### 1.4 Today's decisions (31 Dec)
1. Escort v1: world-fixed **Fibonacci sphere** slots **1 km** from the carrier, slot index by sorted **EntityId**, the sphere's pole **tilted toward her direction of travel**, re-tilted only after a **~30° heading change held for 5 s** (decided). Minimum fuel: match her velocity and coast.
2. Engage on the drone's own AI/turret lock or a shared target; **3 km leash**; **nearest** target; the grid AI flies in combat; turret-only drones keep patrolling.
3. Return to dock at **10 % fuel** (battery/H2) or **10 % ammo**. Commands **launch / recall / patrol** on Dock Control. Carrier jumped or lost → fly to her **last known position**. **Space only**.
4. Hangars stay for a later phase. No stuck logic.

### 1.5 Build order and where we are
1. Raycast Test — built.
2. Shared prep (common code, copy stamp, grid geometry, capped lidar charge) — built.
3. Dock Control + Dock Pilot — built (first slice `cda4d9c`, rest `e40a0b0`: turning-carrier undock, transit avoidance and mother dodge, asteroid hold near the dock; `1a88cc2`: hull = construct bounding box per axis).
4. Combat Drone Escort role v1 — built (`7601297`). **← you are here: testing.**
5. TargetControl hub — next.
6. Designators in TargetControl.
7. AMS v2 projects.
8. Later: hangars, offensive and S&D roles, the rest of the test harness.

### 1.6 Not built yet
Hangars; TargetControl hub (rock list, recall/launch from there); designators; AMS v2; avoiding AMSM's job volume; better target choice than nearest; planets/gravity.

---

## 2. Test setup

### 2.1 Carrier (test mother)
1. Large grid with at least **2 connectors** (3 for the queue tests), a **remote control or cockpit** (for velocity and turn rate), power, an antenna (for the server and long ranges).
2. One PB with **Dock Control**. Recompile once so it writes its Custom Data.
3. For shared-target tests: MotherShip + TargetControl as you already use them (tag `MSL`).
4. Connectors named `[NoDock]` or set to throw out are not used.

### 2.2 Drone (test escort)
1. Small or large grid with a **connector** (name it `Dock` if it has more than one), **thrusters on all six sides**, gyros, a **remote control**, batteries (and H2 tanks if used), an antenna.
2. **PB 1: Combat Drone**, **PB 2: Dock Pilot**. Compile Combat Drone first (it writes the `[Combat Drone: ...]` header that Dock Pilot looks for), then Dock Pilot.
3. A **sensor** (strongly advised: it watches the docking path and feeds transit avoidance).
4. Forward **cameras** (same direction as the remote control's forward) for the asteroid look-ahead.
5. Grid AI drones: **Offensive AI block + Flight AI block** (set your attack pattern on the Offensive block). Turret-only drones: turrets only.
6. Weapons with inventories (for the ammo %).

### 2.3 Custom Data keys that matter (defaults)
| Script | Section / key | Default | Notes |
|---|---|---|---|
| all three | Comms / `ChannelTag` | DOCK | Same on carrier and drones. |
| all three | Comms / `TxTicks` | 12 | Back-to-back repeats. |
| Dock Control | Traffic / `HoverClearance` | 25 m | Waiting spots above the hull. |
| Dock Control | Traffic / `ShipTimeoutSec` | 30 | Silent ship/escort dropped. |
| Dock Control | Sharing / `Share`, `ReadyPct` | true, 95 | Refuel sharing. |
| Dock Pilot | Blocks / `Controller`, `Connector`, `Sensor` | empty = auto | Name parts. |
| Dock Pilot | Docking / `DockAccelPct` | 50 | Retreat threshold. |
| Dock Pilot | Docking / `InsideObbMaxSpeed` | 3.5 m/s | Inside the carrier's box. |
| Dock Pilot | Transit / `CruiseSpeed`, `DeepSpaceSpeed` | 20, 100 m/s | Way in. |
| Dock Pilot | Launch / `UndockDist` | 14 m | Least back-out distance. |
| Combat Drone | Escort / `PatrolDist`, `Leash` | 1000, 3000 m | |
| Combat Drone | Escort / `PatrolSpeed`, `DeadBand`, `LostSec` | 40 m/s, 40 m, 10 s | |
| Combat Drone | Supply / `FuelPct`, `AmmoPct` | 10, 10 | Set higher (e.g. 90) to test the return quickly. |
| Combat Drone | Targets / `TargetTag` | MSL | Empty = off. |
| Combat Drone | LookAhead / `Camera`, `ScanRange`, `SpeedLimit` | empty, 3000 m, 100 m/s | |
| Raycast Test | Scan / `Distances`, `MaxRange` | 500,1000,2000,3000 / 5000 | |

### 2.4 What to capture on any failure
1. A **manual save** right after it happens (a new name; never overwrite your main save).
2. **PB Detailed Info** (Echo) of every script involved: copy the text or screenshot it.
3. The **Custom Data** sections of each PB.
4. **Screenshots** of the scene (drone, carrier, connector, rock).
5. The time and what you did just before.

---

## 3. Tests

### 3.1 Raycast Test, single player
- **Goal**: do camera raycasts hit asteroids at 0.5 / 1 / 2 / 3 km? The look-ahead depends on it.
- **Steps**: 1) A ship with a camera and a PB running Raycast Test. 2) Aim the camera at an asteroid; note the real distance. 3) Run `scan`. 4) Repeat parked at about 400, 900, 1,900 and 2,900 m.
- **See**: one result per distance in Detailed Info and in `[Raycast Test Results]` in Custom Data.
- **Pass**: hits at every distance past the rock surface; misses when the rock is farther than the distance.
- **Fail / capture**: the results section, the camera's distance to the rock, a screenshot.

### 3.2 Raycast Test, server
- **Goal**: the same on the dedicated/Torch server, where the server's copy of the voxels is used.
- **Steps**: 1) As 3.1, parked. 2) Again right after flying in. 3) Once with no player near the asteroid.
- **Pass**: same hits as single player. **Fail**: note which case missed; capture the results section.

### 3.3 Basic dock
- **Goal**: the core loop works on a still carrier.
- **Steps**: 1) Drone parked 300 m from the still carrier. 2) Run `dock` on Combat Drone.
- **See (Dock Pilot Echo)**: Requesting → Approaching (`To high approach N m`, `Routing around mother` if needed) → Final descent → Docked. Then both drone PBs turn off.
- **Pass**: connected; batteries on Recharge, tanks on Stockpile; Dock Control shows the ship Docked.
- **Fail / capture**: Dock Pilot and Dock Control Echo, Custom Data, save.

### 3.4 Launch
- **Goal**: Dock Control launches; the drone backs out and gets its script back.
- **Steps**: run `launch` on Dock Control.
- **See**: Dock Pilot turns on → Launching → back-out → `Launched: handed back`; Combat Drone shows `Launched: back in control`, then Patrol.
- **Pass**: clear of the carrier, Dock Pilot off, Combat Drone on and bound (Echo `Carrier: <id>`).

### 3.5 Moving, accelerating and turning carrier
- **Goal**: docking follows the carrier.
- **Steps**: 1) Carrier at a steady 30–60 m/s, dock. 2) Accelerate the carrier hard during the approach. 3) Turn slowly during the final descent.
- **See**: steady speed → normal dock. Hard acceleration → retreat to the shadow point, then back to the hover point. Turn → hold (offset kept) / slide back onto the axis, then dock.
- **Pass**: docks without touching the hull. **Fail**: capture Echo at the moment it went wrong.

### 3.6 Queue, locks and refuel sharing
- **Goal**: more drones than free connectors.
- **Steps**: 1) Two connectors, three drones; `dock` all three. 2) With both connectors taken and the third waiting, let the docked ones charge.
- **See**: Dock Control Echo `(cleared)` for two, `(spot 1)` for the third (Dock Pilot `Waiting`). Two connectors facing the same way → one at a time (corridor lock). After 5 s waiting with no free connector, the fullest docked drone at ≥ 95 % is launched (`Sharing: Launch: 1 ship(s)`).
- **Pass**: no collisions; the waiting drone docks after the launch.

### 3.7 Failure paths
1. **Dock Pilot turned off mid-approach**: Combat Drone's watchdog takes the ship back after 10 s (`Dock Pilot quiet: back in control`), overrides cleared, dampeners on.
2. **Carrier PB (Dock Control) removed or off**: Dock Pilot gets no beacons → hands back with `dockfail` after `DockTimeoutSec` (60 s). Combat Drone carries on, then (carrier silent) goes `To last known`.
3. **Connector removed during the approach**: Dock Control reassigns another one (`Connector reassigned` on Dock Pilot) or gives a waiting spot.
- **Pass**: never stuck with overrides on; the ship is always handed back.

### 3.8 Turning-carrier undock (new)
- **Goal**: the launch tracks a carrier that turns or accelerates.
- **Steps**: dock; turn the carrier at a steady rate (and once while accelerating), then `launch`.
- **See**: Launching; the drone backs out along the connector axis as it turns with her.
- **Pass**: it never scrapes the hull and ends clear (`Launched: handed back`). **Fail**: screenshot from outside plus Echo.

### 3.9 Obstacle avoidance on the way in (new)
- **Goal**: transit avoidance and the mother dodge.
- **Steps**: 1) Park a small grid or an asteroid between the drone and the carrier, `dock` from 1–2 km. 2) Fly the carrier toward the waiting drone at more than 10 m/s.
- **See**: a sidestep note from avoidance, then `To high approach`; with the carrier closing: `Dodge mother (N m/s)`.
- **Pass**: no contact; it resumes the approach. Beyond 2 km with no rocks it uses DeepSpaceSpeed.

### 3.10 Per-axis hull box (new)
- **Goal**: the hull is the construct's bounding box measured per axis (width, height, length along the connector axis), never one radius, so long thin drones are not treated like big spheres.
- **Steps**: 1) Dock a long, narrow drone (e.g. 3 × 3 × 15 m) and a square one. 2) Recompile Dock Pilot, Dock Control and Combat Drone. 3) Watch the hover point, the waiting spots and two drones docking on neighbouring connectors.
- **See**: Dock Pilot Echo `Hull box W x H x L m (W x H x L, connector axis)`; Combat Drone `Hull box W x H x L m (W x H x L)` (controller frame). The long drone's hover point and waiting spot are spaced by its real width/length, not by its diagonal.
- **Pass**: no contact with the carrier or each other; neighbouring lanes are not blocked by a thin drone's diagonal. Note: a ladder or antenna mast now counts as part of the box (by design; hangar landings may need real blocks later).
- **Fail / capture**: both Echos, Dock Control Echo, screenshots of the spots and lanes, a save.

### 3.11 Asteroid near the dock (new)
- **Goal**: a rock next to the connector is not treated like a grid.
- **Steps**: park the carrier with an asteroid within ~20 m of a connector's approach path; `dock`.
- **See**: the drone holds about 2 m clear of the rock instead of waiting forever; speeds near the spot stay low for 20 s (cooldown).
- **Pass**: docks or holds clear without grinding the rock.

### 3.12 Escort: binding and carrier call
- **Steps**: 1) Launch a drone from Dock Control (binds automatically). 2) Paste a second drone in space near the carrier, recompile its Combat Drone, run `call` on Dock Control.
- **See**: Combat Drone `Carrier: <id>, N m, slot i/n`; Dock Control lists `* <drone name>: Patrol fuel ..% ammo ..%`.
- **Pass**: both bound; a drone with another ChannelTag ignores the call.

### 3.13 Escort: patrol slots, coasting and tilt
- **Goal**: even spread at 1 km, minimum fuel, tilt to the travel direction.
- **Steps**: 1) 3–6 drones patrolling a still carrier. 2) Carrier at a steady speed. 3) Turn the carrier 15° (no re-tilt expected), then 45° and hold the new heading for more than 5 s (re-tilt expected).
- **See**: `Patrol (on station, coasting)` most of the time; slots spread around her; slot 1 ahead when she moves. After a 15° turn the slots stay put; after 45° for 5 s they move once to the new direction.
- **Pass**: thrusters mostly silent while coasting; no two drones share a slot. **Fail**: capture all Echos and a screenshot from far out.

### 3.14 Escort: engage with grid AI
- **Steps**: spawn an enemy within 2 km of the carrier.
- **See**: `Intercept` while there is a target but no lock, then `Engage` once the Offensive block locks (Flight AI on). Another escort's EENY or a MotherShip salvo target also starts Intercept.
- **Pass**: drones engage; after the kill they return to Patrol.

### 3.15 Escort: turret-only drone
- **Steps**: drone without AI blocks; enemy in turret range.
- **See**: stays `Patrol`; turrets fire; `(turrets only: no combat flight)` in Echo.
- **Pass**: no manoeuvring toward the target.

### 3.16 Escort: leash
- **Steps**: enemy at 4–5 km from the carrier, or an enemy that runs away.
- **See**: no Engage beyond 3 km; a drone that crossed 3 km drops the Flight AI and returns to Patrol.

### 3.17 Escort: return at 10 % fuel or ammo
- **Steps**: set `FuelPct` or `AmmoPct` to 90 on one drone and recompile (or empty its weapons).
- **See**: `Docking` → Dock Pilot docks it → both PBs off.
- **Pass**: docks on its own; Dock Control's sharing can launch it again when it is full.

### 3.18 Escort: recall / patrol / launch
- **Steps**: `recall` on Dock Control (all), then `launch`; then `recall <name>` and `patrol <name>` before it reaches the carrier.
- **See**: Dock Control `(recall)` on the escort; drones go Docking. `patrol <name>` does not stop a dock already in progress (Dock Pilot flies); after the next launch they patrol.
- **Pass**: everyone docks on recall and patrols after launch.

### 3.19 Escort: carrier jumped or lost
- **Steps**: jump the carrier away (or turn off Dock Control).
- **See**: after `LostSec` (10 s): `To last known`; drones fly to her last position + their slot offset and brake there.
- **Pass**: they wait there; when she is back in range (or Dock Control is on again), they return to Patrol.

### 3.20 Escort: asteroid look-ahead
- **Steps**: carrier flying at 50–100 m/s toward an asteroid field with drones patrolling or moving to their slots.
- **See**: `Look-ahead: N cam, clear X m, rocks K`; `Rock ahead N m` when a rock is seen; drones go round it.
- **Pass**: no drone hits a rock; speed is capped only when the clear distance drops (scans behind). **Fail**: capture Echo, the camera layout and a save.

### 3.21 Runtime load: 3–4 drones docking at once
- **Goal**: know what docking costs on a server before the fleet grows.
- **Steps**: 1) Carrier with 3–4 connectors, 3–4 drones 300–500 m out. 2) Run `dock` on all of them within a few seconds. 3) Watch each PB's Detailed Info during the approach and the final descent; note the numbers again at launch (`launch` on Dock Control). 4) Repeat on the server.
- **See**: at the end of each Echo (Dock Pilot, Dock Control, Combat Drone):
  ```
  Local Max
  Task: Approaching
  Runtime: 0.1234 Ms
  Instructions: 1234

  Average
  Runtime: 0.0456 Ms
  Instructions: 567
  ```
  (Dock Control has no Task line.) Average is rolling; Local Max is the highest of the last 200–400 runs and its Task is the state it happened in.
- **Note down**: average and peak ms plus instructions per script, single player and server, and the Task at the peak.
- **Compare**: the game's hard limit is 50,000 instructions per run (the script stops with "too complex" above it). Server PB limiter plugins usually throttle or switch off a PB whose *average* runtime stays above a set budget, often somewhere around 0.3–1 ms per tick; ask for your server's exact setting. Dock Pilot runs at Update1 only while docking, Dock Control at Update1 only while ships dock or launch.
- **Pass**: every average well under your server's budget and peaks far below 50,000 instructions. **Fail / capture**: the Echo of the script with the highest numbers, how many drones were docking, and a save.

---

## 4. Known limits / not yet built, and where the logic lives

### 4.1 Known limits
1. The hull is the construct's bounding box: masts, ladders and other add-ons make it bigger (no real-block trim; hangars may need it later).
2. A voxel ahead after 4 m during a launch hands the ship back early (no transit back-out).
3. Look-ahead: one raycast per tick; a cone miss is taken as clear to that distance; cameras must face the remote control's forward; on short legs the drone does not turn its nose, so look-ahead can lag when moving sideways (speed is then capped low).
4. Ammo % = weapon inventory volume vs capacity (approximate per ammo type).
5. Drone `patrol` only clears a local recall; the carrier's `recall` wins on its next message.
6. Space only; no planet/gravity behaviour.
7. Target choice is nearest only; the grid AI chooses its own lock (Closest priority).
8. Hangars, the TargetControl hub, the rock list, designators and AMS v2 are not built.

### 4.2 Logic docs (MD files)
- `projects/grid-systems/logic/combat-drone.md`
- `projects/grid-systems/logic/dock-pilot.md`
- `projects/grid-systems/logic/dock-control.md`
- `projects/grid-systems/logic/raycast-test.md`
- `projects/grid-systems/logic/shared.md`
- Plan: `projects/combat-drone/plan.md`
