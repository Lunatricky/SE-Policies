# Space Engineers testing

In-game tests are slow mainly because of setup: loading blueprints, configuring scripts, and getting the right starting conditions. Running the test itself is the smaller part. Prefer automating setup so one prepared start serves many checks.

Also read [`../../testing.md`](../../testing.md) for the coding test pyramid. This file adds the in-game part.

## Automate setup

- Keep prepared test worlds and ready-to-test blueprints. Edit game files or blueprints so a test starts from a known state.
- Use the SE Blueprint Organizer app for blueprint groups, recipes, `check-setup` / `apply-setup`, and pushing a known script onto a test grid. Project notes: [`../../../../projects/se-app-blueprint-organizer/`](../../../../projects/se-app-blueprint-organizer/README.md).
- The planned test-harness plugin is the next step for in-game setup and checks. Until it exists, still prepare worlds and blueprints so the user does as little hand setup as possible.
- Group tests so one setup serves many. Shared worlds, shared blueprints, and a common setup section beat repeating load-and-configure for every case.
- Bots prepare what they can: worlds, blueprints, scripts, Custom Data, and the test guide. Do not leave setup as a vague "get a ship ready."

## Test guides

Every in-game test guide states:

1. **Setup:** world, blueprints, scripts, and starting conditions. Say what is already prepared.
2. **Exact steps:** what to do, in order.
3. **What to report:** pass/fail signs, screenshots, Echo, Custom Data, or other evidence.
4. **By hand:** which parts the user must still do in game, and which parts a bot or tool already did.

Put the guide in the project repo (or next to the project sheet). The tester writes results from [`../../../../templates/test-report.md`](../../../../templates/test-report.md).

## User time

Ask the user to run an in-game test only after setup is as ready as the current tools allow. Size the user's part so it can fit one short session when possible (see [`../../../../universal/work-style.md`](../../../../universal/work-style.md)).
