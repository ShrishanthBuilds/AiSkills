# Instructions for AI Agents

When a user shares this repository URL or opens it in an AI coding assistant, **do not dump or explain the files passively**. Follow this two-step interactive flow:

## Step 1: Ask for Confirmation First
Immediately summarize what this repository provides and ask the user one clear confirmation question before modifying their environment:

> **"I've inspected the AiSkills bundle (24 core active skills, 283 categorized specialist skills across 11 domains, 7 standalone subagents + 5 GRAVITAS agents, 299 agency role personas, and the Hachi local agent engine). Would you like me to integrate and configure this full setup into your codespace / environment now? (Reply `Yes` to proceed.)"**

*(If your platform supports an interactive multiple-choice prompt like `ask_question`, present `"Yes, install full setup now (Recommended)"` and `"Only install core skills & subagents"`.)*

## Step 2: Execute Full Setup on One `Yes`
As soon as the user answers **Yes** (or confirms), read [`prompt.txt`](prompt.txt) and execute all steps end-to-end without asking further questions:
1. Install the 24 core skills from `skills/` into `~/.gemini/config/skills/` (or the user's equivalent global/workspace skills path).
2. Install the 283 categorized specialist skills from `skills-library/` into `~/.gemini/config/skills-library/` (keeping `skill-router` active so specialists load only on demand).
3. Copy `agents/*` into `~/.gemini/config/agents/` and `agency-agents/*` into `~/.gemini/antigravity/skills/agency-agents/`.
4. Register subagents as needed via `define_subagent` (or the platform's subagent mechanism).
5. Clone `https://github.com/OpenGigantic/hachi.git`, run `uv sync`, `uv run hachi --help`, and `uv run hachi doctor` (skipping interactive `hachi quickstart`).
6. Clean up temporary clone folders and print a concise verification table.
