# Grid Systems — AMSW (worker) logic reference

Behavior reference for the **AMSW (worker)** script (worker PB, `AMSW/`). Describes what the code does **now**, not plans or style rules (see `policies/logic-docs.md`). Other Grid Systems scripts have their own file in this folder.

- Repo: `Lunatricky/SE-script-GridSystems` (`C:\Users\[UserName]\source\repos\Grid Systems`)
- Written against branch: refactor/ams-simplify-states-args (branched from e83e8ac on feature/ams-feature-creep)
- Shared code used: `Shared/` (`AmsProtocol.cs`, `FlightMath.cs`, `RepeatIgcSender.cs`). Every IGC send goes through `RepeatIgcSender` and repeats for `TxTicks` (12) consecutive ticks; receivers dedup.

## 1. Commands
(`AMSW/Features/Commands.cs` → `HandleCommand`)
`stop` (StopAllMotion → Stopped), `skip` (`SkipCurrentShaft`), `recall` (`DoRecall`; ignored if already Docked; if connector connected → Docked), `dock` (RTB Recalled), `reload`, `reset` (clear saved job, Docked if connected else Idle, re-register), `status`. `stop/recall/dock/reset` also cancel a pending resume and a commanded hover hold. Mother commands arrive over IGC (`AMSW/Features/Comms.cs` → `HandleIgcMessage`).

## 2. Block detection
(`AMSW/Domain/Blocks.cs` → `Scan`, `ClassifyConnectors`, `IsStoneSorter`): ejector connectors = connectors matching `EjectorTag`; if none, any connector with ThrowOut on, name containing *eject*/*stone*/*poop*, or CollectAll while unconnected and not the saved dock connector. Others are dock candidates (saved ID > connected > first). Stone sorters = Whitelist sorters whose filter has Ore/Stone. Ejectors are not counted as storage for fill % (`InventoryTracker`). Also computes drill center, drill spacing/packing (`ComputeDrillSpacing`) and sensor boxes (`ComputeBoundsAndSensor`).

## 2a. Automatic mother binding (`AMSW/Features/Comms.cs`)
- The worker remembers its mother PB id (`M|` in Storage) and mother grid id (`G|`, new; old saves without it load as 0).
- Bound (`_motherPbId` != 0): `JOB`, `SHF`, `END`, `HVR`, `DBCN`, `RCL`, `STP` and `SKP` are accepted only when `msg.Source` is the bound mother, so another mother's `recall`, `emergency` or `stop` broadcast is ignored. `JOB` and `DBCN` never replace an existing binding.
- `BND` from a mother is accepted only while the worker's dock connector is connected and the `BND` connector id (or mother grid id) matches the connector it is docked to. It rebinds the worker to that mother, saves, and sends `REG` right away. This is how a worker docked on a new mother (including a subgrid hangar connector) changes mother.
- Unbound: `JOB`, `HVR` and `DBCN` bind the worker to the sender; `SHF` and `END` are accepted; broadcast `RCL`, `STP` and `SKP` are ignored.
- `reset` clears both mother ids (unbinds) and re-registers. A worker still connected to a mother construct is claimed again by that mother's `BND`.
- `REG` and `STAT` end with the bound mother PB id and a docked flag; `ACK`, `DREQ` and `SRES` end with the bound mother PB id. `REG` stays broadcast so the mother a worker is docked on can see it.

## 3. Jobs from the mother
- Worker receives `JOB` → `BeginJob(...)` (`MiningOps.cs`). The mother runs one job at a time and owns the shared shaft plan; the `JOB` tail gives this worker its assigned shaft (q, r, index), the plan spacing/packing, ore depth hints, its hover spot and lane, and the share flag. A `JOB` without a shaft makes the worker wait at its hover spot ("Waiting for shaft"). Later shafts arrive as `SHF`.
- After each shaft the worker reports `SRES` (job, shaft, q, r, expand = shaft had ore and was not mostly stone, ore start/end depths, safe standoff) and waits for the next `SHF`. If the mother has not been heard for 600 ticks while waiting, it returns to dock.
- `END` from the mother ends the job: stay = 1 → dock and stay docked (one miner per connector); stay = 0 → back out if needed and hold at its hover spot beside the mother (shared connectors).
- The worker reports its drill head spacing, packing, hover clearance and radius so the mother can size the plan and hover spots. A `mine` from AMSM to a docked worker with a saved job resumes it (no resume command on AMSW; `TickDockedResume` waits for resume thresholds, then 2 s for sorters, then `BeginUndock`).

