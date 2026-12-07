---
name: ai-agents-blueprints
description: >-
  Selects AI agent frameworks (LangGraph, CrewAI, AutoGen, Agno, LlamaIndex)
  and provides multi-agent blueprints, industry use cases, and Antigravity
  subagent definitions. Use when designing or building AI agent workflows.
---

# AI Agents Blueprints

Inspired by `ashishpatel26/500-AI-Agents-Projects`, this skill helps choose the
right agent framework and scaffold single- or multi-agent architectures fast.

## Quick Framework Selection

| Use Case | Recommended Framework | Why |
| :--- | :--- | :--- |
| Fast prototype / lightweight single agent | **Agno** | Low complexity, fast tool integration, built-in memory/storage |
| Role-based multi-agent team / business workflows | **CrewAI** | Low complexity, intuitive role/task/crew abstractions |
| Stateful cyclic workflows, RAG, human-in-the-loop | **LangGraph** | Explicit graph state, persistence, deterministic control |
| Code generation, debates, iterative research | **AutoGen** | Conversational multi-agent loops and self-healing code runs |
| Enterprise document Q&A / data pipelines | **LlamaIndex** | Purpose-built indexing, retrieval, and query engines |

See [frameworks-and-blueprints.md](references/frameworks-and-blueprints.md) for the full comparison matrix, starter folder layout, and ready-to-use Antigravity `define_subagent` templates.

## Standard Project Scaffold

Keep each agent self-contained:
```text
agents/<agent-name>/
├── agent.py            # Main agent / graph / crew entrypoint
├── requirements.txt    # Pinned dependencies
└── .env.example        # Required API keys (never commit .env)
```

## Pairing with Other Skills
- Use `free-llm-apis` for zero-cost OpenAI-compatible inference endpoints.
- Use `api-anything` when an agent needs structured data from a site without a public API.
