# TargetControl (6 Dec 2026)

Reply by section and number. Shared tests and housekeeping are in `Shared.md`.

## A. To do

1. **Open `Missiles.sln` in VS 2022, deploy TargetControl, and recompile the TC PB.** MDK2 writes `IngameScripts\local\TargetControl\script.cs` with `minify=none` (61,272 characters). The folder name is unchanged. The last VS 2019 file was smaller because it was from before the Screens and surface-snapshot work.
   > Reply:

## B. Waiting on your in-game test

1. **Custom turret controller targets.** TC now reads `IMyTurretControlBlock` the same way it reads ordinary turrets (`HasTarget` / `GetTargetedEntity`). Grids only, friendlies ignored, ships expire after 10 minutes, stations stay until you delete them. The source shows as `CTC`. `UseCtcs=true` is written in the PB Custom Data (you can turn it off and run `reload`). MDK1 used to flag this type; MDK2 and the game accept it. Suggested checks: CTC only (turrets/sensors off) sees an enemy grid; a character is not added; a friendly is ignored; a ship expires; a station stays; `UseCtcs=false` stops new CTC sightings; a recompile keeps stored CTC targets.
   > Reply:

2. **`[TC]` / `[TC_menu]` LCDs, Menu=/Info= on Custom Data, and the Screens page.** Name tags assign info and menu LCDs. Empty `Menu=` means never on that block. The Screens page lets you pick surfaces in game. Please try a dedicated `[TC_menu]` LCD, a cockpit with `Menu=` left empty, and assigning a surface from Screens.
   > Reply:

3. **Auto cockpit menu with snapshot and restore.** A missing section or `Menu=-1` (the default) shows the menu on surface 0 of the occupied seat only while the menu is open, then restores the previous surface settings. The `[TargetControl]` section is written on that seat the first time you run `menu` from it. Other cockpits stay untouched. Please try a fresh seat and a seat that already has Custom Data.
   > Reply:

4. **Seat thruster restore and the gyro question.** Same tests as `Shared.md` B.1 and B.2, on TargetControl.
   > Reply:

5. **Hit tally.** See `Shared.md` B.3. Fire or salvo, get a fuse hit, and check that Hits goes up once per missile and survives a recompile (it is stored in Storage).
   > Reply:

6. **Designator camera (`designate`, fire and forget).** Name a camera `[TC_cam]` (setting `DesignatorTag` in the PB Custom Data); the script turns its raycast on so charge builds. Run `designate` from the toolbar or pick the **Designate** row in the menu (A/D sets the count, shared with the target Fire count). One raycast at `ScanRange`: an enemy grid fires at the hit point, fixed at that moment; a friendly grid shows a warning and does not fire; a neutral grid, the ground, an asteroid or no hit fires along the camera's forward direction. Not enough raycast charge shows "charging Ns" and does not fire. Missiles keep their normal launch clear (detach, then `BoostTime` 3 s straight out, arming only past `ArmDistance` 150 m) before turning to the point or direction. In direction mode they fly the line to `MaxRange` and switch to their AI seeker if it locks an enemy grid. The mother needs the new MotherShip build and each missile PB the new MissileGuidance build. Suggested checks: designate an enemy grid (the target also shows on the list as scan); designate empty space and watch the missiles turn onto the line only after boost; put an enemy near that line and see them lock; designate a friendly grid (no launch); designate twice quickly (charging message); `designate` with no `[TC_cam]` camera.
   > Reply:

## C. To discuss / decide

1. **Extra target info, still not built.** You asked me to suggest useful things for the companion script. These four are still waiting for you to pick any, all, or none:
   1. Missile slot status on the TC screen (Printing, Fueling, Ready, Launched), alongside the mother's LCD.
   2. Closing speed to the selected target.
   3. A hit tally per salvo, not only the running total.
   4. Bearing of each target relative to the ship's nose.
   Say which you want, or if none of them matter yet.
   > Reply:

2. **Custom Data parse-fail rewrite.** Same as `Shared.md` D.1, for the `[TargetControl]` section on the PB. I'd go with skip-the-write once you say yes. (Cockpit Custom Data that fails to parse is already left alone.)
   > Reply:

## D. Questions for you

Covered in B and C. If the CTC source should have a different label than `CTC` on the list, say what you prefer.
   > Reply:

## E. Ideas parked for later

1. **Map script** using this target list, and **player-proximity detonation.** See `Shared.md` C.4 and C.3. Screen sharing between scripts is still off, as you asked.
   > Reply:

## F. Done since last list

- Moved to MDK2, `minify=none`, `interactive=DoNothing`.
- Custom turret controllers are a target source (`8a094d6`).
- `[TC]` / `[TC_menu]` LCDs, `Menu=` / `Info=` surfaces, the Screens page, and Menu=-1 auto cockpit surface with snapshot/restore are committed (`80d8449`, `08553e1`, `db56e7b`).
- Menu hold matches Flight Systems (occupied seat only, empty seats Main, `SetValueBool` restore, no gyro/thruster overrides).
- Grids only, 10 minute ship expiry, stations kept, Flight AI intercept point, `scan`, and the hit-report hook were already in.
