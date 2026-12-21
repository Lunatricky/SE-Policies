# Remove glide, suicide burn, and unused code

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/07 Remove glide, suicide burn, and unused code`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/07` prefix stays.

Run this last, after `06-land-margin.md`.

## What is wrong

Glide and Suicide burn are still commands. Fly to GPS replaces Glide. Land replaces Suicide burn. Both still carry menu rows, arguments, and methods. Older paths that nothing calls are still in the block.

## Required behavior

Remove Glide and Suicide burn. That is the command, the argument, the menu row, the toggle, the enum member, the label, and every method only that command reaches. The command is saved as a label, so removing the enum member does not shift a stored number.

Land stays, including the landing zero from the previous file. Fly to GPS stays, including a dock point. Anything both of the removed commands used, and that Land or GPS still uses, stays. Where the removal leaves Land with a branch that can only be the Land path, fold that branch away.

After the removal, delete methods, ini keys, menu rows, and warnings that nothing calls. Do not keep a method for a later pass. Do not remove a shared helper that a remaining flight still calls. Do not add a feature in this file.

## Check

- The obfuscated script is under 100,000 characters.
- The flight menu has no Glide and no Suicide burn. The arguments `glide` and `sburn` do nothing.
- Land still descends to the raised zero and locks the gears.
- Fly to GPS still flies, and a `D` point with a tagged connector still tries to connect.
- A search for the removed methods finds no leftover that nothing calls.
