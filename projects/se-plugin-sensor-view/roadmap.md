# SE Sensor View — Phased Development Roadmap

- **Target Repo:** `C:\Users\[UserName]\source\repos\SE-plugin-SensorView`
- **Policies:** Read [`../../categories/coding/domains/space-engineers/common-rules.md`](../../categories/coding/domains/space-engineers/common-rules.md) and [`../../categories/coding/domains/space-engineers/plugins/plugin-guidelines.md`](../../categories/coding/domains/space-engineers/plugins/plugin-guidelines.md) first.
- **Execution Mode:** Phased development coordinated via `grok-bridge.exe` strictly confined to `C:\Users\[UserName]\source\repos\SE-plugin-SensorView`.

---

## Completed Roadmap (All Phases 1–6 Complete — Ready for In-Game Testing)

- **Phase 1 (`7f68e1b`):** Persistent 3D color-coded trails, velocity vectors, 2D HUD telemetry tags, offline SP slow-motion (`1.0x`–`0.1x`, Pause, `+1` tick step), settings UI & XML persistence.
- **Phase 2 (`4851b6e`):** War Thunder DX11 Sensor View shader pass (muted purplish-slate world + glowing team-colored grid highlights, terrain occlusion + `Ctrl+Alt+X` X-Ray toggle) and B1 custom missile impact detection (destruction, sudden deceleration `>= 35 m/s` from `> 40 m/s`, or `>= 2` block loss while moving `> 15 m/s`).
- **Phase 3 (`626da63`):** Torch server companion (`SensorViewServer`) streaming server-truth tracks (15 Hz, up to 15 km) and impact events over channel `49271`, installed on both Pulsar client and Torch server on the user's PC.
- **Phase 5A-Live (`f2be677`, `2c7f767`):** Live block-accurate 3D grid silhouettes via `VRage.Render11` + `SensorMesh.hlsl` (with large-grid 65,536-actor traversal fix, LOD0 merged-mesh fallback, occlusion + X-Ray, and OBB fallback) — tested & verified in-game.
- **Phase 5B (`a787ab7`, on `main` for Pulsar testing):** Event-driven post-hit block damage & destruction heatmap (`DamageHeatmapManager.cs`, instanced `SensorHeatmap.hlsl`, `Ctrl+Alt+H` toggle, yellow/orange/red penetration overlay).
- **Phase 4A (`102df99`, merged onto `main` from staged `a10dc7c`):** Binary `.svreplay` format (now v2: adds `PhaseChange` events carrying Phase 6B `PhaseRgba` and `BallisticImpact` events; v1 files still readable), greedy-merged outer-hull proxy mesh snapshots, client SP background recorder (`Ctrl+Alt+R`, Auto-Record / Proxy Meshes checkboxes + Replay Rate slider in Settings, top-left `REC mm:ss` badge), and round-trip test `Tests/ReplayRoundTrip` (`dotnet run -c Release` -> PASS).
- **Phase 4B (`5b262aa`, on `main`):** Client replay playback engine (`ReplayPlaybackSession`, `ReplayPlaybackManager`) with zero Havok mutation, O(log N) forward/backward scrubbing, speed presets (`0.05x–4.0x`), frame stepping, reverse playback, dual-run compare (`StartTime` / `FirstImpact` alignment), delta-follow spectator camera, 3D ghost renderer (`ReplayRenderer`: proxy hull meshes, accumulated block damage, reconstructed trails, velocity vectors, impact & ballistic-impact markers), compact bottom-center timeline scrubber HUD with impact ticks (`ReplayHudRenderer`), and `ReplayBrowserScreen` (`Ctrl+Alt+L` or Settings -> `Replays...`). Extended `Tests/ReplayRoundTrip` passes all round-trip, forward/backward scrub, and dual-run alignment checks.
- **Phase 4C (`266be48`, on `main`):** Torch server background `.svreplay` recorder (`ServerReplayRecorder.cs`, linked directly to `ReplayFormat.cs`/`ReplayWriter.cs` with zero duplication, buffered async I/O, server-truth positions & B1/missile impacts, safe finalization on stop/unload/dispose, `AutoRecordReplays`/`ReplayRecordRateHz`/`ReplayStoragePath` in `ServerConfig.cs`, and admin commands `!svrec start [name]`, `!svrec stop`, `!svrec status`) + friends-hosted Co-op Review Timeline Sync (`CoopReplaySync.cs`, packet `0x10` on channel `49271`, state-change + ~4 Hz playback heartbeat, auto-load + missing-file HUD notice, independent 360° cameras, `SyncCoopReplayTimeline` config toggle, `ReplayBrowserScreen` toggle/status button, and `CO-OP HOST`/`CO-OP SYNC` HUD badge).
- **Phase 6A (`1e56205`, on `main`):** 3D target-lock lines (pilot, AI Offensive/Defensive, turret & CTC with mutual `A <-> B` lock merging and midpoint HUD tags), turret/CTC aim lines with first-order predicted intercept pips, 8-rib missile seeker cones, and automatic Closest Point of Approach (CPA) surface miss-distance tracking & persistent callouts (`CPA: X.Xm @ T+X.Xs`), with 4 individual Settings toggles.
- **Phase 6B (`d660505`, on `main`):** opt-in PB script phase protocol (`Echo("[SV:PHASE]")` / `SV_PHASE: X` in DetailedInfo, or `[SensorView] Phase=X / Color=#RRGGBB` in CustomData, polled every 10 ticks), per-segment phase-colored trails with built-in MissileGuidance/FlightSystems palette and hashed custom colors, HUD `Name [PHASE]` badge, and the *Script Phase-Colored Trails* Settings toggle.
- **Phase 6C (`372b701`, on `main`):** throttled (6 Hz) range overlays for antennas & beacons (`MyRadioAntenna`, `MyBeacon`) with expanding/collapsing ON/OFF stealth pulse indicators, turret & CTC engagement spheres (`MyLargeTurretBase`, `IMyTurretControlBlock`, capped at 64 nearest), and exact asymmetric oriented sensor detection boxes (`MySensorBlock`), with 3 Settings toggles (`ShowAntennaRanges`, `ShowTurretRanges`, `ShowSensorZones`, all default `false`).

