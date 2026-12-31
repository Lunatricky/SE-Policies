# Grid Systems — TargetControl logic reference

- Copied from Lunatricky/Missiles master, commit 49eeab2
- Branch: refactor/consolidate-system-scripts
- LCDInfo/Draw.cs moved to Features/Draw.cs. Behavior unchanged.
- SurfaceSnap stays in this project. It is not the same class as Flight Systems SurfaceSnap.
- Shared: `Shared/SeatHold.cs` (menu seat hold shared with Flight Systems and AMSM). `Features/SeatHold.cs` was removed.
- Deployed script matches the original build: 65,755 characters. After the shared seat hold: 71,379 characters (minify none).

## Menu seat hold
- Shared code: `Shared/SeatHold.cs`, rules in categories/coding/domains/space-engineers/scripts/menu.md.
- `menu` opens only from an occupied seat and only when another cockpit or remote on the construct can fly the ship and no other script's menu holds a seat; otherwise the reason is shown as the status message.
- Main: the hold ticks every tick (reapplied while the menu is open and during the key wait); the menu closes when the hold ends because its seat emptied or was removed.
- `CloseMenu` (argument or C on the list view) keeps the hold until the menu seat has no move or roll input.
- Passenger seats are no longer made Main (the old hold could pick one and then turn Main off on the remotes). The menu seat is never changed.
- Storage `H|id|ctl|thr|wheels|main` lines keep the same format as before, so holds saved by the old version are restored after a recompile.