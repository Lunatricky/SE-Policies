# Confirm dock command before entering dock mode

Repo: `Lunatricky/FlightSystems`  
Branch: `dock-land`  
Commit subject: `Confirm dock command before entering dock mode`

If the checked-out branch is not `dock-land`, stop and ask. Do not commit on another branch.

One commit for this file only. The commit subject is the title above, not the filename. Do not implement the gear-group change or the connector change.

## Scope

The `dock` argument must not decide anything from connectors or gears. It opens the warning and waits. The Dock Mode toggle does not block this command. Automatic docking is unchanged.

## Code that already exists

Work only in `Flight Systems/Program.cs` and the existing `PlayerInput` methods. Do not add groups, tags, or connector custom data.

- `Main` already accepts `dock`, `dock confirm`, and `dock cancel`.
- `OnDock` leaves dock mode when `isDockMode` is already true. Otherwise, when `ConnectorSafeToDock()` is true, it calls `ManualEnterDock` immediately. That shortcut is the bug. Otherwise it calls `ArmDockWarning`.
- `HandleDockWarningInput` already treats Space as confirm on row 1 and Q as cancel. It calls `OcupiedController` and does not call `PrepareController`, so Space still thrusts.
- `PlayerInput.PrepareController` turns thrust and wheel control off on the occupied seat. `OcupiedController` marks every other seat as the main cockpit. `ResetControllers` restores thrust control.
- The settings menu already uses that pair, and the settings argument is only offered when `gc.Cockpits.Count > 1` or the ship is docked.
- `Runtime.UpdateFrequency` is `Update1`. `tickCount` increments once per tick. The dock warning already cancels itself after 900 ticks.
- `ManualEnterDock` sets `dockLatch` and does not check `AllowDockMode`. Keep that. The 50-tick path is what checks `AllowDockMode`.

## Required behavior

`dock` while `isDockMode` is true still leaves dock mode immediately. One press. No warning. Turning thrusters back on does not need confirmation.

`dock` while not in dock mode always calls `ArmDockWarning`. It must not call `ConnectorSafeToDock` and must not call `ManualEnterDock`.

While the warning is open:

- Two or more cockpits: call `OcupiedController` and `PrepareController` when the warning opens. Space confirms. Q cancels. `dock cancel` cancels. When the warning closes, call `ResetControllers`. Do not leave the occupied seat with thrust control off.
- One cockpit: do not call `PrepareController`. Do not treat Space as confirm. That seat is the only flight seat.
- Every ship: three `dock` runs confirm. Each toolbar press is one `Main("dock")`. Holding the key is one press. If this press is within 120 ticks of the previous `dock` press, add to the count. Otherwise start the count at 1. At 3, call `ManualEnterDock` and clear the count. A press after the warning timed out starts a new count.
- `dock confirm` still calls `OnDockConfirm` for a toolbar user who wants to skip the count.

Do not change `ConnectorSafeToDock`, `StaticConnectorStamp`, the 50-tick auto-dock check, `GearOnGround`, or the settings pages.

## Check

- One `dock` on an undocked ship opens the warning and does not turn blocks off.
- On a two-cockpit ship, Space confirms and the ship does not thrust while the warning is open.
- On a one-cockpit ship, Space does not confirm and does not disable the only cockpit.
- The third `dock` within 120 ticks enters dock mode. A fourth press, while already docked, leaves dock mode.
- The Dock Mode toggle can be off and the command still works.
- An old safe connector does not skip the warning.
