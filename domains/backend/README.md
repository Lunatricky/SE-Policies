# Backend domain

Applies to services, daemons, local servers and APIs. Inherits `../../policies/`.

- **Local-only by default:** bind to `127.0.0.1` unless the spec asks for LAN access; protect state-changing endpoints (e.g. CSRF token or auth).
- **Clear APIs:** small, consistent JSON endpoints; validate all input; return proper status codes and a readable error message.
- **Persistence:** keep data in one documented per-user folder; write atomically (temp file + rename); version the format and migrate old data instead of breaking it.
- **Error handling:** never swallow errors; surface them to the caller/UI; long tasks report progress and can be cancelled.
- **Structured logs:** timestamped, leveled logs (JSON lines preferred) with no secrets; bounded size or rotation.