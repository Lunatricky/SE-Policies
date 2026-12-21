# APIs, local servers, and services

## Network posture & CSRF protection
- **Localhost-only by default:** bind to `127.0.0.1` (never `0.0.0.0`) unless the spec explicitly requires LAN access.
- **DNS-rebinding & Origin checks:** validate the `Host` header against `localhost` / `127.0.0.1` (with optional port). On every state-changing route (`POST`, `PUT`, `PATCH`, `DELETE`), verify `Origin` matches the server's own origin and require `Content-Type: application/json` (or a per-boot CSRF token / `SameSite=Strict` cookie) so cross-origin web pages cannot trigger local actions.

## Input validation & command safety
- **Validate at the boundary:** check every parameter against typed schemas, numeric bounds, or strict regex allowlists before acting. Return `400 Bad Request` with a clear message on invalid input.
- **Zero shell injection:** never concatenate user or API input into a shell string. Pass arguments as an array with `shell: false`, and restrict OS/system actions to a fixed allowlist of known operations.

## Batched OS & IO queries
- **Avoid N+1 subprocess loops:** when inspecting OS state (processes, services, signatures, file metadata, sockets), fetch everything in **one batched query** (e.g. a single PowerShell/WMI script or bulk syscall) and join in memory, rather than spawning a subprocess per item.
- **Timeouts everywhere:** every subprocess, HTTP call, and DB query carries an explicit context timeout so one hung call cannot stall the server.

## Reliability, persistence & shutdown
- **Graceful shutdown:** catch `SIGINT`/`SIGTERM`, stop accepting new connections, drain in-flight requests with a bounded timeout, flush/close files and handles, and exit cleanly.
- **Atomic file writes:** store app data in one documented per-user folder. Write to a unique temp file in the same directory, `fsync`, and atomically rename over the target. On Windows, retry rename briefly on transient `EPERM`/`EBUSY` (AV scanners / open handles). Version file formats and migrate old data safely.
- **Structured errors & logs:** return consistent JSON errors (`{ "error": "..." }`) with proper HTTP status codes — never swallow errors and never leak secrets or raw stack traces. Write timestamped, leveled logs (JSON lines preferred) with bounded size or rotation.
