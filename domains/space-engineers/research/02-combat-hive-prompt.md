# Combat & Hive Research Prompt

Agent: Ship Systems Oversight (Architecture Synthesizer)

## Goal
Research Combat Systems ideas and Hive Systems (ex-SmartGridAI) drone AI, plus public combat/swarm scripts. Produce a short findings summary and a list of interesting workshop scripts whose code is only available in-game.

## Project context
- Hive Systems (renamed from SmartGridAI) is the autonomous drone fleet script.
- Combat Systems is reserved for human-piloted ship combat.
- Hive target pipeline: AI Offensive search → set Intercept → use predicted intercept point as threat coord immediately; prefer live lidar/turret lock once available. Defensive stance may lidar-paint at safe distance without pursuing.
- Hive axes stay independent: Formation (slot geometry relative to mother/threat), Stance (leash: Defensive = X km from mother, Neutral = up to AI lock ~2.5 km then return, Aggressive = pursue), Mission (Support/Probe/S&D/Patrol) may set or temporarily override the other two.
- Bind first mother packet only until timeout. Ammo = any gun/cargo with items, stop at first hit. Orphan minefield: local + peer drone catalog; suicide nearest hostile if no list.
- Global rules same as Flight Systems (C# 6, enums, no LINQ on tick, Storage for growing lists, etc.).
- System Manager will oversee via arguments (same-grid TryRun + IGC for fleet).

## What to do
1. Review our Hive Systems notes (project memory and any MD files).
2. Search public SE combat, turret, drone swarm, and IGC targeting scripts for useful patterns.
3. List interesting workshop scripts that need in-game code (name + link).
4. Write a short findings summary (patterns for human combat vs drone swarm, shared vs separate code, argument/IGC ideas).

## Output
- Findings summary.
- Workshop list (name + link).
- Save notes under MD files/domains/space-engineers/research/ if possible.
