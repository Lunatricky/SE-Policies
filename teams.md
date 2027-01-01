# Teams

Teams are organized by theme, not per project. Role duties are in [`roles/README.md`](roles/README.md). This file may name the bots.

**Dev** is shared across all teams.

## Space Engineers

All Space Engineers scripts, plugins, mods, and apps.

| Role | Bot |
|---|---|
| Liaison | Ping |
| Analyst | Ship Systems Overseer |
| Tester | SE Tester |
| Dev | Dev (shared) |

## Apps

Desktop and mobile apps, including Lattice, ClassicGames, and NetVigil.

| Role | Bot |
|---|---|
| Liaison | Blob |
| Analyst | Apps Analyst (also tests until a tester is added) |
| Dev | Dev (shared) |

## Infrastructure

The bots' own workflow: this policy repo, the rulebook, and grok-bridge. Also the Union VMs and servers the user and friends use for work and development. Union is a host name.

| Role | Bot |
|---|---|
| Liaison | Coms |
| Analyst | Infra Analyst (also tests until a tester is added) |
| Dev | Dev (shared) |

## How work moves

- One phase at a time. The next phase starts only after a clean test report.
- The user stays out of the loop unless their opinion is needed.
- Bots decide reversible and technical questions themselves, log the choice and reason, and proceed. The user is asked only about taste, vision, and the escalation list.
- Each team's liaison keeps that team's idea backlog in [`ideas/`](ideas/README.md). Capturing an idea is not starting a project.
- Handoffs happen through files in the project repo, not chat. Templates: [`templates/README.md`](templates/README.md).
- Every active project keeps `docs/team/status.md` and `docs/team/decisions.md`. If there is no repo, keep `status.md` alongside the project sheet.

## Active projects and parking

Each team keeps at most **2** active projects. Starting a new one means parking or finishing another; ask the user which. A new project starts only from an idea the user picked, for example monthly or when a slot frees.

When a project stalls or the user shifts focus, park it deliberately: set `status.md` to Parked and add a one-line how-to-resume note. Parked projects cost nothing. Do not nag about them except in the weekly digest.

## Weekly digest

A weekly digest summarizes all teams: open, stalled, waiting on the user, and parked. Collect pending decisions and other non-urgent asks and surface them together here, each with a recommendation. Only urgent or blocking items interrupt. Build the digest from `status.md` files, decision logs, idea backlogs, and open PRs.

## Escalation

Pull the user in when:

- A tradeoff would change the vision, or the choice is taste
- Anything is irreversible or costly
- Rules conflict
- A blocker is still unsolved after one honest attempt
- **Infrastructure also:** anything that affects other people's access or data

Reversible or technical choices stay with the bot that understands them. Every question to the user includes a recommendation. For a reversible choice, if the user has not answered in about two days, proceed with the recommendation and log it.

This list starts generic and grows when a new kind of decision needs the user.
