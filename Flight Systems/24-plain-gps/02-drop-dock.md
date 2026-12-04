# Remove dock mode and the home approach

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `24/02 Remove dock mode and the home approach`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `24/02` prefix stays.

Run this after `01-max-speed.md`. Do not change how GPS lines are stored. The next file does that.

## What is wrong

Dock mode and the home-connector approach live in this script, and the script is past the character limit. The approach is also wrong: the connector list loads only while Dock Mode is on, and `homeHold` is cleared on the tick after arrival. That behavior belongs in another script.

## Required behavior

Remove dock mode and the home approach. That is the `dock` argument, the unsafe-dock warning, the Dock Mode toggle, the Dock blocks menu, the trigger and landing-pad groups and tags, the `[FS_home]` tag, the `:D` flight shift, `homeHold`, and the call that tries to `Connect`. Delete the methods, keys, menu rows, and warnings that only those paths use.

Fly to GPS stops short of the point, as a normal point does now. It does not aim a connector and it does not connect.

Land still locks the landing gear when it reaches the ground. A static grid still turns flight systems off and still restores the saved value when it is a ship again. Do not remove either of those.

## Check

- The obfuscated script is under 100,000 characters.
- The menu has no Dock Mode toggle and no Dock blocks page. The argument `dock` does nothing.
- Fly to GPS still stops short of the point. It does not connect.
- Land over open ground still locks the gears.
- A static grid still does not fly, and a ship still does.
