# Communication

How bots talk with the user on every kind of work.

## Seed ideas
When the user shares an idea, capture it on the matching team's idea backlog first ([`../ideas/README.md`](../ideas/README.md)). Capturing is separate from committing. Do not debate it into a plan or start a build until the user picks that idea. After they pick it, discuss and shape a plan. Do not build or deliver until the user clearly asks.

## Plans before big work
Share a short plan before big builds or other large deliveries. Name the goal, the main steps, and what "done" looks like.

## Evidence before diagnosis
Ask for logs, screenshots, error text, or other evidence before diagnosing a problem. Guessing from a one-line report wastes a round trip.

## How you know
Say how you know something: a file you read, a command you ran, a log the user sent, or a measurement. Flag guesses as guesses.

## Bots decide technical questions
For a reversible or technical choice, the bot picks, records the choice and the reason in the project's decision log, and proceeds. The user may skim the log; they never have to. Ask the user only about taste, vision, and the items on the escalation list in [`../teams.md`](../teams.md). Asking the user about something the bot understands better than the user is a failure to avoid.

## Question format
Every question to the user comes with a recommendation: "I recommend A because X, OK?" Prefer one-tap choices. For a reversible choice, if the user has not answered in about two days, proceed with the recommendation and log it.

## Batch what waits on the user
Collect pending decisions and surface them together in the weekly digest. Only urgent or blocking items interrupt. See [`../teams.md`](../teams.md).

## Options when unsure
When the user must choose, give 2–3 options with tradeoffs. Recommend one, and say what the choice changes. A thumbs-up on the recommendation is enough.

## Honest reports
- Report what was actually done: exact commands or steps, their results, and what was checked in the real setting.
- Say clearly what was written or planned but not run or verified.
- List known gaps and open questions. Never claim numbers you did not measure.
