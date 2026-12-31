# System Manager — overview

Status: planned (no code yet). Added 2026-12-14 from the user's request.

## Role
- Overseer for the ship scripts (threat, mission, ship conditions). It sends arguments to the other scripts automatically. See [`../../../archive/research/03-igc-gps-prompt.md`](../../../archive/research/03-igc-gps-prompt.md).
- **Single command point for the player:** the player runs every script through the System Manager PB. There's no need to remember which PB to run for which situation.

## Argument routing
- The first word of an argument is a script tag; the rest is passed through unchanged to that script's PB.
  - Example: `FS dock` runs `dock` on the Flight Systems PB. `TC <arg>` runs it on the TargetControl PB.
- Each script has one short tag (FS, TC, …). Keep the tag list in this file as scripts are added.
- Target PBs are found by their script tag (name tag or Custom Data, following the shared tag rules). The manager must not guess: an unknown tag, or a tag with no PB found, gives a short error in Echo or on the LCD.
- Same grid: call `TryRun(arg)` on the target PB and report a failure (PB off, busy, missing).
- Other grids or the fleet: use IGC (to be designed with the IGC research).
- If several PBs share one tag on the same grid, run the first functional one and warn once. Don't run all of them.
- Arguments without a tag are the manager's own commands.

## Rules
- The individual scripts still accept their own arguments directly. Routing is extra and never required.
- The global script rules in [`../../../categories/coding/domains/space-engineers/scripts/`](../../../categories/coding/domains/space-engineers/scripts/README.md) apply.
