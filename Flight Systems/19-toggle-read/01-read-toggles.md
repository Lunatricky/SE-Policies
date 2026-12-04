# Read toggles before the menu can save them

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `19/01 Read toggles before the menu can save them`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `19/01` prefix stays.

## What is wrong

The Toggles page shows the fields in memory, not the custom data. A recompile starts those fields at the code defaults. `ParseIni` returns before it copies the saved toggles when `GPS end` is missing, or when `TryParse` fails on the whole text. The GPS lines are in that text and are not ini.

Custom data is not written on that early return, so the file still looks right. The menu is already showing the defaults. The first `A` or `D` on a toggle does `ic.AllowFlightSystems = !ic.AllowFlightSystems`, and that setter writes the in-memory default over the file.

## Required behavior

Take the `GPS start` / `GPS end` block out of the text, then parse the ini that remains. A GPS line must not stop the toggle read.

Read every toggle from that ini before the menu is drawn. A key that is present and is a bool becomes the field. A missing key keeps that toggle's code default. Do not use the live field as the parse default.

If `GPS end` is missing, still read the toggles, and still do not write custom data. The same if the ini part does not parse. The menu may show the values it read. It must not save a toggle that this run did not read.

A player change still flips the loaded value and writes that one key. It must not write the code default over a value that was in the file. Opening the menu, or opening the Toggles page, writes nothing by itself.

## Check

- The obfuscated script is under 100,000 characters.
- Set Dock Mode to true in custom data. Recompile. The Toggles page shows it on. Custom data still says true. Opening the menu does not change the file.
- Press `A` or `D` on another toggle. Dock Mode stays true in the file. Only the toggle you changed is written.
- Remove `GPS end` and recompile. The toggles still match the file. Custom data is not rewritten.
