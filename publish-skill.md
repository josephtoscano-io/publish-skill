Publish a Claude Code skill to GitHub as a structured, public repo.

## Arguments
$ARGUMENTS

Expected format: `[skill-name]`

Example: `acf-migrate`

---

## Resolving the environment

Do NOT hardcode any of these — resolve them at run time:

- **GitHub user** — `gh api user --jq .login`. Never assume an account name.
- **gh CLI** — invoke `gh` from PATH. If it isn't found, tell the user to install it (`winget install GitHub.cli` / `brew install gh`) and stop. If `gh auth status` shows no login, tell them to run `gh auth login` and stop.
- **Commands directory** — `~/.claude/commands/` (on Windows, `%USERPROFILE%\.claude\commands\`).
- **Repo storage** — where the repo folder gets built. If the project or user has a configured location (e.g. a `_skill-repos` directory named in a CLAUDE.md), use it. Otherwise ask the user once, and default to the current working directory.

---

## Steps

### 1. Parse arguments
Extract:
- `skillName` — kebab-case repo name

### 2. Read the skill content
Look for the skill in this order:
1. `~/.claude/commands/[skillName].md`
2. `~/.claude/skills/[skillName]/SKILL.md`

If not found in either location, ask the user to provide the path. Read the file — this becomes the published command content.

### 3. Create repo folder
Create `[skillName]/` inside the resolved repo-storage location.

If the folder already exists, ask the user before proceeding.

### 4. Write the command file
Write the skill content from step 2 to `[skillName].md` in the repo folder (NOT `SKILL.md`). These are **custom slash commands** — a single `.md` file whose basename becomes the command name — so the distributed file must be named `[skillName].md` and land in the user's `~/.claude/commands/` directory.

### 5. Generate README.md
Read the command file and write a README that:
- Opens with `# [skillName]`
- Has a 1–2 sentence description of what the skill does based on the content
- Sections: **What it does**, **Requirements**, **Installation**, **Usage**, **License**
- Installation quick-start: download the command file straight into the commands directory, e.g.
  ```bash
  curl -o ~/.claude/commands/[skillName].md \
    https://raw.githubusercontent.com/[githubUser]/[skillName]/master/[skillName].md
  ```
  (On Windows the target is `C:\Users\<you>\.claude\commands\[skillName].md`.)
- Usage section shows `/[skillName]` invocation with a realistic example drawn from the skill's actual arguments/workflow
- Infer requirements from the skill content (e.g. if it references Figma MCP, WP-CLI, Python — list them)
- Tone: direct, no fluff

### 6. Generate INSTALL.md
Write INSTALL.md covering:
- Prerequisites inferred from the skill (MCP servers, CLI tools, etc.)
- Clarify these are **slash commands**, installed to `~/.claude/commands/` and invoked by typing `/[skillName]` (not auto-triggered Agent Skills, which would need a `skills/<name>/SKILL.md` folder with YAML frontmatter)
- Option 1 (curl): download `[skillName].md` into `~/.claude/commands/[skillName].md`
- Option 2 (manual): clone the repo anywhere, then copy `[skillName].md` into `~/.claude/commands/`
- How to invoke once installed: reload Claude Code, then run `/[skillName]`

### 7. Generate CONTRIBUTING.md
Short (4–6 lines): public repo, no direct write access, PRs welcome for meaningful improvements, keep the skill focused on its core workflow.

### 8. Generate LICENSE
MIT license — `Copyright (c) 2026 Joseph Toscano`

### 9. Generate .gitignore
```
.DS_Store
Thumbs.db
*.log
```

### 10. Init git and push
Run from inside the repo folder created in step 3:
```bash
git init
git add .
git commit -m "Initial commit"
gh repo create [githubUser]/[skillName] --public --source=. --remote=origin --push
```
`[githubUser]` is the account resolved from `gh api user --jq .login`.

### 11. Report back
- GitHub URL: `https://github.com/[githubUser]/[skillName]`
- List of files created
- Any prerequisites inferred from the skill that users will need to install
