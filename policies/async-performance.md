# Async and performance

- **Never block the UI thread.** All disk, network, and database work runs off the UI thread (async commands, worker threads). Show placeholders and stream results in. User input is handled first.
- **Cancellation:** every request belongs to a scope (a view, a list, a job) with a cancel token. Cancel it when the user navigates away, scrolls past, or closes the view, and ignore late results from stale scopes. Long jobs check their token often, including during verification steps.
- **Priority queues:** interactive → visible → near-visible prefetch → background. Promote work when it becomes visible. Keep queues bounded.
- **Bounded caches:** RAM caches are sized as a percentage of free memory with a minimum and maximum, and use LRU. Disk caches have a size cap (the smaller of a fixed size or a percentage of free space), an expiry, and orphan cleanup. Pause caching when the disk is low. Don't rely on OS caches, and never write to them.
- **Throttled background work:** background threads run at low priority and use at most about half the cores by default (offer Quiet / Balanced / Fast modes). Back off when CPU is high, on battery, or with a full-screen app. On low-end machines, trade speed for a lower load.
- **Virtualized lists:** grids, lists, trees, and wide horizontal views render only visible items plus a little overscan.
- **Measure:** set targets (first paint, latency, frame time, memory) and report measured numbers. Don't guess them.
