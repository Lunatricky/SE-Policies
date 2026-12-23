# AMSM (23 Dec 2026)

Roadmap for the AMS mothership script. Work is on branch `feature/ams-feature-creep`. Reply by section and number.

## A. Agreed next work

1. **Mother menu.** Use the missile MotherShip tile layout. A few limited colour palettes later is acceptable. The `menu` argument switches the LCD to the menu; otherwise the LCD shows the current info.
2. **LCD rendering.** Sprites by default. An FS-style text Ini toggle (`Text Panels`) switches to plain text.
3. **Ore quotas.** Show the predicted amount of ingots. Quotas are editable from the menu. A separate LCD shows the quotas so smaller LCDs stay readable.
4. **Ore catalog.** When a miner mines an ore, mark a GPS near that vein so the player can return later. This feeds a later GPS manager.

## B. To discuss

1. **Shared mothership connectors.** Several miners sharing one connector needs in-game discussion.
   > Reply:

2. **Long-term parking when there are more miners than connectors.** Hangar-style approaches with turns. Recommendation: a separate parking script on the mother plans the route, and AMSW only follows the waypoints.
   > Reply:

3. **Last known miner location and direction.** AMSW already sends status with position and velocity. Recommendation: show that on the mother LCD rather than add a new channel.
   > Reply:

4. **Ore quota scope.** What the quota counts, and whether reaching it stops mining that ore.
   > Reply:

## C. Later

1. **GPS manager.** If the API allows, set jump drive distance to the distance between the GPS and the grid, aim the ship at the GPS, and leave the player to do a blind jump. `IMyJumpDrive.JumpDistanceMeters` is settable.
