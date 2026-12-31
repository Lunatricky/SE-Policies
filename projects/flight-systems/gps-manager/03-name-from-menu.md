# GPS Manager — name from the menu

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `28/03 Name from the menu`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `28/03` prefix stays.

Run this after `02-allowed-name-parts.md`.

## What is wrong

Create here always writes `Mark`. Rename does not exist in the menu. The player must open the terminal and edit Storage to give a point a useful name.

## Required behavior

The GPS list in the settings menu stays the entry point. It shows the finished names.

Space on a name opens: Fly, Rename, Delete, Copy, Back.

**Rename** opens a short wizard that walks the allowed parts in order:

1. Type (list of the allowed types). A/D or W/S to move, Space to pick.
2. Planet (list of the allowed planets). Default to the planet under the ship if gravity > 0, else Space.
3. Ore — only shown when Type is Mine or Ore. Required in that case.
4. Suffix — optional text entry. Accept only the allowed characters. Empty is allowed.
5. Confirm — shows the assembled name. Space saves it; Q or Back discards.

The same wizard is used for **Create here** (starts with Type instead of immediately writing `Mark`).

After a successful Rename or Create, rewrite that one line in Storage and refresh the list. Do not rewrite other lines.

Fly and Delete behave as they do now. Copy Echoes the single vanilla GPS line (or writes it to the clipboard if the game exposes it).

## Check

- Create here opens the wizard. Picking Base / EarthLike / (no ore) / empty suffix writes `Base EarthLike`.
- Rename an existing point. The old name is replaced. Other points are unchanged.
- Ore step is skipped for Base and shown for Mine.
- Confirm shows the exact string that will be stored. Cancel leaves Storage untouched.
- Fly still goes to the point and stops short.
