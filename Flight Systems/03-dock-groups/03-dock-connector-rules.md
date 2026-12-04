# Dock from trigger connectors, landing pads, and static grids

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Dock from trigger connectors, landing pads, and static grids`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this only after `02.1-dock-trigger-group.md` is committed. Do not change `OnDock`, the warning, or the three-press counter.

## Scope

Replace the connector dock lines on `dock-land` with two groups and one connector ini key. Do not add a station class. Do not treat a rotor-linked grid as static.

These lines exist today and are the code to remove from the dock decision:

- `FS_DOCK=Me`
- `FS_DOCK=Other`
- `FS_STATIC=1`

They are written by `StaticConnectorStamp.Apply` and `StaticConnectorStamp.ApplyDockPort`, and read by `ConnectorSafeToDock`. Stop writing them. Stop reading them. Remove a leftover line when that connector is synced. Do not translate an old line into the new behavior. A ship that only had those lines will not auto-dock until it uses a group below, or until its programmable-block grid is static and the new key is written.

`[FS_pad]` and `[Connector]` do not exist yet. Add them. `Dock Trigger Tag` and its `[Restore]` copy already exist. Do not create a second copy of that pair.

## Code that already exists

- `Dock trigger` and the ini key `Dock Trigger Tag` already exist from `02`. The default line is `[FS_trigger]`. The previous spelling is stored at `[Restore]` / `Dock Trigger Tag`. `02.1` put the group name in `Names & Tags` / `Dock Trigger Group`, default `Dock trigger`. Use that value for gears and connectors. Do not hardcode the group name again. A connector in that group is still ignored until the rules below.
- The 50-tick check sets `isDocked`. `AllowDockMode` gates the automatic path. `dockLatch` and `autoDockSuppress` already exist. A locked trigger gear is already part of the suppress cause.
- `DockToggle` charges batteries only when `anyConnected` is true. Keep that. A pad or a static connector can set `anyConnected`. A gear lock must not.
- `IniContext` has a `Mothership` toggle and a `Dock Port` value. `Dock Port` stores one connector's custom name. `ApplyDockPort` writes `FS_DOCK=Other` onto the connector with that name and removes it from the others. Page 2 of `SettingsScreens` shows both rows. `Program` warns when Mothership is on and `Dock Port` is empty. The `Landing pad` group replaces this. Delete `DockPort`, `ApplyDockPort`, the settings helpers that only exist for that row, and the empty-port warning. Stop reading and writing the `Dock Port` ini key so the next parse drops it. Do not keep it as a dead key.
- The ini key `Dock Group` (default `Flight Systems`) is still the blocks `SetBlocks` turns off. Do not use that group as a trigger and do not rename it.
- `ParseIni` clears the programmable block custom data and writes it back from the keys it knows. A key that is not read and written there is deleted on the next parse. The crash copy is that same custom data, the block whose text starts with `[Flight Systems: entityId]`. There is no second store.
- `ReloadOverrideGroup` skips a block whose custom data contains `Flight Systems`. Do not change that filter.
- `HasExactLine` matches one whole custom-data line. Reuse it for the current `Dock Trigger Tag` and for `[FS_pad]`. Do not use `Contains`.
- `Me.CubeGrid.IsStatic` is the station test. `Apply` currently walks rotors, hinges, and pistons and stamps every connector on that chain when any linked grid is static. Do not keep that walk as the station test.

## Required behavior

`Landing Pad Group` is new. No menu row. No `[Restore]` copy. `Dock Trigger Group` already exists from `02.1`. Do not add it again.

| Key | Default |
|---|---|
| `Landing Pad Group` | `Landing pad` |

`Dock Group` (default `Flight Systems`) stays the blocks `SetBlocks` turns off. Do not reuse it and do not rename that key.

The trigger tag stays `Dock Trigger Tag`. The pad tag stays the hardcoded line `[FS_pad]`. Other ships read that line. They do not read the group name.  
Connector ini, only on a connector welded to the programmable block's own grid:

```ini
[Flight Systems]

