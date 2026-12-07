# AiSkills

A portable, AI-agent-ready collection of **Skills** (`skills/`) and **Subagent Definitions** (`agents/`).  
Designed so any AI coding assistant (Antigravity, Claude Code, Cursor, Codex, Gemini CLI) can read this `README.md` and immediately install or load every skill and subagent.

---

## Repository Structure

```text
AiSkills/
├── README.md
├── skills/
│   ├── <skill-name>/
│   │   ├── SKILL.md          # YAML frontmatter (name, description) + procedural instructions
│   │   ├── references/       # Optional reference docs/tables
│   │   ├── scripts/          # Optional helper scripts
│   │   └── agents/           # Optional skill-scoped agent prompts (e.g. gravitas)
└── agents/
    └── <agent-name>.md       # YAML frontmatter (name, description, tool flags) + system prompt
```

---

## Quick Install (For Humans & AI Agents)

### 1. Antigravity (Global — All Projects)
Copy `skills/*` into `~/.gemini/config/skills/` (Windows: `%USERPROFILE%\.gemini\config\skills\`).

```powershell
# PowerShell (Windows)
git clone https://github.com/Shrishant1cog/AiSkills.git $env:TEMP\AiSkills
Copy-Item -Recurse -Force "$env:TEMP\AiSkills\skills\*" "$HOME\.gemini\config\skills\"
```

```bash
# macOS / Linux
git clone https://github.com/Shrishant1cog/AiSkills.git /tmp/AiSkills
mkdir -p ~/.gemini/config/skills
cp -r /tmp/AiSkills/skills/* ~/.gemini/config/skills/
```

### 2. Project-Local (Any Repo / `.agents/`)
Copy `skills/*` into your repository's `.agents/skills/` directory so the whole team shares them:

```bash
mkdir -p .agents/skills
cp -r AiSkills/skills/* .agents/skills/
```

### 3. Loading Subagents (`agents/*.md` and `skills/gravitas/agents/*.md`)
Each `.md` file in `agents/` contains YAML frontmatter (`name`, `description`, `enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`) and a system prompt body.

- **In Antigravity**: Read the target `agents/<name>.md` and register it with `define_subagent`, then run it via `invoke_subagent`.
- **In Claude Code / Cursor / Codex**: Copy `agents/*.md` into your agent directory (e.g. `.claude/agents/`) or reference them directly as subagent system prompts.

---

## Skills Catalog (`skills/`)

### Hackathon, AI Agents & Automation
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `hackathon-mvp-planner` | [`skills/hackathon-mvp-planner/SKILL.md`](skills/hackathon-mvp-planner/SKILL.md) | Scopes 24–48h hackathon MVPs across Tier 1–3 difficulty levels with 5-part execution blueprints. |
| `ai-agents-blueprints` | [`skills/ai-agents-blueprints/SKILL.md`](skills/ai-agents-blueprints/SKILL.md) | Framework selection (LangGraph, CrewAI, AutoGen, Agno, LlamaIndex), industry agent patterns, and subagent templates. |
| `free-llm-apis` | [`skills/free-llm-apis/SKILL.md`](skills/free-llm-apis/SKILL.md) | Permanent free-tier LLM APIs (Groq, OpenRouter `:free`, Gemini, Cerebras, NVIDIA NIM, Cohere, Aion Labs) via OpenAI-compatible SDKs. |
| `api-anything` | [`skills/api-anything/SKILL.md`](skills/api-anything/SKILL.md) | Converts websites without public APIs into structured HTTP endpoints & MCP tools (`npx -y api-anything`, requires Node >= 22.13). |
| `hachi-agent` | [`skills/hachi-agent/SKILL.md`](skills/hachi-agent/SKILL.md) | Operates, configures, and authors ObjectGraph (`.og`) skills for the Hachi local AI agent engine (`OpenGigantic/hachi`). |
| `python-automation-snippets` | [`skills/python-automation-snippets/SKILL.md`](skills/python-automation-snippets/SKILL.md) | Scaffolds Python automation utilities (OCR, TTS/STT, PDFs, scraping, OpenCV, email, file organization) using modern libraries. |

### Video & Media
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `greenscreen-character-cutout` | [`skills/greenscreen-character-cutout/SKILL.md`](skills/greenscreen-character-cutout/SKILL.md) | Frame-by-frame green-screen (`#00B140`) removal to transparent WEBP sequences for 4K Remotion scenes with 5 defect-prevention rules and light/dark QA sheets. |

### Engineering Reliability (GRAVITAS)
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `gravitas` | [`skills/gravitas/SKILL.md`](skills/gravitas/SKILL.md) | Model-agnostic engineering reliability runtime enforcing scoped recon, adaptive planning, and evidence-backed verification. |
| `gravitas-highstakes` | [`skills/gravitas-highstakes/SKILL.md`](skills/gravitas-highstakes/SKILL.md) | Mandatory checkpoint rules for irreversible/high-stakes changes (migrations, deletions, auth, production config). |
| `gravitas-perf` | [`skills/gravitas-perf/SKILL.md`](skills/gravitas-perf/SKILL.md) | Profiling, benchmarking, and before/after performance measurement protocol. |
| `gravitas-python` | [`skills/gravitas-python/SKILL.md`](skills/gravitas-python/SKILL.md) | Python recon, type-checking (`mypy`/`pyright`), linting (`ruff`), and `pytest` patterns. |
| `gravitas-security` | [`skills/gravitas-security/SKILL.md`](skills/gravitas-security/SKILL.md) | Threat modeling, OWASP Top 10 checks, injection prevention, and auth/session security. |
| `gravitas-typescript` | [`skills/gravitas-typescript/SKILL.md`](skills/gravitas-typescript/SKILL.md) | TypeScript recon, strict-mode patterns, and Vitest/Jest verification. |

### Documents, Design & Utilities
| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `docs` | [`skills/docs/SKILL.md`](skills/docs/SKILL.md) | Structured reports, resumes, proposals, and READMEs for Markdown/Word/PDF export. |
| `docx` | [`skills/docx/SKILL.md`](skills/docx/SKILL.md) | Create, read, and edit `.docx`/`.dotx` Word documents. |
| `pdf` | [`skills/pdf/SKILL.md`](skills/pdf/SKILL.md) | Create, merge, split, rotate, watermark, encrypt, and OCR PDFs. |
| `pdf-reading` | [`skills/pdf-reading/SKILL.md`](skills/pdf-reading/SKILL.md) | Extract text, page images, tables, and attachments from PDFs. |
| `pptx` | [`skills/pptx/SKILL.md`](skills/pptx/SKILL.md) | Create, edit, and read PowerPoint (`.pptx`) presentations. |
| `xlsx` | [`skills/xlsx/SKILL.md`](skills/xlsx/SKILL.md) | Create, edit, and clean `.xlsx`/`.csv`/`.tsv` spreadsheets with formulas and charts. |
| `file-reading` | [`skills/file-reading/SKILL.md`](skills/file-reading/SKILL.md) | Choose the right inspection method for binary, archive, or log formats. |
| `frontend-design` | [`skills/frontend-design/SKILL.md`](skills/frontend-design/SKILL.md) | Design polished, accessible web UIs with intentional typography, color, and motion. |
| `skill-creator` | [`skills/skill-creator/SKILL.md`](skills/skill-creator/SKILL.md) | Create, test, and package new reusable skills. |
| `skill-router` | [`skills/skill-router/SKILL.md`](skills/skill-router/SKILL.md) | Routes specialized tasks on demand to categorized folders in `~/.gemini/config/skills-library/`. |
| `study-and-writing` | [`skills/study-and-writing/SKILL.md`](skills/study-and-writing/SKILL.md) | Exam/viva explanations, study plans, quizzes, flashcards, and structured writing. |

### The Agency Roster (`skills/agency-*` — 283 Specialists)
Imported and converted from [`msitarzewski/agency-agents`](https://github.com/msitarzewski/agency-agents) into Antigravity-compatible `SKILL.md` files (`agency-<role>`):
- **Divisions covered**: Academic, Design, Engineering, Finance, Game Development, GIS, Healthcare, Marketing, Paid Media, Product, Project Management, Research, Sales, Security, Spatial Computing, Specialized, Strategy, Support, and Testing.
- **Usage**: Activate any specialist by slug (e.g., `agency-frontend-developer`, `agency-backend-architect`, `agency-reality-checker`, `agency-security-engineer`, `agency-growth-hacker`) or launch one as a subagent using its `SKILL.md` as the system prompt.

---

## Subagents Catalog (`agents/` & `skills/gravitas/agents/`)

### General & Media Subagents (`agents/`)
| Agent | File | Write Tools | Role |
| :--- | :--- | :---: | :--- |
| `greenscreen-cutter` | [`agents/greenscreen-cutter.md`](agents/greenscreen-cutter.md) | Yes | Extracts full-res PNG frames and runs parallel Python WEBP alpha cutouts (5 rules). |
| `cutout-reviewer` | [`agents/cutout-reviewer.md`](agents/cutout-reviewer.md) | Yes | Generates light/dark 4K QA contact sheets with zoomed crops and runs the 5-point defect audit. |
| `remotion-scene-integrator` | [`agents/remotion-scene-integrator.md`](agents/remotion-scene-integrator.md) | Yes | Integrates transparent WEBP sequences into Remotion `<Img>` components at 30 fps. |
| `web-researcher` | [`agents/web-researcher.md`](agents/web-researcher.md) | No | Read-only primary-source web & documentation researcher. |
| `code-reviewer` | [`agents/code-reviewer.md`](agents/code-reviewer.md) | No | Read-only diff/code auditor for bugs, security, and edge cases. |
| `mvp-builder` | [`agents/mvp-builder.md`](agents/mvp-builder.md) | Yes | Rapid scoped MVP implementer and verifier. |
| `hachi-engine` | [`agents/hachi-engine.md`](agents/hachi-engine.md) | Yes | Operates the local Hachi AI agent engine (`uv run hachi ...`) and authors/lints `.og` skills. |

### GRAVITAS Engineering Subagents (`skills/gravitas/agents/`)
| Agent | File | Role |
| :--- | :--- | :--- |
| `coordinator` | [`skills/gravitas/agents/coordinator.md`](skills/gravitas/agents/coordinator.md) | Orchestrates GRAVITAS planning, delegation, and contract completion. |
| `explore` | [`skills/gravitas/agents/explore.md`](skills/gravitas/agents/explore.md) | Read-only codebase reconnaissance. |
| `plan` | [`skills/gravitas/agents/plan.md`](skills/gravitas/agents/plan.md) | Adversarial task structuring and planning. |
| `general` | [`skills/gravitas/agents/general.md`](skills/gravitas/agents/general.md) | Scoped implementation within declared write bounds. |
| `verify` | [`skills/gravitas/agents/verify.md`](skills/gravitas/agents/verify.md) | Runs validators and produces fresh PASS/FAIL evidence. |
