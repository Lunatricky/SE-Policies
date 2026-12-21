# Store GPS points as plain lines

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `11/01 Store GPS points as plain lines`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `11/01` prefix stays.

## What is wrong

Each point is an ini section full of tags the flight does not use. `WriteCustomData` replaces the whole custom data with the ini text, so a raw list pasted underneath would be deleted on the next save.

## Required behavior

A point is one vanilla line between two marker lines. Coordinates are whole meters.

```
GPS start
GPS:Mark:-26744:-35937:-28200:#FF75C9F1:
GPS end
```

Read only between the markers. Split on `:`. Use the name and the three integers. Ignore the color. Skip a line that does not have them. Do not read a `GPS:` line outside the markers. If `GPS end` is missing, import nothing and do not change custom data.

If the markers are missing, write the two lines with nothing between them.

On every custom-data write, take the marker block out of the old text and append it after the ini. The ini write must not drop it.

Delete the per-point ini sections and the tag fields: location type, planet, region, ore, faction, and station. Delete the label maps and parsers that only those fields use. A saved point is a name and a position.

## Check

- Paste two lines between the markers and recompile. Both load. The lines are still there after the script writes custom data.
- A `GPS:` line above `GPS start` does not load.
- Remove `GPS end`. The script does not import, and it does not erase the lines.
