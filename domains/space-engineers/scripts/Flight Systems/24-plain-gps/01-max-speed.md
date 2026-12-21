# Do not crash on a bad Max Speed

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `24/01 Do not crash on a bad Max Speed`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `24/01` prefix stays.

## What is wrong

`Max Speed` uses `double.Parse`. A value that is not a number crashes the programmable block. Cruise speed already survives that with `TryParse`.

## Required behavior

Read `Max Speed` with `double.TryParse`. `Infinity`, `Infinite`, an empty value, and `00` still mean no limit, as they do now. Any other value that is not a number keeps the default and warns `Bad` plus the key, the same way a bad cruise speed does. A missing key warns `No` plus the key. Do not throw.

## Check

- Set `Max Speed` to `abc` and recompile. The programmable block runs. Echo shows `Bad` and that key.
- Set it back to `100`. The warning is gone and the limit is 100.
- `Infinity` still means no limit.
