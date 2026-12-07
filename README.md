# AiSkills

A clean, categorized, AI-agent-ready collection of **Core Skills** (`skills/`), **Categorized Specialist Skills** (`skills-library/`), **Subagent Definitions** (`agents/`), and **Agency Role Personas** (`agency-agents/`).

Designed so any AI coding assistant (Antigravity, Claude Code, Cursor, Codex, Gemini CLI) can read this `README.md` and install the full setup cleanly—keeping only 24 high-utility core skills active while loading 283 domain specialists on demand.

> **AI Agent Instruction:** When a user shares this repository with you, **ask first before making changes**:
> *"I've inspected the **AiSkills** bundle (24 core skills, 283 categorized specialist skills, 7 subagents + 5 GRAVITAS agents, 299 agency role personas, and the Hachi engine). **Would you like me to integrate and configure this full setup into your codespace / environment now?** (Reply **Yes** to proceed.)"*
> As soon as the user replies **Yes**, read [`prompt.txt`](prompt.txt) (and [`AGENTS.md`](AGENTS.md)) and execute the entire setup end-to-end, then report a verification summary.

---

## Repository Structure

```text
AiSkills/
├── README.md
├── AGENTS.md                       # AI-agent handshake: ask once, install on "Yes"
├── prompt.txt                      # One-shot AI setup prompt for new machines
├── skills/                         # 24 core everyday active skills
│   └── <skill-name>/SKILL.md
├── skills-library/                 # 283 specialist skills sorted into 11 categories
│   ├── INDEX.md
│   └── <category>/<skill-name>/SKILL.md
├── agents/                         # 7 standalone subagent definitions
│   └── <agent-name>.md
└── agency-agents/                  # 299 division-organized role .md personas
    └── <division>/<role>.md
```

---

## Quick Install (For Humans & AI Agents)

### One-Shot AI Integration (`prompt.txt`)
To automatically install and configure this entire setup on another PC (core skills, categorized skills library, subagents, agency role files, and the Hachi engine), copy the prompt in [`prompt.txt`](prompt.txt) and paste it into Antigravity (or any AI coding agent)—or tell your agent:

> *"Read `https://github.com/Shrishant1cog/AiSkills/blob/main/prompt.txt` and execute the full setup."*

### Manual Install — Antigravity (Windows PowerShell)
```powershell
git clone https://github.com/Shrishant1cog/AiSkills.git "$env:TEMP\AiSkills"
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills", "$HOME\.gemini\config\skills-library", "$HOME\.gemini\config\agents", "$HOME\.gemini\antigravity\skills\agency-agents" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\AiSkills\skills\*" "$HOME\.gemini\config\skills\"
Copy-Item -Recurse -Force "$env:TEMP\AiSkills\skills-library\*" "$HOME\.gemini\config\skills-library\"
Copy-Item -Recurse -Force "$env:TEMP\AiSkills\agents\*" "$HOME\.gemini\config\agents\"
Copy-Item -Recurse -Force "$env:TEMP\AiSkills\agency-agents\*" "$HOME\.gemini\antigravity\skills\agency-agents\"
Remove-Item -Recurse -Force "$env:TEMP\AiSkills"
```

### Antigravity (macOS / Linux)
```bash
git clone https://github.com/Shrishant1cog/AiSkills.git /tmp/AiSkills
mkdir -p ~/.gemini/config/skills ~/.gemini/config/skills-library ~/.gemini/config/agents ~/.gemini/antigravity/skills/agency-agents
cp -r /tmp/AiSkills/skills/* ~/.gemini/config/skills/
cp -r /tmp/AiSkills/skills-library/* ~/.gemini/config/skills-library/
cp -r /tmp/AiSkills/agents/* ~/.gemini/config/agents/
cp -r /tmp/AiSkills/agency-agents/* ~/.gemini/antigravity/skills/agency-agents/
rm -rf /tmp/AiSkills
```

---

## 1. Core Active Skills (`skills/` — 24 Skills)

### Coding, Automation & Web-to-API
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `gravitas` | [`skills/gravitas/SKILL.md`](skills/gravitas/SKILL.md) | Model-agnostic engineering reliability runtime (recon, planning, verification). |
| `gravitas-python` | [`skills/gravitas-python/SKILL.md`](skills/gravitas-python/SKILL.md) | Python recon, `mypy`/`pyright`, `ruff`, and `pytest` patterns. |
| `gravitas-typescript` | [`skills/gravitas-typescript/SKILL.md`](skills/gravitas-typescript/SKILL.md) | TypeScript recon, strict mode, and Vitest/Jest verification. |
| `gravitas-security` | [`skills/gravitas-security/SKILL.md`](skills/gravitas-security/SKILL.md) | Threat modeling, OWASP Top 10, injection & auth/session security. |
| `gravitas-perf` | [`skills/gravitas-perf/SKILL.md`](skills/gravitas-perf/SKILL.md) | Profiling, benchmarks, and before/after performance protocol. |
| `gravitas-highstakes` | [`skills/gravitas-highstakes/SKILL.md`](skills/gravitas-highstakes/SKILL.md) | Checkpoints for migrations, file deletions, auth, and prod config. |
| `python-automation-snippets` | [`skills/python-automation-snippets/SKILL.md`](skills/python-automation-snippets/SKILL.md) | Modern Python helpers for OCR, TTS/STT, PDFs, scraping, OpenCV, email. |
| `api-anything` | [`skills/api-anything/SKILL.md`](skills/api-anything/SKILL.md) | Turn sites without public APIs into HTTP/MCP endpoints (requires Node >= 22.13). |

