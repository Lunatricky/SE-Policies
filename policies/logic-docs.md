# Logic docs (all projects)

Every project keeps a **logic file**: a concise description of how the software currently behaves.

## Where
`MD files/docs/<Project>/LOGIC.md` (one folder per project, named like the repo folder). List it in [`../docs/README.md`](../docs/README.md).

## What it contains
- Commands/inputs, states and transitions, key thresholds and defaults, detection rules, persistence.
- Source file and function names for each topic, so a bot can jump straight to the code.
- The commit it was last verified against.
- Organized by topic, short. It is a behavior reference — **not** a roadmap, spec of planned work, or coding-style policy (those live in `policies/`, `domains/`, `projects/`, roadmaps).

## Rules
1. Answer behavior questions from the logic file first; check the code when the file is stale or the detail matters.
2. Any change that alters behavior updates that script's logic file in the same pass (and its commit line). A pass isn't done until it is updated.
3. Write only what the code does. Don't document intended or unverified behavior; mark unsure items.
4. Create the file the first time a bot needs to explain or change a project that has none.