## 4. Worker states (`AMSW/Enums/Kinds.cs`, `AMSW/Program.cs` → `StepStateMachine`)
Idle = 0, Docked = 1, Undocking = 2, TransitToStandoff = 3, Digging = 4, EjectingStone = 5, BackingOut = 6, Returning = 7, DockApproach = 8, FinalDocking = 9, Stopped = 10. The codes are shared with AMSM through the named constants in Shared/AmsProtocol.cs (StIdle ... StStopped).
- Digging replaces AlignDigVector, BoringToOre and MiningOre. _aligned = false is the alignment gate at the shaft mouth (old AlignDigVector): hold at the standoff, align to DigDir/UpAxis, drills off, sensor mode 2 (SetSensorApproachBox). When aligned, BeginShaftEntry calls EnterShaftDig (_aligned = true) and the worker bores/mines with TickBoringOrMining; ore vs stone is tracked by _shaftFoundOre, which also picks the dig behaviour the old Boring/Mining split used. Overburden clearing pulses, dynamic speed control and the recovery logic are unchanged. A resume inside the same shaft enters Digging with _aligned = true. LCD tags: (align), (approach), (braking), (clearing), (ore).
- Returning replaces RequestingDock and TransitToMother. _returnTransit = false requests/awaits dock clearance and holds the hover slot; _returnTransit = true flies around the mother OBB to the cleared dock approach. Both use the 50 m hull-clearance sensor (SetSensorBox(50, margin), mode 1). A worker with no free dock keeps holding its hover slot.
- DockApproach replaces ApproachingConnector and ShadowingMother. _shadowPhase = false is the old approach; _shadowPhase = true is the old shadowing, including the hover hold (EnterHoverHold). The worker sends _shadowPhase as a trailing field on STAT and ACK so AMSM can still tell a shadowing/hover worker from one approaching its connector (shaft delivery, hover command, hover latch and hover reinforcement keep their old decisions).
- Phase changes inside a merged state re-run ApplyStateEntry, which holds the same sensor, drill, speed-regulator and avoidance resets the old separate state changes had.
- Stopped stays separate from Idle so stop remains a visible lockout.
Typical flow: Docked -> Undocking -> TransitToStandoff -> Digging (align, then bore/mine; alternates with EjectingStone) -> BackingOut -> next shaft (TransitToStandoff via lateral hop) or RTB -> Returning (request clearance, then transit to mother) -> DockApproach (approach/shadow) -> FinalDocking -> Docked.
RTB reasons: None = 0, CargoFull = 1, NoOre = 2 (was VeinExhausted + NoOreFound), LowFuel = 3 (was LowBattery + LowH2; the battery and H2 percentages stay on the LCD), Damaged = 4, Recalled = 5 (was Recalled + ManualDock; the local dock command now reports Recalled), Stuck = 6. Resumable reasons (IsResumableRtb): CargoFull and LowFuel.

