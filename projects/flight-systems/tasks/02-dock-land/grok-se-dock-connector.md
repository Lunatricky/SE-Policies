# Grok build — connector dock tags and mothership

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is scope only.

**Branch: `dock-connector-tags`**, cut from `dock-gear-static` after that work is on the branch.  
On first edit: `git branch --show-current`. If it is `dock-gear-static`, `git checkout -b dock-connector-tags` and continue. If it is already `dock-connector-tags`, continue. Any other name: stop and ask. If `GearOnGround` or `FS_STATIC=1` from the previous task is missing, stop and ask.

Work only under `Flight Systems/`. Do not add the manual `dock` command or the Land-command hook.

---

## When a connector may dock this ship

Replace `isDocked = anyConnected` in the 50-tick check. A connected connector is not enough.

This ship may enter dock mode from connectors only when `AllowDockMode` is on and **one** of these is true:

1. This ship's own connector Custom Data contains the exact line `FS_DOCK=Me`, and **Mothership is off**.
2. The connector this ship is locked to (`OtherConnector.CustomData`) contains the exact line `FS_DOCK=Other`.
3. The connector this ship is locked to contains the exact line `FS_STATIC=1`.

Do not read `OtherConnector.CubeGrid.IsStatic`. Do not compare grid size or mass.

`FS_DOCK=Me` on the **other** ship's connector must not dock this ship. That is a tug: the tug connector stays untagged, the towed ship owns `FS_DOCK=Me`, and only the towed script shuts its thrusters off.

While Mothership is on, this ship does not dock itself because of any of its own connectors, including one tagged `FS_DOCK=Me`. Rule 2 and rule 3 still dock a **visitor** reading those lines on the mothership's connector. They do not dock the mothership.

Ignore connectors whose name or Custom Data contains the existing ignore tag `[FS_ignore]`. Those are already left out of `gc.Connectors`. Still read `OtherConnector` even if this ship would have ignored that remote block. The tag on the remote block is the signal.

`OtherConnector` can be null. Treat that as not safe.

Require the same safe result on **two** passes of the 50-tick check before `AbortShipContext` and `DockToggle`. One flicker must not kill thrust. Clearing dock mode when the condition becomes false can happen on the next pass. Do not debounce the exit.

`Status` must be `MyShipConnectorStatus.Connected`.

## Custom Data lines

Append a single line. Never replace the rest of the Custom Data.

| Line | Who shuts down |
|---|---|
| `FS_DOCK=Other` | The ship that connected to this connector. The owner keeps flying. |
| `FS_DOCK=Me` | The owner of this connector, unless this ship is a mothership. |
| `FS_STATIC=1` | Already written by the previous task. Visitor treats it as a station. |

## Mothership INI

New bool on the existing Toggles section. Do not rename `Dock Mode` or any other key.

- INI key: `Mothership`
- Default: false
- Settings LCD: one new row in `ToggleSectionEdit`, directly under `Dock Mode`, same A/D toggle pattern.

New string on Names & Tags:

- INI key: `Dock Port`
- Default: empty
- Value: the connector `CustomName`

Settings LCD: a row that cycles `gc.Connectors` with A/D and stores that name. No connectors: show a fixed label `none`, not an enum name.

When the stored name matches a connector, make sure that connector's Custom Data contains the line `FS_DOCK=Other`, and remove that line from any other connector on this construct that this script added. Do not remove `FS_DOCK=Me` or `FS_STATIC=1`. Do not wipe the rest of the Custom Data.

When Mothership is on and `Dock Port` is empty, `Echo` once per grid reload: `Mothership is on but no dock port is assigned.` Do not treat the other connectors as ports.

When Mothership is turned off, leave an existing `FS_DOCK=Other` line in place. The line is the signal. The bool only stops this ship docking itself from its own connectors, and it is what the LCD uses to assign the port.

## Do not

- Dock from `GearOnGround` here.
- Add `dock` / `dock confirm` arguments.
- Change climb, raycast, or sprite column layout.

## Done when

- Connecting to an untagged dynamic grid does not set `isDocked`.
- Connecting to a connector tagged `FS_STATIC=1` or `FS_DOCK=Other` does, after two 50-tick passes, and the owner of an `FS_DOCK=Other` connector does not dock.
- A ship whose own connector says `FS_DOCK=Me` docks, unless Mothership is on.
- The new INI keys round-trip through Custom Data and the settings LCD.
- MDK compiles. C# 6 only. No `Enum.Parse` on the new labels.
