# AMSM (23 Dec 2026)

Roadmap for the AMS mothership script. Work is on branch `feature/ams-feature-creep` (Grid Systems commits `761b0fc`, `655e67f`, `4850ef5`). Reply by section and number.

## A. Done on feature/ams-feature-creep

1. **Mother LCD.** General info on top in cards, like the missile MotherShip sprites. Workers in a grid of cards underneath, with the same look and feel. Lidar, Tip and Max Bore Depth removed.
2. **Quota % and theoretical ETA.** Shown only when a found ore of the job has a quota: the lowest quota % and a theoretical ETA to reach the quota, updated on the fly. Theoretical because the vein may not hold enough ore. No vein-size estimate.
3. **Ore types.** Shown as soon as a miner finds them; more ores are added as merged veins reveal them.
4. **Mother menu.** Missile MotherShip tile layout. The `menu` argument switches the LCD to the menu; otherwise the LCD shows the info.
5. **Default menu surface.** On blocks with more than one surface, the menu uses the block's `LCD1` surface, falling back to the first surface if `LCD1` is not set.
6. **LCD rendering.** Sprites by default. An FS-style `Text Panels` toggle switches to plain text.
7. **Ore quotas.** Predicted ingots on a separate LCD, editable from the menu. Reaching the quota stops the job.
8. **Shared connectors.** If more miners than connectors: once a worker is ready to continue its job it leaves the connector free. When its job ends it hovers next to the mother. If more than one worker follows the mother, hover spots are spread and kept off connector approaches so other large ships can still dock. If one miner per connector, the miner stays docked in case the mother needs to jump.
9. **Last known miner location and direction.** Each worker card shows distance, bearing, report age and heading from the status the miner already sends.
10. **Ore catalog.** Marks a GPS near a mined vein and sends it through a Broadcast Controller on the mother, so it appears in the game's GPS list (grey until the player saves it). The menu can turn the catalog on or off and lists the marked veins.
11. **Concurrent mining.** Several miners work one job. The mother keeps one shared shaft plan and gives each miner its own shaft. Each miner also gets its own hover spot beside the mother and its own lane, lined up with the lidar direction, so miners don't collide.
12. **Refuel queue.** Low fuel still sends a worker to dock and refuel, then back to its hover spot. Workers tell the mother they want to dock, and the mother clears them one at a time so they don't all dock at once.
13. **One job at a time.** The mother runs one job at a time, with several workers on that job.
14. **GPS choice.** Left to the later GPS manager. The mother menu does not choose a GPS.
15. **Hover command.** `hover` or `hover <name>` sends loose, stopped and shared-dock workers to their hover spots and holds them there until mine, dock, recall, stop or reset. Workers in a shaft or docking are left alone; a worker alone on its own dock stays docked. Also on the menu Job page.
16. **Emergency connectors.** Overflow connectors marked by the exact Custom Data line `[AMS Emergency]` (`[AMSM Tags]` key `Emergency`). The menu Docking page lists the connectors and toggles the tag on each, or the line can be added by hand. They are not counted as regular docks.
17. **Recall command.** `recall` (named `emergency` before 2026-12-28) turns the overflow connectors on and recalls all workers home so they can reach safety; overflow connectors are only granted when no regular dock is free. Combat Systems can trigger it with `TryRun("recall")` when an enemy is detected. `mine`, `hover`, `dock` (the plain return-to-dock command, named `recall` before 2026-12-28) or the Docking page toggle turn the overflow connectors off again.
18. **Automatic mother binding.** Workers bind to one mother automatically. A mother claims workers connected to its construct (subgrid connectors included) with `BND`, ignores workers bound to another mother unless they are connected to its construct, and does not take unbound workers docked elsewhere. Two mothers on the default `ChannelTag` nearby no longer share workers.

## B. Open

1. **In-game test.** LCD cards, menu, quotas, catalog GPS via Broadcast Controller and concurrent mining have not been tested in game yet.
2. **Catalog limits.** No delete command. Ores found while the catalog was off are not backfilled. Received GPS markers are grey until the player saves them; that step cannot be automated in vanilla.

## C. Later

1. **Long-term parking.** A separate parking script on the mother plans hangar routes, and AMSW follows the waypoints.
2. **GPS manager.** Set jump drive distance to the distance between the GPS and the grid, aim the ship at the GPS, and leave the player to do a blind jump.