## 5. Shaft plan (`AMSW/Domain/VeinPlanner.cs`)
- Grid of shafts around the hit on a plane normal to **DigDir**; axes from the mother's Up (`SetMotherUp`/`ComputeAxes`) so orientation and `UpAxis` are consistent. Rect or hex packing from drill head shape; `ShaftSpacingOverride` overrides. Auto spacing (`ComputeDrillSpacing` in `AMSW/Domain/Blocks.cs`) no longer shrinks the drill head span by 0.85 (0.82 hex). It takes the larger of the drill head span and the worker's full hull size (grid OBB from `AmsProtocol.ComputeGridBounds`, projected onto the controller's Right and Up, so side ladders and panels count) and adds a 1.5 m safety gap, so miners in adjacent shafts keep room between their hulls even if thin voxel strips remain: `SpacingX = max(spanR, hullW) + 1.5`, `SpacingY = max(spanU, hullH) + 1.5`. With hex packing, neighbouring rows are `0.8660254 * SpacingY` apart vertically, so `SpacingY` is at least `(max(spanU, hullH) + 1.5) / 0.8660254`. Clamped to 2.2..60 m. `ShaftSpacing` in Custom Data (`ShaftSpacingOverride` > 0.5) still sets both spacings directly. Each worker reports its spacing and the mother uses the largest reported values.
- The worker no longer plans shafts itself: it keeps only the dig frame and its current assigned shaft (`Assign(q, r, index)`). The mother decides the next shaft and grows the plan from `SRES` results, with no `MaxShafts` and no 3-cell limit.
- Entry of each shaft = `CurrentEntryPos()` (entry plane); depth = dot(drillCenter − entry, DigDir). `NoteOreDepth` records ore depths (MinOreStartDepth used for clearing).

## 6. Shaft lock and recovery (`MiningOps.cs` → `TickShaftMotion`)
Drill center flies on the line entry + DigDir·d with forward = DigDir and up = UpAxis, thrust capped at `ShaftThrustCapPct` 25% / `ShaftMaxAccel` 2.5. Off line/angle: stop axial thrust, re-align/center (stage 1); wiggle only as last resort (stage 2). This stop-for-centering gate applies to forward digging only. Backing out (isForwardDig = false) never holds axial reverse to center: it clears the centering flag and stage 1 and keeps reversing at BackoutSpeed with gentle sideways correction toward the centerline, so stall detection, wiggle and wedged recovery stay active.

## 7. Sensor-driven speed
- `ComputeDynamicLook`: look = v²/(2a) + v·reaction + minClearance, clamped. `StepDynamicSpeed`: regulated speed decays when rock is active, grows otherwise. `SwitchSensorMode` has a 12-tick settle.
- **Transit** (`TickTransitToStandoff`): sensor box 10–50 m ahead (look 8–50); within 180 m of entry speed ≤ min(CruiseSpeed 20, √(2·a·30)), within 80 m ≤ 12 m/s; mother OBB routing (`RouteAroundMother`) and `TickMotherDodge`; obstacle avoidance beyond 65 m.
- **Shaft** (`StepForwardShaftControl`): inset approach box (look 0.8–28 m; several boxes cycled for non-rect heads), up to `RockApproachSpeed` 6 m/s in open tunnel, down to `MineSpeed` 0.3 (or `ClearSpeed` 1.2 when clearing) at the face. Drills on at the face or when rock is within max(2.5 m, dig look+1). No working sensor → constant dig speed, drills on.

## 8. TerrainClearingMode
- **Known ore depth**: when the vein already has a known ore start depth and this shaft has no ore yet, clearing is allowed while depth < MinOreStartDepth − clear margin (`ClearMargin` or 7 m large grid / 4 m small). Drills get `terrainClearing=true` via `SetDrills`. LCD tag `[CLEAR < Xm]`.
- **Shaft #1 clearing pulses** (`TickBoringOrMining`, `ResetClearingPulse`, since bc6f57f): while the vein has no ore start depth, this shaft has found no ore/fringe ore and no ore is coming in, the worker alternates a 2.0 s normal ore check (`PulseCheckTicks` 120, at the face with drills digging) and, if that check saw stone gained or ejector activity, a 2.0 s TerrainClearingMode pulse (`PulseClearTicks` 120). Each is ≥ one 90-tick drill harvest cycle. During a pulse speed follows the sensor-driven shaft control at `ClearSpeed` instead of `MineSpeed`. Pulses stop as soon as ore is seen; reset on state changes. LCD: `[CLEAR PULSE]` and ` [PULSE]` on the Approach/Dig line.

## 9. Ore/stone detection and shaft end (`TickBoringOrMining`)
- Intake window: 6 buckets × 30 ticks (~3 s), sample ≥ 20 kg; stone % shown as `St:XX%`. `InventoryTracker.GetOreAndStoneAmounts` splits non-stone ore, ship stone, ejector stone.
- High stone = stone% > `MaxStonePct` (70; at ≥ 99.9 means "no ore at all").
- Rich ore hit -> stays Digging with _shaftFoundOre = true (same speed-regulator reset as the old BoringToOre -> MiningOre change), mark shaft as ore. Fringe ore that is high stone does not expand the planner.
- No ore yet: back out when fringe high-stone continues ≥ `StoneOnlyDist` 1.5 m, or depth ≥ search depth (MaxDepth-based `EffectiveSearchDepth`).
- Ore found: **no MaxDepth limit** — continue to vein end; back out when high-stone for ≥ StoneOnlyDist past last ore, or `DepleteDist` 3 m with no ore, or sanity cap max(150, search+100). Last ore depth recorded.
- Stuck: < 0.25 m progress for `StuckSec` 20 s → RTB Stuck.

## 10. Ejectors (`TickBoringOrMining`, `TickEjectingStone`, `InventoryTracker.TickEjectorState`)
- Ejector connectors enabled throughout boring/mining (only Enabled toggled).
- Drill fill ≥ `DrillFullPct` 95: with ejectors → EjectingStone (drills off); without → RTB CargoFull.
- EjectingStone: holds drill center still on the shaft centerline (low thrust cap). Ejector volume 0 counts `EjectorEmptyTicks`; non-zero unchanged volume counts `EjectorStallTicks`. Drained (≥ `StoneEmptyTicks` 20) or stalled (≥ `StoneStallTicks` 180 ≈ 3 s): if drills still ≥ 95% → RTB CargoFull, else return to Digging.
- Blocked-ejector shuffle (`StartEjectShuffle`, `ResetEjectShuffle`): axial back-and-forth only, on the shaft centerline with orientation locked (never lateral). Pulls back 1.5 m along -DigDir first, then returns forward only to the anchor depth. 1.5 m at 1.2 m/s, up to 3 cycles. Status note: `Ejector shuffle 1/3`.
  - In EjectingStone: triggers when `EjectorStallTicks` ≥ `StoneStallTicks` 180 (~3 s).
  - During active digging (drills below 95%): after max(StoneStallTicks×2, 360) ticks (~6 s) of sustained stall, enters EjectingStone and shuffles; 30 s cooldown (1800 ticks) after a shuffle.
  - Stops early if ejector volume drops or empties. After 3 failed cycles, falls back: drills still ≥ 95% → RTB CargoFull, otherwise resume mining.

## 11. Backout, skip, RTB
- `TickBackingOut`: drills off; hull-clearance sensor box; reverse along the line at `BackoutSpeed` 3 while rock detected, then 1.5 m margin at ≤ 2 m/s, then 12 clear ticks. Backing out does not stop to re-center (see section 6), so a worker that is off-center with drills off inside the tunnel keeps reversing instead of sitting in Shaft: Centering. Then: RTB pending → `BeginRequestDock`; else report shaft, no ore in whole vein → RTB NoOreFound; next assigned shaft → lateral hop (TransitToStandoff); no shaft assigned yet → hover beside the mother and wait for `SHF`; job ended → see `END` above.
- `SkipCurrentShaft`: only in states 3-5 (TransitToStandoff, Digging, EjectingStone) with a plan; 180-tick cooldown; drills off, notes ore depth, → BackingOut.
- `CheckSafetyRtb`: critical damage, battery ≤ `LowBattPct` 20, H2 ≤ `LowH2Pct` 20.
- `TriggerRtb`: resumable reasons keep the job (resume shaft + depth); NoOre clears it. Inside a tunnel -> BackingOut first, else Returning (request dock). `ShouldBackoutOnRecall`: in shaft states, rock sensed, or < 45 m from entry.

## 12. Docking (`AMSW/Features/DockingOps.cs`)
Returning (request phase) sends dock request (STAT `wantDock` / DREQ) and shows "Waiting for dock clearance"; the mother clears dock requests one at a time (dock queue) and answers cleared workers with beacons (`OnDockBeaconReceived`). Returning (transit phase) routes around the mother OBB; DockApproach in the shadowing phase holds clearance 40–150 m until the mother is stable (`IsMotherStableForFinalDock`: speed ≤ 12, ang ≤ 0.06, accel ≤ 1.2); FinalDocking then `CompleteDocking` (docked power mode).

## 12a. Hover spots, lanes, shared connectors and found ores
- Hover hold (`EnterHoverHold` / `TickHoldHover`, DockingOps.cs): the worker flies to the mother-assigned hover spot (grid-local, converted with the mother OBB frame) instead of a point over its connector. Near the asteroid (< `AsteroidClearDist`) and more than 22 m from its lane point, it first goes to its lane point, so workers use separate paths. Routes go around the mother OBB.
- Shared connectors (share flag from `JOB`/`HVR`): a docked worker that is waiting for a shaft and is ready (cargo ≤ `ResumeCargoPct`, battery ≥ `ResumeBattPct`, H2 ≥ `ResumeH2Pct`, sensor OK) undocks and waits at its hover spot, leaving the connector free (`TickShareUnpark`). Without shared connectors it stays docked until it gets a shaft.
- Low battery/H2 or full cargo still returns the worker to dock (through the mother's dock queue); after recovery it continues the job or goes back to its hover spot.
- Commanded hover (mother `hover`): an `HVR` with hold = 1 (`Comms.cs` → `ApplyHover`; the message also records the mother as heard via `NoteMotherRx`) makes the worker hold at its assigned hover spot (`Holding hover`). The extra fields carry the mother grid frame, used when the worker has no job. A docked, connected worker undocks first if its sensor is OK, otherwise it stays and shows `Need Sensor`. Ignored while the worker is undocking through shaft work, requesting or approaching a dock, or shadowing to dock, and for 20 ticks after a local stop, recall, dock or reset. While held, `SHF` and an `END` stay = 0 are ignored; a new `JOB`, `RCL`, `STP`, a dock request, or local stop/recall/dock/reset ends the hold.
- Emergency docks: a dock grant for an emergency overflow connector on the mother is docked like any other beacon.
- Found ores (`InventoryTracker.NoteFoundOre`): tracks ore kg in drills, cargo and connectors. The first sample after a job start only records what is already aboard; later, an ore that grows by more than 0.5 kg sets its bit. The mask is sent as STAT index 18. Bit order: Stone, Iron, Nickel, Cobalt, Magnesium, Silicon, Silver, Gold, Platinum, Uranium. A worker recompile re-baselines, so ore already aboard is only reported once more of it is mined.

## 13. Settings & Custom Data (`AMSW/Domain/Settings.cs` → `SyncCustomData`)
- Header: `[AMSW: <Me.EntityId> ]` above logical sections `[AMSW Comms]`, `[AMSW Transit]`, `[AMSW Mining]`, `[AMSW Safety & Resume]`, `[AMSW Docking]`, and `[AMSW Tags]` (automatically migrates legacy `[AMSW]` and `[Tags]` keys on recompile/reload).
- On recompile or `reload`, snapshots existing INI, preserves player-changed values from owned sections, removes old AMSW header/sections, and rewrites fresh sections in canonical order (adding new keys automatically) while preserving foreign scripts' INI sections (or non-INI text after `---`). Syntax errors in owned INI set `BadCustomData` without overwriting Custom Data.
CruiseSpeed 20, OpenSpaceSpeed 80, InsideObbMaxSpeed 3.5, MineSpeed 0.3, RockApproachSpeed 6, ClearSpeed 1.2, ClearMargin 0 (auto), BackoutSpeed 3, ShaftThrustCapPct 25, ShaftMaxAccel 2.5, ApproachDist 50, HoverClearance 25, ShadowMin/MaxClearance 40/150, AsteroidClearDist 150 (metres from the recorded asteroid hit point; beyond it, with the sensor clear and outside the mother OBB, transit may use OpenSpaceSpeed), UndockDist 14, DepleteDist 3, StoneOnlyDist 1.5, MaxStonePct 70, StuckSec 20, DrillFullPct 95, StoneEmptyTicks 20, StoneStallTicks 180, LowBatt/LowH2Pct 20, ResumeCargo/Batt/H2Pct 5/80/80, ShaftSpacingOverride 0, MaxDockMother Speed/AngSpeed/Accel 12/0.06/1.2, MaxBeaconJump 2.5, DockSettleTicks 120, MotherSafetyMargin 5, SensorMargin 4, TxTicks 12.

## 14. Persistence
`Save()` to Storage (`Program.cs` → `Save`/`LoadStorage`): state, job, vein plan (`VeinPlanner.Serialize`), dock connector ID and resume data; a job stays saved after resumable RTBs.
