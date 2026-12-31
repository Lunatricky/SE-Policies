# Grok build — gear dock waits 5 seconds

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is scope only.

**Branch: `dock-gear-hold`**, cut from `dock-land`.  
On first edit: `git branch --show-current`. If it is `dock-land`, `git checkout -b dock-gear-hold` and continue. If it is already `dock-gear-hold`, continue. Any other name: stop and ask. If `GearOnGround` is missing, stop and ask.

Work only under `Flight Systems/`. This replaces the 2 m gear test and adds the automatic gear path on the 50-tick check. Do not change connector tags, the `dock` command, or the Land immediate-dock call.

This is the last task in the dock group. After it is applied, file that group as `MD files/categories/coding/domains/space-engineers/scripts/README.md` section 10 says.

---

## 1. Altitude limit

`GearDockAgl` of 2 m never passes on a large-grid gear. `GetPosition()` is the block center, not the foot, and `GroundLevel` is the surface under the controller.

For each locked gear (`IsLocked` only, not `ReadyToLock`):

```csharp
down = normalize(gravity)
offset = controller.GetPosition() - gear.GetPosition()
drop = offset.Dot(-down)
horiz = (offset - drop * -down).Length()
pad = gc.Me.CubeGrid.GridSizeEnum == MyCubeSize.Large ? 4.0 : 1.5
limit = drop + horiz + pad
```

`GearOnGround` is true when `GroundLevel < limit` for that gear. Do not also require `gearAgl > 0`. A negative value means the gear is below the surface sample.

Still return false when gravity length is 0, there is no controller, or `GroundLevel` is NaN or infinite.

`GearOnGround` stays the Land-command check. Land still docks immediately when it already calls `GearOnGround`. SBurn still must not dock from `HandleLockGear`.

## 2. Working list and removed list

Two `List<long>` fields, cleared and reused. No new list per tick.

- **Working:** gear `EntityId`s allowed to start a dock. Fill from `gc.Gears` when the list is empty after a grid reload.
- **Removed:** gears that already failed one attempt.

The 50-tick pass (`tickCount % 50 == 1`) only arms the attempt:

- If `AllowDockMode` is off, or `autoDockSuppress` is set, do not arm.
- If `readyToDockFromGear` is already true, do not restart the timer.
- Else if some gear in the working list `IsLocked` and `GearOnGround` is true for that gear, set `readyToDockFromGear` and remember those ids.
- If a removed gear's `IsLocked` changed from true to false since the last 50-tick sample, move that id back to the working list. Store the last `IsLocked` per removed id so a short unlock is not missed between samples.

## 3. Five seconds, outside that pass

The 50-tick pass returns before the rest of `Main`. Run this on the other ticks, before the `isDockMode` return. Count `Runtime.TimeSinceLastRun`. Do not count five of the 50-tick passes.

While `readyToDockFromGear` is true:

- If `GearOnGround` is still true for one of the remembered ids at **5 seconds**, enter dock mode the same way a connector does: `AbortShipContext`, `DockToggle(true)`. This is not `dockLatch`.
- If `GearOnGround` becomes false for those ids before 5 seconds, move those ids to the removed list and clear the flag. Do not dock.

Stay docked from this path only while `AllowDockMode` is on and some non-removed locked gear still passes `GearOnGround`. When that stops, clear this dock on the next 50-tick pass. A connector that is still safe keeps dock mode on.

`autoDockSuppress` blocks this arm the same way it blocks a connector. A manual `dock` exit while the gear is still on the ground must not dock again until the gear condition has gone false and then true again. Extend the existing suppress; do not add a second one.

## Do not

- Remove the Land-command dock call.
- Dock from SBurn's `HandleLockGear`.
- Treat `ReadyToLock` as locked.
- Restart the 5 seconds on every 50-tick pass.
- Remove a gear that was not locked for this attempt. A second gear has to stay on the working list.

## Done when

- A large-grid gear locked on flat voxel passes `GearOnGround`.
- Locking a mag plate and climbing out of the limit within 5 seconds does not dock, and that same lock does not dock again while it stays locked.
- Unlocking that gear puts it back, and the next lock can start another 5 seconds.
- Staying locked and inside the limit for 5 seconds enters dock mode.
- MDK compiles. C# 6 only.
