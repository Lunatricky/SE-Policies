# Grid Systems — Shared code for the new scripts

Files in Grid Systems `Shared/` written for the new projects (Raycast Test, Combat Drone, Dock Control, Dock Pilot). AMSW and AMSM do **not** link them; they keep their own copies in `AmsProtocol.cs` (their deployed output is unchanged). Older shared files (`AmsProtocol.cs`, `RepeatIgcSender.cs`, `FlightMath.cs`, `SeatHold.cs`) are described in the AMSM, AMSW, Flight Systems and TargetControl logic files.

| File | What it does |
|---|---|
| `Common.cs` | `const bool Yes/No` and `TxNl` ("\n") for the new scripts. |
| `ScriptIni.cs` | Sectioned Custom Data: header `[<Script>: <PB id> ]`, then `[<Script> <Topic>]` sections. Reads the player's values (TryParse, clamped), drops the script's own old sections, writes a fresh ordered set; keeps other scripts' sections (empty ones too) and text after `---`; unparseable text that mentions the script is left alone (`Bad`). Script output keys via `Put`. |
| `CopyStamp.cs` | `StampLine()` = `I|<PB EntityId>` (Storage line 1); `CopiedStorage()` is true when line 1 is another PB's stamp (pasted/projected copy), so the script starts fresh. No AMS `C|` fallback. |
| `GridGeom.cs` | `GridBox` (one grid's cell OBB), `Construct` (grids joined by rotors/hinges/pistons/wheels; connector and gear docks not followed), `ConstructBox` (union OBB in a reference grid's axes), `ClearAlong` (distance along an axis until a box is cleared + margin), `InBox` (point inside a grown box), `Hull` (hull box and radius from real blocks: add-on layer trim like AMSW TrimHull, mechanical subgrids unioned, radius from per-layer occupied corners; returns false when the instruction budget runs short). Adapted from the AMS helpers. |
| `CappedLidar.cs` | Capped camera charge: `Tick` switches EnableRaycast on only below `Cap` and off at it; `Off`; `SecondsTo(cam, range)` = (range - available) / (RaycastTimeMultiplier x 1000), -1 when the multiplier is 0. |
| `FleetMsg.cs` | Versioned message header `<KIND>|<version>|<seq>|...` (version "1"); `Is(parts, kind, minFields)` accepts only matching kind and version; `Seq`. |
| `Mini.cs` | Short wrappers with the AMS `Minify.cs` names (extension `Mx`: `Lsq`, `Len`, `Wm`, `Pos`, `Cls`, `IsConn`, `Lv`, `Av`, `F0/F1`, `DampOn`, `Has` (name contains, empty = any) ...; statics `Dot`, `Crs`, `Nrm`, `Dist`, `V3`, `Zero`, `Abs/Max/Min`, `DMax`, `Sqrt`, `Tf`, `VUp`, `VFw`, `IsVox`), so copy-adapted AMS code and `FlightMath.cs` compile unchanged. |
| `DockAxes.cs` | Connector cardinal axes (copied from `AmsProtocol.cs`): snap a direction to an axis, axis vector, opposite, perpendicular, snap-perpendicular, aligned matrix, default connector axis guess (platform/pad/deck/flat = Up). |
| `DockProtocol.cs` | `DockMsg`: Dock Control ↔ Dock Pilot kinds (DREQ, DGNT, DBCN, DSTA, DREL) and the Dock Pilot → drone script heartbeat (DPHB, tag `DockPilot`), field layout, Dock Pilot state numbers and names, builders (`Start`/`Add`, doubles as round-trip `R`) and TryParse readers. Versioned through `FleetMsg`. |
| `EscortProtocol.cs` | `EscMsg`: carrier ↔ escort kinds: ECAL (carrier call, broadcast), ESTA (escort fleet status, broadcast with the carrier's PB id), MSTA (carrier → one escort: box centre, velocity, radius, patrol pole, slot, slot count, mode), EENY (enemy report, open). Field layout in the file; builders/readers from `DockMsg`. |
| `FlightMath.cs` | (existing, AMSW's) also linked by Dock Pilot and Combat Drone for point flight, velocity control, gyro alignment and box geometry. |
| `RepeatIgcSender.cs` | (existing) back-to-back tick repeats and sequence dedup; needs `Yes/No` (from `Common.cs` in the new scripts). |

