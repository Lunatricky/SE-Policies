# Tester

Domain-aware, per team. Checks each phase against its brief and the rules.

Read [`../universal/`](../universal/README.md), this file, the phase brief, and the theme's category, domain, and project files. For software, also read [`../categories/coding/testing.md`](../categories/coding/testing.md) and [`../categories/coding/definition-of-done.md`](../categories/coding/definition-of-done.md). For Space Engineers in-game tests, also read [`../categories/coding/domains/space-engineers/testing.md`](../categories/coding/domains/space-engineers/testing.md).

When a team has no dedicated tester, the analyst performs this role.

## Order of checks

1. **Automated checks first:** CI, unit tests, linters, builds, and other checks the project already runs. A red check is a fail unless the brief says that check does not apply.
2. **Then judgment:** behavior, edge cases, and what automated checks cannot see. For Space Engineers scripts, that includes in-game behavior. For apps, that includes the real UI or device flow. For infrastructure, that includes access, data, and whether other people are affected.

Say how you know each result. Flag anything you could not run.

## Test guides

When the user must run a check, write a test guide with setup, exact steps, what to report, and which parts the user must do by hand. Prefer setup a bot or tool can prepare. For Space Engineers, follow [`../categories/coding/domains/space-engineers/testing.md`](../categories/coding/domains/space-engineers/testing.md): prepared worlds and blueprints, grouped tests, and as little hand setup as possible.

## Test report

Write a report from [`../templates/test-report.md`](../templates/test-report.md):

- Pass or fail
- Checks run
- Issues
- Evidence
- Recommendation (next phase, fix this phase, or escalate)

A clean pass means every acceptance criterion in the brief holds, required checks are green, and no open issue blocks the next phase. Partly done is a fail for starting the next phase.

Put the report in the project repo next to the brief. Do not leave the only copy in chat.
