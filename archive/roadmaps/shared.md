# Shared notes (6 Dec 2026)

Cross-script items for Flight Systems, MotherShip, MissileGuidance and TargetControl. Reply by section and number. Script-specific lists are in the other files in this folder.

## A. Housekeeping

1. **Unpushed commits.** Nothing below is pushed. Flight Systems `size-cleanup-dock-gps` is 2 commits ahead of origin (`45adcf1` Menu=-1, `41af58e` MDK2). Missiles `master` is 5 commits ahead (`08553e1` Screens/Menu=-1 through `a3c6cb1` MDK2 DoNothing). I will not push until you say to.
   > Reply:

2. **Open the solutions in VS 2022 and recompile the PBs.** MotherShip, MissileGuidance, TargetControl and Flight Systems now deploy from MDK2 in Visual Studio 2022 (or `dotnet build -c Release`). The deploy folder names are unchanged (`Flight Systems`, `MotherShip`, `MissileGuidance`, `TargetControl`). The other projects in the Flight Systems solution are still MDK1 and still deploy from VS 2019.
   > Reply:

3. **The other Flight Systems-solution projects are still on MDK1.** Sensor Detection, Where's Waldo, Ingot Inventory, Sprites, ODD, both Skid Steering projects, RotorSkid and Landing gear dock were left as they are. Mixing MDK1 and MDK2 in that solution builds fine in VS 2022; only the MDK1 ones no longer deploy from 2022.
   Options: 1 leave them until you work on one. 2 move them all now. I'd go with 1.
   > Reply:

4. **Scratch folders from the MDK2 tests.** `C:\Users\[UserName]\source\repos\_mdk2-ctc-test` and `C:\Users\[UserName]\source\repos\_mdk2-migrate` are throwaway. The first also left `CtcTest` and `RotorPistonHinge2` in your in-game script list. A copy of the last VS 2019 Flight Systems deploy is in `_mdk2-migrate\fs-deploy-copy`.
   Options: 1 I delete the two repo folders and you delete the two in-game script entries. 2 leave them. I'd go with 1.
   > Reply:

5. **Uncommitted policy edits already in the MD files repo.** Both copies of `GROK_SE_BUILD.md` still have uncommitted lines on the cockpit `Menu=-1` rule and the menu seat-hold rule (control off on the occupied seat only, no gyro/thruster overrides). Those lines describe what we already built. My later MDK2 policy commits did not include them.
   Options: 1 commit them as they are. 2 leave them uncommitted. 3 you want to edit them first. I'd go with 1.
   > Reply:

6. **Untracked `Flight Systems/setest.json`.** It showed up in the Flight Systems repo after today's work and I did not touch it. It may be from the SETest work. Should I leave it, gitignore it, or delete it?
   > Reply:

## B. Waiting on in-game tests that touch more than one script

1. **Seat thruster restore on a Suspended Control Station.** After the menu closes, that seat was not getting Control Thrusters back in both Flight Systems and TargetControl. The fix was to set `ControlThrusters` / `ControlWheels` / `MainCockpit` through the terminal property (`SetValueBool`), because the normal setters do nothing unless Main Cockpit is free. Please try the menu on a Suspended Control Station again in both scripts, and on any other seat types you care about.
   > Reply:

2. **Gyro question (both menus).** From a non-main seat with thruster control still on, the ship did not rotate with QE or the mouse, even though gyros were not disabled. We left gyros alone on purpose: the hold only turns control off on the occupied seat and makes the empty seats Main, so scripts keep flying. Please confirm whether that still feels right, or whether something still needs a change. No gyro or thruster overrides, per the rule we settled.
   > Reply:

3. **Hit report over IGC.** When TargetControl is present it writes `ReportHit=true` on the missile PBs. The missile then pulses `HIT|...` for several ticks before a fuse detonation (not on fuel-out). Keen only delivers a broadcast that is repeated on consecutive ticks. Please confirm TargetControl actually receives the hit and the tally goes up.
   > Reply:

## C. To discuss / future scripts

1. **Target-info pulse.** A later note: a missile (or similar) would pulse the enemy's GPS, name and id over the antenna for a few ticks, and only send again if it is a new enemy or the target has moved more than about 500 m. This is not started. Do you want to design it now, or leave it parked?
   > Reply:

2. **Swarm status after launch.** You were fine with pre-launch slot status only, and wanted a later display for several missiles of the same group once they are in the air. Not started. Leave parked?
   > Reply:

3. **Detonate near an enemy player.** If a player comes close to a missile or probe, detonate. It needs the AI blocks to lock onto players, not just grids. You marked this for later. Leave parked?
   > Reply:

4. **Map script (new).** A separate script that draws known grids: friendlies from transponders, enemies from TargetControl's list. Not started. Leave parked until you want to design it?
   > Reply:

5. **Probe script (new).** Probes sweep sectors, build a volume of what they have covered, and come back near the mother to report over a short-range antenna so the broadcast stays quiet. Not started. Leave parked?
   > Reply:

6. **Stealth and IGC, already settled, just so it stays in one place.** Only the mother broadcasts, except the hit pulse and any later pulse we agree on. Missiles keep the antenna on to receive. IGC sends are repeated on Update1 for `TxTicks` (default 12). Say if any of that should change.
   > Reply:

## D. Questions that affect more than one script

1. **Custom Data that fails `MyIni.TryParse`.** The policy says: do not rewrite a block's Custom Data when the parse fails; skip the write. Flight Systems already does that (`badCustomData`). MotherShip, MissileGuidance and TargetControl still rebuild and write a fresh `[Mother]` / `[Missile]` / `[TargetControl]` section, which can wipe text you typed. This is a behavior change, so I have been waiting on your yes.
   Options: 1 apply the skip-the-write rule to all three. 2 leave the rewrite. I'd go with 1.
   > Reply:
