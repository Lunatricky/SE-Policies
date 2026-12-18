# Definition of done

A task or pass is done only when **all** of these hold:

1. **Tests are green:** formatting, lint (warnings as errors) and unit tests for every language in the project, on the target platforms. New behaviour has tests, and every bug fix has a regression test.
2. **The app was actually launched** (e.g. `cargo tauri dev` or `npm run dev`) and **clicked through**: the main flows of the pass were exercised by hand, not only through tests.
3. **A smoke test runs in CI.** It starts the app (or its UI with a mocked backend), opens the main screen and one key feature, and fails on console errors.
4. **For UI work, screenshots are compared to the mockup** at the mockup's size (default 1440×900). Intentional differences are listed.
5. **There is a short report** covering what changed, the commands run and their results, the screenshots, **measured numbers** where relevant (e.g. first paint, latency, memory), and known gaps.

If an item can't be done (missing hardware, blocked by a decision), the report says so plainly. The work then counts as **partly done**, not done.
