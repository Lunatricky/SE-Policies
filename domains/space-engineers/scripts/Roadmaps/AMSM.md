# AMSM (23 Dec 2026)

Roadmap for the AMS mothership script. Work is on branch `feature/ams-feature-creep`. Reply by section and number.

## A. Agreed next work

1. **Mother LCD.** General info on top in cards, like the missile MotherShip sprites. Workers in a grid of cards underneath, with the same look and feel. Remove Lidar, Tip and Max Bore Depth. Show the % of the current job.
2. **Mother menu.** Missile MotherShip tile layout. A few limited colour palettes later is acceptable. The `menu` argument switches the LCD to the menu; otherwise the LCD shows the info.
3. **LCD rendering.** Sprites by default. An FS-style `Text Panels` toggle switches to plain text.
4. **Ore quotas.** Predicted ingots on a separate LCD, editable from the menu. Reaching a quota stops the job.
5. **Shared connectors.** If more miners than connectors: once a worker is ready to continue its job it leaves the connector free. When its job ends it hovers next to the mother. If more than one worker follows the mother, spread the hover spots far enough apart that other large ships can still dock. If one miner per connector, keep the miner docked in case the mother needs to jump.
6. **Last known miner location and direction.** Show the status the miner already sends on the mother LCD.
7. **Ore catalog.** Mark a GPS near a mined vein.

8. **Concurrent mining.** Several miners work one job. The mother keeps one shared shaft plan and gives each miner its own shaft. Each miner also gets its own hover spot beside the mother and its own path, so miners don't collide. Proposed: lay the hover spots around the mother's bounds, aligned to the lidar direction when there is a scan, otherwise to the mother's controller.
9. **Refuel queue.** Low fuel still sends a worker to dock and refuel, then back to its hover spot. Workers tell the mother they want to dock, and the mother clears them one at a time so they don't all dock at once.
## B. To discuss

1. **GPS choice.** Should the mother menu choose a GPS, or should that stay with the later GPS manager?
   > Reply:

2. **One job or several.** Whether the mother runs only one job at a time, or allows either concurrent jobs or concurrent workers but not both.
   > Reply:

## C. Later

1. **Long-term parking.** A separate parking script on the mother plans hangar routes, and AMSW follows the waypoints.
2. **GPS manager.** Set jump drive distance to the distance between the GPS and the grid, aim the ship at the GPS, and leave the player to do a blind jump.



