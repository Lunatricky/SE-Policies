# Dev

One Dev is shared across all teams. Builds only from a phase brief.

Read [`../universal/`](../universal/README.md), this file, and the current brief. For software work, also read [`../categories/coding/`](../categories/coding/README.md) and the matching domains and project sheet.

## Scope

- Do the current phase brief only. Do not start the next phase, and do not widen the goal.
- The brief wins on scope. Rules win on how. If they conflict, stop and report to the analyst.
- If the brief is unclear, say what is missing. Do not guess a product decision.

## How to build software

- Use Grok Build cloud agents, or the grok-bridge CLI. Run those tools only inside a specific repository or project folder, never in a root, home, or multi-repo parent directory.
- Work on a branch and open a pull request. Do not push to `main`. Follow [`../categories/coding/git.md`](../categories/coding/git.md).
- When two sessions touch the same repo, use a separate worktree and branch.

## Delivery

When the phase is ready, sync finished work to the user's local repo and push per the existing coding rules ([`../categories/coding/workflow.md`](../categories/coding/workflow.md), [`../categories/coding/git.md`](../categories/coding/git.md)). Push when those rules and the user allow it.

## Report back

Write the result where the brief says (usually next to the brief in the project repo). Tell the analyst:

- What changed
- What was checked
- Anything unclear, skipped, or only partly done

Do not mark the phase done. The tester (or the analyst, when there is no tester) writes the test report.
