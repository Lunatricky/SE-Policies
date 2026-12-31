# Store GPS points in an ini section

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `24/03 Store GPS points in an ini section`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `24/03` prefix stays.

Run this after `02-plain-gps.md`.

## What is wrong

Points live between `GPS start` and `GPS end`, which other scripts cannot read as ini. Create, Delete, and the old toggle parse that block with the rest of custom data, the parse fails, and the next save can publish an empty ini. A game line with decimals is skipped because the coordinates are parsed as integers.

## Required behavior

Store points in one section named `GPS Library`. Each point is one numbered key. The value is the game's GPS line. `Count` is how many keys there are.

```ini
[GPS Library]
Count=1
1=GPS:Mark:100.5:200.0:30.2:#FF75C9F1:
```

This section is not an owned key in the big rewrite. Copy it through unchanged, as a section this script does not own. Create and Delete change `Count` and the one numbered key. They do not rebuild the library, and a failed edit writes nothing.

Read coordinates with `double.TryParse`, so a pasted line with more than one decimal still loads. When this script writes a point, round each coordinate to one decimal. Do not rewrite the other lines just to round them. There is no dock flag and no extra tag. The menu shows the name. `A` and `D` do nothing on that list.

Create here uses the remote's position. Fly still stops short of the point.

## Check

- Create here adds one key under `GPS Library`, with one decimal, and the menu shows the name. Recompile. The line is still there.
- Paste a second line with many decimals. It loads. The first line is not rewritten.
- Delete removes only the chosen key. Screen Colors and a section this script does not own are still there.
- Fly goes to the point and stops short of it.
