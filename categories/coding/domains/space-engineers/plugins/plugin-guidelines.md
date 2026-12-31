# Space Engineers Plugin Guidelines (Pulsar Client & Torch Server)

Applies to every Space Engineers **Pulsar Legacy** client plugin and **Torch** dedicated server plugin (starting with `SESensorView`).

Read [`../common-rules.md`](../common-rules.md) and [`../../../../../universal/README.md`](../../../../../universal/README.md) first. This file adds SE plugin rules. Do **not** apply [`../scripts/`](../scripts/README.md) (C# 6 / MDK Programmable Block only).

---

## 1. Target Runtime & Language

- **Target framework:** `.NET Framework 4.8` (`net48`), `PlatformTarget = x64`.
- **Language version:** **C# 7.3** (`<LangVersion>7.3</LangVersion>`).
  - Pulsar Legacy compiles development folders from source using its bundled Roslyn compiler. Stick strictly to C# 7.3 — **no C# 8+ features** (no `using var`, switch expressions, `??=`, ranges/indices, nullable reference annotations, target-typed `new()`, or file-scoped namespaces).
- **No `System.Globalization` culture assumptions:** Use `CultureInfo.InvariantCulture` (or `TryParse` with invariant formatting) when serializing/parsing config, telemetry, or replay metadata.

---

## 2. Project Layout & Pulsar Compatibility

- Keep the Pulsar client plugin (`ClientPlugin/`) and optional Torch server companion (`TorchPlugin/`) as separate projects in one solution (`.sln`).
- Keep Pulsar's `SourceDirectories` in the root plugin XML manifest pointed strictly at `ClientPlugin` so Pulsar does not attempt to compile Torch server files or tests.
- Keep HLSL shaders and other runtime assets under `ClientPlugin/Shaders/` (or an explicit `<Asset>` folder in the plugin XML).
- **Publicizer & Harmony:**
  - Use `Krafs.Publicizer` + `IgnoresAccessChecksTo` only for assemblies that genuinely require internal access (such as `VRage.Render11`).
  - Guard all `VRage.Render11` and SharpDX hooks with `try/catch`: log once under a clear prefix (e.g., `[SensorView]`) and degrade gracefully rather than crashing the game or blanking the viewport.
- **No automatic config/install edits:** Never modify Pulsar's `sources.xml`, `Profiles/Current.xml`, `%APPDATA%\SpaceEngineers\...`, or Torch's `Torch.cfg` / `Plugins/` during a coding task unless the task explicitly asks for deployment.

---

## 3. Performance & Lifecycle Safety

- **Zero per-frame GC churn:** Avoid LINQ, lambdas that capture, and per-frame allocations inside `Draw`, `UpdateBeforeSimulation`, `RenderScene`, or HUD callbacks. Reuse buffers, lists, and `StringBuilder` instances.
- **Clean unload:** Unpatch Harmony or reset all static/session state on world unload and plugin `Dispose()`. Restore simulation speed (`1.0x`) and release all SharpDX GPU resources (`Buffer`, `Shader`, `BlendState`, `DepthStencilState`, `RasterizerState`).
- **Multiplayer & Fair Play:**
  - Time-control features (slow-mo, pause, tick-stepping) must be **strictly gated to offline single-player** (`MySession.Static != null && MyAPIGateway.Multiplayer.IsServer && !MyAPIGateway.Multiplayer.MultiplayerActive` or equivalent offline check) and auto-reset on unload.
  - Server-side plugins (Torch) must respect their config (`Enabled`, `AllowAllPlayers`, admin gating) and never crash the server simulation loop.
  - Replay playback must run client-side (single-player or friends-hosted co-op world), never mutating live dedicated server state.

---

## 4. Build & Verification Gates (Definition of Done)

Before any sub-phase or commit is considered done:

1. **Release solution build passes with 0 errors and 0 warnings:**
   ```powershell
   dotnet build <Repo>.sln -c Release
   ```
2. **Pulsar source-compile check passes** (confirm `ClientPlugin/` contains no C# 8+ syntax, no broken `#if LOCAL_BUILD` vs `PULSAR` branches, and no missing references when compiled from `SourceDirectories`).
3. **Unit / round-trip tests pass** (for binary formats, serializers, timeline math, or parsers when present).
4. **Small, focused commits:** One logical commit per sub-phase on the working branch. Never `git add -A` blindly, never commit build artifacts (`bin/`, `obj/`, `.vs/`), and never push without explicit owner approval.

---

## 5. Coordinating Coding Agents via `grok-bridge`

When delegating implementation phases to Grok Build CLI via `grok-bridge.exe`:

- **Repo-only confinement is mandatory:**
  - Always pass `--cwd <target-repo-root>`.
  - Never pass `--always-approve` or `--permission-mode bypassPermissions`. Use `--permission-mode acceptEdits` (or explicit `--allow`/`--deny` rules).
  - Always include a `--rules` constraint forbidding writes/edits/deletes outside `--cwd` (read-only access to `MD files` policies is fine).
  - Optionally set `$env:GROK_SANDBOX = "enabled"` and/or use `--worktree <branch>` for extra isolation.
- **Session hygiene:** Start a fresh `grok-bridge new` session per sub-phase (with a focused brief and acceptance criteria), verify `git diff` + `dotnet build -c Release` after it finishes, and commit cleanly before starting the next sub-phase.
