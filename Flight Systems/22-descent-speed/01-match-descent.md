# Match speed on the way down

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `22/01 Match speed on the way down`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `22/01` prefix stays.

Do not add a planet name. Do not change the home-connector hold.

## What is wrong

`SuicideBurn` turns dampeners off and falls until the altitude is inside `StopYDist`. It never asks for a speed. `AutoLand` does call `MatchVerticalSpeed`, but the target is a fraction of the altitude, so a change in thrust does not change how fast the ship is allowed to fall.

`MatchVerticalSpeed` already rebuilds the hover percent from `MaxEffectiveThrust`. More atmo thrust lowers that percent. Weaker ions raise it. Leave that. The missing piece is the requested speed.

## Required behavior

Both descents call `MatchVerticalSpeed`. The target comes from the same upward net decel `StopYDist` already uses.

`safe = sqrt(2 * a * altitude)` when `a` is above zero. Otherwise the target is 0.

Land commands `0.35` of that safe speed. Suicide burn commands `0.75`. Neither command may be faster than that safe speed. Keep the land cap at cruise speed, and keep a descent of about 2 m/s once the ship is low. Suicide burn is not capped by cruise speed.

Pass the gain into `MatchVerticalSpeed`. Land keeps `0.5`. Suicide burn uses `1.5`. The other callers, including the home hold and the gear lock, keep today's gain.

Do not hand either descent to the lock step while it is still falling faster than its target. The home hold stays as it is.

## Check

- The obfuscated script is under 100,000 characters.
- Suicide burn no longer free-falls. It settles near its target, and that target is faster than land at the same altitude.
- In thicker air the atmo ship is allowed to descend faster. An ion ship in thicker air is commanded slower.
- Land still eases to about 2 m/s near the ground and does not dive at cruise speed.
- A home approach still holds and connects. It does not use the suicide-burn gain.
