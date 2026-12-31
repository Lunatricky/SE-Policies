# Performance and size

## 3. Performance (PB instruction limit)

Hot path = `Main` / `NewRun` / per-tick flight or fire.

- No LINQ on tick (`Where`, `Select`, `ToList` on GTS results every run).
- Reuse `List<T>` fields; `Clear()`; do not allocate a new list per tick unless the list is tiny and rare.
- `GridTerminalSystem` scans: constructor, rare refresh, or every N ticks — not every `Update1`.
- Cached lists and sets (static or instance) are cleared on every reload. A reload must not leave stale blocks behind, and a new cached list needs its `Clear()` in the same method that fills it.
- Spread heavy startup (`Program()`) and reload (`GetBlocksOfType`, INI parse, subgrid scans) over several ticks with a small phase counter (0 = ready, 1..N = phase). `Main` runs one phase per tick and returns early until it is 0. A reload request only sets the counter.
- Never auto-reload mid-maneuver. Periodic, closed-block and undock refreshes run only when the script is Idle (no active command, thrust override or menu) and not docked: skip while docked, reload once after undock. The one exception is the active controller being destroyed, which reloads at once.
- Write a block or surface property only when it differs from the current value (`if (b.Enabled != on) b.Enabled = on;`, colors, font, content type, script). An equal write still costs instructions and syncs to clients on every reload.
- One `GetBlocksOfType<IMyFunctionalBlock>` pass with a type check (`is`) per block replaces one scan per block type. A reload scans the grid once for a group of block types.
- A quiet scheduled reload (periodic, closed-block) skips the phases whose inputs did not change (tag sync, LCD rebind, finish); a reload after undock keeps the LCD rebind. Time each phase (`Runtime.LastRunTimeMs`, `CurrentInstructionCount`) and show it in Echo until the next reload.
- One LCD line is one `string.Format`, or one interpolation. Do not split it into a chain of `Append` calls and a helper that only writes one number. `Append` and `Math.Round` are framework names. Minify does not shorten them. A helper such as `AppendWhole` costs a call per number and its name is still in the block. Write the line once: `line.Append(string.Format("L {0:0}  Lat {1:0}  V {2:0}", forward, right, up));` `{0:0}` is a whole number. `{0:F1}` is one decimal. Use the one the screen asked for.
- Keep `StringBuilder` for a screen made of several finished lines. Add each finished line once.
- Add a helper with a large body for readability when its minified name is shorter than repeating that body. A short wrapper around a long library/API name is different: add it only when the deployed minified size shrinks (see the next line).
- A long library/API name that minify cannot rename (for example `CustomData`, `ThrustOverridePercentage`, `Vector3D.Normalize`, `ini.Get(...).ToString(...)`) may be wrapped in a short helper in `Hlp` even when the body is one call. Put it in only when the deployed minified `script.cs` gets shorter: net saving is about `(uses - 1) * (API text replaced - helper call)`, minus the helper declaration and any `Hlp.` prefix or extra comma or `ref` an instance call needs. Measure in the deployed file, not the source, and skip it when the net is only a few characters.
- Do not extract a number into a local unless the minified form is shorter. A one-character local costs `double a=1000.0;` (16 characters). It pays for itself only when it also replaces a long literal, such as `1000000.0` written as `(a*a)`. Replacing `1000` alone does not. Parenthesize: `a/b*b` is `a`, not a division by `b*b`. A saving of a few characters is not a reason to add the local.
- **Size levers that keep behavior (MDK2 full minify).** Measured on AMSW/AMSM in Dec 2026 (AMSW 112,651 -> 97,570 deployed characters, AMSM 102,460 -> 94,930) without changing logic, thresholds, keys or player text. Try them in this order and measure each in the deployed `script.cs`:
  - Run the deploy newline strip (`Shared/strip-deploy-newlines.ps1`, see section 12) on every full-minify script.
  - `var` for locals whose declared type equals the initializer type.
  - Shared helpers as members of `partial class Program` (classes nested in Program), so call sites need no `ClassName.` prefix; only extension wrappers stay in the top-level static class `Mx`.
  - Thin wrappers for frequent API names minify cannot rename (`Dot`, `Crs`, `Nrm`, `Lsq`, `Len`, `Abs`, `Max`, `Min`, `IsE`, `Zero`, `V3`, `Lv`, `Gid`, `Fn`, `Sw` for ordinal `StartsWith`, `F0`/`F1` for `ToString("0")`/`ToString("0.0")`), using the measuring rule above.
  - Custom Data read helpers (`IniR`/`IniRz` range-checked reads, `IniT` optional tags, `SetKeptD` writes) instead of repeating the same read/check/write lines per key.
  - Repeated string literals as `const string` (the compiler inlines consts, the text stays the same).
  - No `static` on helpers that are only called from instance code (the compiler flags the ones that need it).
  - Bool literals as `const bool Yes = true, No = false;` on Program (minify renames them to one character; `true`/`false` cost 4-5 characters each). Saved about 2,000 characters on AMSW. Not usable in the top-level `Mx` class.
  - A chain of `if (x is T) return true;` becomes one `return x is A || x is B ...;` expression with the same types in the same order.
  - Keep the `Instructions.readme` header (deployed as a comment) to a few lines.
  - Check that MDK already drops unused members and uses expression bodies before hand-editing for those (it does).
- No reflection, no `dynamic`, no regex on tick.
- Prefer `for` over `foreach` only when it actually matters; readability wins on cold code.
- Do not "optimize" fire timing, PID, or pitch math while organizing files.

Organize **without** extra types on the tick path. A `partial` split is free at runtime. A new virtual `IFeature.Tick()` chain is not free and is usually useless.

---


## Extra guidelines

- Camera raycast / lidar charge: never leave `EnableRaycast` charging nonstop. Cap banked charge at a task-appropriate max range (e.g. mining lidar: 5 km); turn raycast off once the cap is reached and back on only to top up.
- Cap work on Update1 / Update10. Prefer Update100 for rare checks.
