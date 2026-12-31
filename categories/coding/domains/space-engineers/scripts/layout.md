# Layout, code shape, and vectors

## 4. Layout (same folders, script-specific types)

```
Program.cs              // wire only: construct, parse arg, tick, draw
Domain/                 // grid, blocks, INI/tags — no "do the mission"
Physics/                // only scripts that have physics
Features/ or UseCases/  // modes, sequences, menus
LCDInfo/ or Features/*View.cs
Utils/                  // math, labels, color, parse helpers
Enums/ or Utils/*Enum.cs
```

Rules:

- `Program` does not own block lists or INI keys.
- Domain does not fire, climb, or draw.
- LCD / View formats state; it does not change phase.
- First split of a god file: `partial` of the same class, move methods. Rename the class only when the task says so (`GAU` stayed `GAU`; do not invent `GauGeo` as the gun type).
- File name may describe the slice (`GauGeo.cs` = planes). Class name stays the façade (`GAU`).
- Delete empty stubs (`LCDManager` with no body).

No shared Command/CommandParam kit across scripts until a third script is copy-pasting the same 50 lines. Each script owns its session type.

---


## 7. Code shape

- C# 6, `namespace IngameScript` / `IngameScript.Domain` as the project already uses.
- No `System.Globalization`. Do not use `CultureInfo` or `NumberStyles`. Use `TryParse(text, out value)`.
- Explicit types on public fields of contexts (`GridContext`, `PhysicsContext`).
- No unused usings that pull game-server APIs (`Sandbox.ModAPI` without `.Ingame`) — ingame only.
- Comments: why, not what. Do not decorate a file move with essays.
- Do not reformat a whole file "for style" in the same change as a behavior fix.
- Replaced behavior is deleted in the same change, not left unused for a later pass. A programmable block still compiles and ships a method nothing calls. Delete the method, the ini key, the menu row, and the warning that only served the old path.
- If this task must not touch that code, the task that removes the last caller deletes it and names the methods. Do not write "leave it unused" with no task that deletes it.

---


## 14. Vector spaces

Grid-local and world vectors do not mix. The math still compiles, looks right on a level ship, and breaks when the ship turns. GridHeight and GridLength were both this mistake.

- Grid-local: `Orientation.Up/Forward`, `Base6Directions`, `CubeGrid.Min/Max`, `Position` (block coords). Measured in blocks; multiply by `CubeGrid.GridSize` for metres.
- World: `WorldMatrix`, `GetPosition()`, `GetNaturalGravity()`, `GetShipVelocities()`, `WorldAABB`, `WorldVolume`. Measured in metres.
- Cross over only with an explicit transform: `Vector3D.TransformNormal(local, CubeGrid.WorldMatrix)`, or use `block.WorldMatrix.Up` instead of `Orientation.Up`.
- `WorldAABB` is aligned to the world, not the ship. Do not use it for the ship's height, length or lowest point.
- Ship size along an axis is a block count on that local axis times `GridSize`.
- Do not scale metres by `IsLG ? 2.5 : 0.5`. That turns blocks into metres; applying it to metres is wrong.

---