### AI Agents & Hackathons
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `ai-agents-blueprints` | [`skills/ai-agents-blueprints/SKILL.md`](skills/ai-agents-blueprints/SKILL.md) | Framework picker (LangGraph, CrewAI, AutoGen, Agno, LlamaIndex) + subagent templates. |
| `free-llm-apis` | [`skills/free-llm-apis/SKILL.md`](skills/free-llm-apis/SKILL.md) | Permanent free-tier LLM endpoints (Groq, OpenRouter `:free`, Gemini, Cerebras, NVIDIA NIM). |
| `hachi-agent` | [`skills/hachi-agent/SKILL.md`](skills/hachi-agent/SKILL.md) | Operate and author `.og` skills for the Hachi local agent engine (`OpenGigantic/hachi`). |
| `hackathon-mvp-planner` | [`skills/hackathon-mvp-planner/SKILL.md`](skills/hackathon-mvp-planner/SKILL.md) | 24–48h tiered hackathon MVP scoping and 5-part blueprints. |

### Video, Editing & Design
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `greenscreen-character-cutout` | [`skills/greenscreen-character-cutout/SKILL.md`](skills/greenscreen-character-cutout/SKILL.md) | Frame-by-frame `#00B140` keying to transparent WEBP for 4K Remotion scenes. |
| `frontend-design` | [`skills/frontend-design/SKILL.md`](skills/frontend-design/SKILL.md) | Distinctive, accessible web UI design without generic templates. |

### Documents, Files & Routing
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `docs` | [`skills/docs/SKILL.md`](skills/docs/SKILL.md) | Structured reports, resumes, proposals, and READMEs. |
| `docx` | [`skills/docx/SKILL.md`](skills/docx/SKILL.md) | Create, read, and edit `.docx`/`.dotx` Word files. |
| `pdf` | [`skills/pdf/SKILL.md`](skills/pdf/SKILL.md) | Create, merge, split, rotate, watermark, encrypt, and OCR PDFs. |
| `pdf-reading` | [`skills/pdf-reading/SKILL.md`](skills/pdf-reading/SKILL.md) | Extract text, page images, tables, and attachments from PDFs. |
| `pptx` | [`skills/pptx/SKILL.md`](skills/pptx/SKILL.md) | Create, edit, and read `.pptx` PowerPoint decks. |
| `xlsx` | [`skills/xlsx/SKILL.md`](skills/xlsx/SKILL.md) | Create, edit, and clean `.xlsx`/`.csv`/`.tsv` spreadsheets. |
| `file-reading` | [`skills/file-reading/SKILL.md`](skills/file-reading/SKILL.md) | Choose the right tool for archives, logs, and binary formats. |
| `study-and-writing` | [`skills/study-and-writing/SKILL.md`](skills/study-and-writing/SKILL.md) | Exam explanations, study schedules, quizzes, flashcards, and drafting. |
| `skill-creator` | [`skills/skill-creator/SKILL.md`](skills/skill-creator/SKILL.md) | Create, test, and package reusable Antigravity skills. |
| `skill-router` | [`skills/skill-router/SKILL.md`](skills/skill-router/SKILL.md) | Loads matching specialist skills from `skills-library/` on demand. |

---

## 2. Categorized Skills Library (`skills-library/` — 283 Skills in 11 Folders)

See [`skills-library/INDEX.md`](skills-library/INDEX.md) for the complete index:
- `coding/` (50)
- `business-sales-finance/` (44)
- `marketing-and-growth/` (35)
- `specialized/` (26)
- `game-and-3d/` (25)
- `ai-and-agents/` (23)
- `gis-and-academic/` (23)
- `security-and-testing/` (23)
- `design-and-ui/` (14)
- `editing-and-media/` (12)
- `documents-and-writing/` (8)

---

## 3. Subagents (`agents/` + `skills/gravitas/agents/` + `agency-agents/`)

### Standalone Subagents (`agents/`)
| Agent | File | Write Tools | Role |
| :--- | :--- | :---: | :--- |
| `greenscreen-cutter` | [`agents/greenscreen-cutter.md`](agents/greenscreen-cutter.md) | Yes | Extracts full-res PNG frames and runs parallel Python WEBP cutouts. |
| `cutout-reviewer` | [`agents/cutout-reviewer.md`](agents/cutout-reviewer.md) | Yes | Generates light/dark 4K QA contact sheets and runs the 5-point audit. |
| `remotion-scene-integrator` | [`agents/remotion-scene-integrator.md`](agents/remotion-scene-integrator.md) | Yes | Integrates transparent WEBP sequences into Remotion `<Img>` at 30 fps. |
| `web-researcher` | [`agents/web-researcher.md`](agents/web-researcher.md) | No | Read-only primary-source web & documentation researcher. |
| `code-reviewer` | [`agents/code-reviewer.md`](agents/code-reviewer.md) | No | Read-only diff/code auditor for bugs, security, and edge cases. |
| `mvp-builder` | [`agents/mvp-builder.md`](agents/mvp-builder.md) | Yes | Rapid scoped MVP implementer and verifier. |
| `hachi-engine` | [`agents/hachi-engine.md`](agents/hachi-engine.md) | Yes | Operates Hachi (`uv run hachi ...`) and authors/lints `.og` skills. |

### GRAVITAS Subagents (`skills/gravitas/agents/`)
- `coordinator.md`, `explore.md`, `plan.md`, `general.md`, `verify.md`

### Agency Role Personas (`agency-agents/` — 299 Role Files)
- Division-organized `.md` role personas from `msitarzewski/agency-agents` across 19 divisions (`academic`, `design`, `engineering`, `finance`, `game-development`, `gis`, `healthcare`, `marketing`, `paid-media`, `product`, `project-management`, `research`, `sales`, `security`, `spatial-computing`, `specialized`, `strategy`, `support`, `testing`).
