# Grid Systems — Gimbal Cockpit logic reference

- Copied from Lunatricky/SE-script-GimbalCockpit main, commit 166c175, folder GimbalCockpit
- Branch: refactor/consolidate-system-scripts
- LCDInfo/Status.cs moved to Features/Status.cs. Behavior unchanged.
- A cockpit on a gimbal subgrid steers the main ship: main-grid gyros chase the cockpit orientation, and cockpit WASD/Space/C drives main-grid thrusters.
- Shared: none
- Deployed script matches the original build: 7,582 characters.