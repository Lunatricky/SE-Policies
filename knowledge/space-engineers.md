# Space Engineers known issues

Recurring SE problems (plugin/mod quirks, physics/collision bugs, server/tooling pitfalls) and how to fix or disable them. Check here first when troubleshooting; add or update an entry whenever an issue is diagnosed or resolved.

Newest first. Use `[UserName]` / `%APPDATA%` in paths, never a real username.

## Entry template

See [`README.md`](README.md).

## Issues

### Deployed script size depends on the checkout line endings of `Instructions.readme`
- **Date:** 2027-01-01
- **Context:** coding / Space Engineers programmable block scripts / MDK2 size counts
- **Symptom:** the same commit packs to a few more characters on Windows (a CI runner or a PC) than on Linux. For example, +3 for a 3-line readme and +26 for a 26-line one. Hashes of the deployed `script.cs` differ unless line endings are normalized.
- **Cause:** MDK2 copies each line of `<Script>/Instructions.readme` into the deployed header as a comment and keeps the `\r`. With `core.autocrlf=true` (the Windows default, including `actions/checkout` on `windows-latest`), the readme is checked out as CRLF. Code lines are rewritten by minify, so only the header keeps the CR.
- **Fix / disable:** add `Instructions.readme text eol=lf` to `.gitattributes`, and prove byte identity with raw (not normalized) hashes before and after. Until then, treat the Windows count as the conservative one for the 100,000 limit, and note whether a stored size baseline was counted on LF or CRLF.
- **Status:** workaround (documented; an LF rule proposed for the script repo)

### Offline tests for PB scripts: project setup that works
- **Date:** 2027-01-01
- **Context:** coding / Space Engineers programmable block scripts / offline xUnit tests and CI
- **Symptom:** tests that copy script files drift from the real code; repo-wide script build targets run on the test project; `Program` can't be constructed outside the game; nested test classes are not discovered.
- **Cause:** copied sources go stale. Build targets that select projects by `RootNamespace` (`IngameScript`) also match a test project that reuses it. The `Program` constructor needs `Me`, `Runtime`, `GridTerminalSystem` and so on from the game. xUnit v2 discovers only public top-level test classes, but script types are internal and tests of them sit nested in `partial class Program`.
- **Fix / disable:**
  1. **Link** script sources with `<Compile Include="..\..\Script\File.cs" Link="Linked\..." />`, never copy them. Keep a guard test that fails if a game namespace gets linked into the game-free project.
  2. Give each test project **its own `RootNamespace`** (for example `<Script>.LogicTests`), so version-stamp, deploy or strip targets aimed at scripts skip it.
  3. **Game DLLs on CI:** download the Space Engineers Dedicated Server anonymously with SteamCMD (app 298740), keep only the needed DLL subset in the Actions cache (the key includes the build id and a hash of the subset list), and expose it as `SE_BIN`. Never commit game DLLs. Projects that need them print `SKIPPED` and exit 0 when `SE_BIN` is missing. MDK2 can also pack all scripts on `windows-latest` against that subset, for a size report.
  4. **Build `Program` without its constructor:** `FormatterServices.GetUninitializedObject(typeof(Program))`, then a small helper fills the private fields (by reflection) that the tested code reads.
  5. **Nested tests:** put them in `partial class Program` in namespace `IngameScript`, and add public top-level wrapper facts that call them. A skip must be on the wrapper too.
  6. Run script tests under `InvariantCulture` (see the entry below), net48 and LangVersion 6 as the deciding target.
- **Status:** fixed (pattern in use)

### Tests describe today's behaviour; bugs become `bug:` skips
- **Date:** 2027-01-01
- **Context:** coding / Space Engineers programmable block scripts / adding tests to proven scripts
- **Symptom:** a new test exposes a script bug. Fixing it in the same change would alter deployed output that is supposed to stay byte-identical, and mixes testing with behavior changes.
- **Cause:** test projects and fix projects have different risks. A fix needs an in-game test; a test project shouldn't change what gets deployed.
- **Fix / disable:** pin the current behavior in passing tests. Write the correct expectation for the bug as a test with `Skip = "bug: <what is wrong>"`, and report it. The fix project later unskips it as its acceptance test. Behavior the game can't reach (for example a non-invariant culture) gets `Skip = "test-time only: <why>"`, not `bug:`. Write behavior tests only for scripts already proven in game; scripts still changing get format tests only.
- **Status:** workaround (convention)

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
