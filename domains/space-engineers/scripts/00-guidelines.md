# Shared guidelines — Space Engineers MDK scripts

Applies to every script in the FlightSystems repo (Flight Systems, Combat Systems, Hive Systems, GPS Manager, System Manager, Railgun-GAU).

Script-specific notes live in their own `MD files/<Script>/` folders. They add goals; they do not override this file or `GROK_SE_BUILD.md`.

Language: **C# 6** only (MDK / programmable block). No C# 7+ features (tuples, out-var in if, pattern matching, local functions, async, default literal as style).

No `System.Globalization`. Parse with `int.TryParse` / `double.TryParse`.

---

## 1. What "done" means

- Compiles under MDK and runs after minify / obfuscate.
- Instruction count stays reasonable on the update frequency the script already uses.
- Behavior does not change unless the task says so.
- No new shared framework or interface pile unless the task says so.

---

## 2. Obfuscation — enums live, names die

MDK minify strips enum member names.

- Keep real `enum` types for logic and state machines.
- Player / LCD / argument text goes through an explicit label map (`EnumLabels` or a string `switch`).
- Parse commands with `switch (s.Trim().ToUpper())`, never `Enum.Parse` on player input.
- When you add an enum member, add the label and the parse arm in the same change.
- Do not print enums with `.ToString()` on LCDs, Echo, Custom Data, or GPS names.

---

## 3. Performance (server / instruction limit)

Hot path = `Main` / per-tick flight or fire.

- No LINQ on tick (`Where`, `Select`, `ToList` on GridTerminalSystem results every run).
- Reuse `List<T>` fields; `Clear()`; do not allocate a new list per tick unless tiny and rare.
- GridTerminalSystem scans: constructor, rare refresh, or every N ticks — not every Update1.
- One LCD line is one `string.Format` (or interpolation). Do not split into many `Append` calls.
- Cap work on Update1 / Update10. Prefer Update100 for rare checks.
- Camera raycast / lidar charge: never leave `EnableRaycast` charging nonstop. Cap banked charge at a task-appropriate max range (e.g. mining lidar: 5 km, enough for a few scans in a row while keeping scans short enough for accurate voxels); turn raycast off once the cap is reached and back on only to top up.

---

## 4. Persistent data

- Settings / tags: PB **Custom Data** + `MyIni`.
- Lists that grow (GPS book, long logs): **Storage** or a tagged block — not INI on the PB if it will blow the custom-data cap.
- A tag this script writes onto its own blocks is a player setting. Put the line in the PB ini with the current text as the default.
- A terminal group name that only this script matches is the same kind of setting. Put it in the ini.
- A tag or ini key that **another grid's script** must recognize is protocol. Leave it hardcoded and identical on every ship.
- Do not change INI key strings unless the task says so (ships in the world already have them).
- ParseIni must not clear the last good copy until the new text has parsed. A failed parse keeps the last good copy and does not save. Echo "Bad custom data" while the text is bad.
- GPS waypoint book lives in Storage (or tagged block). Custom Data never holds GPS points after the first import.

---

## 5. LCD / sprites

- Use `panel.SurfaceSize` for layout, `panel.TextureSize` for sprite coordinates.
- Column count is per surface, not one value for a whole tag list.
- Fit columns with a conservative DEBUG width. If it does not fit, drop a column.
- Cap scale by line height so rows do not overlap on short panels.
- No `enum.ToString()` on sprite text.
- MP LCD sprite blank/blue: known server-side sprite streaming desync. Fix is a periodic empty `MySprite()` at the start of the draw frame in `Sprites.DrawTo`.
- Leaving any screen that reads cockpit keys keeps the shared menu seat hold until the menu seat has no move or roll input (`Shared/SeatHold.cs`, GROK_SE_BUILD.md section 15).
- Call `Echo(_lastText)` on every `Main()` tick, even when status text and LCDs are only rebuilt periodically or on change. Reuse the cached string (no per-tick allocation). Skipping `Echo()` on a tick clears the PB's DetailedInfo, so the BuildInfo mod keeps swapping in its cached copy with the 2-line "(Text from 0s ago)" header and the terminal readout jumps up and down.

---

## 6. Code shape

- C# 6, `namespace IngameScript` / `IngameScript.Domain` as the project already uses.
- Explicit types on public fields of contexts.
- No unused usings that pull game-server APIs (`Sandbox.ModAPI` without `.Ingame`) — ingame only.
- Comments: why, not what.
- Do not reformat a whole file "for style" in the same change as a behavior fix.
- Replaced behavior is deleted in the same change, not left unused. Delete the method, the ini key, the menu row, and the warning that only served the old path.

---

## 7. Lessons from Flight Systems (do not repeat)

Most reverts were a new mode, a new store, or a new screen built before the last test was allowed to fail.

- If the user says to treat a case like one that already exists, change that path. Do not add a mode.
- A new point, tag, or color uses the store that already exists. Do not invent a parallel custom-data format.
- Keys, and the exact custom-data line, are decided before the screen that uses them.
- A display that does not change where the ship goes needs a character estimate and an explicit yes before it is a task.
- The third bug on a command that overlaps another command is a reason to merge or delete, not a new file.
- One task file, then the user flies that file. A folder run overnight is how the menu passed 100k and had to be reverted.
- When a new request contradicts a test that already passed, say so in the task and name the test that is allowed to change.
- Build one minified script when the group folder is finished. Do not build after each task file. Check that the obfuscated script is under 100,000 characters only in the last task file of that folder.

---

## 8. File layout

- Working orders: `MD files/<ScriptName>/NN-task-name/`
- Common to scripts and the app (git, task vs policy): `MD files/policies/` and `MD files/domains/space-engineers/COMMON_RULES.md`. Script policy: `MD files/domains/space-engineers/scripts/`. App policy and docs: `MD files/domains/space-engineers/apps/BlueprintOrganizer/`.
- Code: all in `Lunatricky/FlightSystems` repo. Each script is its own MDK project / script build.

---

## 9. When to split vs keep shared

- Rules that apply to every script (C# 6, obfuscation, performance, INI vs Storage, LCD basics, "do not build what we just threw away") stay in this file and `GROK_SE_BUILD.md`.
- Rules that are specific to one script (GPS name parts, combat target pipeline, hive formation axes, railgun charge sequence) live in that script's MD folder.
- If a pattern appears in a second script, move the shared part here and leave a short pointer in each script's notes.

---

## 10. Programmable Block Custom Data INI

- Mark each script's Custom Data with a header section above its sections matching Flight Systems: `[<ScriptName>: <Me.EntityId> ]` (followed by a blank line and the script's own named INI sections).
- Never skip writing a script's own sections just because `Me.CustomData` is non-empty (e.g. another script previously ran on the PB).
- On recompile or reload: parse the existing INI, snapshot all sections and keys, read and preserve every player-changed value from this script's owned sections, delete this script's old header and owned sections, and rewrite a fresh INI from the current version with all keys organized in canonical order (so new keys from newer versions always appear and removed keys are cleaned up).
- Preserve all foreign sections (other scripts' Custom Data) verbatim. If another script left non-INI text and our owned sections are absent, preserve that text verbatim in `MyIni.EndContent` (after `---`). If our own INI has a syntax error, set `BadCustomData = true` and leave `Me.CustomData` untouched so the player can fix it.
- Organize Custom Data sections by logic/topic rather than dumping all settings into one catch-all section, with short comments on non-obvious keys. When a script has an in-game menu, organize its menu pages by logic/topic too, using the same topics in both Custom Data and the menu.
