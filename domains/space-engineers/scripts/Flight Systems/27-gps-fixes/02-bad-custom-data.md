# Keep custom data when a line will not parse

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `27/02 Keep custom data when a line will not parse`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `27/02` prefix stays.

Run this after `01-keep-gps-edits.md`.

## What is wrong

`ParseIni` clears `ini` and then parses. A raw `GPS:...` line, or any other line that is not valid ini, makes the parse fail and leaves `ini` empty. The next save writes only this script's sections. `[GPS Library]` and sections that belong to other scripts are deleted.

## Required behavior

Do not clear `ini` until the new text has parsed. A failed parse keeps the last good copy and does not save. No command save, toggle write, or color write may replace custom data while the text is bad.

Echo one line, `Bad custom data`, on every tick while the text is bad. Put it after the runtime line so the runtime does not jump. Stop echoing it when a later parse succeeds.

## Check

- Paste a bare `GPS:...` line into custom data and recompile. The echo shows `Bad custom data`. `[GPS Library]` and the other sections are still there.
- Remove the bad line and recompile. The echo line is gone. A normal save works again.
