# Fly to GPS is a plain point again

Repo: `Lunatricky/FlightSystems`\
Branch: `dock-land`\
Commit subject: `24/02 Fly to GPS is a plain point again`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `24/02` prefix stays.

Run this after `01-max-speed.md`. Do not change how GPS lines are stored. The next file does that. Do not change Dock Mode.

## What is wrong

Fly to GPS still treats a `:D` line as a home connector approach. It shifts the target onto `[FS_home]`, sets `homeHold`, and tries to connect. That approach belongs in another script. Dock Mode is a different feature and stays.

## Required behavior

Fly to GPS stops short of the point, for every point. Remove the `:D` flight shift, `homeHold`, the home-connector target, and the `Connect` call on arrival. Delete the methods and fields that only that approach uses.

Do not remove the `dock` argument, the unsafe-dock warning, the Dock Mode toggle, the Dock blocks menu, the trigger and landing-pad groups, or the `[FS_home]` tag. Dock Mode keeps working as it does now.

Do not read or write GPS tags such as asteroid, planet, base, or ore. A point is a name and a position. The menu shows the name.

Land still locks the landing gear and connectors with \[FS_trigger\] tag when it reaches the ground.

## Check

- Fly to a normal point and to a `:D` point. Both stop short. Neither connects.
- Dock Mode still toggles. The Dock blocks page is still there. The argument `dock` still opens the warning.
- Land over open ground still locks the gears.