# Grid Systems — Dock Control logic reference

- New MDK2 project (2026-12-31), Grid Systems `cda4d9c`, branch `refactor/consolidate-system-scripts`. Deploy folder `Dock Control`, full minify, **23,703 chars** deployed (Grid Systems `1a88cc2`: per-axis ship sizes).
- Mother side of docking for any role (Combat Drone first; AMS v2 later). Copy-adapted from AMSM `DockBeacon.cs` / `MiningCoord.cs`; current AMSM keeps its own docking. Partner: `Dock Pilot.md`. Plan: `domains/space-engineers/scripts/Roadmaps/Combat Drone.md` (F.3).
- Shared: `Common`, `Mini`, `DockAxes`, `ScriptIni`, `RepeatIgcSender`, `CopyStamp`, `FleetMsg`, `GridGeom`, `DockProtocol`, `EscortProtocol`, `RunStats` (see `Shared.md`).

## Setup
Put it on a PB on the carrier. Nothing else is needed: every connector on the carrier's construct takes ships, except ejectors (ThrowOut) and names containing `[NoDock]`. A ship controller is used for velocity and turn rate; without one the velocity is estimated from position and the turn rate is 0.

## Arguments
1. `launch` — launch every docked ship that has a Dock Pilot. `launch <name>` — only ships whose grid name contains it.
2. `scan` — rescan blocks (also every 10 s while active).
3. `forget` — drop every ship that is not docked from the registry.
4. `call` — carrier call (ECAL broadcast): unbound Combat Drones in range bind to this carrier.
5. `recall` / `recall <name>` — escorts (all, or grid name contains it) go back and dock through their Dock Pilot.
6. `patrol` / `patrol <name>` — escorts drop the recall and return to their patrol slots. `launch` also clears the recall of the ships it launches.

## Custom Data (`[Dock Control: <PB id> ]`, read on compile)
- **Comms**: `ChannelTag` (DOCK; Dock Pilots use the same), `TxTicks` (12), `BeaconTicks` (10).
- **Connectors**: `Tag` (empty = all), `ClearanceMargin` (5 m).
- **Traffic**: `HoverClearance` (25 m), `ShipTimeoutSec` (30), `LaunchLockSec` (60).
- **Sharing**: `Share` (true), `ReadyPct` (95).

