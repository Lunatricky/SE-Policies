# Definition of done

A task or pass is done only when **all applicable items** hold (see [`testing-and-quality.md`](testing-and-quality.md) for depth by project type):

1. **Checks and tests are green:** formatting, lint/`vet` (warnings as errors where supported), target-platform builds, and unit tests pass for every language in the project. New behavior has tests, and every bug fix has a regression test.
2. **Actually run and verified:** the built app, CLI, or service was launched and its main flows were exercised — not only checked via unit tests.
3. **Smoke check passes:** for UI or server apps, the main screen / key endpoint loads cleanly with zero console or uncaught runtime errors (in CI when configured, or locally before merge).
4. **UI matches intent:** when a mockup exists, compare screenshots at the mockup's target size and list any intentional differences.
5. **Honest short report:** covers what changed, exact commands run and their results, measured numbers where relevant (latency, memory, build size), and any known gaps.

If an item cannot be completed (missing hardware, target OS unavailable on the build box, blocked by a user decision), say so plainly in the report. The work then counts as **partly done**, not done.
