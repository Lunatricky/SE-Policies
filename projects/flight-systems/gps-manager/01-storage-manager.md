# GPS Manager — store the book in PB Storage

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `28/01 Store the GPS book in PB Storage`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `28/01` prefix stays.

## What is wrong

Points live in Custom Data under `[GPS Library]`. A long book bloats the INI. A single bad line anywhere in Custom Data can make `ParseIni` fail and drop the library on the next rewrite. The standing rule is that the waypoint book uses the programmable block’s Storage (or a tagged `[FS_GPS]` block), never Custom Data.

## Required behavior

Move the book to `Me.Storage`.

Format (plain text, one point per line):

```
GPS Book
GPS:Mark:100.5:200.0:30.2:#FF75C9F1:
GPS Book end
```

- On load, if Storage is empty and Custom Data still contains `[GPS Library]`, import every valid numbered key once, write the book to Storage, then remove the entire `[GPS Library]` section from Custom Data so it is never written again.
- After that, Custom Data never contains GPS points.
- A point is still a name + three coordinates + the fixed color. Round to one decimal only when this script writes a line. Read with `double.TryParse`. Skip a malformed line.
- Write Storage only when the list actually changes. A failed edit leaves Storage untouched.
- The book survives recompile.

Do not add tags, dock flags, or planet/ore fields yet. That is the next file.

## Check

- Create here, recompile. The point is in Storage, not in Custom Data. The menu still shows the name.
- Delete a point. It is gone from Storage. Other points remain.
- A long book does not appear in Custom Data. Screen Colors and other owned sections are unchanged.
- Paste a bare `GPS:` line into Custom Data and recompile. The book in Storage is still there.
