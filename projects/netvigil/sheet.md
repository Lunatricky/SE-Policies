# NetVigil

Local network, port, and process security watchdog for Windows and Linux (Go single binary: CLI + embedded local web UI).

- **Repo:** `Lunatricky/netvigil`
- **Mainframe path:** `C:\Users\[UserName]\source\repos\netvigil`
- **Read:** [`../../universal/`](../../universal/README.md), [`../../categories/coding/domains/desktop-cli/`](../../categories/coding/domains/desktop-cli/README.md), [`../../categories/coding/domains/backend/`](../../categories/coding/domains/backend/README.md), [`../../categories/coding/domains/frontend/`](../../categories/coding/domains/frontend/README.md)

## Key project conventions

- **Batched Windows inspection:** collect Authenticode signatures, PE version info, service mappings, and process metadata in a **single batched PowerShell call** per scan — never spawn a PowerShell process per PID.
- **Strict Verified-OS classification:** only genuine kernel PIDs (e.g. PID 4 System), Microsoft-signed `System32`/`SysWOW64` binaries, or confirmed Windows services count as Verified OS — **never classify by port number alone** (a rogue or unsigned binary on port 445 or 3389 must stay visible).
- **OS-native controls & revert log:** prefer official Windows/Linux feature toggles and Settings links (`ms-settings:...`) in the **OS Controls** tab over ad-hoc kills/blocks; record every firewall, OS-toggle, and process-freeze action in `~/.netvigil/changes.jsonl` with one-click **Revert**.
- **Safe process controls:** guard critical Windows/Linux system processes against Kill and Freeze (`NtSuspendProcess` / `SIGSTOP`), and never auto-block processes silently in user space.
- **Embedded local UI:** bind strictly to `127.0.0.1`, serve assets with explicit MIME types and `Cache-Control: no-store`, keep **Verified OS** off by default via filter chips on Local Ports, and ensure **Auto-refresh** only re-runs local scans (never LAN scans).
