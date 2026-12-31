# Friend setup: Grok Bot + Grok Build workflow

This sets your Grok Bot up to work like Daniel's: shared rules in this repo (`universal/` → `categories/` → `projects/`), two specialist bots (Space Engineers and Apps), and heavy coding handed to Grok Build CLI through `grok-bridge`.

## 1. Clone (fork recommended)
Fork `https://github.com/Lunatricky/SE-Policies` so your own `projects/` notes stay separate, then clone it into your repos folder:

```sh
# Linux / macOS
git clone https://github.com/<you>/SE-Policies ~/repos/MD-files
```
```powershell
# Windows
git clone https://github.com/<you>/SE-Policies "$HOME\source\repos\MD files"
```

To pull Daniel's later rule updates into your fork: `git remote add upstream https://github.com/Lunatricky/SE-Policies` then `git pull upstream main`.

## 2. Connect your PC and install Grok Build
- In the Grok Bot app, connect your computer so your bot can read and run things in your repos folder.
- Install Grok Build CLI and check that `grok --version` works in a terminal. Also have `git` and `go` installed (Go is needed to build `grok-bridge`; the recipe walks your bot through it).

## 3. Paste the starter prompt
Send this to your Grok Bot (fill in your clone path):

```text
I cloned the SE-Policies (MD files) repo to <PATH TO YOUR CLONE>.
Read setup/grok-bot-recipe.md in that folder on my connected computer and follow every step in order.
Ask me only for what you can't discover yourself (repos folder, which computer to use).
Show me what you'll save to memory and which bots you'll create before doing it, then confirm when both bots are ready.
```

Full bot instructions: [grok-bot-recipe.md](grok-bot-recipe.md). Skill it installs: [grok-bridge-skill.md](grok-bridge-skill.md).

## Tips
- Start each project by asking for a phased plan; let the bot write it into the repo before any coding.
- Keep a project's `AGENTS.md` short and pointing at this repo's rules.
- Review diffs and commit per phase; only push when you're happy.

## Included Files
- [`grok-bot-recipe.md`](grok-bot-recipe.md) — 7-step bootstrap instructions executed by your Grok Bot.
- [`grok-bridge-skill.md`](grok-bridge-skill.md) — portable `grok-bridge-cli` skill template.
- [`agents-template.md`](agents-template.md) — starter `AGENTS.md` to copy into every new repository.
