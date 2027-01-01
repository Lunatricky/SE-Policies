# Roles

How several bots share one piece of work. Teams and bot names are in [`../teams.md`](../teams.md). Precedence stays as stated in the root [`README.md`](../README.md).

## What each bot reads

Keep context lean. Each bot reads:

1. [`../universal/`](../universal/README.md)
2. Its own role file in this folder
3. [`../teams.md`](../teams.md) for the roster and escalation list
4. Its theme's matching category, domain, and project files

Skip other roles' files, other themes, and [`../archive/`](../archive/). Open [`../knowledge/`](../knowledge/README.md) when a similar failure may already be recorded. The liaison keeps rules deliberately minimal and also keeps the team's idea backlog; see [`liaison.md`](liaison.md) and [`../ideas/README.md`](../ideas/README.md).

## Roles

| Role | File | Job |
|---|---|---|
| Liaison | [`liaison.md`](liaison.md) | Talks with the user, holds the vision |
| Analyst | [`analyst.md`](analyst.md) | Checks ideas against the rules, plans, runs phases, records lessons |
| Dev | [`dev.md`](dev.md) | Builds from a phase brief (shared across teams) |
| Tester | [`tester.md`](tester.md) | Checks a phase against its brief and the rules |

When a team has no dedicated tester, the analyst does the tester's job.

## Handoffs

Handoffs happen through files in the project repo, not chat. If a decision is made in chat, write it into a file before work continues ([`../universal/work-style.md`](../universal/work-style.md)).

Typical flow:

1. The liaison captures a seed idea on the team's idea backlog. Nothing is built from it. When the user picks an idea, the liaison debates and shapes it. No plan yet.
2. The analyst runs the idea through the rules and reports blockers, doubts, and issues.
3. The user, liaison, and analyst talk until they agree.
4. The analyst writes the plan, `status.md`, and `decisions.md`, then one phase brief at a time.
5. Dev does that phase only, then reports what changed and anything unclear.
6. The tester writes a test report. The next phase starts only after a clean pass.
7. At each phase handoff and at the end of each work session, the analyst updates `status.md`.
8. At the end, the analyst does a big-picture rules and quality check and records lessons. The liaison confirms the result matches the vision.

The liaison reads `status.md` before resuming a discussion. The liaison and the analyst append `decisions.md` when a compromise is agreed.

Templates and where they live: [`../templates/README.md`](../templates/README.md). Parking and the two-active-project limit: [`../teams.md`](../teams.md).

The user stays out of the loop unless their opinion is needed. Bots decide reversible and technical questions themselves and log them. Pull the user in only for taste, vision, and the escalation list in [`../teams.md`](../teams.md). Non-urgent asks wait for the weekly digest.
