# AMSW (23 Dec 2026)

Roadmap for the AMS worker script. Work is on branch `feature/ams-feature-creep` (Grid Systems commits `761b0fc`, `655e67f`, `4850ef5`). Reply by section and number.

## A. Done on feature/ams-feature-creep

1. **No shaft-count limit.** The 3-cell radius and `MaxShafts` are dropped. The job stops only when no ore remains or the ore quota is met.
2. **Shared connectors.** When ready to continue the job, leave the connector free. When the job ends, hover next to the mother. Hover spots are spread when more than one worker follows the mother. If one miner per connector, stay docked.
3. **Concurrent mining.** Work the shaft the mother assigns from its shared shaft plan and report each shaft result. Use the miner's own hover spot and lane beside the mother so workers don't collide.
4. **Refuel queue.** Low fuel still docks to refuel, then returns to the hover spot. The worker asks the mother for dock clearance and waits in a queue.
5. **Found ores.** Report ores found in the miner's inventory to the mother, so the mother LCD shows ore types as soon as they are found.
6. **Commanded hover.** When the mother sends `hover`, fly to the assigned hover spot and hold there (undocking first if docked and the sensor is OK) until a new job, recall, stop, dock or reset. Workers busy in a shaft or docking ignore it.
7. **Emergency docks.** Dock at an emergency overflow connector the mother grants during an emergency like any other dock.
8. **Automatic mother binding.** Bind to the first mother that commands it or claims it with `BND` while docked on that mother's construct, ignore orders and broadcasts from other mothers, rebind only through `BND` while docked on the new mother, and unbind on `reset`. Binding is saved in Storage.

## B. Open

1. **In-game test.** Shared mining, hover lanes and the dock queue have not been tested in game yet.

## C. Later

1. **Long-term parking.** Follow waypoints from a separate parking script on the mother.
2. **Planet mining.** Keep a pin on it. Given AMSW's current size, this may need a separate script.
