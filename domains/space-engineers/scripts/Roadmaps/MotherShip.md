# MotherShip (6 Dec 2026)

Reply by section and number. Missile-side items are in `MissileGuidance.md`. Shared tests and housekeeping are in `Shared.md`.

## A. To do

1. **Open `Missiles.sln` in VS 2022, deploy MotherShip, and recompile the mother PB.** MDK2 writes `IngameScripts\local\MotherShip\script.cs` with `minify=none` (52,468 characters). The folder name is unchanged.
   > Reply:

## B. Waiting on your in-game test

1. **Silent mode, `SilentGo`, and the manual `go`.** With `SilentGo=true` under `[Mother]`, the mother does not broadcast GO. It puts `eta` in the fire command instead. You can still force a GO with the `go` argument. Please try a silent salvo and a manual `go`.
   > Reply:

2. **Salvo timing and the ring.** Arrival estimates include boost, acceleration and braking. The last in-game report was that the mother predicted arrival correctly. Please say if that still looks right with a full salvo, including late prints.
   > Reply:

3. **Paint, fire and salvo from the mother, and from TargetControl.** Paint uses the Fire Control camera (one ray). `paint clear` drops the painted target. Fire and salvo take a count or `all` and a GPS. Please shout if any of that has drifted since the last test.
   > Reply:

## C. To discuss / decide

1. **In silent mode, an early batch can release itself before later prints reach the ring.** Each missile self-releases at launch plus the mother's eta plus `SelfGoMargin` (5 s). If you print a second wave after the first is already waiting, the first wave's timer can fire before the later missiles arrive, so they go in without waiting.
   Options: 1 leave it. 2 change it so the go-at time is decided when the last missile of that salvo is actually ready (or printed). 3 something else you have in mind. If it bothers you, I'd go with 2. If it does not, leave it.
   > Reply:

2. **Error states on the mother LCD.** Ready, printing, fueling and not-setup are in. You asked to leave errors for later. What should count as an error (for example no camera, no warhead, no thrusters, setup failed), and should the missile report that to the mother LCD the same way it reports ready?
   > Reply:

3. **Custom Data parse-fail rewrite.** Same question as `Shared.md` D.1, for the `[Mother]` section. A failed parse can still replace the PB's Custom Data with a fresh template. I'd go with skip-the-write, once you say yes.
   > Reply:

## D. Questions for you

1. **Anything still wrong with the pre-launch LCD tiles?** Last time the overlapping sprites, the "configure missiles" message after a launch, and tiles disappearing were fixed, and you were happy with the LCDs. Say if something has come back.
   > Reply:

## E. Ideas parked for later

1. **Swarm status after launch.** See `Shared.md` C.2. The mother LCD stays pre-launch until you want that later display.
   > Reply:

2. **Target-info pulse.** See `Shared.md` C.1. The mother stays silent except for the broadcasts we already agreed (fire/GO when not in silent mode, and not the hit pulse, which comes from the missile).
   > Reply:

## F. Done since last list

- Moved to MDK2, `minify=none`, `interactive=DoNothing`.
- `SilentGo`, `eta` on the fire command, and the manual `go` command are committed, not yet signed off in game.
- IGC sends are an Update1 burst for `TxTicks`.
- Lidar paint on the Fire Control camera, `paint clear`, and fire/salvo with a count are in (this was still a note on 4 Dec, then we built it).
- Groups only (WHAM/LAMP portability), welder and projector toggle around launch, auto setup / wake a missile PB that was printed off, AutoFire, Spread/Direct, the 4 km ring with 2.5 km engage and 4.5 km follow, and Spread falling back to Direct in gravity.
