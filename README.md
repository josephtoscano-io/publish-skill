# publish-skill

A Claude Code skill that turns any other skill into a structured, public GitHub repo. Give it a skill name and a one-line description — it reads the skill content, generates all the supporting docs (README, INSTALL, CONTRIBUTING, LICENSE), and pushes the repo live to your GitHub.

---

## What it does

1. **Reads your skill** — finds the skill content from `~/.claude/commands/` or `~/.claude/skills/`
2. **Asks for your setup** — GitHub username and where to store the repo locally
3. **Generates the full repo structure** — README, INSTALL, CONTRIBUTING, LICENSE, .gitignore, all written from the skill content
4. **Checks for GitHub CLI** — guides you through installation and auth if needed
5. **Pushes to GitHub** — inits git, creates the public repo, and pushes in one step

---

## Requirements

- [Claude Code](https://claude.ai/code) with local skills enabled
- [GitHub CLI](https://cli.github.com) (the skill will walk you through installing it if you don't have it)
- A skill already written as a `.md` file in `~/.claude/commands/` or `~/.claude/skills/`

---

## Installation

```bash
git clone https://github.com/josephtoscano-io/publish-skill ~/.claude/skills/publish-skill
```

Restart your Claude Code session.

---

## Usage

```
/publish-skill [skill-name] "[short description]"
```

Example:

```
/publish-skill acf-migrate "Full ACF migration workflow for WordPress themes"
```

Claude will ask for your GitHub username and local storage path, then handle everything from there.

---

## License

MIT — see [LICENSE](./LICENSE)
