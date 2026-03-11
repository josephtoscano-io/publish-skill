# Installation

## Requirements

- [Claude Code](https://claude.ai/code) with local skills enabled
- [GitHub CLI](https://cli.github.com) — the skill will guide you through this if you don't have it

---

## Option 1 — Clone directly into Claude skills

```bash
git clone https://github.com/josephtoscano-io/publish-skill ~/.claude/skills/publish-skill
```

Restart your Claude Code session. The skill is available immediately.

---

## Option 2 — Manual install

1. Download or clone this repo
2. Copy the folder to `~/.claude/skills/publish-skill/`
3. Confirm `SKILL.md` exists at the root of that folder
4. Restart Claude Code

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
/publish-skill [skill-name] "[short description]"
```

Your skill must already exist at `~/.claude/commands/[skill-name].md` or `~/.claude/skills/[skill-name]/SKILL.md` before running.
