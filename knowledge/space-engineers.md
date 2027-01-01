# Space Engineers known issues

Recurring SE problems (plugin/mod quirks, physics/collision bugs, server/tooling pitfalls) and how to fix or disable them. Check here first when troubleshooting; add or update an entry whenever an issue is diagnosed or resolved.

Newest first. Use `[UserName]` / `%APPDATA%` in paths, never a real username.

## Entry template

See [`README.md`](README.md).

## Issues

### Programmable block scripts run under InvariantCulture
- **Date:** 2027-01-01
- **Context:** coding / Space Engineers programmable block scripts / offline tests of script code
- **Symptom:** an offline test of script code running under a comma-decimal culture (for example `de-DE`) parses `4.9` as 49 with `double.TryParse(s, out v)`. The result looks like a script bug.
- **Cause:** test-time only. The IL of `Sandbox.Game.dll` (client and Dedicated Server, same IL) shows that scripts always run under the invariant culture:
  1. `Sandbox.MyInitializer.InvokeBeforeRun` → `InitExceptionHandling` sets the main thread's `CurrentCulture` and `CurrentUICulture` to `InvariantCulture`. That thread is the update thread that runs scripts.
  2. The `MyProgrammableBlock` static constructor captures the current culture into `m_safeCulture` / `m_safeUICulture`.
  3. `RunSandboxedProgramActionCore` applies that captured culture around every script run (constructor, `Save`, `Main`) and restores the previous one afterwards.
  - Caveat: the culture is captured when the first programmable block loads, so a plugin that changes the main thread's culture before that could change it. Nothing in the game does this, and it hasn't been confirmed in game yet. An in-game check: a PB that echoes `CultureInfo.CurrentCulture.Name`, `double.TryParse("4.9", ...)` and `(4.9).ToString()` on a PC with a comma-decimal regional format. Invariant predicts an empty name, 4.9 and a dot.
- **Fix / disable:** run tests of script code under `CultureInfo.InvariantCulture` by default. Keep culture-variant cases only as documented test-time notes, not script bugs. Culture-explicit parsing in scripts is optional hardening, not a required fix.
- **Status:** workaround (tests use the invariant culture)
