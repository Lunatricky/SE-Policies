# Flight Systems (6 Dec 2026)

Reply by section and number. Cross-script items (VS 2022, unpushed commits, seat restore, gyro, scratch folders, policy edits) are in `Shared.md`.

## Menu surface default (23 Dec 2026)

1. **Default menu surface on multi-surface blocks.** When `Menu=-1` (auto) on a block with more than one surface, use the same surface as that block's `LCD1`. If `LCD1` is not set, fall back to the first surface. Today auto always uses surface 0. An explicit `Menu` index stays as set.
## A. To do

1. **Open `Flight Systems.sln` in VS 2022, deploy, and recompile the Flight Systems PB.** MDK2 now writes `IngameScripts\local\Flight Systems\script.cs` with `minify=full`. VS 2019 will no longer deploy this project.
   > Reply:

2. **Check the in-game character count.** The minified script I got is 96,850 characters (109,755 bytes), under the 100,000 limit. That is 857 characters smaller than the last VS 2019 full-minify deploy (97,707). The older size-cut pass we talked about is probably unnecessary now. Please read the count in the PB and tell me the number you see.
   > Reply:

## B. Waiting on your in-game test

1. **Menu=-1 auto seat surface.** The first time you run `fs menu` (or `menu`) from a seat, that seat's Custom Data gets `[Flight Systems] Menu=-1`. The menu takes over surface 0 only while it is open, and the previous surface settings are restored when you close it, leave the seat, or recompile. Seats you never use for the menu stay untouched. Please try this on a ship that already has Custom Data, and on a fresh seat.
   > Reply:

2. **Seat thruster restore and the gyro question.** Same tests as in `Shared.md` B.1 and B.2, on Flight Systems.
   > Reply:

## C. To discuss / decide

1. **`ShipType.ToString()` is renamed by full minify.** At `GridContext.cs:208` (grid-name fallback) and `Program.cs:432` (sets `CubeGrid.CustomName`) the name comes out as an obfuscated symbol instead of `Atmo`, `Space` or `Interplanetary`. The rest of the script already has `EnumLabels` for this kind of player-facing text.
   Options: 1 switch those two calls to `EnumLabels`. 2 leave them. I'd go with 1, it is a small change.
   > Reply:

2. **15 `MDK03` warnings on sub-namespaces.** Files that live in `IngameScript.Domain`, `.Enums`, `.Physics`, `.Utils` and `.UseCases` warn that all script code should be in `IngameScript`. The in-game compiler strips namespaces anyway, and the deployed script has none. Flattening would be a large, noisy source change.
   Options: 1 leave the warnings. 2 flatten everything into `IngameScript`. I'd go with 1 unless you want a clean build list.
   > Reply:

3. **Zero-g thrust still looks like it can stutter.** Space cruise still aims with a tight 0.005 rad gate (`AimAtGps` uses `precise: true`) and calls `ReleaseForwardBurn` whenever the nose drifts past about 0.3°. That is the November 25 stutter: thrust pulses, speed builds slowly, the brake can drop out. A likely fix is to wait for alignment only before the first burn, then release only if the nose drifts a lot (around 5°).
   Options: 1 I fix it that way. 2 you test first and we only change it if you still feel the stutter. 3 leave it. I'd go with 2, then 1 if it is still there.
   > Reply:

4. **Land may still connect trigger connectors only when Dock Mode is on.** `ConnectTriggerConnectors` still walks `gc.Connectors`, and that list is only filled when `AllowDockMode` is on. So a marked connector on a land (with Dock Mode off) may never connect. I have not changed this.
   Options: 1 you test land with Dock Mode off and tell me what happens. 2 I fix it so the method gathers the trigger connectors itself, then you test. I'd go with 1 first.
   > Reply:

5. **No Bad/No warnings for typed Max Speed or Cruise Speed.** A typo still falls back to the default with no message. Specs 18/02 and 24/01 still asked for those warnings.
   Options: 1 add the warnings. 2 leave the silent fallback. I need your yes before adding them.
   > Reply:

6. **Space GPS distance can use stale planet data.** `isGpsOnPlanet` is only updated while there is gravity. After the ship leaves the well, distance can still be measured along a curve around a planet that is no longer there.
   Options: 1 I clear the on-planet flag (or recompute) when gravity is zero. 2 you test a space GPS after leaving a planet first. I'd go with 1 if you are happy with that behavior.
   > Reply:

7. **`StopCruiseWhenOutOfGrav` still aborts whatever is running, including a GPS flight, when the ship leaves gravity.** The flag is cleared on a soft abort, but if it is on, leaving the well calls `AbortShipContext`.
   Options: 1 leave it, it is a setting. 2 make it apply only to Cruise, not GPS / CNav / Orbit. 3 something else. I need you to say what you want, I do not want to assume.
   > Reply:

8. **Long names are still cut with `..` rather than shrinking to fit.** That is still how `Sprites.Truncate` works.
   Options: 1 leave the `..` cut. 2 shrink the font or scale to fit. I need your preference.
   > Reply:

9. **Old Custom Data names are not carried over.** Renames such as `Names & Tags` to `Grid tags`, and the `-Dock trigger` / `-Landing pad` group names, mean existing ships need a one-time retag. The build policy now says no old-name fallbacks.
   Options: 1 leave it, you retag ships once. 2 a one-time import of the old names. I'd go with 1, to match the policy, unless you have many ships still on the old names.
   > Reply:

10. **New GPS points are still named `New GPS`, not `Mark`.** A leftover mismatch with an older spec. Do you want the default name changed?
    Options: 1 leave `New GPS`. 2 change it to `Mark`. I'd go with 1 unless you still want the spec name.
    > Reply:

11. **The placeholder `Instructions.readme` is prepended to the deployed script.** It is still the MDK template text ("In this file you can include any instructions..."). It costs a little size and shows up at the top of the PB.
    Options: 1 replace it with a short real readme. 2 clear it so nothing is prepended. 3 leave it. I'd go with 2 or 1, your call.
    > Reply:

12. **`//TODO improve this!` in `GridContext.ReloadOverrideGroup`.** It is the filter that picks override blocks by name or Custom Data tag, and it skips blocks whose Custom Data already contains `Flight Systems`. I am not sure what you wanted improved. Do you want this looked at, or should I leave the comment?
    > Reply:

## D. Questions for you

Covered in C. Seat and gyro tests are in B and in `Shared.md`.

## E. Ideas parked for later

- **Organize Custom Data sections and menu pages by matching logical topics**: Reorganize Flight Systems' Custom Data sections by logic/topic (rather than broad catch-all groups like `Toggles` / `Params`) and align its in-game menu pages to use those same topics, migrating existing player values cleanly on recompile.

## F. Done since last list

- Menu=-1 auto seat surface with snapshot and restore is committed (`45adcf1`).
- The script is on MDK2 with `minify=full` (`41af58e`).
- Occupied-seat menu, `SetValueBool` seat restore, and the original menu hold (empty seats Main, no gyro/thruster overrides) are in.
- The November 25 remote-control menu close looks fixed: `CloseMenuIfSeatEmpty` now uses all ship controllers, not only cockpits. Please still try a Remote Control once.
- Orbit arrival in gravity now goes to Land when a GPS is reached (`ReachedGps`).
- Land approach was left at 0.60 after your 26 Nov request (the old spec said 0.35).
- Earlier sweep items already gone before the last list, still gone: GPS create/delete undone, Custom Data wipe on a bad parse, swapped Dock rows, H2 tanks counted twice, seat-hold nudges, Close (C) doing nothing, null ref with no one in a seat.

