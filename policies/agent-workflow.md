# Agent workflow

## Context lives in files, not in chat
- Everything an agent needs is in the repo: spec, rules, decisions, and the current pass brief. Chat history is not a source of truth.
- If a decision is made in chat, write it into a file (spec, rules, or decision record) before work continues.

## Task prompt vs. policy precedence
- The **task prompt** wins on **scope** (which files, which features, which behavior).
- **Policies and domain rules** win on **how** (safety, git hygiene, architecture, testing, UI conventions).
- If they conflict, stop and ask rather than guessing.

## Work in passes
- For multi-step work, use a pass brief (`PASS-N.md`) at the project root listing work **in priority order**, with **file references** and **acceptance criteria** for each item.
- The project's entry file (e.g. `AGENTS.md` or `PROTOTYPE.md`) points to the current pass.
- Work top to bottom. **Finish a whole section before pausing.** Don't leave several sections half done.

## End of a session
1. Tick off finished items in `PASS-N.md` (`[x]`) and mark partly done items clearly.
2. Add a short **"Next steps"** note at the bottom: what's left, what's blocked, what to do first next time.
3. Commit as a checkpoint (see [`git-and-sessions.md`](git-and-sessions.md)).

## Sessions
- Prefer **fresh sessions** over very long ones. Long sessions lose context and hit usage limits. A new session starts by reading the entry file, the rules, and the current pass brief.

## Review loop
- A reviewer (the assistant) checks each pass **between sessions**: reads the code, runs the tests, and checks every item against its acceptance criteria.
- The **next brief comes from the review**: fixes first, then the next planned work.

## Honest reports
- Report what was **actually run**: exact commands, their results, the platform, and what was exercised in the running app.
- Say clearly what was written but not run or verified. "Implemented and unit-tested" is not the same as "works in the app".
- List known gaps and open questions. Never claim performance numbers you didn't measure.

## Delivery & target repo priority
- When a new build or update is ready, prioritize syncing and updating the target repository folder on Mainframe (`C:\Users\[UserName]\source\repos\<repo>`; bots substitute `[UserName]` with the local Windows username automatically) and pushing to GitHub, since Daniel usually runs apps directly from the repo folder.

## Known issues: log them, check them first
- When a notable or recurring issue is diagnosed or resolved (plugin/mod quirk, physics/collision bug, tool or environment pitfall), log it in that context's `KNOWN_ISSUES.md` under `domains/<context>/` (e.g. [`domains/space-engineers/KNOWN_ISSUES.md`](../domains/space-engineers/KNOWN_ISSUES.md)). Each context gets its own file; create it from the same template when its first issue appears. Don't leave the fix buried in chat history.
- Each entry records: **date**, **symptom**, **cause**, **fix / how to disable**, and **status**. Update the existing entry (don't duplicate) when more is learned.
- When troubleshooting, check the relevant `KNOWN_ISSUES.md` first.
- No personal usernames in entries: use `[UserName]` or `%APPDATA%`-style paths.
