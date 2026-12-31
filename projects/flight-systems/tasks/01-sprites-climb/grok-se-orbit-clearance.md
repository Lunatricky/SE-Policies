# Grok build — orbit-from-ground tail clearance

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is **scope** only.

**Branch: `multiSpritesWideLcd`** on `Lunatricky/FlightSystems`.  
On first edit: `git branch --show-current`. If it is not that name, stop and ask.

Do this **after** `GROK_SE_SBURN_LOCK_THRUST.md` if both are queued.  
Do not change SBurn lock, cruise PID gains, sprites, or INI key strings unless you add one optional clearance multiplier defaulting to 1.

---

## Problem

Orbit from the ground: align, then `Climb()` immediately pitches using `pc.DesiredUpVector` (`PitchUp` + `GetMaxPitchAngle`). On a long ship the **tail** hits the ground.

`OrbitStateSwitch` today:

```
On → GravityAlignedOverride → Preclimb → Climb
Climb = VectorAlignedOverride(..., DesiredUpVector) + CruiseControl
```

There is no vertical lift before nose-up. CNav/GPS `Preclimb` → `Climb` has the same gap if started from the dirt.

## Clearance to use

Do **not** guess a 90° turn. Lift straight up (keep gravity-aligned) until AGL covers the tail sweep, then existing climb.

Let

- `H` = `gc.GridHeight` (already: cockpit/center to lowest AABB point along gravity)
- `L` = ship length along **forward** (AABB half-extent along `WorldMatrix.Forward`, times 2)
- `θ` = climb pitch from `GetMaxPitchAngle` (degrees → radians), the angle `Climb` will use

Tail drop when rotating about the ship center ≈ `L/2 * sin(θ)`.

Need:

```
clearance = H + (L * 0.5) * sin(θ) + pad
pad = IsLG ? 2.5 : 0.5     // same units as GridHeight fudge, or a flat 2 m
```

Stay in a **vertical lift** step while `pc.GroundLevel < clearance` (and gravity > 0).  
Use `GravityAlignedOverride` + `MatchVerticalSpeed` with a modest **positive** climb rate (not -2). No forward cruise yet (`ResetThrusters` forward).

When `GroundLevel >= clearance` **or** `θ` is ~0 (no pitch, nothing to sweep), go to existing `Step.Climb`.

If already above `ic.SafeAltitude`, skip lift (current CNav behavior).

## Where to put it

Same helper for Orbit, CNav, and GPS climb-from-ground so they cannot drift.

Suggested:

- `Step.Preclimb` = still “level and stopped-ish”
- New `Step` **or** a bool on `CommandParam` for lift: `Clearance` / `Lift`
- `OrbitStateSwitch` after Preclimb succeeds → Lift until clearance → Climb
- CNav/GPS: if `GroundLevel < clearance` after Preclimb, Lift first; if already high, Climb as now

Do **not** invent a fourth terrain-avoid state machine. This is only “high enough to pitch.”

Compute `L` once in `ReloadGridHeight` (or next to it) as `GridLength` on `GridContext` so the tick does not rebuild AABB math twice. If gravity is zero, skip.

`GetMaxPitchAngle` / `PitchUp` stay as they are. Only the **when** of calling `Climb` changes.

## Do not

- Terrain-avoid 90° guesses
- Change UpReserve / FwdReserve / θ lock
- Pitch while AGL < clearance
- Use only `% of length` with no `sin(θ)` — a flat 20% is wrong when θ is 5° vs 30°

## Done when

- Long ship on the pad, Orbit: rises nearly level, then pitches. Tail does not scrape at the first pitch.
- Already at cruise altitude: no extra hover.
- Small ship / θ ≈ 0: Lift is a no-op or one tick.
- MDK compiles.
