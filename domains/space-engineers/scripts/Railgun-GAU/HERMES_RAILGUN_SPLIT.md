# Hermes prompt — Railgun-GAU split (partial classes)

Copy everything below the line into the agent.

---

You are working on **GitHub `Lunatricky/Railgun-GAU`**, default branch, MDK ingame script.

Repo path on this machine: the local clone of `Lunatricky/Railgun-GAU` (not FlightSystems).

## Goal

Split `Domain/GAU.cs` (~1240 lines) into **partial class `GAU`** files. **Behavior must not change.** Same fire timing, same INI keys, same Custom Data on the programmable block, same `GAUActionEnum`, same `Program.cs` public API (`AcquireGAUs`, `Run`, `RunWithTag`).

This pass is organization only. No new session type. No shared Command/CommandParam kit. No fire-law rewrite.

## Hard rules

1. Keep `partial class GAU` in namespace `IngameScript.Domain`. New files are extra parts of the same type so existing fields stay accessible.
2. Do not change method bodies except `using` / moving them. Do not “clean up” delays, hangar ticks, exhaust vs salvo order, or `DetailedInfo` charge parsing.
3. INI stays on the **programmable block Custom Data**. Same section/key strings. Move `ParseIni` only.
4. `GAURuntimeManager` stays on `GAU` (the façade file is fine).
5. Delete `Domain/LCDManager.cs` (empty stub). LCD text lives in `GauView`.
6. Do not edit sibling repos. Do not add interfaces, generics, or a shared kit project.
7. After the split, the script must compile in MDK. Update `Railgun GAU.csproj` if it uses explicit `<Compile>` includes; if it wildcards `**/*.cs`, new files are enough.
8. Small commits if you commit: files first, then delete LCDManager, then csproj if needed.

## Target files

| File | Move these from `GAU.cs` |
|---|---|
| `Domain/GAU.cs` | Façade only: fields/properties that others need, ctor, `AcquireGAUs`, `RunWithTag`, `TryRegisterGridProgram`, `Run` **dispatcher** (status clear, parse argument, `switch` that **calls** helpers), `GAURuntimeManager`, `Off`, `ToggleBlocks`, `IsBlockMissing` |
| `Domain/GauIni.cs` | INI constants/keys, static + instance `ParseIni` |
| `Domain/GauBlocks.cs` | `GetBlocksIni`, `GetBlocksGeneric`, `Initialize` (exhaust grouping), `GridSizeSettings`, `SetupSurface` |
| `Features/GauCycle.cs` | The `switch (GAUState)` cases only, if you pull them out of `Run`; **or** leave the switch in `GAU.Run` and have each case call the feature methods. Prefer **switch stays in `GAU.Run`**, cases become one-liners calling the files below. |
| `Features/GauCharge.cs` | `IsCharged`, `IsAlmostCharged`, `CheckCounter` |
| `Features/GauDoors.cs` | `OpenDoors`, `CloseDoors`, `IsDoorOpen`, `IsDoorAlmostOpen` |
| `Features/GauRotors.cs` | `ConfigureGAURotors`, `TrySetRotorOrRotors` overloads, `SetVectorOffsets`, `GetRotorAngle360` |
| `Features/GauSalvo.cs` | `RailgunShootSalvo`, `IsPointBetweenAngles` |
| `Features/GauExhaust.cs` | `TriggerExhaustEffect`, `ExhaustOff`, `ExhaustReset` |
| `Features/GauView.cs` | `InfoString`, any LCD `WriteText` helpers (PB surface write in `Run` can stay in `GAU.cs` and call `InfoString`) |
| `Utils/GauGeo.cs` | Nested `Plane`, `RotationHelper`, `getRotatedPlanes`, `GetWorldPosition`, `TryParseVector3I`, `Vector3ItoString` — keep as `GAU` nested types **or** `internal` types in the same namespace if that compiles without touching call sites. Prefer **leave nested types inside `partial GAU`** in this file so call sites stay `getRotatedPlanes()`. |

Create the `Features/` folder. Existing `Utils/` enums stay where they are.

## `GAU.Run` after the split

Must still:

1. `GAURuntimeManager()`
2. Rebuild status / `InfoString()`
3. Parse argument → `_gauTempCommand`
4. Same OFF / charging guards
5. Same `switch (GAUState)` transitions and the same assignments (`FIRE` → `FIRESTATE`, timeouts, etc.)

Only the **work** inside a case moves (`OpenDoors()`, `RailgunShootSalvo()`, …).

## Do not do

- Rename `GAUActionEnum` members or split command vs phase
- Introduce `GauSession`
- Change `Program.cs` command strings (`ON`, `FIRE`, `FIRE:tag`, …)
- Touch `$(APPDATA)/SpaceEngineers/IngameScripts/local/...` deploy copy unless the project’s compile output is that folder — prefer editing the repo sources (`Domain/`, `Program.cs`, `.csproj`)
- Reformat the entire file “for style” beyond what the move requires

## Done when

- `LCDManager.cs` is gone
- `GAU.cs` is no longer the place that implements salvo / doors / charge / geo
- MDK / the `.csproj` includes every new `.cs`
- A mental check: `FIRE` still opens doors then `FIRESTATE` still calls `RailgunShootSalvo` with the same timeout formula

If something does not compile because a nested type moved badly, put that type back on `partial GAU` in `GauGeo.cs` rather than inventing a new public API.
