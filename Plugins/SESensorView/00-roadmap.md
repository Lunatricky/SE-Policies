# SE Sensor View — Phased Development Roadmap

- **Target Repo:** `C:\Users\Morto\source\repos\SESensorView`
- **Policies:** Read `../../Shared/COMMON_RULES.md`, `../../Shared/agent-rules/README.md`, and `../00-plugin-guidelines.md` first.
- **Execution Mode:** Phased development coordinated via `grok-bridge.exe` strictly confined to `C:\Users\Morto\source\repos\SESensorView`.

---

## Completed Baseline (Phases 1–3 — Ready for In-Game Testing)

- **Phase 1 (`7f68e1b`):** Persistent 3D color-coded trails, velocity vectors, 2D HUD telemetry tags, offline SP slow-motion (`1.0x`–`0.1x`, Pause, `+1` tick step), settings UI & XML persistence.
- **Phase 2 (`4851b6e`):** War Thunder DX11 Sensor View shader pass (muted purplish-slate world + glowing team-colored grid highlights, terrain occlusion + `Ctrl+Alt+X` X-Ray toggle) and B1 custom missile impact detection (destruction, sudden deceleration `>= 35 m/s` from `> 40 m/s`, or `>= 2` block loss while moving `> 15 m/s`).
- **Phase 3 (`626da63`):** Torch server companion (`SensorViewServer`) streaming server-truth tracks (15 Hz, up to 15 km) and impact events over channel `49271`, installed on both Pulsar client and Torch server on Mainframe.

> **Testing Gate:** Wait for Daniel's feedback from his first in-game test of Phases 1–3 before starting Phase 4 (or start Phase 4A once he gives the green light). Any fixes from that test become Phase 3.5 before Phase 4A.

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

---

## Execution Workflow via `grok-bridge`

Every sub-phase (4A, 4B, 4C, 5A, 5B, 6A, 6B, 6C) runs in a fresh, repo-confined `grok-bridge.exe` session on Mainframe:

```powershell
$env:GROK_SANDBOX = "enabled"
C:\Users\Morto\.grok\bin\grok-bridge.exe new `
  --cwd "C:\Users\Morto\source\repos\SESensorView" `
  --permission-mode acceptEdits `
  --rules "REPO-ONLY CONFINEMENT: Never create, edit, move, or delete any file outside C:\Users\Morto\source\repos\SESensorView. Do not touch Pulsar/Torch configs, %APPDATA%, or sibling repos (MD files is read-only reference only). Follow AGENTS.md. Never git push." `
  --prompt-file "phase-brief.txt"
```

**Per-sub-phase loop:**
1. Write a focused brief (scope, files to touch, C# 7.3 constraints, acceptance criteria).
2. Run `grok-bridge.exe new` confined to `C:\Users\Morto\source\repos\SESensorView`.
3. Inspect `git status` and `git diff --stat`, run `dotnet build SESensorView.sln -c Release`, and verify 0 errors / 0 warnings.
4. Make one clean commit for the sub-phase (never push unless Daniel asks).
5. Update this roadmap with the commit hash and any notes.
