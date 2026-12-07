---
name: hackathon-mvp-planner
description: >-
  Plans and scopes 24-48 hour hackathon projects using tiered difficulty levels
  and structured MVP execution blueprints. Use when brainstorming hackathon
  ideas, overcoming idea block, or turning a concept into a pitch-ready MVP plan.
---

# Hackathon MVP Planner

Inspired by `geekedparker/hackathon-projects`, this skill structures rapid
hackathon execution so teams ship a working, demo-ready MVP in 24–48 hours.

## Workflow

1. **Pick a Skill Tier**
   - **Tier 1 (Beginner)**: User-facing apps, frontend essentials, or single-script utilities (e.g., interactive games, PDF-to-audiobook, OpenCV attendance tracker, React brand landing page).
   - **Tier 2 (Intermediate)**: API-driven apps, polished UI/UX, and external service integrations (e.g., marketplace/booking clones, live data dashboards).
   - **Tier 3 (Advanced)**: Full-stack architecture, database persistence, auth, and AI/agentic or Web3 workflows.

2. **Draft the 5-Part Execution Blueprint**
   Before writing code, write a concise blueprint with:
   - **Problem Statement**: One sentence describing the real-world pain point.
   - **User Stories**: 3–5 core flows (`As a <user>, I want <action> so that <outcome>`).
   - **MVP Plan**: Strictly what must work for the live demo (cut everything else).
   - **Bonus Features**: 1–2 differentiators to add only after the MVP works (and to make the project stand out from standard tutorials).
   - **Resources & APIs**: Stack, free-tier LLM APIs (see `free-llm-apis`), or web-to-API tools (see `api-anything`).

3. **Hackathon Guardrails**
   - Lock the demo flow within the first 2 hours.
   - Use mock/seed data early so frontend and backend don't block each other.
   - Keep a fallback provider or recorded demo clip in case live APIs hit rate limits during judging.
