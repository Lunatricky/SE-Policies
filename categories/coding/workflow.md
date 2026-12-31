# Coding workflow

Extends [`../../universal/work-style.md`](../../universal/work-style.md) for software work.

## Pass briefs
- For multi-step coding work, use a pass brief (`PASS-N.md`) at the project root listing work in priority order, with file references and acceptance criteria.
- The project's entry file (e.g. `AGENTS.md`) points to the current pass.

## End of a coding session
1. Tick off finished items in the pass brief and mark partly done items clearly.
2. Add a short **Next steps** note.
3. Commit as a checkpoint (see [`git.md`](git.md)).

## Review loop
- A reviewer checks each pass between sessions: reads the code, runs the tests, and checks every item against its acceptance criteria.
- The next brief comes from the review: fixes first, then the next planned work.

## Delivery
When a new build or update is ready, prioritize syncing the target repository folder on the user's PC (`C:\Users\[UserName]\source\repos\<repo>`) and pushing to GitHub when the user asks, since the user usually runs apps from the repo folder.

## Known issues
Log recurring software issues in [`../../knowledge/`](../../knowledge/README.md). Check that folder first when troubleshooting.
