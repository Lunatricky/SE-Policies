# AMSW (23 Dec 2026)

Roadmap for the AMS worker script. Work is on branch `feature/ams-feature-creep`. Reply by section and number.

## A. Agreed next work

1. **No shaft-count limit.** Drop the 3-cell radius and `MaxShafts`. The job stops only when no ore remains or the ore quota is met.
2. **Shared connectors.** When ready to continue the job, leave the connector free. When the job ends, hover next to the mother. Spread hover spots when more than one worker follows the mother. If one miner per connector, stay docked.

3. **Concurrent mining.** Work the shaft the mother assigns. Use the miner's own hover spot and path beside the mother so workers don't collide.
4. **Refuel queue.** Low fuel still docks to refuel, then returns to the hover spot. The worker asks the mother for dock clearance and waits in a queue.
## B. Later

1. **Long-term parking.** Follow waypoints from a separate parking script on the mother.
2. **Planet mining.** Keep a pin on it. Given AMSW's current size, this may need a separate script.


