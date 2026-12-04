# Drop a command the script cannot read

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `24/04 Drop a command the script cannot read`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `24/04` prefix stays.

Run this after `03-gps-library.md`.

## What is wrong

`WarnCommand` warns when the saved `Command` section cannot be read. The script writes that section. The player is not meant to. A bad value should not become a menu row or an echo line.

## Required behavior

If the saved command is missing, idle, or any of its fields cannot be read, stay Idle and do not restore the flight. Remove the `Command` section on the next write. Do not call `WarnCommand`, and do not show `Bad` for `State`, `Step`, `Land`, `Number`, `X`, `Y`, or `Z`.

A player-typed key still warns. A missing or unreadable cruise speed, and a bad Max Speed, keep the `No` and `Bad` lines they have now.

## Check

- Set `State=NotAFlight` under `Command` and recompile. The ship stays Idle. The section is gone after the script writes. Echo has no `Bad State` line.
- Set cruise speed to `abc` and recompile. Echo still shows `Bad` and that key.
