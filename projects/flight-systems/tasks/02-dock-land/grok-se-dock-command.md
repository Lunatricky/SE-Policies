# Grok build — dock command, warning, latch

Read `MD files/categories/coding/domains/space-engineers/scripts/README.md` first. This file is scope only.

**Branch: `dock-command`**, cut from `dock-connector-tags`.  
On first edit: `git branch --show-current`. If it is `dock-connector-tags`, `git checkout -b dock-command` and continue. If it is already `dock-command`, continue. Any other name: stop and ask. If the connector safe check from the previous task is missing, stop and ask.

Work only under `Flight Systems/`. Do not hook the Land command. Do not change gear altitude math or the static stamp.

---

## Parse it before `new Command`

`Command` maps an unknown argument to `MainState.Abort`. `Main` returns immediately when `isDockMode` is set, so a dock verb inside the flight switch never runs.

Handle these arguments in `Main` before `command = new Command(argument)`, case-insensitive, whole string:

| Argument | Action |
|---|---|
| `dock` | Toggle or arm the warning. Never confirms. |
| `dock confirm` | Confirm a pending warning. |
| `dock cancel` | Drop the warning. |

A second `dock` is not a confirm. A toolbar or timer that sends `dock` twice must not kill thrust.

The command works when `AllowDockMode` is off. That bool stays the automatic path only.

## States

Call the existing connector-safe check. Do not copy it. `GearOnGround` is **not** a pass for this command. Gear docking belongs to the Land command.

1. **Already docked.** `dock` exits immediately. No warning. `AbortShipContext`, `DockToggle(false)`, stay `Idle`. Do not resume the flight command that was running. Clear the latch and set the suppress below.
2. **Not docked, connector check passes.** `dock` enters dock now and aborts the flight command. No warning. Set the latch.
3. **Not docked, connector check fails.** `dock` does not dock. Show the warning. Only `dock confirm` enters dock, then set the latch and abort the flight command.

`dock confirm` with no warning pending does nothing. `dock cancel`, the settings-screen back action, or **15 seconds** (`900` runs at `Update1`) clears the warning and restores the normal sprites.

## Latch and suppress

Automatic docking is still the 50-tick check from the previous task.

- **Latch.** A dock entered by `dock` or `dock confirm` must not be cleared on the next 50-tick pass just because no gear is locked and the connector check is false.
- **Suppress.** A manual exit blocks automatic docking until the connector-safe condition has gone false and then true again. A ship that exits while still sitting on a safe connector must not dock again on the next pass.

Gear-on-ground is not an automatic enter. Do not let the latch logic turn it into one.

## Warning

While the warning is pending, replace the flight sprites on `Lcds1`, `Lcds2`, and `LcdsSettings` with one stack:

- `DOCK UNSAFE`
- `Thrusters and tools will turn off`
- the failed reason, one fixed string: `No safe connector`
- `Send dock confirm`

Settings LCD, while the warning is up, shows a Confirm row and a Cancel row. Confirm runs the same path as `dock confirm`. Cancel runs the same path as `dock cancel`.

No `enum.ToString()` on the sprite text. Connectors and landing gear stay powered. `DockToggle` already leaves them out of the disabled block list. Do not add them.

## Do not

- Change `FS_DOCK` or `FS_STATIC` spelling.
- Make `dock` when already docked ask for confirmation.
- Enter dock from altitude in this task.

## Done when

- `dock` on an untagged ship in flight only shows the warning.
- `dock` twice does not dock.
- `dock confirm` docks, and the 50-tick check does not kick it back out.
- `dock` while docked turns blocks back on and a still-safe connector does not immediately dock again.
- MDK compiles. C# 6 only.

---

## Later change (2026-12-14): `dock` is a real toggle

This file is the original scope. The current behavior:

- `dock` outside dock mode connects every Connectable dock trigger connector and locks every ReadyToLock tagged dock gear first. If something holds, it enters dock mode without the latch (a hand disconnect still exits through the auto check). The battery routine waits until the connector status is real: ChargeBatteries for a connected connector, GearDockBatteries for gears only. If nothing could connect or lock, the warning, `dock confirm` and triple-press path above still apply.
- `dock` in dock mode runs the undock routine, then on the next tick disconnects the tagged dock connectors and unlocks the tagged dock gears. Never untagged blocks. Unlocked gears get Autolock off until clear of the ground.
- Before undocking it checks the main batteries (backup excluded) and hydrogen against `Minimum accepted fuel`, the Low Fuel Auto Land threshold. Below it, the same warning screen shows "Low power" / "Low fuel" and needs `dock confirm` (or `dock cancel`).
- Ini toggle `Backup Battery=true` (Toggles). False means no backup battery.
