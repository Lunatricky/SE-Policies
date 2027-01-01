# Space Engineers ideas

Liaison: Ping. Capture only. Nothing here is a project until the user picks it. Format: [`../templates/idea.md`](../templates/idea.md).

## Open

- Test-ready blueprint export in SE Blueprint Organizer: open a blueprint, insert the matching script version into its programmable block, and write test settings into Custom Data so a pasted blueprint is ready to test. Reuses the Custom Data logic covered by the offline logic tests, and builds on the recipe and version stamp work.
  Why it excited the user: in-game tests are slow mostly because of setup; this removes most of it.

- In-game test harness: a separate test world on a headless test server (Pulsar only when someone needs to see it), driven by a harness plugin. The plugin reads PB Detailed Info and Storage, Custom Data, block states and grid motion directly, rather than from screenshots. It runs only when the user asks. First uses: a warhead fuse sweep (the best detonation distance for small-grid warheads by closing speed), raycast range against asteroids, and script runtime with several drones docking at once. A model, for example a local one at 1280×720, would step in only for new or odd checks. The offline logic tests project covers the pure-logic part first.
  Why it excited the user: in-game tests are slow and manual, and the missile script sometimes detonates small-grid warheads at the wrong moment.
- Shared seat-lock flag: while a script's menu holds a seat, it writes a `[MenuHold]` line in that seat's Custom Data, so Flight Systems, AMSM and TargetControl don't fight over the same seat.
  Why it excited the user: a cheap fix for seat conflicts between the user's own scripts, with no coupling between them.
- Flight Systems config in Storage with menu-only edits: it saves about 5–6k chars, but the measured saving was judged not worth losing Custom Data editing for now. Revisit only if Flight Systems runs out of room.
  Why it excited the user: it would free characters in a script close to the 100k limit.
