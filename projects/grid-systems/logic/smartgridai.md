# Grid Systems — Hive Systems (SmartGridAI) logic reference

- Copied from Lunatricky/SmartGridAI master, commit 509afa5
- Branch: refactor/consolidate-system-scripts
- Kept as Program.cs plus CombatBroadcast.cs. Small enough not to split further.
- CombatBroadcast is unused. Its fields produced CS0169, so the file is wrapped in pragma warning disable 169. The deployed script matches the original build: 15,038 characters.
- Deploy folder stays SmartGridAI.
- Shared: none