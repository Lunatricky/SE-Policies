# Enter dock mode when a Dock trigger gear locks

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Enter dock mode when a Dock trigger gear locks`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename.

Run this only after `01-dock-command-confirm.md` is committed. Do not edit `OnDock`, the warning, or the three-press counter. Do not implement the connector rules.

## Scope

A landing gear in the terminal group `Dock trigger` starts dock mode when it locks, at any altitude. Connectors are not part of this change.

The existing ini value `Dock Group`, whose default text is `Flight Systems`, is the list of blocks `SetBlocks` turns off after dock mode starts. Do not use that group as the trigger. Do not rename it.

The tag line is not a constant. It lives in the programmable block ini so the player can change it. `[FS_pad]` and the connector `Static` key are not part of this file. Those are read by other ships and stay fixed when they are added.

## Code that already exists

- `ReloadGridContext` reloads the grid. Tag sync belongs there, including when the Dock Mode toggle is off.
- `IniContext` section `Names & Tags` already holds player tags such as `Ignore` (default `[FS_ignore]`). `ParseIni` clears the programmable block custom data and writes back only the keys it knows. A new key that is not read and written there is deleted on the next parse.
- `IniSnapshot` remembers the last value in memory only. A recompile clears it, so it is not the record of the previous tag.
- The 50-tick check is `tickCount % 50 == 1` in `Flight Systems/Program.cs`. It sets `isDocked` from `ConnectorSafeToDock` through `connectorSafePasses`. Two passes are required. `AllowDockMode` gates that automatic path.
- `dockLatch` forces `isDocked` true. `autoDockSuppress` forces it false. `ManualExitDock` sets `autoDockSuppress`.
- Today suppress clears only after the connector cause goes away and then comes back:

```csharp
if (autoDockSuppress)
{
    if (!connectorOpen)
        suppressSawUnsafe = true;
    else if (suppressSawUnsafe)
        autoDockSuppress = false;
}
```

- `StaticConnectorStamp.HasExactLine` matches one whole custom-data line. Reuse it. Do not use `Contains`.
- `GearOnGround` exists and is not called. Leave it. Do not add an altitude test. The next file deletes it.
- `HandleLockGear` and `TryLock` lock gears for Land and SBurn. Do not change them. A tagged gear they lock may enter dock mode on a later 50-tick pass. That is intended.
- `DockToggle` charges batteries only when `anyConnected` is true. A gear lock must not start battery recharge. Do not change `DockToggle`.
- Blocks whose custom name or custom data contain `ic.IgnoreTag` are already skipped by `GetSameConstructBlocks`. A gear with that tag is not a trigger.
- Do not add a settings-menu row for this tag. The player edits it in the programmable block custom data.

## Required behavior

Group name stays `Dock trigger`.

Ini, section `Names & Tags`, key `Dock Trigger Tag`, default `[FS_trigger]`. Do not rename any existing key.

Also store the last tag that was actually written, in a section the menu does not show:

```ini
[Restore]
Dock Trigger Tag=[FS_trigger]
```

`ParseIni` must read and write that `Restore` key. The visible key is what the player edits. The `Restore` key is the previous spelling.

On every `ReloadGridContext`, for landing gears on this construct:

- Let `current` be `Dock Trigger Tag`. Let `previous` be the `Restore` value.
- If `previous` is non-empty and not the same exact line as `current`, remove only the `previous` line from every landing gear, including gears that are not in the group and gears that carry the ignore tag. Do not remove any other line.
- If the gear is in `Dock trigger`, `current` is non-empty, and that exact line is missing, append only `current`. Keep every other line of custom data.
- If the gear is not in the group and the `current` line is present, remove only that line.
- Skip a null or closed gear. An ignore-tagged gear is included in the `previous` removal and is not given `current`.
- If the player clears the tag, remove `previous` and do not write a blank line. No gear can trigger until the tag is set again.
- After the sweep, set the `Restore` key to `current`, including empty.
- Do not read or write connector custom data in this change. A connector sitting in `Dock trigger` gets no tag yet.

The first run has an empty `Restore` value, so nothing is stripped. Gears already in the group get `[FS_trigger]`, and `Restore` becomes `[FS_trigger]`.

Automatic entry, inside the existing 50-tick check:

- A trigger is a non-ignored landing gear that is locked and has the exact `current` line. Altitude does not matter. A mag plate counts only when it has that line, because a mag plate is an `IMyLandingGear`.
- This trigger is allowed only when `AllowDockMode` is true.
- `isDocked` is true when `dockLatch` is true, or when suppress is clear and either the existing connector passes still say so or a trigger gear is locked.
- Leaving dock mode must stay off while that same gear is still locked. Treat a locked trigger gear as part of the same cause bit the suppress logic already uses for `connectorOpen`. Suppress stays while that cause is still true. Suppress clears only after the cause has gone away, so a later new lock can dock again. Do not clear suppress on the tick the gear is still locked.

Do not call `GearOnGround`. Do not remove `FS_DOCK=Me`, `FS_DOCK=Other`, or `FS_STATIC=1`. The connector path stays as it is until the next file.

## Check

- A locked gear with no tag does not dock the ship.
- Adding that gear to `Dock trigger` and reloading writes `[FS_trigger]` and leaves the rest of its custom data in place. The programmable block ini shows `Dock Trigger Tag=[FS_trigger]` and `[Restore]` holds the same line.
- Locking it then enters dock mode at any altitude, including in space, when Dock Mode is on.
- Dock Mode off: the tag is still written, but the gear does not enter dock mode.
- `dock` while that gear stays locked leaves dock mode and does not enter again until the gear unlocks and later locks again.
- Removing the gear from the group and reloading removes only `[FS_trigger]`.
- Changing `Dock Trigger Tag` to `[FS_go]` and reloading removes `[FS_trigger]` from every landing gear and writes `[FS_go]` only on gears still in the group. `[Restore]` then holds `[FS_go]`. A recompile between the edit and the reload still removes the old line.
- Clearing the tag removes the old line and writes nothing.
- Land and SBurn still lock gears. Battery recharge does not start from a gear lock alone.
