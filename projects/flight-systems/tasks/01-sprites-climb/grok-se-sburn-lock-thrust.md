# Grok build — SBurn lock + leftover thrust override

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is **scope** only.

**Branch: `multiSpritesWideLcd`** on `Lunatricky/FlightSystems`.  
On first edit: `git branch --show-current`. If it is not that name, stop and ask.

Work only under `Flight Systems/`. Do not change climb pitch law, sprite columns, INI key strings, or `RenameSubgrids`.

---

## Bug A — SBurn sometimes never locks gear

### What happens

`SBurnSwitch` Drop → `LockGear` → `TryLock`. Lock often never sticks, so the ship sits in lock or bounces back to `Land`.

### Current code

`Program.SBurnSwitch` / `AutoLandSwitch` / `TryLock` (~754–775, 1144–1154).

```csharp
foreach (var g in gc.Gears)
    g.Lock();
return gc.Gears.Exists(g => g.IsLocked);
```

Problems:

1. `Lock()` does nothing if the gear is off, not `AutoLock`, or not `ReadyToLock`.
2. SBurn `LockGear` **leaves** the phase if  
   `UpVelocity > -(CruiseSpeed/4) && 4 * GroundLevel > 1 + StopYDist`  
   and jumps to `Land` / `Drop`. A bounce or a still-high AGL after burn exits lock before gears can grab.
3. `MatchVerticalSpeed(..., -2)` keeps a descent while trying to lock. Fine if close; if slightly high it never enters lock range.
4. Empty `gc.Gears` (gear only on a filtered-out grid) → `Exists` is false forever.

### Fix

In `TryLock`:

- Skip closed gears.
- `g.Enabled = true`, `g.AutoLock = true`, then `g.Lock()`.
- Prefer success when **any** gear is `IsLocked` **or** was `ReadyToLock` this tick after `Lock()`.
- If `gc.Gears.Count == 0`, do not spin forever: Echo/status and stop the -2 descent (dampeners only).

In `SBurnSwitch` `LockGear`:

- Do **not** jump to `Land` while any gear is `ReadyToLock` or `IsLocked`.
- Only bail to Land if clearly going back up and AGL is well above lock (keep a real hysteresis, e.g. GroundLevel > 3 * GridHeight **and** ClimbRate > 2).
- Keep calling `TryLock` while near the pad.

Do not change SuicideBurn ignition distance unless a lock miss is clearly from stopping too high (then only tighten the `1.1 * StopYDist + 2 * GridHeight` term after saying so in the commit).

Land `LockGear` should use the same `TryLock` (already does).

---

## Bug B — atmo thrusters keep a small override

### What happens

After abort / leaving cruise / analog W-S, atmo thrusters stay at a few percent override so the ship creeps.

### Causes in this tree

1. `CruiseControl` when `ForwardVelocity >= CruiseSpeed` calls `ResetThrusters(ForwardThrusters)` then **returns** without zeroing `currentOverride` / `currentBrake` / `integral`. Next apply writes the old PID again.
2. `AnalogThrust` only adds/subtracts `0.01` on forward. Nothing zeros those atmo blocks on abort except `ResetThrusters(gc.Thrusters)` — which **does** set override to 0. If analog ran and abort did not, leftover stays. `ForwardThrusters.First()` also throws if the list is empty.
3. `MatchVerticalSpeed` clamps to **minimum 0.01**. After land/SBurn that 1% can remain on **up** atmo if SoftAbort does not run or `UpwardThrusters` is a subset and other atmo (side) still have analog/cruise leftovers.
4. `ResetThrusters` only touches the list passed in. Side atmo are in `Thrusters` but not Forward/Up/Brake. SoftAbort uses `gc.Thrusters` (good). Cruise only resets forward.

### Fix

- `SoftAbort` / `AbortShipContext`: set `currentOverride = currentBrake = integral = lastError = 0` then `ResetThrusters(gc.Thrusters)` (already there).
- `CruiseControl` early-out: zero those four fields **and** reset forward **and** brake lists.
- `AnalogThrust`: if no W/S this tick, do not leave values; either leave them (player analog) or document that analog is sticky until abort. Guard `ForwardThrusters.Count == 0`.
- `MatchVerticalSpeed`: when `|error|` is small and we are not in Land/SBurn lock, do not force `0.01`. Floor `0` after abort. During lock, 0.01 hover-ish is OK.
- Optional one-liner in `ResetThrusters`: skip `Closed` blocks.

Do not add LINQ on the tick. Do not retune PID gains.

---

## Done when

- SBurn to a pad with working gears: at least one gear locks and the script aborts.
- Bounce that does not leave lock range does not flip to Land.
- Abort / cruise done / SBurn done: all listed thrusters `ThrustOverridePercentage == 0`.
- MDK compiles. No pitch/sprite edits.
