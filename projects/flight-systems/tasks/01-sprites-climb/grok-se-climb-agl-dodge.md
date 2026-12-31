# Grok build — climb loses altitude: max up, cut forward, keep pitch

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is **scope** only.

**Branch: `multiSpritesWideLcd`** on `Lunatricky/FlightSystems`.  
On first edit: `git branch --show-current`. If it is not that name, stop and ask.

Do **not** add cameras or raycasts. Do **not** change tail-clearance `Step.Lift` (that only runs before the first pitch). Do not change pitch law (`GetMaxPitchAngle`, `PitchUp`, reserves).

---

## Problem

`Climb()` is shared by Orbit, CNav, and GPS. It pitches to `DesiredUpVector` and runs cruise. Pitch is the hull angle. The path is `atan(vertical speed / forward speed)`. Cruise keeps forward speed high, so the path is flatter than the nose. On a rising slope AGL falls and the ship meets the ground.

Do **not** level the nose. Do **not** fly vertical until SafeAltitude. Orbit must not exit climb at SafeAltitude (CNav and GPS already leave `Climb` when `GroundLevel > SafeAltitude`; leave that as it is).

`pc.GroundLevel` is the surface under the ship, not ahead. This pass does not see a cliff in front.

## Signal

Use `pc.ClimbRate` (gravity-aligned). Negative = AGL dropping.

Arm from either signal:

- `ClimbRate < -1` m/s for 5 ticks while `ForwardVelocity > 5`, or
- a forward ray hit inside threat range (`GROK_SE_FORWARD_RAY.md`). That one must not wait until altitude is already falling.

Do not arm during `Lift`, `Preclimb`, Land, or SBurn.

## What to do

No new step. A bool on the script (or on `CommandParam` if one already exists for transient flags) is enough: `climbBoost`.

When the streak hits 5, set `climbBoost`. While it is set, `Climb()` still calls `VectorAlignedOverride` to `DesiredUpVector` (same pitch), and also:

1. Up thrusters: `ThrustOverridePercentage = 1`, `Enabled = true`. That takes them off the dampeners on purpose.
2. Forward: `ResetThrusters` on forward and set `currentOverride = 0` so cruise does not write speed back into the hill on the same tick. Skip `CruiseControl` while `climbBoost` is set.

Release only when a forward scan is clear and `ClimbRate > 1` for 2 scans. A tick that does not scan must not release and must not reset that count. Then:

- `ResetThrusters` on the up list so override is **0** (do not leave 1% on atmo).
- Clear `climbBoost` and the streak.
- Next `Climb()` tick runs cruise again at the same pitch.

Do not wait for SafeAltitude. If AGL falls again, the streak may re-enter. No re-entry cap unless it chatters in testing.

Call this from `Climb()` only, so Orbit, CNav, and GPS share it. CNav/GPS code that already switches to level cruise above SafeAltitude stays.

## Do not

- `GravityAlignedOverride` during the boost (that levels the nose).
- Max up for the whole climb on flat ground.
- Turn, raycast, cameras, or new INI keys.
- Change `NeedsTailClearance` / `LiftClearance`, land, SBurn, or PID gains.

## Done when

- Flat ground climb: boost never starts, up thrusters stay on dampeners.
- Climb into a slope that eats AGL: pitch stays, forward thrust drops, up thrusters go to full override until climb rate is positive, then override is 0 and cruise resumes.
- Abort / leaving `Climb` also clears the up override.
- Orbit does not level off at SafeAltitude.
- MDK compiles.
