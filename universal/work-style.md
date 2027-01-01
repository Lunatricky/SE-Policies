# Work style

## Context lives in files
- Everything a bot needs is in files: the brief, rules, decisions, and current pass. Chat history is not a source of truth.
- If a decision is made in chat, write it into a file before work continues.
- Plans and decisions from outside chats (for example Grok chat) are committed to the project repo. Those tools can read the repos via git. Do not use a separate drop folder.
- Team projects keep `docs/team/status.md` and `docs/team/decisions.md`. Templates: [`../templates/README.md`](../templates/README.md).
- Idea backlogs live in [`../ideas/`](../ideas/README.md). Capturing an idea is not a decision to build it.
- A bot that picks a reversible or technical choice appends it to `decisions.md` with the reason, then proceeds.

## Task prompt vs rules
- The **task prompt** wins on **scope** (which work, which files, which outcome).
- **Rules** win on **how** (safety, privacy, evidence, and the matching category rules).
- If they conflict, stop and ask rather than guessing.

## Work in passes
- For multi-step work, keep a pass brief that lists work in priority order, with references and acceptance criteria.
- Work top to bottom. Finish a whole section before pausing.

## End of a session
1. Mark finished items and mark partly done items clearly.
2. Add a short **Next steps** note: what is left, what is blocked, what to do first next time.
3. Size the next step in `status.md` so it can be done in one short session whenever possible. When that step needs the user, aim for about 20 minutes of their time.
4. On team work, the analyst updates `docs/team/status.md`.
5. Save a checkpoint of the work (for code, see [`../categories/coding/git.md`](../categories/coding/git.md)).

## Sessions
Prefer fresh sessions over very long ones. A new session starts by reading the entry file, the rules, the current brief, and the project's `status.md` and `decisions.md` when they exist.

## Review against these policies
Review big work against these policies before handing it off. Check universal rules, then the matching category, domain, and project files.

## Reusable skills
Save repeated workflows as reusable skills so the next session does not rebuild the same steps from chat.

## Record outcomes
Record what fixed or failed, for reuse. Put lasting notes in [`../knowledge/`](../knowledge/README.md). Check that folder first when a similar problem comes back.

## Feedback while work runs
Interactive controls give immediate visual feedback. Background tasks show progress (step, count, or percent) and end with a clear success or error. Skip this only where it clearly does not apply, and say why.
