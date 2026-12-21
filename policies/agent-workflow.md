# Agent workflow

## Context lives in files, not in chat
- Everything an agent needs is in the repo: spec, rules, decisions, the current pass brief. Chat history is not a source of truth.
- If a decision is made in chat, it goes into a file (spec, rules or a decision record) before work continues.

## Work in passes
- Each pass has a brief, `PASS-N.md`, at the project root. It lists the work **in priority order**, with **file references** and **acceptance criteria** for each item.
- The project's entry file (e.g. `PROTOTYPE.md` or `AGENTS.md`) points to the current pass.
- Work top to bottom. **Finish a whole section before pausing.** Don't leave several sections half done.

## End of a session
1. Tick off the finished items in `PASS-N.md` (`[x]`), and mark partly done items as such.
2. Add a short **"Next steps"** note at the bottom: what's left, what's blocked, what to do first next time.
3. Commit as a checkpoint (see `git-and-sessions.md`).

## Sessions
- Prefer **fresh sessions** over very long ones. Long sessions lose track of context and hit usage limits. A new session starts by reading the entry file, the rules and the current pass brief.

## Review loop
- A reviewer (the assistant) checks each pass **between sessions**. It reads the code, runs the tests, and checks every item against its acceptance criteria.
- The **next brief comes from the review**: fixes first, then the next planned work.

## Honest reports
- Report what was **actually run**: commands, their results, the platform, and what was clicked in the running app.
- Say clearly what was written but not run or verified. "Implemented and unit-tested" is not the same as "works in the app".
- List known gaps and open questions. Don't claim performance numbers you didn't measure.

## Delivery & Target Repo Priority
- When a new build or update is ready, prioritize syncing and updating the target repository folder on Mainframe (C:\Users\Morto\source\repos\<repo>) and pushing to GitHub, since apps are usually run directly from the repo folder.
