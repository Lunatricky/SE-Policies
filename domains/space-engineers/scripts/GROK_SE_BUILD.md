# Grok / Hermes — Space Engineers MDK build policy

Use this on **every** Lunatricky ingame script (Flight Systems, Railgun-GAU, DockPad, next one). It is for scripts only: the SE Blueprint Organizer app has its own policy (`MD files/BlueprintOrganizer/APP_BUILD.md`), and the git and task-vs-policy rules both share are in `MD files/Shared/COMMON_RULES.md`.

Script-specific prompts add goals; they do not override this file.

Language: **C# 6** (MDK / PB). No C# 7+ tuples, out-var in `if`, pattern matching, `default` literal as a style, local functions, `async`.

The programmable block does not include `System.Globalization`. Do not use `CultureInfo`, `NumberStyles`, or any other type from that namespace. Parse with `int.TryParse(text, out value)` and `double.TryParse(text, out value)`.

---

## 1. What "done" means

- Compiles under MDK and runs after **minify / obfuscate**.
- Instruction count stays reasonable on `Update1` / `Update10` / `Update100` as the script already uses.
- Behavior does not change unless the task prompt says so.
- No new framework, shared kit, or interface pile unless the task prompt says so.

---

## 2. Obfuscation — enums live, names die

MDK minify **strips enum member names**. After publish:

- `MainState.Gps` is still a valid **int** in `switch`.
- `MainState.Gps.ToString()` may be `"1"`.
- `Enum.Parse(typeof(MainState), "Gps")` may fail.

**Do**

- Keep real `enum` types for logic and state machines.
- Player / LCD / argument text goes through an explicit label map (`EnumLabels`, or a `switch` on the string).
- Parse commands with `switch (s.Trim().ToUpper()) { case "FIRE": ... }`, never `Enum.Parse` on player input.
- When you add an enum member, add the label and the parse arm in the **same** change.

**Do not**

- Replace enums with magic strings in the machine.
- Print enums with `.ToString()` on LCDs, Echo, Custom Data, or GPS names.

---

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

## 5. Input and state

- PB `argument` is always a `string`. Parse once at the edge.
- After parse, store an **enum** (command and/or phase).
- Player verbs and internal phases may share one enum for small scripts; do not let `Enum.Parse` accept a phase name as a command (`CHARGING` must not be a legal argument unless you intend that).
- Persistent player data:
  - Settings / tags: PB **Custom Data** + `MyIni`.
  - Lists that grow (GPS book): **Storage** or a tagged block — not INI on the PB if it will blow the custom-data cap.
