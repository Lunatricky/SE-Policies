# Warn with No and Bad

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `18/02 Warn with No and Bad`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. The `18/02` prefix stays.

Run this after `01-save-command.md`.

## Required behavior

Two strings cover the warnings: `No` and `Bad`. Each warning is that word, a space, and an ini key or command key that already exists. Do not add a new sentence.

`No` means the key is missing. `Bad` means the value did not parse. This includes a command field rejected by `01`. A cruise speed that does not parse is `Bad` and the cruise-speed key. A missing one is `No` and that same key.

Show each current warning in two places. Append the lines to the runtime echo, after the runtime text, on every tick that echo already runs. Do not echo them on their own, and do not put them above the runtime text. A line that comes and goes above it makes the runtime text jump. The menu has a page that lists the same lines, one per row, then `Back (C)`. The home list shows that page only while at least one warning exists. When the last warning clears, the row disappears and an open warnings page returns home.

Do not echo or list a key that parsed. When no warning exists, the echo is only the runtime text. Do not add a blank line or a heading for them.

## Check

- The obfuscated script is under 100,000 characters.
- Set cruise speed to `abc` and recompile. Every runtime echo ends with `Bad` and the cruise-speed key. The lines above it do not move. The menu has a row for that same line.
- Remove that key and recompile. The echo and the menu show `No` and the same key. The script keeps the default.
- Fix the key. The warning row is gone from the home list. The runtime echo has no warning line and no blank line where it was.
