# Grid Systems AMS — logic reference

Behavior reference for the AMS mining scripts. Describes what the code does **now**, not plans or style rules (see `policies/logic-docs.md`).

- Repo: `Lunatricky/SE-script-GridSystems` (`C:\Users\[UserName]\source\repos\Grid Systems`)
- Written against commit: **a6cd846** (main)
- Scripts: **AMSM** (mothership PB, `AMSM/`), **AMSW** (worker PB, `AMSW/`), shared code in `Shared/` (`AmsProtocol.cs`, `FlightMath.cs`, `RepeatIgcSender.cs`).

## 1. Commands

### AMSM (`AMSM/Features/Dispatch.cs` → `HandleCommand`)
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

### AMSW (`AMSW/Features/Commands.cs` → `HandleCommand`)
`stop` (StopAllMotion → Stopped), `skip` (`SkipCurrentShaft`), `recall` (`DoRecall`; ignored if already Docked; if connector connected → Docked), `dock` (RTB ManualDock), `reload`, `reset` (clear saved job, Docked if connected else Idle, re-register), `status`. `stop/recall/dock/reset` also cancel a pending resume. Mother commands arrive over IGC (`AMSW/Features/Comms.cs` → `HandleIgcMessage`).

## 2. Block detection
- **AMSM** (`AMSM/Domain/Blocks.cs` → `Scan`): blocks filtered by `IsSameConstructAs(me)`, so cameras on rotor/hinge/piston subgrids count; docked grids don't. Cameras go through `CameraTag` filter, then `PickCamera`: first working camera named *LIDAR* > active camera > camera most parallel to the controller (dot > 0.7) > first working > first. Missing camera/controller/connector → alert `NO CAMERA` / `NO CONTROLLER` / `NO CONNECTOR`.
- **AMSW** (`AMSW/Domain/Blocks.cs` → `Scan`, `ClassifyConnectors`, `IsStoneSorter`): ejector connectors = connectors matching `EjectorTag`; if none, any connector with ThrowOut on, name containing *eject*/*stone*/*poop*, or CollectAll while unconnected and not the saved dock connector. Others are dock candidates (saved ID > connected > first). Stone sorters = Whitelist sorters whose filter has Ore/Stone. Ejectors are not counted as storage for fill % (`InventoryTracker`). Also computes drill center, drill spacing/packing (`ComputeDrillSpacing`) and sensor boxes (`ComputeBoundsAndSensor`).

## 3. Lidar scan and aim (`AMSM/Features/Lidar.cs`)
- `TickCharge` keeps raycast on only while `AvailableScanRange` < cap (max of `MaxChargeDist` 5000, `ScanRange` 2000) — charge never grows unbounded.
- `Scan` casts from the bound camera's own position/forward (works for subgrid cameras). Status shows charge time if not ready; hits < 2 m rejected.
- Stores `HitPos`, `CameraPos`, `DigDir = normalize(hit − camera)`, `SurfaceDistance`, `ScanUp` = controller Up (camera Up if no controller).

## 4. Dispatch / IGC
- `DispatchJob` (`Dispatch.cs`): needs a target and a ready worker (`WorkerRegistry.PickReadyWorker`). Captures the mother dock frame, computes mother bounds/OBB and clear-approach distance, sends `EncodeJob` (hit, DigDir, MaxDepth, StandoffDist, connector, mother centre/radius/OBB, ScanUp) by unicast.
- All sends go through `RepeatIgcSender` and repeat for `TxTicks` (12) consecutive ticks; receivers dedup. AMSM sends dock beacons every `BeaconIntervalTicks` (75) (`DockBeacon.cs`).
- Worker receives job → `BeginJob(hit, dir, standoff, maxDepth, motherUp)` (`MiningOps.cs`). A `mine` to a docked worker with a saved job resumes it (no resume command on AMSW; `TickDockedResume` waits for resume thresholds, then 2 s for sorters, then `BeginUndock`).

## 5. Worker states (`AMSW/Enums/Kinds.cs`, `AMSW/Program.cs` → `StepStateMachine`)
Idle, Docked, Undocking, TransitToStandoff, AlignDigVector, BoringToOre, MiningOre, EjectingStone, BackingOut, RequestingDock, TransitToMother, ApproachingConnector, ShadowingMother, FinalDocking, Stopped.
Typical flow: Docked → Undocking → TransitToStandoff → AlignDigVector → BoringToOre → MiningOre (⇄ EjectingStone) → BackingOut → next shaft (TransitToStandoff via lateral hop) or RTB → RequestingDock → TransitToMother → ApproachingConnector/ShadowingMother → FinalDocking → Docked.
RTB reasons: CargoFull, VeinExhausted, NoOreFound, LowBattery, LowH2, Damaged, Recalled, Stuck, ManualDock.

