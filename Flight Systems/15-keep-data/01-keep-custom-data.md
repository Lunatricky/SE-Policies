# Keep custom data across a recompile

Do not implement this file. `01.1-ordered-sections.md` replaces it. A run of this file deletes the ordered rewrite, and `01.1` has to put it back.

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `15/01 Keep custom data across a recompile`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `15/01` prefix stays.

## What is wrong

A recompile clears the programmable block custom data and writes the keys this script knows. A value the player edited is replaced. A section this script does not own is deleted. The `GPS start` / `GPS end` block is not ini, so that rebuild drops it too.

## Required behavior

A recompile reads the custom data and does not write it back.

When the running script changes one of its own values, re-read the custom data first, change that key, and write. Sections this script does not own stay. The text between `GPS start` and `GPS end` stays byte for byte, including when those markers are the only extra lines. If `GPS end` is missing, do not rewrite the custom data.

A key that is present keeps the player's text. Write a default only when the key is absent. Do not add a reset command.

## Check

- Edit a cruise speed and a tag. Recompile. Both are still the edited values.
- Add a section this script does not own. Recompile. It is still there.
- Put two GPS lines between the markers. Recompile. Both lines are unchanged.
- Change a toggle in the menu. That value updates. The GPS lines and the foreign section stay.
