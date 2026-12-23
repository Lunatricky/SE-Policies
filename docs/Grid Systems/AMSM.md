# Grid Systems — AMSM (mothership) logic reference

Behavior reference for the **AMSM (mothership)** script (mothership PB, `AMSM/`). Describes what the code does **now**, not plans or style rules (see `policies/logic-docs.md`). Other Grid Systems scripts have their own file in this folder.

- Repo: `Lunatricky/SE-script-GridSystems` (`C:\Users\[UserName]\source\repos\Grid Systems`)
- Written against commit: **f77a72d** (main)
- Shared code used: `Shared/` (`AmsProtocol.cs`, `FlightMath.cs`, `RepeatIgcSender.cs`). Every IGC send goes through `RepeatIgcSender` and repeats for `TxTicks` (12) consecutive ticks; receivers dedup.

## 1. Commands
(`AMSM/Features/Dispatch.cs` → `HandleCommand`)
| Arg | Effect |
|---|---|
| `scan [range]` | Lidar raycast (range > 10 overrides `ScanRange`), stores target, saves |
| `depth <m>` | Sets `MaxDepth` (5–500) |
| `mine [depth]` | Optional depth (5–500), then `DispatchJob()` |
| `recall` | Broadcast MsgRecall to all workers |
| `stop` | Broadcast MsgStop to all workers |
| `skip [name]` | Unicast MsgSkip to workers (optionally name-filtered, case-insensitive substring) whose state code is 3–7 (TransitToStandoff…EjectingStone) |
| `reload` | Re-read Custom Data, rescan blocks |
| `reset` | Clear lidar target and worker registry |
| `status` | Redraw |

## 2. Block detection
(`AMSM/Domain/Blocks.cs` → `Scan`): blocks filtered by `IsSameConstructAs(me)`, so cameras on rotor/hinge/piston subgrids count; docked grids don't. Cameras go through `CameraTag` filter, then `PickCamera`: first working camera named *LIDAR* > active camera > camera most parallel to the controller (dot > 0.7) > first working > first. Missing camera/controller/connector → alert `NO CAMERA` / `NO CONTROLLER` / `NO CONNECTOR`.

## 3. Lidar scan and aim (`AMSM/Features/Lidar.cs`)
- `TickCharge` keeps raycast on only while `AvailableScanRange` < cap (max of `MaxChargeDist` 5000, `ScanRange` 2000) — charge never grows unbounded.
- `Scan` casts from the bound camera's own position/forward (works for subgrid cameras). Status shows charge time if not ready; hits < 2 m rejected.
- Stores `HitPos`, `CameraPos`, `DigDir = normalize(hit − camera)`, `SurfaceDistance`, `ScanUp` = controller Up (camera Up if no controller).

## 4. Dispatch / IGC (sending side)
- `DispatchJob` (`Dispatch.cs`): needs a target and a ready worker (`WorkerRegistry.PickReadyWorker`). Captures the mother dock frame, computes mother bounds/OBB and clear-approach distance, sends `EncodeJob` (hit, DigDir, MaxDepth, StandoffDist, connector, mother centre/radius/OBB, ScanUp) by unicast.
- Sends dock beacons every `BeaconIntervalTicks` (75) (`DockBeacon.cs`) in reply to worker dock requests.
- `mine` to a docked worker that has a saved job resumes it (resume logic lives on AMSW, see `AMSW.md`).
- `skip` targets only workers in state codes 3–7 (TransitToStandoff…EjectingStone).

## 5. Settings & Custom Data (`AMSM/Domain/Settings.cs` → `SyncCustomData`)
- Header: `[AMSM: <Me.EntityId> ]` above logical sections `[AMSM Comms]`, `[AMSM Scan & Job]`, `[AMSM Docking]`, and `[AMSM Tags]` (automatically migrates legacy `[AMSM]` and `[Tags]` keys on recompile/reload).
- On recompile or `reload`, snapshots existing INI, preserves player-changed values from owned sections, removes old AMSM header/sections, and rewrites fresh sections in canonical order (adding new keys automatically) while preserving foreign scripts' INI sections (or non-INI text after `---`). Syntax errors in owned INI set `BadCustomData` without overwriting Custom Data.
ScanRange 2000, MaxChargeDist 5000, MaxDepth 10, StandoffDist 16, TxTicks 12, BeaconIntervalTicks 75, MotherClearanceMargin 18.

## 6. Persistence
`Save()` to Storage (`Program.cs` → `Save`/`LoadStorage`): lidar target (`MotherLidar.Serialize`, `T|…` line) and worker registry.

## 7. Mother LCD (`AMSM/Features/Display.cs`)
Plain text on the PB screen and tagged LCDs. Optional collision danger/caution banner first. Then: header, bad Custom Data warning, alerts, lidar charge and bound camera, surface distance and hit label, max bore depth, the `depth = OreDist - SurfaceDist` tip, and the last action. Then one entry per worker: name, state, return reason, shaft number, depth, ore %, battery %, and H2 % when the miner has hydrogen.