> **Testing Gate:** Wait for the user's feedback from their first in-game test of Phases 1–3 before starting Phase 4 (or start Phase 4A once the user gives the green light). Any fixes from that test become Phase 3.5 before Phase 4A.

---

## Phase 4 — Replay Recorder & Instant-Rewind Timeline Scrubber

Goal: Record battles and missile tests as compact state snapshots so you can scrub forward and backward smoothly in a single-player world (or friends-hosted co-op world) with full 360° spectator camera control — no War Thunder checkpoint lag and no touching the live Torch server.

### Phase 4A — Binary `.svreplay` Format & Client SP Recorder
- **Deliverables:**
  - Versioned binary replay format (`.svreplay`) stored in `%APPDATA%\SpaceEngineers\Storage\SensorViewReplays\`.
  - Header: format version, world/planet metadata, record rate (15–60 Hz configurable), start timestamp, entity table (ID, name, grid size, initial faction/relation, bounding/hull metadata).
  - Frame stream: delta/keyframe state snapshots (position, orientation quaternion, linear velocity, block count, alive/removed state) + discrete events (missile spawns, B1 impact markers, detonations) + seek index table for O(1) instant scrubbing.
  - Client hotkey + settings controls to Start / Stop / Auto-record a run in single-player, with HUD recording indicator (`REC 00:42`).
- **Acceptance Criteria:**
  - `dotnet build SESensorView.sln -c Release` passes with 0 errors, 0 warnings.
  - Unit/round-trip verification test writes and reads a multi-entity `.svreplay` file and verifies exact seek-to-timestamp interpolation.

### Phase 4B — Client Playback Engine, Timeline Scrubber & Dual-Run Compare
- **Deliverables:**
  - Offline replay playback mode (runs in any SP world — empty test world or same map so terrain aligns) that renders recorded entities, trails, velocity vectors, impact markers, and HUD telemetry as Sensor View ghosts without mutating live Havok physics.
  - Smooth timeline scrubber HUD/controls:
    - Play forward / reverse, Pause, speed presets (`0.05x`, `0.1x`, `0.25x`, `0.5x`, `1x`, `2x`, `4x`), `±1` tick step, and direct timeline drag/jump with instant backward scrubbing.
    - Full 360° free spectator camera at full framerate even when paused or scrubbing, plus optional entity lock/orbit camera.
  - **Dual-run comparison:** Load a second `.svreplay` file aligned by start time (or impact time) with distinct ghost tinting so two missile guidance tweaks can be compared side by side in 3D.
- **Acceptance Criteria:**
  - `dotnet build SESensorView.sln -c Release` passes with 0 errors, 0 warnings.
  - Scrubbing backward/forward across spawns and impacts leaves no stale trails, orphaned ghosts, or memory leaks.

### Phase 4C — Torch Background Recorder & Co-Op Review Sync
- **Deliverables:**
  - **Torch server background recorder (`SensorViewServer`):** Optional server-side recording of live skirmishes to `.svreplay` (using server-truth positions past sync range), controlled via `SensorViewServer.cfg` and Torch admin commands (`!svrec start|stop|status`). Zero live playback on the server.
  - **Co-op review timeline sync:** In a friends-hosted SE co-op world (not dedicated server), everyone loads the same `.svreplay` file locally and the host broadcasts lightweight timeline sync packets (timestamp, playback speed, play/pause state) so all viewers watch the same moment while flying their own cameras freely.
- **Acceptance Criteria:**
  - Both `ClientPlugin` and `TorchPlugin` build cleanly with 0 errors, 0 warnings.
  - Server recording adds negligible tick overhead and cleans up file handles cleanly on server stop/unload.

---

## Phase 5 — True Per-Grid Silhouettes & Post-Hit Damage Heatmap

Goal: Upgrade the War Thunder visual look from glowing bounding boxes to actual ship/missile geometry silhouettes and show exactly where a salvo hit.

### Phase 5A — Simplified Per-Grid Mesh Silhouettes
- **Deliverables:**
  - Extract and cache simplified per-grid block/hull geometry (coarse voxel/chunk or merged block-box mesh) on grid discovery and invalidate only when block count changes.
  - Render flat glowing team-colored ship silhouettes in the DX11 Sensor View pass with terrain occlusion and `Ctrl+Alt+X` X-Ray toggle.
  - Store compact silhouette geometry snapshots in `.svreplay` so recorded ships bank, roll, and lose chunks visually as you scrub across impacts.
- **Acceptance Criteria:**
  - Graceful fallback to OBB bounding boxes if mesh extraction or GPU buffer creation fails.
  - Zero per-frame GPU buffer reallocation for undamaged grids; 0 errors/0 warnings build.

### Phase 5B — Post-Hit Damage & Destruction Heatmap
- **Deliverables:**
  - Track per-grid block delta snapshots (damaged / deformed / destroyed blocks) before and after impact events.
  - Toggleable post-hit damage heatmap overlay (yellow = damaged, orange = heavy damage, red = destroyed/missing) visible in live Sensor View and replay playback so penetration and blast radius can be inspected without flying inside the wreck.
- **Acceptance Criteria:**
  - Toggleable in Settings/hotkey; clean disposal on world unload; 0 errors/0 warnings build.

---

## Phase 6 — Combat, Guidance & Script Telemetry Overlays

Goal: Make Sensor View an end-to-end debugging workbench for `MissileGuidance`, `Flight Systems`, turret defense, and stealth/EW testing.

### Phase 6A — Targeting, Seeker Cones & Miss-Distance (CPA)
- **Deliverables:**
  - Optional 3D overlays for turret/CTC aim lines, missile seeker cones, and predicted intercept points.
  - Automatic **Closest Point of Approach (CPA)** calculation and persistent miss-distance callout (`CPA: 14.2m @ T+8.4s`) whenever a tracked missile passes a target without impacting.
- **Acceptance Criteria:**
  - Toggleable per overlay in Settings; zero per-frame allocations; 0 errors/0 warnings build.

### Phase 6B — PB Script Phase-Colored Trails Protocol
- **Deliverables:**
  - Lightweight, opt-in tag convention (e.g., a compact Custom Data section or PB `Echo` / grid-name/block-tag convention — **no changes required to existing scripts unless opted in**) allowing `MissileGuidance` and `Flight Systems` to report their active phase:
    - `MissileGuidance`: `DETACH`, `BOOST`, `CRUISE`, `LOCK`, `TERMINAL`
    - `Flight Systems`: `ORBIT_CLIMB`, `AUTO_LAND`, `DOCK`, `HOLD`
  - Trail segments automatically shift color by phase (and record phase transitions into `.svreplay`).
- **Acceptance Criteria:**
  - Works seamlessly with untagged grids (falls back to team color); 0 errors/0 warnings build.

### Phase 6C — Antenna, Turret & Sensor Range Spheres
- **Deliverables:**
  - Toggleable translucent 3D range spheres / wireframe bubbles for antenna broadcast radius, turret engagement range, and sensor zones (great for stealth/EW and blind-spot testing).
  - Visual pulse indicator when a ship's antenna switches on/off.
- **Acceptance Criteria:**
  - Toggleable per bubble type in Settings; respects occlusion/X-Ray setting; 0 errors/0 warnings build.


### Phase 6D — Ballistic Projectile Tracking & Burst Telemetry
- **Deliverables:**
  - Track Space Engineers ballistic projectiles (Sandbox.Game.Weapons.MyProjectiles / MyProjectile): rifle rounds, gatling (25x184mm), autocannon, assault cannon, artillery, and railgun slugs.
  - Render 3D tracer trails and impact markers for every tracked projectile (colored by shooter relation, respecting occlusion/X-Ray).
  - **Smart HUD labeling:**
    - Heavy / single-shot rounds (railgun, artillery, assault cannon) get individual HUD telemetry labels (ammo/caliber name, speed, distance).
    - Rapid-fire bursts (gatling, autocannon, rifle) group into one cluster/burst summary label (e.g., ammo type, round count, lead speed) so bursts do not flood the HUD with overlapping text.
    - Optional Settings toggle to show individual per-bullet labels when in slow-mo or paused.
  - Record ballistic projectile bursts and impacts into .svreplay when replay recording is active.
- **Acceptance Criteria:**
  - Toggleable in Settings (with separate option for burst clustering vs per-bullet slow-mo labels); zero per-frame allocations in hot loops; 0 errors/0 warnings build.
---

## Execution Workflow via `grok-bridge`

Every sub-phase (4A, 4B, 4C, 5A, 5B, 6A, 6B, 6C) runs in a fresh, repo-confined `grok-bridge.exe` session on the user's PC:

```powershell
$env:GROK_SANDBOX = "enabled"
C:\Users\[UserName]\.grok\bin\grok-bridge.exe new `
  --cwd "C:\Users\[UserName]\source\repos\SE-plugin-SensorView" `
  --permission-mode acceptEdits `
  --rules "REPO-ONLY CONFINEMENT: Never create, edit, move, or delete any file outside C:\Users\[UserName]\source\repos\SE-plugin-SensorView. Do not touch Pulsar/Torch configs, %APPDATA%, or sibling repos (MD files is read-only reference only). Follow AGENTS.md. Never git push." `
  --prompt-file "phase-brief.txt"
```

**Per-sub-phase loop:**
1. Write a focused brief (scope, files to touch, C# 7.3 constraints, acceptance criteria).
2. Run `grok-bridge.exe new` confined to `C:\Users\[UserName]\source\repos\SE-plugin-SensorView`.
3. Inspect `git status` and `git diff --stat`, run `dotnet build SESensorView.sln -c Release`, and verify 0 errors / 0 warnings.
4. Make one clean commit for the sub-phase (never push unless the user asks).
5. Update this roadmap with the commit hash and any notes.
