# Grok build — Land command enters dock mode

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is scope only.

**Branch: `dock-land`**, cut from `dock-command`.  
On first edit: `git branch --show-current`. If it is `dock-command`, `git checkout -b dock-land` and continue. If it is already `dock-land`, continue. Any other name: stop and ask. If `GearOnGround` is missing, stop and ask.

Work only under `Flight Systems/`. One call site.

---

## Behavior

`AllowDockMode` on, and the **Land** command only.

`HandleLockGear` is shared with SBurn (`leaveToLand == true`). Do not dock from that path. Do not put the dock call inside `TryLock`.

When Land's own lock phase (`AutoLandState.LockGear`, `HandleLockGear(..., false)`) has just locked a gear and `GearOnGround()` is true and `AllowDockMode` is on:

- Enter dock mode with the existing `DockToggle`.
- `AbortShipContext` already runs from `HandleLockGear` when `TryLock` returns true. Do not start another flight command.
- This is an automatic entry, not a manual latch. Exiting dock with the `dock` command still uses the suppress from the previous task.

If `AllowDockMode` is off, Land only locks the gear, as it does now.

SBurn must not enter dock mode when its gears lock.

A locked gear during cruise, CNav, orbit, or GPS must not enter dock mode. That was removed on `dock-gear-static` and stays removed.

## Do not

- Add a second altitude formula. Call `GearOnGround`.
- Check `IsStatic` on the other grid.
- Show the dock warning. Land already proved the gear is on the ground.

## Done when

- Vertical land onto locked gear with Dock Mode on ends in dock mode.
- The same lock during SBurn does not.
- A gear locked in flight on any other command does not.
- MDK compiles. C# 6 only.
