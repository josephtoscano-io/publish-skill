# Installation

## Requirements

- [Claude Code](https://claude.ai/code) with local skills enabled
- [GitHub CLI](https://cli.github.com) — the skill will guide you through this if you don't have it

---

## Option 1 — curl the command file

```bash
curl -o ~/.claude/commands/publish-skill.md \
  https://raw.githubusercontent.com/josephtoscano-io/publish-skill/master/publish-skill.md
```

On Windows the target is `C:\Users\<you>\.claude\commands\publish-skill.md`. Reload Claude Code and run `/publish-skill`.

---

## Option 2 — Manual install

1. Download or clone this repo
2. Copy `publish-skill.md` into `~/.claude/commands/`
   (Windows: `C:\Users\<you>\.claude\commands\`)
3. Reload Claude Code

Only that one file is needed — the rest of the repo is documentation.

---

## GitHub CLI setup

This skill requires the GitHub CLI to create and push repos. If you don't have it:

- **Mac:** `brew install gh`
- **Windows:** Download from [https://cli.github.com](https://cli.github.com) → run the `.msi` installer
- **Linux:** `sudo apt install gh` or see [https://cli.github.com](https://cli.github.com)

After installing, authenticate:

```bash
gh auth login
```

Choose: **GitHub.com → HTTPS → Login with a web browser**

The skill will check for gh and walk you through this if it's missing — you don't need to do it in advance.

---

## Invoking the skill

```
/publish-skill [skill-name]
```

Your skill must already exist at `~/.claude/commands/[skill-name].md` or `~/.claude/skills/[skill-name]/SKILL.md` before running.
