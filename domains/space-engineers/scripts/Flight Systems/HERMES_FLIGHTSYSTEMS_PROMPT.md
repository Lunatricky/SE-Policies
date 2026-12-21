# Hermes prompt — Flight Systems (Menus) v2

Copy everything below the line into the agent.

---

You are working on **GitHub `Lunatricky/FlightSystems`, branch `Menus` only** (`Flight Systems/` MDK ingame script).

Do not touch sibling folders (`Auto Land`, `CruiseControl`, `Flight Systems Old`, …). Instruction limit matters: no LINQ-heavy allocs, no extra files unless a split of `Program.cs` is listed below.

## Already done — do not redo

- GPS book in `GpsStore` / `GpsWaypoint` (not PB Custom Data). Parser/formatter on `UtilsHelpder`.
- `SumEffectiveThrust`, shared gyro apply, `VectorHelper.Reject`.
- `FormatTime` hours fix.
- GPS → Land sets `Step.On` + `SoftAbort` + `Align`.
- Aim yaw sign: `yawSign = -Math.Sign(fwdHoriz.Cross(targetHoriz).Dot(gDown))`.
- Z stop: no full-`g` subtract on brake axis.

## This slice

1. Naming + comments + small safety (no INI key string changes).
2. Keep enums; LCD/chat must go through `EnumLabels` only.
3. Shared **terrain avoid** for CNav / GPS cruise / Orbit-climb / GPS-climb — first version only (no guessed 90° turns).

Small commits. No flight-law rewrite except terrain avoid as specified.

---

## Enums vs obfuscation — keep the enums

MDK minify/obfuscate **strips enum names**. `MainState.Gps.ToString()` in-game becomes `"1"` or similar. That is why `EnumLabels` exists.

**Still use enums in source.** They compile to ints. `switch (command.State)` is safe after obfuscation. What breaks is only:

- `.ToString()` on an enum for LCDs / Echo / Custom Data
- `Enum.Parse(typeof(MainState), playerText)` if you expected the name to exist at runtime

Rules:

- Logic, state machines, GPS tags in **code**: enums (`MainState`, `Step`, `ShipType`, `LocationType`, …).
- Anything a **player or LCD** sees or types: `EnumLabels.State(...)`, `EnumLabels.ParseState(...)`, etc.
- Never `enumValue.ToString()` in `Lcd1Display`, settings, Echo, GPS name builder, or `Command` parse.
- Confirm `Command` uses `EnumLabels.ParseState` / `ParseStep`, not `Enum.Parse`.
- Do **not** replace enums with string constants. You would lose compile errors when you add a mode and miss a switch.
- When you add an enum member, add **both** the label and the parse arm in the same commit. That pairing is the contract.

`EnumLabels` looking verbose is fine. It is the stable ABI after minify.

---

## Terrain avoid (new, shared)

### Problem

`SafeAltitude` is only checked **before** cruise (`GroundLevel < ic.SafeAltitude` → Preclimb). While `Climb()`, GPS `Step.Orbit`, or CNav/GPS cruise at pitch-up, **GroundLevel is not watched**. A ridge can walk up under the ship. Orbit climb never checks AGL at all.

There is no forward radar. “Turn left or right” is a guess. First version must not invent a heading.

### Detect (every flight tick while `Gravity > 0` and mode is CNav / GPS / Orbit)

```
floor = max(ic.SafeAltitude * 0.5, 4 * pc.StopYDist + 2 * gc.GridHeight)
closing = pc.ClimbRate < 0 && pc.GroundLevel < ic.SafeAltitude
danger  = pc.GroundLevel < floor || closing
```

Use hysteresis so it does not chatter: enter avoid on `danger`; leave only when `GroundLevel > ic.SafeAltitude` **and** `ClimbRate >= 0`.

Optional later (do not build now): `floor` also from pitch  
`SafeAltitude * cos(pitch)` — `GetMaxPitchAngle` already encodes climb capability. First slice uses `StopYDist` + `SafeAltitude` only.

### React — one helper, all three modes call it

`TerrainAvoidResult TickTerrainAvoid(...)` with two phases stored on `CommandParam` (add an enum `TerrainAvoidPhase { Off, BrakeClimb, Hold }` or a bool + remembered heading).

**Phase BrakeClimb (enter):**

1. Remember current horizontal heading (projected forward on the gravity plane) — CNav and GPS both need this to resume.
2. Kill / brake forward (`ResetThrusters` forward, allow brake). Do **not** keep cruise PID.
3. `GravityAlignedOverride` (level, nose not pitched into the hill) + up-thrust to climb (`MatchVerticalSpeed` with a small positive target, or existing `Climb` with cruiseSpeed `0` if that already means no forward).
4. Stay here until horizontal speed is small **and** `ClimbRate >= 0`, or `GroundLevel > ic.SafeAltitude`.

**Phase Hold / resume:**

5. When `GroundLevel > ic.SafeAltitude` and not descending: restore remembered heading (CNav: that heading; GPS: `AimHorizonToGps` again) and return to the caller’s previous `Step` (`Cruise` / `On` / `Orbit` climb).

Do **not** yaw 90° in this slice. If after level+vertical the AGL still falls, keep climbing vertical; do not pick a random side.

Hook from:

- `CircumNavigateStateSwitch` `On` and `Climb`
- `GPSStateSwitch` `Cruise`, `Climb`, `Orbit`
- Shared `Climb()` so Orbit GPS cannot skip the check

LCD: if avoid is active, append something like ` - Avoid` on the state line so it is visible.

---

## Naming / comments / hygiene (same slice if small; else follow-up commit)

Safe identifier renames **only**. Do **not** change INI key strings (`"Analog Throtle"`, `"Cnav Altitude"`). Read those exact keys forever or read old+new.

| Code today | Rename to |
|---|---|
| `BreakingThrusters` | `BrakingThrusters` |
| `AnalogThrotle` property | `AnalogThrottle` (key stays `ANALOG_THROTLE`) |
| `OcupiedController` | `OccupiedController` |
| `AbortShipContext` | `AbortFlight` |
| `String GetRuntimeInfo` | `string` |

Leave type name `UtilsHelpder`. Empty `GridManager`: delete or stop inheriting.

Comments: add **why** on antipode vs horizon aim, GPS land handoff, Z-decel, paint vs sprite bind. Delete `⭐` and `PD ShipContext.Controller`. Replace `TODO improve this!` on `ReloadOverrideGroup` with a real filter or remove it.

`AnalogThrust`: do not call `ForwardThrusters.First()` on an empty list.

Do **not** move all of `Program.cs` in this slice. If you split, only `TickTerrainAvoid` + maybe align helpers. No drive-by PID rewrite.

---

## Out of scope

- Full mountain routing / side-step yaw
- Replacing enums with strings
- Renaming INI keys
- GPS type taxonomy UI
- Other repo projects

## Done when

- LCD/Echo/Command never use enum `.ToString()` or `Enum.Parse` on obfuscated names
- CNav, GPS cruise, GPS/Orbit climb share one avoid that brakes, levels, climbs, then resumes heading
- Avoid is visible on the state LCD
- Identifier typos above fixed or listed as follow-up; INI strings unchanged
- Existing GPS land / aim / Z-stop behavior unchanged
