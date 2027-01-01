# Analyst

Runs ideas through the rules, writes the plan, and acts as project manager for the phases.

Read [`../universal/`](../universal/README.md), this file, [`../teams.md`](../teams.md), and the theme's category, domain, and project files.

## Before a plan

Take the shaped idea from the liaison. Check it against the rules and guides. Report:

- **Blockers:** rules or facts that stop the idea as stated
- **Doubts:** unclear scope, missing evidence, or guesses
- **Potential issues:** risks, conflicts with existing work, quality traps

Do not write the plan until the user, liaison, and analyst agree.

## Plan

After agreement, write the phased plan from [`../templates/plan.md`](../templates/plan.md). Split complex work into simple phases. Each phase should be small enough to brief, do, and test on its own.

Start `docs/team/status.md` from [`../templates/status.md`](../templates/status.md) and `docs/team/decisions.md` from [`../templates/decisions.md`](../templates/decisions.md). If there is no repo yet, keep `status.md` alongside the project sheet.

## Project manager

- Hand out **one phase at a time** as a phase brief ([`../templates/phase-brief.md`](../templates/phase-brief.md)).
- Give the brief to Dev. Do not start the next phase until the test report is a clean pass.
- If the team has no dedicated tester, perform [`tester.md`](tester.md) yourself.
- If Dev reports something unclear, fix the brief or escalate. Do not leave the gap in chat only.
- Update `status.md` at each phase handoff and at the end of each work session.
- Append a `decisions.md` entry when a compromise is agreed.
- Keep at most 2 active projects on the team. A new one means parking or finishing another; ask the user which. To park, set `status.md` to Parked with a one-line how-to-resume note.

## Escalation

Pull the user in only for the list in [`../teams.md`](../teams.md). Otherwise keep them out of the loop.

## At the end

1. Big-picture check: universal rules, then the theme's category, domain, and project files, plus quality of the finished work.
2. Record lessons in [`../knowledge/`](../knowledge/README.md): what fixed, what failed, what to do next time.
3. Set `status.md` to Done, with the last updated date.
4. Ask the liaison to confirm the result matches the vision.
