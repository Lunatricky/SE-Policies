# GPS Manager overview

Sequential tasks for a constrained GPS book.

1. `01-storage-manager.md` — move the book from Custom Data `[GPS Library]` to PB Storage.
2. `02-allowed-name-parts.md` — define the only legal name parts and the rules that reject nonsense combinations.
3. `03-name-from-menu.md` — wizard so Create and Rename build a legal name from the menu.
4. `04-import-and-list.md` — import from argument and show distance / sort in the list.

Standing rule: the book lives in Storage (or a tagged `[FS_GPS]` block). Custom Data never holds GPS points after the first import.

Notes moved from Flight Systems/28-gps-manager/ on 2026-11-25.
