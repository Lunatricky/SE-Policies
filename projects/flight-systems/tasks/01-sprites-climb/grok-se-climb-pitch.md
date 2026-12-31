# Flight Systems — climb pitch and can't-clear landing (settled Dec 2026)

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file records a settled rule, not a task.

It replaces the pitch law in `GROK_SE_ORBIT_CLEARANCE.md`, `GROK_SE_CLIMB_AGL_DODGE.md` and `GROK_SE_FORWARD_RAY.md`. Those files call it `GetMaxPitchAngle` plus reserves and a 35° cap. That code is gone. Everything else in them stands (`Step.Lift`, `climbBoost`, the forward ray).

Code: `PhysicsContext.ComputeClimb`, `Program.Climb`, `Program.ClimbCannotClear`.

## Who uses it

All four climb paths share `Climb()` and `pc.ClimbPitch`:

1. Orbit command, `Step.Climb`
2. CNav, `Step.Climb`
3. GPS, `Step.Climb`
4. GPS, `Step.Orbit`

## Rule

1. Dampeners stay ON for the whole climb.
2. The script overrides **forward** thrust only, through cruise control. Forward override varies as the ship climbs: the ship has enough thrust to reach and then hold top speed. Do not force full forward thrust. Every thruster that is not on override helps the climb through the dampeners.
3. The nose goes up by a pitch worked out each physics tick from live `MaxEffectiveThrust`:

```
Up  = sum of functional up thrusters
Fwd = sum of functional forward thrusters
pitch = min(atan2(Fwd, Up), 85°)
```

With the nose raised by θ, up thrust lifts `Up·cos θ` and forward thrust lifts `Fwd·sin θ`. The sum is largest at `atan(Fwd/Up)`. So:

- more up than forward: pitch under 45°
- more forward than up: pitch from 45° up to 85°
- nothing in the angle depends on gravity or mass

85° and not 90° because `PitchUp` tilts toward the ship's current horizontal heading. A nose that passes vertical flips that heading.

4. There is no 35° cap in `PitchUp`.
5. `peakGravity` and `UnlockClimbPitch` are deleted. The angle has no weight in it, and for the can't-clear check live gravity is the right weight because gravity falls as the ship climbs.

## Can't clear gravity

```
lift = 0.90·Up·cos θ + 0.80·Fwd·sin θ        (live thrust, at the pitch above)
CanClear = lift > mass · gravity              (live gravity)
```

The 0.90 and 0.80 are the safety margin for dampeners and effective-thrust lag in atmosphere.

- Checked every physics tick. Atmospheric thrust drops with altitude, so it can turn false mid-climb.
- `Climb()` counts back-to-back flight ticks where it is false. 40 ticks (`ClearTicks`, about 2 s) abort the climb. A single good tick resets the count.
- Abort is `AbortShipContext`, then `command.State = Land`. That is the same hand-off as a GPS arrival.
- A non-atmo ship that cannot brake used to bounce Land back to Orbit (`AutoLand`). After a failed climb that would loop, so `landNoClear` skips the bounce until the next `AbortShipContext`.

Examples (thrust as a multiple of weight):

| Up | Fwd | Pitch | Lift | Clears |
|---|---|---|---|---|
| 3 | 1 | 18.4° | 2.81 | yes |
| 1.5 | 1.2 | 38.7° | 1.65 | yes |
| 2 | 2 | 45.0° | 2.40 | yes |
| 1.05 | 3 | 70.7° | 2.58 | yes |
| 0.5 | 1.2 | 67.4° | 1.06 | yes |
| 0.5 | 0.9 | 60.9° | 0.85 | no, lands |
| 1 | 0 | 0° | 0.90 | no, lands |
| 0 | 2 | 85° | 1.59 | yes |

## Tail clearance

`NeedsTailClearance` reads the same `pc.ClimbPitch`, so the lift height follows the steeper angle: `GridHeight + L/2·sin θ + pad`. Lift is skipped when `0.90·Up` cannot hold the weight, since Lift uses up thrusters only and would never finish. That ship pitches from the ground.

## Left alone

- `Step.Lift` itself, and `climbBoost` (it still sets the up thrusters to override 1 on steep terrain).
- Menu and seat-hold logic.

## Cruise control

`CruiseControl` compared forward speed with `ic.CruiseSpeed` while its PID targets the speed it was given. It now compares with the speed it was given. This matters for a CNav climb with a speed argument above the INI value.

## Test in game

1. Up-heavy ship: Orbit pitches under 45° and leaves gravity.
2. Forward-heavy ship: pitch over 45°, forward thrust ramps with cruise control, ship does not sink.
3. Underpowered ship: aborts after about 2 s and lands. Landing does not flip back to Orbit.
4. A ship that has more thrust than it needs does not abort at any altitude.
