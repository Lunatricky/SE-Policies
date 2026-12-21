# Git and sessions

- **Gitignore build output and local files** before the first commit: `target/`, `node_modules/`, `dist/`, build folders, `*.db` and WAL files, temp files, `.env`, OS junk (`Thumbs.db`, `.DS_Store`).
- **Small commits, one per item** (e.g. one per brief item such as `A3`), with clear messages: `A3: run index scans on a background worker`.
- **A branch per pass** (`pass-2`, `pass-3`). Merge to `main` when the pass meets the definition of done, or when the reviewer accepts it.
- **Commit before any big refactor** or risky change (splitting large files, moving modules, dependency upgrades), so it can be rolled back.
- **Checkpoint at the end of every session:** tick off the pass file, add "Next steps", commit, and push if the owner asked for pushes.
- Never rewrite published history (force-push, amend or rebase of pushed commits) without the owner's explicit OK.
- Never commit secrets. If one slips in, rotate it. Removing it from history is not enough.
