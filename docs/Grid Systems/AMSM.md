# Grid Systems — AMSM (mothership) logic reference

Behavior reference for the **AMSM (mothership)** script (mothership PB, `AMSM/`). Describes what the code does **now**, not plans or style rules (see `policies/logic-docs.md`). Other Grid Systems scripts have their own file in this folder.

- Repo: `Lunatricky/SE-script-GridSystems` (`C:\Users\[UserName]\source\repos\Grid Systems`)
- Written against branch: refactor/ams-simplify-states-args (branched from e83e8ac on feature/ams-feature-creep)
- Shared code used: `Shared/` (`AmsProtocol.cs`, `FlightMath.cs`, `RepeatIgcSender.cs`). Every IGC send goes through `RepeatIgcSender` and repeats for `TxTicks` (12) consecutive ticks; receivers dedup.

## 1. Commands
(`AMSM/Features/Dispatch.cs` → `HandleCommand`)
| Arg | Effect |
|---|---|
| `scan [range]` | Lidar raycast (range > 10 overrides `ScanRange`), stores target, saves. Refused while a job is running or finishing ("Job running. recall or stop first.") |
| `mine [depth]` | Clears emergency mode first. Optional depth (5–500), then `TryMine()`: starts the one shared job (or adds ready workers to the running job on the same target). A different target while a job runs is refused |
| `recall` | Clears emergency mode first. Broadcast MsgRecall to all workers; cancels the job |
| `stop` | Broadcast MsgStop to all workers; cancels the job |
| `hover [name]` | `CommandHover`: sends a hold `HVR` (hold = 1, plus the mother grid frame) to seen workers, optionally name-filtered (case-insensitive substring of the worker name). Clears emergency mode first. Targets loose (docked but not connected), docked/idle, stopped and DockApproach workers in the shadowing phase (hover hold), and shared-dock workers. Workers in shaft states 2-6 are left in the shaft, workers approaching or docking (7-9, except a shadow-phase hover hold not waiting to dock) are left docking, and a worker on its own regular dock when connectors are not shared is kept on the dock. Last action reports the counts (sent, kept on dock, left in shaft, left docking), `Worker not found: <name>` or `No worker to hover`. The mother keeps reinforcing the hold every `BeaconIntervalTicks` while the worker is docked/idle, stopped or holding, until the worker leaves the hold: a new job (`SendJob`), recall, stop, reset (`CancelJob`), or the worker reporting dock/approach states or a changed state to idle/docked/stopped/shaft |
| `emergency` | `TryEmergency`: turns emergency mode on (overflow emergency connectors may be granted), cancels the job and broadcasts MsgRecall so all workers come home. Last action `Emergency: workers returning, overflow docks on`; the LCD shows `Emergency docks: on`. Another PB (e.g. Combat Systems on enemy detection) can call it with `IMyProgrammableBlock.TryRun("emergency")`; `Main` accepts `UpdateType.Script` arguments. `emergency` is idempotent (always turns emergency mode on). There is no `emergency off` argument any more: emergency mode ends when `mine`, `hover` or `recall` runs, or when the Docking menu page `Emergency` toggle is switched off (`ClearEmergency`; workers already cleared or docked keep their connector, new grants use regular docks only) |
| `skip [name]` | Unicast MsgSkip to workers (optionally name-filtered, case-insensitive substring) whose state code is 3-5 (TransitToStandoff, Digging, EjectingStone) |
| `menu` | Open/close the seat menu (see 9). Needs a seated player |

Removed PB arguments: `depth`, `emergency off`, `reload`, `reset`, `status`, `text` and the menu-nav args `up` `down` `left` `right` `apply` `back` `page`. Depth is set on the Job menu page or with `mine <depth>`; Text Panels is toggled on the Display menu page; the display redraws itself; reload and reset are Job menu actions (`Reload blocks`, `Reset job/workers`); menu navigation uses the seat keys. The kept arguments are `scan [range]`, `mine [depth]`, `recall`, `hover [name]`, `emergency`, `stop`, `menu` and `skip [name]`.

Worker state codes reported to AMSM (Shared/AmsProtocol.cs constants StIdle..StStopped): 0 Idle, 1 Docked, 2 Undocking, 3 TransitToStandoff, 4 Digging, 5 EjectingStone, 6 BackingOut, 7 Returning, 8 DockApproach, 9 FinalDocking, 10 Stopped. DockApproach carries a trailing shadow-phase flag on STAT and ACK (`ShadowPhase` on the mother), so the old ShadowingMother decisions (shaft delivery, hover command, hover latch, hover reinforcement) still apply only to shadowing/hover workers. Return reasons: 0 None, 1 Cargo Full, 2 No Ore, 3 Low Fuel, 4 Block Damaged, 5 Recalled, 6 Stuck.

