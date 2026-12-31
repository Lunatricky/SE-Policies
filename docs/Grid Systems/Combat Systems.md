# Grid Systems — Combat Systems logic reference

Behavior reference for the Combat Systems copy in Grid Systems.

- Repo: Lunatricky/SE-script-GridSystems, branch refactor/consolidate-system-scripts
- Copied from Lunatricky/CombatSystems master, commit 4b231d6
- Grid Systems commit that added it: 2d909ae
- Original repo left unchanged
- Shared/: not used by this script

## What it does
Turret lead. A turret named AIM REFERENCE stays under vanilla control and only supplies target lock, position and velocity. Other large turrets on the same grid are aimed at a predicted position from estimated target acceleration, with smoothing, and ShootOnce when elevation error is within 3.5 degrees.

Argument reload rescans turrets. If no reference turret is found, Main echoes an error and returns.

## Layout
- Program.cs: configuration fields, turret lists, constructor, Main.
- Domain/TargetingState.cs: nested TargetTracker and TurretData, plus tracker fields.
- Features/Reload.cs: Reload and the same-grid filter.
- Features/Targeting.cs: Run, AimTurret, PredictTargetState.

## Notes
- The source project was MDK 1.4.12 with minify None. The copy is an MDK2 SDK project with minify=none and interactive=DoNothing.
- The unused field SMOOTHING = 0.3 was removed. AimTurret uses its own local constant SMOOTHING = 0.5. Removing the unused field clears warning CS0414 and does not change aiming.
- MDK2 writes Instructions.readme as // comments instead of the MDK1 /* */ block. That is comment text only.
- Deployed script after this import: 12,749 characters.