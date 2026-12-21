# Mark dock points on the GPS line

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `23/04 Mark dock points on the GPS line`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `23/04` prefix stays.

Run this after `03-fuel-bars.md`.

## What is wrong

A home or connector point is still stored apart from the GPS markers, and old tag fields are still written on it. The menu never shows those points. Every point should be one game GPS line, and the only extra is a dock flag.

## Required behavior

Read and write points only between `GPS start` and `GPS end`. One point is one line, the game's GPS text, and nothing else. Do not store an offset, a heading, or the old tags. Do not move lines that already sit outside the markers. Do not sort the list.

A dock point has `D` as its own field after the color. The name does not contain the flag.

```text
GPS:Mark:100:200:300:#FF75C9F1:
GPS:Mark:100:200:300:#FF75C9F1:D
```

The menu shows `Mark` or `[D] Mark`. On the GPS list, `A` or `D` toggles that final field on the highlighted point and does not change the name or the order of the lines. Any number of points may have it.

A flight to a point without `D` stops short, as it does now. A flight to a point with `D`, when this ship has a connector tagged `[FS_home]`, shifts the target by the current remote-to-connector vector so that connector arrives on the point, then tries to connect. Recompute that vector while the flight runs. Do not write it down. With no tagged connector, fly that point like any other and do not connect. Do not match the connector's direction.

## Check

- The obfuscated script is under 100,000 characters.
- Create a point and recompile. It is one line between the markers. The menu shows the name.
- Press `A` or `D` on it. The stored line gains or loses the final `D`, and the menu shows or hides `[D]`. The name stays put.
- Fly to a normal point. The ship still stops short of it.
- Fly to a `D` point with a tagged connector. The connector reaches the point and the script tries to connect. With no tagged connector, it stops short and does not connect.
