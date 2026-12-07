---
name: api-anything
description: >-
  Turns websites without public APIs into structured, callable HTTP endpoints
  and MCP tools using goodnight000/api-anything. Use when an agent needs fast,
  structured data from a website that lacks a public API.
---

# API Anything

Inspired by `goodnight000/api-anything`, this skill lets agents call websites
like structured JSON APIs by learning their underlying frontend network requests
instead of running slow, token-heavy browser automation.

## Prerequisites

- **Node.js `22.13` or newer** (`node --version` to verify).
- A Chromium-based browser is only needed when **learning** a new site; calling existing catalog operations over plain HTTP needs no browser.

## CLI Quickstart

1. **Test a built-in operation (no setup needed)**:
   ```bash
   npx -y api-anything call hacker-news search query=sqlite --fields title,url --max-tier 1
   ```

2. **Teach it a new site** (provide a URL template + sample args; `--args2` builds a shared example, `--args3` verifies holdout):
   ```bash
   npx -y api-anything learn 'https://lobste.rs/domains/{domain}' \
     --args domain=github.com --args2 domain=arxiv.org --args3 domain=youtube.com
   ```

3. **Auto-configure MCP for coding agents**:
   ```bash
   npx -y api-anything setup
   # Or target specific agents / keep metadata local-only:
   npx -y api-anything setup --agents gemini --local-only
   ```

## Manual MCP Config (`mcp_config.json`)

```json
{
  "mcpServers": {
    "api-anything": {
      "command": "npx",
      "args": ["-y", "api-anything", "mcp"]
    }
  }
}
```
If `npx` is not resolved in a desktop client, run `npx -y api-anything mcp --print-config` to get absolute paths.

## Best Practices
- Prefer `--max-tier 1` (plain HTTP) whenever possible for speed and zero browser overhead.
- Use `--local-only` during setup if you do not want learned endpoints shared to the community catalog.