- A tag this script writes onto its own blocks, and that only this script reads back, is a player setting. Put the line in the PB ini (`Names & Tags`, or that script's existing tag section) with the current text as the default. Do not hardcode it.
- A terminal group name that only this script matches is the same kind of setting. Put it in that ini section with the current name as the default. Do not hardcode it. Changing the group name does not need a hidden previous-name key: the name is not written onto the blocks. The next reload uses the new group, and a block that is no longer in it loses the tag this script owns.
- A tag or ini key that **another grid's script** must recognize is protocol. Leave it hardcoded and identical on every ship. A player rename would make the other ship miss it.
- Renaming a block tag must remove the old line. `ParseIni` rewrites custom data from the keys it knows, and an in-memory snapshot is wiped on recompile, so store the last spelling that was written as a key the menu does not show. On reload, if that previous line differs from the current one, strip only the previous line from the blocks that can carry it, then write the current line. Do not wipe the rest of the block's custom data. An empty current value removes the old line and writes nothing.
- Do not change INI **key strings** unless the task says so (ships in the world already have them).

---

## 6. LCD / sprites

- Use `panel.SurfaceSize` for layout, `panel.TextureSize` for sprite coordinates. Origin of the visible script area is typically `(TextureSize - SurfaceSize) / 2`.
- Column count is **per surface**, not one value for a whole tag list (seat vs square panel).
- Columns are whole HUD **stacks**, not wrapping a flat line list across the screen.
- Fit columns with a conservative DEBUG width: `~20 * scale * longestChars`. If it does not fit, drop a column; do not paint over the next cell.
- Cap scale by line height so rows do not overlap on short cockpit panels.
- No `enum.ToString()` on sprite text.
- Leaving any screen that reads cockpit keys keeps the player's cockpit off the main seat until every key that was down has been released. The handoff is the same one the menu uses. Do not return control on the press that closes the screen.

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

## 8. Git / agent hygiene (scripts)

The common git rules (work on the named branch, no master, the cheap branch check, small diffs, no sibling repos or deploy copies) are in `MD files/Shared/COMMON_RULES.md` section 1. Script additions:

- The commit subject starts with the group number and the file number, then the title. A task in `08-menu-lists/03-fixed-row-size.md` is `08/03 Cap the row count and keep the old text scale`. A correction is `06/02.1 Confirm or cancel color changes`. The words after the number in the filename stay out of the subject. A task line that says the subject is the title, not the filename, still gets this prefix.
- Do not mix a folder split with a flight-law or fire-timing change.
- Do not edit `$(APPDATA)/.../script.cs` deploy copies unless that is the compile output.
- If a move breaks compile, put the type back on the existing `partial` rather than inventing a new public API.
- After obfuscation-sensitive changes (parse, LCD labels), say so in the commit message.

---

## 9. Task prompt vs this file

The precedence rule is in `MD files/Shared/COMMON_RULES.md` section 2. For scripts: the task prompt wins on **scope** (which files, which behavior); this file wins on **how** (enums, INI, partials, tick cost, no kit). If those conflict, stop and ask rather than "just implementing."

---

## 10. File the task MDs when the group is done

A group is the chain of task MDs for one feature (the dock files, the climb files). `GROK_SE_BUILD.md` is not a task MD.

All of a script's task MDs live in `MD files/<project>/`. `<project>` is the script those tasks named: `Flight Systems`, `Railgun-GAU`, `DockPad`. Not the branch name.

Inside that folder, one subfolder per group, numbered in the order the groups were worked. The last numbered folder is the live queue. Finished groups stay there so they are not run again. Do not keep a second queue in `md/` or beside this policy.

- Create a folder if it is missing. Do not leave task files in a flat list next to this policy.
- Move a finished group. Do not keep a second copy.
- Do not move `GROK_SE_BUILD.md` out of `MD files/Scripts/`. The next session still reads it from where the user pointed.
- A Hermes prompt that already ran sits in the project folder, not inside a numbered group.
- Do not rename a task file while filing it. The group folder carries the order.
- Before creating a group folder, list `MD files/<project>/`. The new folder's number is one higher than the highest `NN-` folder already there. Do not pick it from memory, from the last file inside the current group, or from a task number such as `04-settings-menu.md`. A file number and a folder number are different sequences. If that folder number already exists, use the next free one. Two group folders never share a number.
- A correction to a task that already ran is a new file in that same group, numbered `N.1`, and it runs before `N+1`. Do not put that correction into the next feature file. `N.1` contains only the missed change.

---

## 11. One group per run

The user names the group folder. Run every task file in that folder, in name order, one commit each. Do not start the next numbered folder in the same run.

A miss found in play becomes an `N.1` file. It is not fixed by redoing the folder. If the user says the run is unusable, revert every commit from that run, not one commit in the middle.

---

## 12. Deployed script backup

Build one minified script when the group folder is finished. Do not build after each task file. The check that the obfuscated script is under 100,000 characters goes in the last task file of that folder only. Earlier files in the folder do not ask for it.

When that build writes the minified script into the game script folder (`$(APPDATA)/SpaceEngineers/IngameScripts/local/<script name>/`):

- Save the new script as `script.cs`. The game loads that file.
- Save the same script again as `<group folder>_<last task file>.cs` in that folder. Drop `.md` from the task file. The last file in `22-descent-speed/` is `22-descent-speed_02-project-thrust.cs`.
- Leave every other named script in that folder. A later build must not delete or overwrite another folder's file.
- Rebuilding the same folder may replace only that folder's named file.
- Do not use `script.backup.cs`. One shared backup name is replaced on the next build.
- A plain compile that does not write `script.cs` leaves the named scripts alone.
- Do not commit `script.cs` or the named copies.
- **Newline strip (Flight Systems, AMSW, AMSM).** MDK2 full minify wraps the deployed script at about 175 characters, and each inserted line break counts toward the 100,000 character limit. MDK2 has no setting to turn that wrapping off. Flight Systems therefore runs `strip-deploy-newlines.ps1` from a csproj target (`StripDeployedNewlines`, `AfterTargets="MdkPack"`, Release only) right after the MDK deploy.
  - It edits only the deployed `script.cs`. A line break is removed only when it is outside every string, char, verbatim and interpolated literal and outside comments, and it is not needed as a separator. It stays when the characters on both sides are identifier characters (letter, digit, `_` or non-ASCII), because removing it would join two tokens.
  - If the scan does not end in normal code, the script stops with an error and leaves `script.cs` unchanged.
  - Check the size after this step. After a change to the strip script, compare the token stream before and after, or compile both in a scratch project with the SE API DLLs, and load the script in game once.

---

## 13. Do not build what we just threw away

Most reverts were a new mode, a new store, or a new screen built before the last test was allowed to fail. A task that only adds behavior on top of a behavior the user has not accepted yet stops and asks.

- If the user says to treat a case like one that already exists, change that path. Do not add a mode. Hovering over a grid, and a second GPS book, were both this mistake.
- A new point, tag, or color uses the store that already exists. Do not invent a parallel custom-data format. Dock flags and colors both had to be redone for this.
- Keys, and the exact custom-data line, are decided before the screen that uses them. `Back (Q)` was built and then replaced by `Back (C)`.
- A display that does not change where the ship goes needs a character estimate and an explicit yes before it is a task. Bingo and the planet name were removed for this.
- The third bug on a command that overlaps another command is a reason to merge or delete, not a new file. Glide and Suicide burn grew this way.
- One task file, then the user flies that file. A folder run overnight is how the menu passed 100k and had to be reverted.
- When a new request contradicts a test that already passed, say so in the task and name the test that is allowed to change. Do not satisfy only the latest sentence.

## 14. Vector spaces

Grid-local and world vectors do not mix. The math still compiles, looks right on a level ship, and breaks when the ship turns. GridHeight and GridLength were both this mistake.

- Grid-local: `Orientation.Up/Forward`, `Base6Directions`, `CubeGrid.Min/Max`, `Position` (block coords). Measured in blocks; multiply by `CubeGrid.GridSize` for metres.
- World: `WorldMatrix`, `GetPosition()`, `GetNaturalGravity()`, `GetShipVelocities()`, `WorldAABB`, `WorldVolume`. Measured in metres.
- Cross over only with an explicit transform: `Vector3D.TransformNormal(local, CubeGrid.WorldMatrix)`, or use `block.WorldMatrix.Up` instead of `Orientation.Up`.
- `WorldAABB` is aligned to the world, not the ship. Do not use it for the ship's height, length or lowest point.
- Ship size along an axis is a block count on that local axis times `GridSize`.
- Do not scale metres by `IsLG ? 2.5 : 0.5`. That turns blocks into metres; applying it to metres is wrong.

---

## 15. Settled rules (Dec 2026)

- **PB arguments are plain, no script prefix.** Each toolbar slot targets one specific PB, and the toolbar truncates long labels. Write `menu`, `scan`, `reload`, not `TC menu`. A display name or label may carry a prefix; the argument the script compares does not.
- **Missiles never broadcast.** Turning antenna broadcasting on shows the faction tag on the HUD. The mother is the only transmitter. The one exception is the hit-report pulse right before a fuse detonation (never on fuel-out). Missiles still receive.
- **IGC broadcasts need a multi-tick pulse.** Keen sends IGC over several ticks; a send on the same tick as the detonation does not get out. Start sending N ticks before the expected event (time to impact = distance / closing speed) and repeat every tick. Receivers dedup by sender id.
- **IGC sends repeat on consecutive ticks (Update1) for a burst, never once per Update10 run.** A broadcast sent every 10 ticks may never be delivered. Queue the message, switch the PB to `Update1 | Update10`, resend it every tick for `TxTicks` (default 12), then restore `Update10`. Do only the resend on the Update1-only ticks (cheap path). If the same run switches an antenna on, start the burst after that (one extra tick).
- **IGC isolation for related ships.** All IGC communications for related ships (for example a mother and its workers, drones or sub-ships) must be isolated to their own group or bound pair, for example by automatic mother/construct binding plus ID filtering, not only by relying on players editing a channel tag, so nearby ships running the same scripts do not collide. Only true fleet-wide broadcasts, such as reporting an enemy's info and position to the fleet, may be open for all ships to read without ignoring.
- **Shared IGC library.** Consolidate the IGC mechanics (repeat back-to-back tick sends, sequence dedup, automatic group/mother binding and isolation, and explicit open fleet-broadcast support) into a shared lightweight MDK2 library/mixin across SE scripts, rather than a separate relay PB per ship.
- **Prefer code that will not need to be changed or deleted later.** No compatibility shims, no old-name fallbacks, no "kept for later" unused paths.
- **Build with VS (MDK1 projects: the older scripts that are not on MDK2, e.g. Sensor Detection, ODD, Sprites).** MDK1 command-line MSBuild compiles but does not deploy (it does not write the game `script.cs`). Deploy from Visual Studio 2019. Opened in VS 2022, an MDK1 project still compiles but does not deploy.
- **MDK2 on VS 2022 for Flight Systems, and for the scripts made after it** (MotherShip, MissileGuidance and TargetControl in `Missiles`, and new scripts). The other projects in the Flight Systems solution stay on MDK1 until they are moved on purpose; the solution opens in VS 2022 with both kinds.
  - SDK-style `.csproj` with the `Mal.Mdk2.PbAnalyzers` / `PbPackager` / `References` packages, `LangVersion` 6, and an explicit `<Compile>` list (`EnableDefaultCompileItems=false`), so the partial-file rule below still holds.
  - `<Project>.mdk.ini` is checked in; `<Project>.mdk.local.ini` is machine-local and git-ignored. `.mdk.ini` sets `interactive=DoNothing`: MDK Hub is not installed, and without it every build opens an "MDK Hub Not Found" page in the browser.
  - The repo has a `nuget.config` that clears package source mapping and restores from nuget.org. The user NuGet.Config otherwise fails restore with NU1100. Do not edit the user config.
  - `dotnet build -c Release` and a VS 2022 build both compile and deploy to `IngameScripts/local/<ProjectName>/script.cs`; the folder name is the project name.
  - MDK2 allows `IMyTurretControlBlock` (custom turret controller). The MDK1 "prohibited" flag was a stale whitelist.
- **Only Flight Systems, AMSW and AMSM need full minify** (`minify=full` in their `.mdk.ini`). The other MDK2 scripts use `minify=none` so the deployed script stays readable. After a build, check the deployed `script.cs` is under 100,000 characters; step up to `lite` or `full` only when a script gets close.
- **SE sprite rules.**
  - A `TEXT` sprite's `RotationOrScale` is a font scale (about 28.8 px of line height per 1.0).
  - Sprite coordinates are on the texture; the visible area starts at `(TextureSize - SurfaceSize) / 2`.
  - Use `MeasureStringInPixels` to fit text to a bar or column.
  - Wrap the visible area in `CLIP_RECT` so nothing paints outside it.
- **Cockpit menu.** The menu's screen settings live in an INI section on the **cockpit's** Custom Data, not on the PB. Key `Menu`: a missing section or missing key behaves as `-1` (auto: surface 0 of the occupied seat, only while the menu is open; the prior surface state is snapshotted to Storage and restored on close, seat exit, or recompile). `n` = that surface while open; empty = never on this seat. The section / `Menu=-1` is written the first time the player runs the menu command from that seat; cockpits never used for the menu stay untouched. The menu works only in a cockpit a player sits in and closes when the player leaves it. Same as Flight Systems and Target Control.
- **Menu seat hold never turns off ControlThrusters or ControlWheels on the seated menu cockpit.** Space Engineers then kills the dampeners and a hovering ship drops (Keen bug report: https://support.keenswh.com/spaceengineers/pc/topic/disabling-control-thrusters-in-cockpit-disables-thrust-override). The lock on the seated cockpit's input comes from another controller being Main Cockpit while the menu is open. A spare cockpit or helm is preferred over a remote control. Main Cockpit is handed back only after the menu has closed AND the player has released movement input (move and roll), so a key held at close does not thrust in a tight space. With no other controller that can fly the ship the menu does not open and says why. Scripts (fly-to-GPS, cnav, dampeners) keep flying the ship while WASD/QE/Space/C drive the menu. Never use gyro overrides, thruster overrides, or other block overrides for the menu hold. Never change existing control/hold logic beyond the change the task asked for (e.g. SetValueBool restore path, or showing the menu from the occupied seat).
- **One shared menu seat hold: `Shared/SeatHold.cs` in Grid Systems (settled Dec 27, 2026).** Flight Systems, AMSM and TargetControl link it; a new script with a seat menu links it too instead of writing its own hold. Only projects that hold a seat include the file.
  - **Which controllers.** Ship controllers on the construct (rotor, hinge and piston subgrids included) that can fly the ship: remote controls and cockpits with `CanControlShip` (no passenger seats or cryo chambers), functional, not the menu seat and not occupied. Spare cockpits are made Main Cockpit; remotes only when no spare cockpit exists (with a spare cockpit, remotes are switched off as Main). A controller made Main gets Control Thrusters on. No gyro or thruster overrides.
  - **The menu seat is never changed.** No Control Thrusters or Control Wheels writes on it during the hold or on release. A seat an older version turned off is still restored from its saved Storage line.
  - **Refuse to open** when no eligible controller exists, with a clear message. Same in every script (Flight Systems no longer opens without one while docked).
  - **Saved state.** Before the first change to a controller, its Main Cockpit, Control Thrusters and Control Wheels are saved in Storage as `H|id|ctl|thr|wheels|main` lines next to the script's other Storage lines. Release restores the exact previous values (Main off first, then Main on), retries every 10 ticks if a write did not take, and drops removed blocks. Older AMSM `H|id` lines release as Main off.
  - **Every tick** the hold is reapplied while the menu is open and during the key wait.
  - **Every close path** (argument, C, Space, leaving the seat, dock warning) keeps the hold until the menu seat has no move or roll input. Another seat is never checked; an empty or removed menu seat releases at once and closes the menu.
  - **Recompile**: the menu starts closed, the saved hold is released in the constructor, and the PB's own leftover flags are removed. No script clears Main Cockpit on every controller at reload.
  - **`[MenuHold]` flag.** While a hold lasts, the menu seat's Custom Data has `[MenuHold]` with `Owner=<PB entity id>` and `Script=<name>`; it is removed when the restore finishes. One hold per construct: a script does not open its menu while another script's live flag is on any controller of the construct ("<Script> menu holds a seat. Close it first."), so no script undoes another's hold or saves another's temporary Main as the original. A flag is live while its PB exists and works and the flagged seat is occupied; stale flags (empty seat, removed or stopped PB, own leftovers) are removed by whichever script finds them. Other Custom Data is kept, and Custom Data that `MyIni` cannot read is not rewritten (that seat then carries no flag).
  - **Flight Systems analog throttle** is off while Flight Systems holds a seat (menu open or key wait) and whenever the piloted seat has a live `[MenuHold]` flag from any script.
- **C always exits any menu or input page.** On every menu, page, picker, confirmation or warning screen that player input acts on, C (crouch / down) leaves it: back one level on a sub-page, close the menu from its top level, and cancel on a confirmation or warning. Handle it through one shared C edge check, not per-page code. It does not apply where the seat still flies the ship (a single cockpit), because there C is thrust. Leaving by C follows the menu seat hold rule above: Main Cockpit goes back only after the page has closed and the player has released movement input.
- **The no-override rule is only about the menu seat hold.** Features whose job is to drive thrusters or gyros (cruise, climb, aim, analog throttle, docking) set thrust and gyro overrides as normal; a script has no other way to throttle thrusters. Do not flag or remove those as policy breaks.
- **Partial files must be listed in the `.csproj`** (`<Compile Include="Domain\X.cs" />`). A new file MDK does not compile is silently missing.
- **Do not rewrite a block's Custom Data that fails `MyIni.TryParse`.** Skip the write; never replace text the player wrote with a fresh template.
- **Number text on the wire (GPS, IGC, Storage) uses `.` as the decimal separator**, but `System.Globalization` is not available. Write with `d.ToString("R").Replace(',', '.')` and parse by mapping `.` and `,` to the current decimal separator before `double.TryParse`.

---

## 16. Recipe stays current

Moved to `MD files/BlueprintOrganizer/RECIPES.md` section 8 (a commit that changes what the grid needs updates the recipe in the same commit).
