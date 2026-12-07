---
name: skill-creator
description: >-
  Create, test, and improve Antigravity skills in ~/.gemini/config/skills/
  (global) or .agents/skills/ (workspace). Use when the user asks to add,
  package, or refine a reusable skill.
---

# Creating & Improving Antigravity Skills

## Locations
- **Global (permanent across all projects)**: `C:\Users\mdnik\.gemini\config\skills\<skill-name>\SKILL.md`
- **Workspace (project-specific)**: `.agents\skills\<skill-name>\SKILL.md`

## Structure
```text
<skill-name>/
├── SKILL.md          # Required: YAML frontmatter (name, description) + instructions
├── scripts/          # Optional helper scripts
└── references/       # Optional detailed docs
```

## Rules
1. `name` must be lowercase and hyphenated, matching the folder name.
2. `description` must clearly state **what** the skill does and **when** to trigger it (written in third-person).
3. Keep `SKILL.md` concise and procedural; move bulky reference tables into `references/`.
4. Verify the file exists and has valid YAML frontmatter after writing.
