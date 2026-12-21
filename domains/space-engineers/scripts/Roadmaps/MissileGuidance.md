# MissileGuidance (6 Dec 2026)

Reply by section and number. Mother-side items are in `MotherShip.md`. Shared tests and housekeeping are in `Shared.md`.

## A. To do

1. **Open `Missiles.sln` in VS 2022, deploy MissileGuidance, and recompile each missile PB.** MDK2 writes `IngameScripts\local\MissileGuidance\script.cs` with `minify=none` (58,475 characters). The folder name is unchanged.
   > Reply:

## B. Waiting on your in-game test

1. **Ring hold: proportional burns, `HoldRadius`, and `velBand` 0.5.** Burns are 0–100% by velocity error, and the missile idles once it is inside `HoldRadius` of its ring point (your 100–200 m "close enough"). You also lowered the stopping velocity band from 2 to 0.5 in `Ring.cs`. That may need a fine-tune if they still hunt or sit too loose. Please watch a salvo at the ring, including in a gravity well if you can.
   > Reply:

2. **Self-release in silent mode.** If no GO arrives, the missile releases itself at launch plus the mother's eta plus `SelfGoMargin` (5 s). If GO arrives first, it still goes on GO. Please try both: a silent salvo that self-releases, and a `go` that beats the timer.
   > Reply:

3. **Hit pulse.** See `Shared.md` B.3. The pulse starts a few ticks before a fuse detonation, not when fuel runs out.
   > Reply:

4. **Gravity flight.** Braking in gravity holds the missile's weight first and uses leftover thrust to slow down, with a warning if gravity takes most of the thrust. Intercepting after entering a well is meant to be acceptable; hovering in gravity was the problem. Please say how that feels now.
   > Reply:

## C. To discuss / decide

1. **Dodge patterns while locked.** This is still on the roadmap and not started. You wanted patterns only once a target is locked, to dodge point defense. I have not assumed a pattern (weave, barrel, random offset, or something else), or when it starts and stops.
   Options: 1 we design it now (tell me what you want it to look like). 2 leave it parked until you want to talk it through. I need your lead here.
   > Reply:

2. **The early-batch silent release.** Same issue as `MotherShip.md` C.1: an earlier wave can self-release before later prints have joined the ring. If that bothers you, we should change how the go-at time is chosen. If it does not, we leave it.
   > Reply:

3. **Error states.** Setup currently reports printing, fueling and ready, and you asked to leave errors for later. See `MotherShip.md` C.2. What should the missile treat as a failed setup or a flight error, and should it keep retrying setup or stop?
   > Reply:

4. **Custom Data parse-fail rewrite.** Same as `Shared.md` D.1, for the `[Missile]` section. I'd go with skip-the-write once you say yes.
   > Reply:

## D. Questions for you

1. **Fuel-out already arms and detonates.** That used to be a future note. It is in the flight loop now (`fuel out: detonate`). It does not send the hit pulse. Is that what you still want, or should a fuel-out hit also be reported?
   > Reply:

2. **Anything still off about early detonation or the random hull aim?** We left Camera/Proximity around 6 m after your stationary-target tests, with the four fuse fixes and random aim at 70% of the box. You were going to test more, including moving targets. Any new results?
   > Reply:

## E. Ideas parked for later

1. **Target-info pulse** and **detonate near an enemy player.** See `Shared.md` C.1 and C.3.
   > Reply:

## F. Done since last list

- Moved to MDK2, `minify=none`, `interactive=DoNothing`.
- Proportional ring burns, `HoldRadius`, and your `velBand` 0.5 change are in, awaiting a fresh in-game pass.
- Self-release (`SelfGoMargin`) and receive-only antenna (broadcast only for the hit pulse) are in.
- Fuel-out detonation is in (hit pulse is not sent on fuel-out).
- Random lidar aim, the early-detonation fixes, gravity braking, flip-and-burn when there is no back thrust, auto setup every 100 ticks then shut down, and state kept across reprints, were already in before the last list.