## 2. Block detection
(`AMSM/Domain/Blocks.cs` → `Scan`): blocks filtered by `IsSameConstructAs(me)`, so cameras on rotor/hinge/piston subgrids count; docked grids don't. Cameras go through `CameraTag` filter, then `PickCamera`: first working camera named *LIDAR* > active camera > camera most parallel to the controller (dot > 0.7) > first working > first. Missing camera/controller/connector → alert `NO CAMERA` / `NO CONTROLLER` / `NO CONNECTOR`. `NO CONNECTOR` is not raised when only emergency connectors exist.
- Connectors have an explicit role, set by exact Custom Data lines (case-insensitive whole line) on the connector: **job** = the `Connector` tag line (default `[AMS Dock]`), **emergency** = the `EmergencyTag` line (default `[AMS Emergency]`), **off** = neither. Untagged connectors are off and are never used by AMSM. There is no auto-grab: a blank `Connector` tag in the PB Custom Data is rewritten to `[AMS Dock]`, and if the job tag equals the emergency tag the job tag falls back to `[AMS Dock]` (or `[AMS Job]`). If a connector has both lines, emergency wins.
- `AllConnectors` keeps every main-grid (`Me.CubeGrid`) connector for the Docking menu. `Connectors` holds only job connectors (regular docks); `Emergency` holds only emergency connectors, which are overflow docks and do not count for shared connectors (`ShareConnectors`). `ConstructConnectors` (every connector on the construct, subgrids included) is used to see whether a worker is docked anywhere, whatever the connector's role, and to capture its dock frame for launch and undock.
- With no job connector assigned, the old `NO CONNECTOR` alert is replaced by the `NO JOB DOCK` warning (see 8).
- Text panels tagged `LcdTag` (default `[AMS]`) are info LCDs. Text panels tagged `QuotaTag` (default `[AMS Quota]`) are quota/catalog LCDs (checked first).
- All ship controllers are kept for the menu (seat lookup and spare main seat).
- Broadcast controllers (also on subgrids) are kept for ore catalog GPS (see 11).

## 3. Lidar scan and aim (`AMSM/Features/Lidar.cs`)
- `TickCharge` keeps raycast on only while `AvailableScanRange` < cap (max of `MaxChargeDist` 5000, `ScanRange` 2000) — charge never grows unbounded.
- `Scan` casts from the bound camera's own position/forward (works for subgrid cameras). Status shows charge time if not ready; hits < 2 m rejected.
- Stores `HitPos`, `CameraPos`, `DigDir = normalize(hit − camera)`, `SurfaceDistance`, `ScanUp` = controller Up (camera Up if no controller).

## 4. One job, shared shaft plan (`AMSM/Domain/ShaftPlan.cs`, `AMSM/Features/MiningCoord.cs`)
- The mother runs **one job at a time** with any number of workers on it. `mine` starts a job (`_plan.Begin`) from the lidar hit, DigDir and up hint, or launches more ready workers onto the running job if the lidar target is the same.
- The mother owns the shaft plan: a lattice of shaft cells (q, r) around the hit on the plane normal to DigDir. Spacing = the largest drill head spacing reported by seen workers; hex packing only if every reporting head is hex. A worker whose head is larger than the plan spacing, or rectangular on a hex job, is held off the job (`HeadExcluded`, shown as "held").
- Multi-worker launch: every `mine` (new job or adding workers to the running job) first runs `SeedShaftsForReady`, which counts ready workers plus workers that already own a shaft and calls `ShaftPlan.SeedForWorkers`. If fewer shafts are open or assigned than that count, shafts around (0,0) are opened ring by ring on the job lattice (hex rings or rectangular rings) until there is one per worker, so worker #1 gets (0,0), #2 the next neighbour, and so on, and all start at once. Cells already queued, assigned or dug are skipped, so joins mid-job and resumes never duplicate. The assumption is that the shafts around shaft 1 have ore; a seeded shaft that turns out stone-only reports `SRES` with expand = 0, adds no neighbours, and that worker is given the next open shaft as usual. Shafts that find ore expand their neighbours as usual.
- `ReadyForLaunch`: a worker docked on any connector of the construct (job, emergency, off, or on a subgrid) launches when its state is docked/idle/stopped (1, 0, 10); an undocked loose worker launches in state 0 or 10; commanded-hover workers as before.
- Shafts are assigned per worker (`TryAssign`); a result with ore that is not mostly stone (`SRES`, `OnShaftResult` → `AcceptResult`) adds the unvisited neighbours with no radius limit. There is no `MaxShafts` and no 3-cell limit: the job ends when no open or assigned shaft remains.
- Delivery: docked/idle workers that have not had this job get `JOB` (dig frame + tail with spacing, shaft, hover spot, lane, share flag); airborne workers get `SHF` (next shaft). Workers in shaft/return states are not given a new shaft until they are ready.
- Job end (`FinishJob`): sends `END` to seen workers with stay = 1 when connectors are not shared (workers dock and stay docked), stay = 0 when shared (workers hover beside the mother). The plan is deactivated and the job is "finishing" until no worker is in shaft states.
- Quota stop: `JobShouldStop()` = plan active and `QuotaReached()` (see 10). Same end-of-job behaviour, last action "Quota reached. …".
- Shared connectors (`ShareConnectors`): true when seen workers > working, non-ejector mother connectors.

