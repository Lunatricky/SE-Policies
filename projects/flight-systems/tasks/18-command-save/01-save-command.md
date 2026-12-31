# Save the running command

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `18/01 Save the running command`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `18/01` prefix stays.

Use the existing custom-data write. Do not clear foreign sections. Do not add a second copy of the mode for other scripts.

## What is wrong

The running command is only in memory. A restart forgets it. The mode toggles also start false. `ToggleCommand` treats a false toggle as off and sets the step to `Off`, which cancels a flight that was just restored.

## Required behavior

When the command changes, write a `Command` section. Write a field only when it is not the default. Use the labels that already exist.

| Field | Write it when | Value |
|---|---|---|
| State | Not `Idle` | `EnumLabels.State` |
| Step | State is not `Idle` | `EnumLabels.StepName` |
| AutoLand | Not `Idle` | `EnumLabels.Land` |
| Number | Not `0` | The number |
| X Y Z | The target is not `0,0,0` | Whole meters |

`Idle` removes the `Command` section. A stale `Land` must not survive. Do not write the downward hit, the cruise smoothing, or dock mode.

On the next start, read that section. Do not run the flight until a controller exists. Ignore `Abort` and `Reload`. A `Gps` value with no X Y Z is ignored. The warning is `Bad` and the key `X`, and the command stays `Idle`. `02` is what shows that warning. Any other saved state is restored, including its step and its target.

Set that mode's toggle to true directly. Do not call `SetActiveMode` or `ToggleCommand` for the restore. A saved step of `Toggle` becomes `On`.

## Check

- The obfuscated script is under 100,000 characters.
- Start Land and recompile. It is still Land, on the same step, and it keeps descending.
- Reach Idle and recompile. It stays Idle. The `Command` section is gone.
- A `Gps` section with no coordinates does not fly. The warning is `Bad` and `X`. The command stays `Idle`.
- Open Flight after a restored Land. Land is highlighted. Selecting it turns the flight off. It does not reset the step and keep flying.