## 6. Shaft plan (`AMSW/Domain/VeinPlanner.cs`)
- Grid of shafts around the hit on a plane normal to **DigDir**; axes from the mother's Up (`SetMotherUp`/`ComputeAxes`) so orientation and `UpAxis` are consistent. Rect or hex packing from drill head shape; `ShaftSpacingOverride` overrides.
- `ReportCurrentShaftResult(foundOre)`: ore → adds unvisited neighbours within 3 cells to the frontier. `TrySelectNextShaft`: nearest to origin then to current; stops at `MaxShafts` (19).
- Entry of each shaft = `CurrentEntryPos()` (entry plane); depth = dot(drillCenter − entry, DigDir). `NoteOreDepth` records ore depths (MinOreStartDepth used for clearing).

## 7. Shaft lock and recovery (`MiningOps.cs` → `TickShaftMotion`)
Drill center flies on the line entry + DigDir·d with forward = DigDir and up = UpAxis, thrust capped at `ShaftThrustCapPct` 25% / `ShaftMaxAccel` 2.5. Off line/angle: stop axial thrust, re-align/center (stage 1); wiggle only as last resort (stage 2).

## 8. Sensor-driven speed
- `ComputeDynamicLook`: look = v²/(2a) + v·reaction + minClearance, clamped. `StepDynamicSpeed`: regulated speed decays when rock is active, grows otherwise. `SwitchSensorMode` has a 12-tick settle.
- **Transit** (`TickTransitToStandoff`): sensor box 10–50 m ahead (look 8–50); within 180 m of entry speed ≤ min(CruiseSpeed 20, √(2·a·30)), within 80 m ≤ 12 m/s; mother OBB routing (`RouteAroundMother`) and `TickMotherDodge`; obstacle avoidance beyond 65 m.
- **Shaft** (`StepForwardShaftControl`): inset approach box (look 0.8–28 m; several boxes cycled for non-rect heads), up to `RockApproachSpeed` 6 m/s in open tunnel, down to `MineSpeed` 0.3 (or `ClearSpeed` 1.2 when clearing) at the face. Drills on at the face or when rock is within max(2.5 m, dig look+1). No working sensor → constant dig speed, drills on.

## 9. TerrainClearingMode
Only when the vein already has a known ore start depth and this shaft has no ore yet: clearing is allowed while depth < MinOreStartDepth − clear margin (`ClearMargin` or 7 m large grid / 4 m small). Drills get `terrainClearing=true` via `SetDrills`. So a fresh vein's first shaft never clears.

## 10. Ore/stone detection and shaft end (`TickBoringOrMining`)
- Intake window: 6 buckets × 30 ticks (~3 s), sample ≥ 20 kg; stone % shown as `St:XX%`. `InventoryTracker.GetOreAndStoneAmounts` splits non-stone ore, ship stone, ejector stone.
- High stone = stone% > `MaxStonePct` (70; at ≥ 99.9 means "no ore at all").
- Rich ore hit → MiningOre, mark shaft as ore. Fringe ore that is high stone does not expand the planner.
- No ore yet: back out when fringe high-stone continues ≥ `StoneOnlyDist` 1.5 m, or depth ≥ search depth (MaxDepth-based `EffectiveSearchDepth`).
- Ore found: **no MaxDepth limit** — continue to vein end; back out when high-stone for ≥ StoneOnlyDist past last ore, or `DepleteDist` 3 m with no ore, or sanity cap max(150, search+100). Last ore depth recorded.
- Stuck: < 0.25 m progress for `StuckSec` 20 s → RTB Stuck.

