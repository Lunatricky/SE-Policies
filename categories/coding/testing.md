# Testing and quality

Practical verification scaled to the project — enough to catch real bugs and regressions without slow, brittle test suites.

## The practical test pyramid
1. **Static checks (fast, every change):**
   - Formatting, linter / `vet` (warnings as errors where supported), and compile checks for **every target OS/architecture** (e.g. `GOOS=windows` and `GOOS=linux` for cross-platform Go).
2. **Unit tests (fast, deterministic, every change):**
   - Cover pure logic, parsers, scoring/filtering rules, state machines, and **safety guards** (e.g. blocked executables, protected OS PIDs, path-traversal/allowlist rejections).
   - Every bug fix gets a **regression test** that fails without the fix.
   - Use **fake/synthetic data only** — never run tests against live user folders or real system services.
   - Include **failure paths**: malformed input, missing permissions, cancellation, timeouts, and partial-write/rollback recovery.
3. **Runtime / live smoke test (before shipping):**
   - Launch the actual built binary or app on the target OS/runtime when feasible and exercise the core flow end-to-end.
   - For local web UIs or APIs, verify HTTP status codes, MIME types, and zero console/JS errors.
   - When a live run isn't possible on the current machine, state that plainly in the report — never conflate passing unit tests with a verified live run.

## Scope tests to what actually changed
To save time and token usage, only run the test layers and visual checks that the change can actually affect:
- **Backend-only changes** (no UI, frontend, or IPC contract/schema changes): run backend static checks and backend unit/integration tests (plus a real-app smoke test only when shipping a new release build). **Skip frontend typechecks, frontend unit/E2E suites, and screenshots.**
- **Frontend-only changes** (no backend or IPC changes): run frontend static checks, unit/E2E tests, and UI build; skip unrelated backend test suites.
- **Docs-only changes:** skip code builds and test suites unless a doc/lint check applies.
- **Cross-cutting changes** (IPC contracts, shared schemas, or full-stack features): run both backend and frontend suites.
- **Screenshots:** only capture or review screenshots when visual layout or UI rendering changed — never take or regenerate screenshots for backend-only or non-visual changes.

## Quality checks before merging to `main`
- Zero skipped or failing tests without an explicit reason documented in the report.
- No dead code, leftover debug prints, or hardcoded temporary paths.
- Safety guards and error paths were tested, not just the happy path.

## Project-type applicability

| Project type | Static checks | Unit tests | Live smoke test |
|---|---|---|---|
| **Solo CLI / utility** | Format + `vet` + target-OS build | Parsers, flags, edge cases, error exit codes | Run binary with `--help`, `version`, and one real read-only command |
| **Multi-bot app (API + UI)** | Format + `vet` + cross-OS build | Core logic, input validation, CSRF/safety guards, regression tests | Launch app, hit key endpoints, verify UI loads with zero console errors |
| **Background service / daemon** | Format + `vet` + race detector where available | State transitions, timeouts, atomic persistence, shutdown | Start/stop cleanly, verify graceful shutdown and logs |
| **Game script / plugin / mod** | Target compiler / minifier / obfuscator check | Pure helper logic & parse/label round-trips | Static check + in-game or runtime test when available. For Space Engineers, automate setup first: [`domains/space-engineers/testing.md`](domains/space-engineers/testing.md) |