## 5. Hover spots and lanes (`MiningCoord.cs` → `ComputeWorkerSpot`, `SendHover`)
- Each registered worker gets a fixed hover slot. Slots alternate right/left of the dig frame, in tiers and rings, and are nudged off connector approach directions so other large ships can still dock.
- Commanded hover (`hover`): the hold `HVR` also carries the mother grid centre, forward, up and OBB half-extents, so a worker with no job can still place its spot. The mother LCD adds `hover` to a commanded worker's card.
- The spot is mother-grid-local: bounds centre + direction × `HoverDistance`. `HoverDistance` (Custom Data `[AMSM Docking]` `HoverDistance`, default **200 m**, 30–1000, Docking menu `Hover dist` in 10 m steps) is measured from the mother's bounds centre; it is never closer than OBB support + `MotherClearanceMargin` + miner radius. Because slots differ by direction, a larger distance also spreads neighbouring slots further apart.
- The lane point is on the standoff plane in front of the vein, offset sideways, so each worker has its own path to and from the vein.
- The frame follows the plan DigDir (or the lidar target), else the controller. Hover data goes in the `JOB` tail and in `HVR`, refreshed every `BeaconIntervalTicks` for airborne workers outside shaft states.

## 6. Dock queue (`MiningCoord.cs` → `TickDockGrants`, `AMSM/Features/DockBeacon.cs`)
- A worker that wants to dock reports it (STAT `wantDock`, or DREQ). The mother queues requests by arrival tick and clears the oldest first, one per free connector, so workers do not all dock at once.
- A free connector is working, not an ejector, not connected, and not already cleared for another worker; connectors whose approach direction is close (dot > 0.72) to a cleared worker's approach are skipped. The worker's own previous connector is preferred.
- Clearance is revoked if the connector is lost, taken by another grid, or its role became off. Beacons are sent only to cleared workers.
- Dock roles: normal job docking, refuel and `recall` use **job** connectors only. `emergency` uses job connectors first, then emergency connectors. Off/untagged connectors are never granted or offered in a beacon (`IsDockAllowed`).
- No dock available (none assigned, or all occupied): the waiting worker is not cleared and gets no beacon for an unusable connector. While it is waiting to dock and not cleared (docking states 7-9), the mother sends it a hold `HVR` every `BeaconIntervalTicks`, so it flies to and holds its spread hover slot around the mother instead of waiting near a dock. When a dock is later cleared for it, the beacon (ready = 1) lets it dock as usual.
- Low fuel/H2 or full cargo still sends a worker to dock; after refuelling/unloading it returns to its hover spot or next shaft.
- Emergency connectors (`PickFreeConnector`): regular docks are tried first (the worker's previous regular dock, then any free regular dock). Only while emergency mode is on, and only when no regular dock is free, a free emergency connector is granted (previous emergency dock preferred, then any free one), through the same one-at-a-time queue. While emergency mode is off, a worker whose assigned connector is an emergency connector and is not yet cleared is moved to a free regular dock (`SendDockBeaconNow`).

## 7. Dispatch / IGC (sending side)
- `JOB` unicast carries hit, DigDir, MaxDepth, standoff, connector, mother centre/radius/OBB, up hint, plus the tail (spacing, shaft, hover, lane, share).
- Messages: `REG`, `JOB`, `ACK`, `STAT`, `DREQ`, `DBCN`, `RCL`, `STP`, `SKP`, `SHF`, `SRES`, `END`, `HVR`.
- `STAT` index 18 is the worker's found-ore mask (10 bits: Stone, Iron, Nickel, Cobalt, Magnesium, Silicon, Silver, Gold, Platinum, Uranium). Older workers without it report no ores.
- **Automatic mother binding** (`DockBeacon.cs` → `ClaimWorker`, `SendBind`): keeps two mothers on the same `ChannelTag` from sharing workers. Workers report their bound mother PB id as a trailing field of `REG`, `STAT`, `ACK`, `DREQ` and `SRES`; `REG`, `STAT` and `DREQ` also end with a docked flag (1 = worker connector connected). `ConstructConnectors` (`Blocks.cs`) holds every connector on the construct, rotor/hinge/piston subgrids included, and is used only to see whether a worker grid is connected to this construct. A worker bound to this mother, or unbound and either connected here or not docked, is handled normally. An unbound worker connected to this construct is registered and sent a unicast `BND|seq|motherPbId|motherGridId|motherConnId` (through `RepeatIgcSender`) so it binds before any command; `BND` is repeated on later reports until the worker reports this mother. A worker bound to another mother is ignored and dropped from the registry, unless it is connected to this construct, in which case it is kept and sent `BND` to rebind it. An unbound worker that reports docked = 1 but is not connected to this construct is ignored and dropped, so a mother does not take a worker parked on another mother or grid.

## 8. Mother LCD (`AMSM/Features/Display.cs`)
- Sprites by default (missile MotherShip card style), laid out from `SurfaceSize`/`TextureSize`, scale capped; an empty `MySprite()` is drawn about every 3 s (desync fix). `Text Panels = true` draws one left-aligned plain-text column instead.
- Drawn on the PB screen and info LCDs. While the menu is open these show the menu; when it closes they show info again.
- Sprite cards on top: **AMSM** (last action, job line: job #, shafts dug/open, shared/keep, miner count), **Surface** (surface distance and hit label, ores found), **Quota** (only when a found ore has a quota: lowest quota % and theoretical ETA), **Alert** (only when collision warning, bad Custom Data or an alert). Lidar charge, the tip and Max Bore Depth are not shown.
- Below: a grid of worker cards (name; state, return reason, held; shaft, depth, ore %, battery, H2; last known position as distance and left/right bearing from the mother controller, report age, and heading L/R when speed > 1 m/s). If not all fit, pages rotate about every 5 s.
- Text mode shows the same info as lines, plus the collision banner.
- The cached text is echoed every tick.
- `Emergency docks: on` is shown under the last action while emergency mode is on; a worker under a commanded hover is marked `hover`. When no job connector is assigned, text mode shows `WARN: NO JOB DOCK (set one on Docking menu)` and the sprite Alert card shows `NO JOB DOCK`, so the player knows to set a connector to `job` on the Docking menu.
- `MOTHER CARGO FULL`: when auto-unload (see 14) finds a registered worker docked on a job connector that still holds ore which no conveyor-connected mother cargo container can take (all full, or none connected), text mode shows `WARN: MOTHER CARGO FULL` and the sprite Alert card shows `MOTHER CARGO FULL`. It clears when space frees up, auto-unload is turned off, or no docked worker has blocked ore.
- Quota LCDs (plain text): each ore "have / quota" (or `--` when no quota), `Catalog: on/off`, and the catalog GPS strings.

## 9. Seat menu (`AMSM/Features/Menu.cs`)
- `menu` from a seated player opens the menu on that seat; `menu` again closes it. Leaving the seat closes it.
- Seat Custom Data section `[AMSM]`: the first `menu` from a seat writes `Menu=-1` only if the key is missing.
- Surface: `Menu=-1` (auto) → on blocks with more than one surface, the `LCD1` surface from `[AMSM]`, else an `LCD1` key in another section (e.g. `[Flight Systems]`), else surface 0; single-surface blocks use surface 0. An explicit `Menu` index is used as set; an empty or invalid `Menu` does not take a surface.
- The chosen surface is snapshotted (content type, font, colours, script, text) and restored on close, seat exit or recompile (snapshot kept in Storage `N|`/`Z|`).
- Hold: a spare controller (cockpit preferred, else remote) is made Main Cockpit, which locks the seated player's input. Control thrusters and gyros are not touched; a controller that is already main is left alone. Main is cleared only on the block the script set, after the menu is closed and movement/roll are released.
- Pages (missile-style tiles, by Custom Data topic): **Job** (scan, mine, recall, stop, hover, emergency, Reload blocks, Reset job/workers; depth, standoff, scan range). `Reload blocks` (`ReloadBlocks`) re-reads Custom Data and rescans blocks; `Reset job/workers` (`ResetJobWorkers`) clears the lidar target, worker registry and job. **Quotas** (each ore, have / quota; left/right change by the step, apply cycles the step 1k → 10k → 100k → 1M), **Catalog** (catalog on/off, list of marked veins as GPS strings), **Comms** (channel, Tx ticks, beacon interval), **Docking** (clearance; hover dist; `Auto-unload` on/off toggle (writes `AutoUnload` to Custom Data); `Emergency` on/off toggle, which runs `emergency` when off and `ClearEmergency` when on; one row per main-grid connector showing its role `off`, `job` or `emerg`. Right or apply cycles off → job → emerg → off, left cycles the other way. The cycle removes both role lines from that connector's Custom Data and then adds the line for the new role, so a connector never keeps both tags and the rest of its Custom Data is left alone), **Tags** (read-only, includes `Emergency`), **Display** (Text Panels).
- Menu edits are written to Custom Data (`MotherSettings.Store`), keeping other keys and foreign sections.
- Controls: menu navigation is by seat keys only (the toolbar menu-nav arguments were removed; the internal `MenuCommand` navigation is unchanged). While the menu is open the seated player can also use seat keys, matching Flight Systems (dead zone 0.1 on the menu seat, `ReadMenuKeys`): **W/S** move the row up/down (wraps), **A/D** adjust left/right, **Space** applies, **E** next page and **Q** previous page (both wrap; Q from the first page opens the last page and never closes), **C** back (previous page, closes on the first page). W/S/A/D repeat while held after an input lock of about 11 ticks; Space/C/Q/E fire once per press (rising edge, sampled every tick). C already held when the menu opens does not close it. While the menu is open AMSM runs at Update1 so short presses are not missed. The text and sprite menu footer hint reads `W/S row  A/D set  Space ok  Q/E page  C back`.

## 10. Ore quotas (`AMSM/Features/Quotas.cs`)
- Per-ore quotas in ingots in `[AMSM Quotas]`; 0 = no quota. Editable in Custom Data or on the menu Quotas page.
- "Have" = ingots of that type on the same construct + stored ore × vanilla refinery yield (no modules): Stone 0.014 gravel, Iron 0.70, Nickel 0.40, Cobalt 0.30, Magnesium 0.007, Silicon 0.70, Silver 0.10, Gold 0.01, Platinum 0.005, Uranium 0.01. Stone also adds iron 0.03, nickel 0.0024, silicon 0.004. Basic refinery yields are not modelled. Inventories sampled about every 300 ticks.
- Found ores: the job's ore mask collects new bits from worker STAT reports (reports in the first ~60 ticks after a job starts are ignored). Ore names show as soon as reported; more are added as merged veins reveal them.
- Quota % and theoretical ETA are shown only when at least one found ore has a quota. % = the lowest have/quota among those ores. ETA = the longest remaining/rate among them, from a smoothed ingots-per-minute rate (0.7 old + 0.3 new, sampled about every 300 ticks); `--` while the rate is unknown. "Theoretical" because the vein may not hold enough ore. Both update as the job runs. No vein-size estimate.
- `QuotaReached()`: true when every found ore of this job that has a quota has reached it (0.5 kg tolerance). It then stops the job (see 4). No quota, or no ore found yet, never stops the job.

## 11. Ore catalog (`AMSM/Features/Quotas.cs`)
- When `Catalog` is on and a worker reports a newly found ore, the mother stores a vein mark for each new ore at the worker's shaft mouth (`ShaftPlan.CellWorld`), else the plan origin, else the worker's last position, else the PB position.
- Marks live in Storage (`G|ore|x|y|z|sent`), max 40, oldest dropped. Not written to Custom Data.
- Real GPS: for each unsent mark the mother sends the `GPS:Name:x:y:z:` string through a working Broadcast Controller on the construct (`IMyChatBroadcastControllerComponent.SendMessage`). A GPS received in chat appears in the recipients' GPS list (grey until saved; the player double-clicks to keep it). Unsent marks are retried every coordination tick, e.g. after a Broadcast Controller is added. Without one, marks stay only as strings on the quota LCD and Catalog page.
- Choosing a GPS for flight/jump is left to the later GPS manager; the menu only toggles the catalog and lists marks. There is no delete command; ores found while the catalog was off are not backfilled.

## 12. Settings & Custom Data (`AMSM/Domain/Settings.cs` → `SyncCustomData`)
- Header: `[AMSM: <Me.EntityId> ]` above logical sections `[AMSM Comms]`, `[AMSM Scan & Job]`, `[AMSM Docking]`, `[AMSM Tags]`, `[AMSM Display]`, `[AMSM Quotas]`, `[AMSM Catalog]` (automatically migrates legacy `[AMSM]` and `[Tags]` keys on recompile/reload).
- On recompile or `reload`, snapshots existing INI, preserves player-changed values from owned sections, removes old AMSM header/sections, and rewrites fresh sections in canonical order (adding new keys automatically) while preserving foreign scripts' INI sections (or non-INI text after `---`). Syntax errors in owned INI set `BadCustomData` without overwriting Custom Data.

| Section | Key | Default |
|---|---|---|
| `AMSM Comms` | `ChannelTag`, `TxTicks`, `BeaconIntervalTicks` | `12`, `75` |
| `AMSM Scan & Job` | `ScanRange`, `MaxChargeDist`, `MaxDepth`, `StandoffDist` | 2000, 5000, 10, 16 |
| `AMSM Docking` | `MotherClearanceMargin`, `HoverDistance`, `AutoUnload` | 18, 200, `true` |
| `AMSM Tags` | `Reference`, `Camera`, `Connector`, `Lcd`, `Sound`, `Quota`, `Emergency` | Connector (job line) `[AMS Dock]`, Lcd `[AMS]`, Quota `[AMS Quota]`, Emergency `[AMS Emergency]` |
| `AMSM Display` | `Text Panels` | `false` (sprites) |
| `AMSM Quotas` | `Stone`, `Iron`, `Nickel`, `Cobalt`, `Magnesium`, `Silicon`, `Silver`, `Gold`, `Platinum`, `Uranium` | `0` (no quota) |
| `AMSM Catalog` | `Catalog` | `true` |
| Seat `[AMSM]` | `Menu` (written once as `-1`), `LCD1` (read only) | |

## 13. Persistence
`Save()` to Storage (`Program.cs` → `Save`/`LoadStorage`): depth (`D|`), lidar target (`T|`), worker registry, shared shaft plan, job closing (`K|`), job ore mask (`O|`), catalog marks (`G|`), menu surface snapshot (`N|`, `Z|`). Emergency mode and commanded hovers are not saved, so a recompile turns emergency mode off.

## 14. Auto-unload of docked workers (`AMSM/Features/AutoUnload.cs`)
- `AutoUnload` (Custom Data `[AMSM Docking]`, default `true` = ON) turns it on or off; the Docking menu `Auto-unload` toggle flips it and writes it back to Custom Data. Player-changed values are kept on recompile like the other keys.
- Runs about every 30 ticks (~0.5 s), only while `AutoUnload` is on. Only **job** connectors (`Connectors`) that are `Connected` with an `OtherConnector` are checked, and only when `OtherConnector.CubeGrid` is the grid of a registered worker (`WorkerRegistry.Workers`). Other ships or shuttles docked on a job connector, and workers on off or emergency connectors, are never touched.
- Mother destinations: `IMyCargoContainer` blocks on `Me.CubeGrid` with an inventory, cached in `MotherBlocks.Scan` (`MotherCargo`).
- Worker sources: the worker's dock connector plus `IMyCargoContainer` and `IMyShipDrill` blocks on the worker's grid, found with one terminal scan per pulse (only when a registered worker is docked on a job connector). Reused lists, no LINQ.
- Every item of type `MyObjectBuilder_Ore` is moved, **Ice and Stone included** (miners stockpile their H2 tanks anyway), with `TransferItemTo` into a mother cargo container that has free volume and is conveyor-connected to the source (`IsConnectedTo`). Fuel, ammo, tools and components stay on the worker. At most 10 transfers per pulse, so CPU stays flat with several docked miners.
- Once the worker's ore is gone, AMSW's existing docked check can relaunch it; AMSW needed no changes.
- If a docked worker still has ore that no mother container could take, `MOTHER CARGO FULL` is shown on the mother LCD (see 8) instead of retrying silently. The flag clears when space frees up, auto-unload is turned off, or no docked worker has blocked ore. A pulse that runs out of its transfer budget with ore left does not count as full.
