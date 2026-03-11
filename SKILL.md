# Publish Skill

Publish a Claude Code skill to GitHub as a structured, public repo — complete with README, INSTALL, CONTRIBUTING, LICENSE, and .gitignore — then push it live.

## Arguments
$ARGUMENTS

Expected format: `[skill-name] "[short description]"`

Example: `acf-migrate "Full ACF migration workflow for WordPress themes"`

---

## Steps

### 1. Parse arguments
Extract:
- `skillName` — kebab-case repo name
- `description` — short one-liner describing what the skill does

### 2. Gather user config
Ask the user two questions (use AskUserQuestion if available, otherwise ask in chat):

**Question 1 — GitHub username**
"What's your GitHub username?"

**Question 2 — Local storage path**
"Where should the repo folder be created? Common options:
- `~/Desktop`
- `~/Documents/claude-skills`
- Or enter a custom path"

Store as `githubUser` and `storagePath`.

### 3. Read the skill content
Look for the skill in this order:
1. `~/.claude/commands/[skillName].md`
2. `~/.claude/skills/[skillName]/SKILL.md`
3. Current working directory: `./[skillName].md` or `./SKILL.md`

If not found, ask the user to provide the path or paste the content directly. This becomes the SKILL.md for the new repo.

### 4. Check for GitHub CLI
Run: `gh --version`

If gh is not found:
- Tell the user: "GitHub CLI is required to create and push the repo."
- Provide install instructions:
  - **Mac:** `brew install gh`
  - **Windows:** Download from https://cli.github.com → run the `.msi` installer
  - **Linux:** `sudo apt install gh` or see https://cli.github.com
- Tell them to run `gh auth login` after installing, choosing GitHub.com → HTTPS → Login with a web browser
- Wait for the user to confirm gh is installed and authenticated before continuing

If gh is found but not authenticated, run `gh auth status` to check — if unauthenticated, prompt them to run `gh auth login`.

### 5. Create repo folder
Create: `[storagePath]/[skillName]/`

If the folder already exists, ask the user before proceeding.

### 6. Write SKILL.md
Write the skill content from step 3 to `SKILL.md` in the new folder.

### 7. Generate README.md
Read the SKILL.md and write a README that:
- Opens with `# [skillName]`
- Has a 1–2 sentence description of what the skill does based on the content
- Sections: **What it does**, **Requirements**, **Installation**, **Usage**, **License**
- Installation quick-start:
  ```bash
  git clone https://github.com/[githubUser]/[skillName] ~/.claude/skills/[skillName]
  ```
- Usage section shows `/[skillName]` invocation with a realistic example drawn from the skill's actual arguments/workflow
- Infer requirements from the skill content (e.g. Figma MCP, WP-CLI, Python, Node — list what's relevant)
- Tone: direct, no fluff. No emojis.

### 8. Generate INSTALL.md
Write INSTALL.md covering:
- Prerequisites inferred from the skill
- Option 1: clone directly into `~/.claude/skills/[skillName]/`
- Option 2: manual copy steps
- How to invoke the skill after installation

### 9. Generate CONTRIBUTING.md
Short (4–6 lines): public for reference and forking, no direct write access, PRs welcome for meaningful improvements, keep the skill focused.

### 10. Generate LICENSE
MIT license with `Copyright (c) [current year] [githubUser]`

### 11. Generate .gitignore
```
.DS_Store
Thumbs.db
*.log
```

### 12. Init git and push
```bash
cd [storagePath]/[skillName]
git init
git add .
git commit -m "Initial commit"
gh repo create [githubUser]/[skillName] --public --source=. --remote=origin --push
```

If `gh` was installed to a non-standard path (e.g. Windows: `C:\Program Files\GitHub CLI\gh.exe`), use the full path.

### 13. Report back
Tell the user:
- GitHub URL: `https://github.com/[githubUser]/[skillName]`
- Files created
- Any prerequisites inferred from the skill that their users will need
- Install command others can use to get the skill
