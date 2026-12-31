# Sync dock group tags without a recompile

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Sync dock group tags without a recompile`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this after `01-tag-sections.md`. Use the ini values from that file, including Landing Pad Tag. Do not hardcode `[FS_pad]`.

## What is wrong

`SyncDockTriggerGears` and `SyncDockConnectors` run from `ReloadGridContext`. Adding or removing a block in the Dock trigger or Landing pad group does nothing until the script is recompiled. The 50-tick pass never looks at those groups.

## Required behavior

On its own pass, every 100 ticks, compare the member entity ids of the three groups with the ids from the last sync. Do not add this to the `tickCount % 50 == 1` dock pass. That pass already decides docking and then returns.

- Dock Trigger Group gears
- Dock Trigger Group connectors
- Landing Pad Group connectors

If every id list is the same, stop. Do not read or write custom data.

If any list changed, call the same two sync methods the reload already calls. A new member gets its line. A member that left loses that line. Pad still wins over trigger. Ignored blocks still get no line. Then remember the new id lists.

Do not scan every gear and connector on the construct just to decide that nothing changed. The group lookup is the cheap check. The custom-data pass is only for a real change.

A tag edit still updates lines through the reload path. This file does not move that.

## Check

- Add a gear to Dock trigger while the script is running. Within one 100-tick pass its custom data gains the trigger line. No recompile.
- Remove it from the group. The line is removed on a later 100-tick pass.
- A pass where the groups did not change does not write custom data.
- A connector added to Landing pad gets the pad line and not the trigger line.