## 11. Ejectors (`TickBoringOrMining`, `TickEjectingStone`, `InventoryTracker.TickEjectorState`)
- Ejector connectors enabled throughout boring/mining (only Enabled toggled).
- Drill fill ≥ `DrillFullPct` 95: with ejectors → EjectingStone (drills off); without → RTB CargoFull.
- EjectingStone: holds drill center still on the shaft centerline (low thrust cap). Ejector volume 0 counts `EjectorEmptyTicks`; non-zero unchanged volume counts `EjectorStallTicks`. Drained (≥ `StoneEmptyTicks` 20) or stalled (≥ `StoneStallTicks` 180 ≈ 3 s): if drills still ≥ 95% → RTB CargoFull, else return to previous state (Boring/Mining).
- Blocked-ejector shuffle (`StartEjectShuffle`, `ResetEjectShuffle`): axial back-and-forth only, on the shaft centerline with orientation locked (never lateral). Pulls back 1.5 m along -DigDir first, then returns forward only to the anchor depth. 1.5 m at 1.2 m/s, up to 3 cycles. Status note: `Ejector shuffle 1/3`.
  - In EjectingStone: triggers when `EjectorStallTicks` ≥ `StoneStallTicks` 180 (~3 s).
  - During active digging (drills below 95%): after max(StoneStallTicks×2, 360) ticks (~6 s) of sustained stall, enters EjectingStone and shuffles; 30 s cooldown (1800 ticks) after a shuffle.
  - Stops early if ejector volume drops or empties. After 3 failed cycles, falls back: drills still ≥ 95% → RTB CargoFull, otherwise resume mining.

## 12. Backout, skip, RTB
- `TickBackingOut`: drills off; hull-clearance sensor box; reverse along the line at `BackoutSpeed` 3 while rock detected, then 1.5 m margin at ≤ 2 m/s, then 12 clear ticks. Then: RTB pending → `BeginRequestDock`; else report shaft, no ore in whole vein → RTB NoOreFound; next shaft → lateral hop (TransitToStandoff); none → RTB VeinExhausted.
- `SkipCurrentShaft`: only in states 3–7 with a plan; 180-tick cooldown; drills off, notes ore depth, → BackingOut.
- `CheckSafetyRtb`: critical damage, battery ≤ `LowBattPct` 20, H2 ≤ `LowH2Pct` 20.
- `TriggerRtb`: resumable reasons keep the job (resume shaft + depth); VeinExhausted/NoOreFound clear it. Inside a tunnel → BackingOut first, else RequestingDock. `ShouldBackoutOnRecall`: in shaft states, rock sensed, or < 45 m from entry.

## 13. Docking (`AMSW/Features/DockingOps.cs`)
RequestingDock sends dock request; mother answers with beacons (`OnDockBeaconReceived`). TransitToMother routes around the mother OBB; ShadowingMother holds clearance 40–150 m until the mother is stable (`IsMotherStableForFinalDock`: speed ≤ 12, ang ≤ 0.06, accel ≤ 1.2); FinalDocking then `CompleteDocking` (docked power mode).

## 14. Settings defaults (Custom Data)
AMSM (`AMSM/Domain/Settings.cs`): ScanRange 2000, MaxChargeDist 5000, MaxDepth 10, StandoffDist 16, TxTicks 12, BeaconIntervalTicks 75, MotherClearanceMargin 18.
AMSW (`AMSW/Domain/Settings.cs`): CruiseSpeed 20, OpenSpaceSpeed 80, InsideObbMaxSpeed 3.5, MineSpeed 0.3, RockApproachSpeed 6, ClearSpeed 1.2, ClearMargin 0 (auto), BackoutSpeed 3, ShaftThrustCapPct 25, ShaftMaxAccel 2.5, ApproachDist 50, HoverClearance 25, ShadowMin/MaxClearance 40/150, AsteroidClearDist 150, UndockDist 14, DepleteDist 3, StoneOnlyDist 1.5, MaxStonePct 70, StuckSec 20, DrillFullPct 95, StoneEmptyTicks 20, StoneStallTicks 180, LowBatt/LowH2Pct 20, ResumeCargo/Batt/H2Pct 5/80/80, MaxShafts 19, ShaftSpacingOverride 0, MaxDockMother Speed/AngSpeed/Accel 12/0.06/1.2, MaxBeaconJump 2.5, DockSettleTicks 120, MotherSafetyMargin 5, SensorMargin 4, TxTicks 12.

## 15. Persistence
Both scripts `Save()` to Storage (`Program.cs` → `Save`/`LoadStorage`). AMSM saves the lidar target (`MotherLidar.Serialize`, `T|…` line) and worker registry. AMSW saves state, job, vein plan (`VeinPlanner.Serialize`), dock connector ID and resume data; a job stays saved after resumable RTBs.
