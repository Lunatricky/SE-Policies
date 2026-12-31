# Grok build — gear altitude helper and FS_STATIC stamp

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is scope only.

**Branch: `dock-gear-static`**, cut from current `master` of `Lunatricky/FlightSystems`.  
On first edit: `git branch --show-current`. If it is `master`, `git checkout -b dock-gear-static` and continue. If it is already `dock-gear-static`, continue. Any other name: stop and ask.

Work only under `Flight Systems/`. Do not add the dock command, mothership INI, `FS_DOCK` tags, or Land-command docking. Those are later files.

---

## 1. Stop treating any locked gear as docked

`Program.Main` around the 50-tick check currently does:

```csharp
isGearlocked = gc.Gears.Exists(g => g.IsLocked);
anyConnected = gc.IsAnyConnectorConnected();
isDocked = anyConnected || isGearlocked;
```

Remove the gear term. `isDocked` for this task is still `anyConnected` only. A mag-plate locked in flight must not enter dock mode. Connector behavior does not change in this file.

Leave `isGearlocked` unused rather than inventing a new caller. The Land command will use the helper below in a later task.

## 2. `GearOnGround`

Add a method the later Land task can call. Do not call it from the 50-tick dock check.

`pc.GroundLevel` is the controller's surface altitude (`GetPlanetElevation` on the controller). The gear is lower than that.

```csharp
up = normalize(-gravity)
gearAgl = GroundLevel - (controller.GetPosition() - gear.GetPosition()).Dot(up)
```

Return true only when some gear is `IsLocked` (not merely `ReadyToLock`) and its `gearAgl` is under **2 m**. Constant name: `GearDockAgl`.

Return false when:

- `pc` is null, gravity length is 0, or there is no controller
- `GroundLevel` is NaN or infinite (space, no surface)
- the gear is null or closed

A cockpit 8 m above its gears with `GroundLevel` about 8 m must still return true. The same gear at 500 m must return false.

## 3. `FS_STATIC=1` on connectors

The visiting ship must not check `CubeGrid.IsStatic`. The only static signal is a line in the connector Custom Data: `FS_STATIC=1`.

Run this when connectors are reloaded (`ReloadGridContext` / the existing connector reload), not every tick.

Walk **both directions** of rotors, hinges and pistons. `RenameSubgrids.CollectConnectedGrids` only follows `TopGrid`, so a PB on the head never sees a static base. Do not reuse that method as-is.

- Include `IMyPistonBase`.
- Include `IMyMotorStator` (this covers rotors and hinges).
- Exclude `IMyMotorSuspension`. It extends `IMyMotorStator`. A wheel is not a station.
- Do not cross connectors or landing gear.
- From the current grid, follow `TopGrid` when `block.CubeGrid == current`, and follow `block.CubeGrid` when `block.TopGrid == current`.
- Skip null and `Closed`. Guard `TopGrid` the same way `RenameSubgrids` now does.

If any grid in that set `IsStatic`, append this exact line to every connector on those grids, including connectors whose name contains `[FS_ignore]`:

```
FS_STATIC=1
```

The ignore tag only keeps this script from managing the block. The other ship still reads `OtherConnector.CustomData`.

If none of those grids is static, remove that line. Do not touch any other Custom Data line. Do not write `FS_DOCK=Other` here. Write only when the line is missing or still present and should be gone. Do not rewrite Custom Data every reload.

## Do not

- Change `AllowDockMode`, `DockToggle`, climb, sprites, or INI key strings.
- Enter dock mode from `GearOnGround` in this task.
- Check `IsStatic` on the grid a ship is docking to. This script only stamps its own connectors.

## Done when

- Locked gear in flight no longer sets `isDocked`.
- A connector on a rotor head of a static base gets `FS_STATIC=1` after a grid reload, and loses it if the base is no longer static.
- A connector on a ship that is only attached by a connector or landing gear does not get the line.
- MDK compiles. C# 6 only.