[Connector]
Static=true
```

`Static` is the only key a visitor reads. The title is the section `[Flight Systems]`, not the programmable block's `[Flight Systems: entityId]` line.

On every `ReloadGridContext`, for connectors on this construct:

- Let `current` be `Dock Trigger Tag` and `previous` be the `[Restore]` value of that same key. The gear file already removes `previous` from gears. This file also removes `previous` from every connector on the construct when it differs from `current`, then sets `Restore` to `current` once.
- In `Dock Trigger Group` and not in `Landing Pad Group`: append `current` if that exact line is missing and `current` is non-empty.
- In `Landing Pad Group`: append `[FS_pad]` if that exact line is missing. Pad wins, including when the connector is also in `Dock Trigger Group`. Do not let `current` on that connector dock this ship. You may leave or remove the trigger line. The reader must ignore it either way.
- Not in a group: remove only that group's line.
- Skip a null, closed, or ignore-tagged connector.
- Do not replace the connector's custom data. Keep every other line.

Station flag, same reload:

- Write it only when `Me.CubeGrid` is static, and only onto connectors whose `CubeGrid` is that same grid. A connector on a rotor or hinge arm does not get `Static=true`. Put that arm in `Landing pad` if visitors should dock to it.
- Set `Static=false` on those same connectors when the programmable block's grid is a ship again.
- If `MyIni.TryParse` fails, or writing the ini back would drop the trigger line, `[FS_pad]`, or any other existing line, edit the `Static` line in place. Do not clear the custom data.
- This write runs even when the Dock Mode toggle is off and even when Flight Systems is off. Visitors decide with their own toggle.

This ship enters dock mode from a connector only when `AllowDockMode` is true, suppress is clear, and this grid is not static. Any one of these is enough:

- This connector is connected, has the exact current `Dock Trigger Tag`, and does not have `[FS_pad]`.
- The other connector has the exact line `[FS_pad]`.
- The other connector's `[Connector]` key `Static` parses as true.

A static grid never auto-docks. Not from its own gears, not from its own connectors, not from the other ship's pad. `dockLatch` from the dock command still holds. Keep two passes before a connector cause sets `isDocked`. One failed read must not dock and must not undock.

Suppress uses the same cause bit as the gear file. A connected trigger, pad, or static connector keeps that cause true. Leaving dock mode stays off until that cause has gone away. A later new connection may dock again.

While the programmable block's grid is static, force the visible Flight Systems toggle off so flight commands do not run. Keep the previous value in the programmable block ini, in a section the menu does not show:

```ini
[Restore]
Flight Systems=true
```

Write `[Restore]` only on the change to static, when the key is absent. A later reload while the grid is still static must not replace it with `false`. When the grid is a ship again, copy that value back onto the visible toggle and delete the key. Do not change the stored low-fuel-land value. Skip flight setup while the grid is static even if low-fuel land is on.

Delete the rest of that old path, not only the menu rows:

- `Mothership` in `IniContext`, its menu row, and the `Dock Port` row. Lower that page's `ClampRow` by 2. Stop reading and writing both keys.
- `mothershipPortWarning` and the report line `Mothership is on but no dock port is assigned.`
- `DockMe`. It is only read, never written.
- `StaticConnectorStamp.Apply` and its rotor, hinge, and piston walk. That walk exists only to stamp `FS_STATIC=1`.
- `ApplyDockPort`.
- `dockPortsListed`, `EnsureDockPortConnectors`, `DockPortLabel`, and `CycleDockPort`.

Keep `HasExactLine` and the line add/remove helpers if the new tag sync uses them. Keep `dockLatch`, `autoDockSuppress`, and `gearLockNote`. Those are still used.

## Check

- A connected connector with no tag and a non-static other grid does not dock this ship.
- A connector added to `Dock trigger` gets only the current `Dock Trigger Tag`, then docks this ship when connected. Dock Mode off does not dock, and the tag is still written. Changing that tag removes the previous line from connectors as well as gears.
- The same connector also in `Landing pad` does not dock this ship. The other ship docks when its own Dock Mode is on.
- Converting the programmable block's grid to a station writes `Static=true` on its own connectors only. A visitor docks. This grid does not. An arm connector on a rotor is unchanged.
- Flight Systems turns off on that conversion, `[Restore]` keeps the old value, and converting back to a ship restores it. A second reload while static does not overwrite `[Restore]`.
- `FS_DOCK=Me`, `FS_DOCK=Other`, and `FS_STATIC=1` are no longer written or read. Other custom-data lines on the connector stay.
- The Mothership toggle and the Dock Port key are gone from the menu and from the programmable block ini. The blocks-to-turn-off group is still `Flight Systems`.
- Manual `dock` still works with the Dock Mode toggle off, and a static grid can still be latched by that command.
