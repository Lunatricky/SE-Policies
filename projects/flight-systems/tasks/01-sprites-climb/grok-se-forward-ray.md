# Grok build — predictive forward ray

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. Scope only.

**Branch: `multiSpritesWideLcd`.** On first edit: `git branch --show-current`. If it is not that name, stop and ask.

This replaces the ray that only ran in level cruise and refused to cast until the camera could cover the full look distance. That version never saw a hill during `Climb`.

## Where it runs

In gravity, not during `Lift` or `Preclimb`:

- CNav `Step.On` and GPS `Step.Cruise`: a close hit goes to `Preclimb` (start the climb early).
- Orbit `Step.Climb`, CNav `Step.Climb`, GPS `Step.Climb`, and GPS `Step.Orbit`: a close hit calls `ArmClimbBoost()` (same boost as `GROK_SE_CLIMB_AGL_DODGE.md`: keep pitch, up override 1, forward thrust off).

Do not leave `Climb` for SafeAltitude while `climbBoost` or the last scan still blocks (`rayBlocksLevel`). Orbit still does not level off at SafeAltitude.

No camera block: behavior unchanged. A cockpit view is not `IMyCameraBlock`.

## Cast

Cache one result per `tick`. Leave `EnableRaycast = true` between casts so the camera charges. Do not turn it off after a cast.

At most one cast per 10 ticks. Cast distance is `min(threat, AvailableScanRange)`, not the full threat:

```
threat = clamp(max(StopZDist * 1.5, CruiseSpeed * 4), 50, 2000)
```

If the charged range is under 20 m or `CanScan(cast)` is false, do not cast. Keep the previous `rayBlocksLevel`. A short cast that hits still counts when `distance < threat`.

Ignore own-grid entity ids. Use `cam.Raycast(cast)` along the camera, not a world-direction overload.

## Release

While boosting, do not release on climb rate alone. On a scan that is clear and `ClimbRate > 1`, count one. After 2 such scans, clear the up override and resume cruise at the same pitch. Throttled ticks do not count and do not reset that streak.

The negative-`ClimbRate` arm in `Climb()` stays. A forward hit must also arm, without waiting for altitude to fall.

## Do not

- Require `CanScan` of the full 2000 m look.
- Level the nose for the boost.
- Add INI keys beyond the existing `[FS_RAY]` camera tag.
- Raycast every tick.

## Done when

- No forward camera: CNav unchanged.
- Level CNav toward a cliff inside threat range: enters Preclimb before AGL collapses.
- Already in Climb with a face ahead: forward thrust drops, up thrusters go to 1, pitch stays, and it does not level off at SafeAltitude while the hit remains.
- Own-grid hits do not trigger. MDK compiles.
