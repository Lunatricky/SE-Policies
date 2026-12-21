# MD files: rules and specs for all bots and projects

All of Daniel's bots follow what lives here when building or changing apps and code.

## Inheritance (top-down)
1. **`policies/`**: universal rules for every bot and project.
2. **`domains/`**: stack or layer rules; apply every domain that fits:
   - `frontend/`: UI design, click feedback, progress
   - `backend/`: APIs, persistence, error handling, logs
   - `desktop-cli/`: cross-platform CLI and local apps
   - `space-engineers/`: SE rules, with `apps/`, `scripts/`, `plugins/`, `mods/`
3. **`projects/`**: specs for general (non-SE) apps. SE projects live inside `domains/space-engineers/`.

Lower levels add detail and may override higher ones for their scope. Safety rules are never relaxed. Skip a rule only where it clearly doesn't apply.

The structure can grow: add a domain or project folder with its own `README.md` and link it here.