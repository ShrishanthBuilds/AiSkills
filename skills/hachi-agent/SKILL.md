---
name: hachi-agent
description: >-
  Operates, configures, and authors ObjectGraph (.og) skills for the Hachi
  local AI agent engine (OpenGigantic/hachi). Use when running hachi CLI/TUI/
  gateway/web UI, diagnosing with hachi doctor, or writing/linting .og skills.
---

# Hachi Local AI Agent Engine

Hachi (`OpenGigantic/hachi`) is a local-first agent engine with budget caps,
code-enforced permissions, and ObjectGraph (`.og`) skills.

## Local Checkout & Prerequisites
- **Repo path**: `C:\Users\mdnik\.gemini\antigravity\scratch\hachi`
- **Runtime**: Python 3.11+ and `uv` (and Node.js 22+ for the `frontend/` Web UI).

## Essential Commands (Run inside the `hachi` directory)

```powershell
uv sync                          # Install Python dependencies
uv run hachi quickstart          # Choose a model provider and add an API key
uv run hachi                     # Start interactive CLI / TUI
uv run hachi doctor              # Diagnostics (--live to test key, --fix to repair)
uv run hachi skill benchmark     # Measure .og routing token savings
uv run hachi gateway             # Start REST+SSE localhost gateway
uv run hachi serve               # Serve production build (http://127.0.0.1:8787)
```

## Authoring `.og` Skills

`.og` skills start with a compact `::index` (~30 tokens) so the agent loads only
the needed `::node[...]` instead of stuffing every skill into the prompt:

```og
::meta
  title: Example Skill
  version: 1.0.0
  scope: worker

::index
  # node-id   | type    | scope | conf | keywords
  protocol    | concept | all   | 1.0  | rules, steps

::node[protocol]
->[:role=rule]
::dense
Read target files first, then execute with minimal tool calls.
::steps
1. Read referenced files
2. Apply scoped edit
::assertion
  trigger: after[write_file]
  check: file_exists == true
  on-fail: ->[:retry limit=1] current_step
::end
```

## Bundled Engineering Subagents (in `hachi/.claude/agents/`)
- `plan-critic.md`, `scope-sentinel.md`, `code-standard-reviewer.md`, `regression-guard.md`, `gate-keeper.md`.
