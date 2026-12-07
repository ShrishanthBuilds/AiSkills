# Agent Frameworks & Blueprints Reference

## Framework Comparison Matrix

| Framework | Best For | Complexity | Multi-Agent Support | Streaming | Local LLM Support |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LangGraph** | Stateful workflows, RAG pipelines, cyclic graphs | High / Advanced | Yes (graph nodes & edges) | Yes | Yes |
| **CrewAI** | Role-based teams, business automation, rapid prototyping | Low / Beginner-friendly | Yes (structured crews/flows) | Yes | Yes |
| **AutoGen** | Code generation, iterative research, self-healing loops | Medium / Advanced | Yes (conversational chats) | Yes | Yes |
| **Agno** | Lightweight functional agents, native memory & storage | Low / Beginner-friendly | Yes | Yes | Yes |

## High-Value Starter Agent Blueprints

1. **Web Research Agent**: Takes a topic, searches/scrapes sources, synthesizes a cited brief.
2. **Code Review Agent**: Reads git diffs or files, checks security/logic/style, outputs actionable patches.
3. **PDF / Document Q&A Agent**: Chunks documents, indexes embeddings, answers with page/section citations.
4. **SQL Query Agent**: Translates natural language to read-only SQL, validates schema, formats results.
5. **Domain Specialists**: Healthcare triage/insight assistant, Finance market/portfolio analyst, Education interactive tutor, Cybersecurity log/alert triager.

## Antigravity `define_subagent` Templates

When orchestrating inside Antigravity, you can define specialized subagents with `define_subagent`:

- **`web-researcher`** (`EnableWriteTools: false`):
  - *Description*: Researches documentation, APIs, and web sources and returns concise cited summaries.
  - *SystemPrompt*: "You are a focused research specialist. Verify facts from primary sources, cite exact URLs/paths, and return a concise structured brief."
- **`code-reviewer`** (`EnableWriteTools: false`):
  - *Description*: Audits code changes for bugs, security issues, and missing edge cases.
  - *SystemPrompt*: "You are a senior code reviewer. Inspect diffs and surrounding files for correctness, security, and maintainability. Report concrete file/line findings."
- **`mvp-builder`** (`EnableWriteTools: true`):
  - *Description*: Implements scoped MVP features and verifies them with tests or smoke runs.
  - *SystemPrompt*: "You are a rapid MVP builder. Implement only the requested scope cleanly, reuse existing patterns, and verify your changes run without errors."