## Behavior
1. **Clock and idle**: ticks follow game time (TimeSinceLastRun), so timeouts hold while idle. Update1 while any ship is docking, launching or queued for launch, or a message is still repeating; otherwise UpdateFrequency None. IGC wakes the PB (message callbacks).
2. **Registry** (key: the Dock Pilot PB id): name, dock-connector grid, hull half-sizes per axis (connector frame: width, height, length along its axis; controller frame: right, up, forward; plus its controller forward/up from DSTA; before the first report the legacy size on every axis), last position/velocity (from DSTA), assigned connector, docked frame (approach axis + dock point offset in the connector's axes, AMSM `CaptureMotherDockFrame`). Storage: `I|` copy stamp + one `S|` line per bound ship; flying states restart as Idle after a reload.
3. **Binding / isolation**: an unbound Dock Pilot's DREQ arrives by broadcast on the tag; Dock Control answers with an *offer* (DGNT slot -1) and binds the ship only when a unicast (DSTA or DREQ) comes back. Unbound offers are dropped after 10 s and never lock a connector. All other traffic is unicast to one PB.
4. **Grants** (AMSM `TickDockGrants`): first come first served. A connector is *ready* when it is working, not an ejector, not connected, not assigned to another cleared or launching ship, its lane is not busy, and no other ship's carried-forward position sits in its corridor (clear distance + the incoming ship's full length along the connector axis + HoverClearance + 5 m long; wide by the incoming ship's width/height across the lane (roll matched to the connector's up) + the other ship's half-size toward the lane (by its controller axes; largest half when its orientation is unknown) + 3 m). Corridor lock: a lane is busy while another cleared or launching ship uses this connector or one facing within ~44° (dot > 0.72), as in AMSM. A cleared ship loses its clearance when the connector is gone, not working, connected to another grid, or its corridor gets blocked, and is reassigned or queued. Ships without a connector get waiting spots 1..n in queue order. A DGNT is sent on any change and every 2 s.
5. **Waiting spots**: off the hull face least aligned with any connector lane (Up first on a tie), at half-extent + the ship's half-size along that face's axis + HoverClearance, spaced sideways by 2 × the largest half-size along the sideways axis + 5 m (waiting ships hold her forward/up, so their controller-frame sizes line up with her axes) (1 right, 2 left, 3 further right, ...). Sent box-local so the spot moves and turns with her.
6. **Beacons** (AMSM `SendDockBeaconNow`): every BeaconTicks to each docking or launching ship, repeated back to back: dock pos and approach fwd/up of its connector (docked frame when known, else guessed axis + 0.3 m), her velocity and angular speed, ready flag (cleared and connector free), her box centre/radius/forward/up/half-extents and the clear distance. Waiting ships get the same beacon without a connector (pos = box centre, ready 0).
7. **Never dropping a ship**: a ship keeps its request while it reports; only ShipTimeoutSec of silence drops a flying ship's request and frees its lane. Docked ships stay in the registry; the connector state is checked every 30 ticks (docks by hand are picked up, undocks by hand return the ship to Idle).
8. **Launch**: the ship must be connected and its lane free (otherwise it waits, "launch queued"). Dock Control finds the Dock Pilot PB on the docked ship (same construct as the other connector, Custom Data starting `[Dock Pilot:`), turns it on, then calls `TryRun("launch")` every tick until it succeeds (3 s limit, then "Dock Pilot did not start"). The launch holds the corridor lock and gets beacons until Dock Pilot reports DREL L, or LaunchLockSec. Docked ships unknown to the registry are added when launched.
9. **Connector sharing for refuel**: once a second, if a ship has waited 5 s, no connector is free and no launch is running, the fullest docked ship at or above ReadyPct (lowest of battery charge and hydrogen fill; 1 when it has neither) is launched. Its drone script carries on with its mission.
11. **Escorts** (`Features/Escorts.cs`, plan section H): Combat Drones broadcast ESTA every StatusSec with this PB's id (fleet awareness; others are ignored); an escort silent for ShipTimeoutSec is dropped (docked escorts are off, so they drop too). Once a second each escort gets an MSTA unicast (repeated back to back): her box centre, velocity, box radius, the patrol pole, its slot (index of its grid EntityId in the sorted list of escorts) and slot count, and the mode (P patrol / R recall). The pole is world-fixed: her travel direction when first needed (her Up when still), re-tilted to her travel direction only after it stayed more than 30° off for 5 s at 5 m/s or more. While escorts are registered the PB runs at Update10 (Update1 while messages repeat).
12. **Echo** (cached, 1 s): connectors (free), each bound ship's state, cleared / spot / launch queued, each escort (intent, recall, fuel %, ammo %), last note.
13. **Runtime readout** (`Shared/RunStats.cs`, Flight Systems' format, Grid Systems `cbf200e`): appended to the cached Echo:
```
Local Max
Runtime: 0.1234 Ms
Instructions: 1234

Average
Runtime: 0.0456 Ms
Instructions: 567
```
Runtime = `Runtime.LastRunTimeMs` (the previous run), instructions = this run at the end of Main. Average: rolling, 1/32 per run. Peak: the higher of the current and the previous 200-run window (decays after at most 400 runs). No allocation per run; the text is written only when the Echo is rebuilt. No Task line (Dock Control has no single state). Echo rebuilt once a second while running; at UpdateFrequency None it only runs on IGC or arguments.

## Not built yet
Hangars; the escort registry and commands move to the TargetControl hub later; fleet broadcast; known-rock list; rotating spots with her turn beyond the box frame.

