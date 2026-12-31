# Grid Systems — Raycast Test logic reference

- New MDK2 project (2026-12-31), branch `refactor/consolidate-system-scripts`. Deploy folder `Raycast Test`, full minify, 7,378 chars.
- Purpose: Combat Drone plan, test-harness item 1: do camera raycasts hit asteroids at 0.5 / 1 / 2 / 3 km, in single player and on a server.
- Shared: `Shared/Common.cs` (Yes/No, TxNl), `Shared/ScriptIni.cs` (sectioned Custom Data).

## How to test
1. Build a ship (or use any grid) with a **camera** and a **programmable block**; load the script `Raycast Test` on the PB.
2. Point the camera at an asteroid: sit in the camera view (or aim the whole ship) so the camera's forward line goes through the rock. Note the real distance (GPS or the HUD distance) for each test.
3. Run `scan` from the PB terminal or a toolbar. The script charges the camera for each distance and fires one forward raycast at 500, 1000, 2000 and 3000 m, then one at the "max available" (MaxRange, default 5000 m). With Recharge = true it waits after each raycast until the charge is back.
4. Read the results in the PB's Detailed Info, or copy them from the `[Raycast Test Results]` section of the PB's Custom Data (written when the test finishes; also kept in Storage, so they survive save/load and recompiles).
5. Repeat at different distances to the asteroid (e.g. park at about 400 m, 900 m, 1,900 m and 2,900 m so each step is just beyond or before the rock), and repeat everything on the server.
6. **Single player**: run it as above.
7. **Server** (dedicated/Torch): PBs run on the server, so the raycast uses the server's copy of the world. Test with the ship parked, then again right after flying in (asteroid freshly streamed), and once from far away with no player near the asteroid, to see whether the server still hits voxels it has not loaded near a player. Same commands; copy the Custom Data results after each run.
8. `scan <m>` fires a single raycast at <m> metres (clipped to MaxRange). `stop` aborts and turns charging off. `clear` clears the results.

## Settings (Custom Data, `[Raycast Test Scan]` under the `[Raycast Test: <PB id> ]` header)
1. `Camera`: name or part of it; empty = first working camera on this ship (same construct).
2. `Distances` = 500,1000,2000,3000 (metres, ≤ MaxRange).
3. `MaxRange` = 5000 (100–100000): charge cap and the distance of the final raycast.
4. `Recharge` = true: wait after each raycast until the charge is back and record the time.
5. `TimeoutSec` = 30 (5–600): give up waiting for charge after this long.
Other scripts' sections and text after `---` are kept when the script rewrites its Custom Data.

## Behavior
1. Idle: UpdateFrequency None; the cached Echo is printed on each run.
2. `scan`: re-reads Custom Data, picks the camera, turns `EnableRaycast` on and runs on Update1. For each distance: wait until `AvailableScanRange` reaches it (the world `RaycastDistanceLimit` clips it), fire `Raycast(distance)`, then (Recharge) wait until the charge is back to its level before the shot.
3. **Charge cap**: the camera charges only during a test and never past MaxRange; at the end, on `stop` or when the camera is lost, `EnableRaycast` is turned off and the script goes back to None.
4. Recorded per raycast: hit or "no hit"; hit type (label map: asteroid, planet, large grid, small grid, player, character, floating object, meteor, missile, none, unknown); distance from the camera to the hit point; EntityId (and grid name for grids); bounding box min, max and size (world, metres); charge wait in seconds and the observed charge rate (m/s); charge used; recharge time (or timeout).
5. Run line: date and time, camera name, world raycast limit, `RaycastTimeMultiplier`, charge at start, and a note when `scan <m>` was clipped.
6. Times are counted in ticks / 60, so they stretch when sim speed drops.
7. Results: Custom Data keys `Run`, `S1`…`Sn`; Storage lines `H|` (run) and `R|` (results).
