---
name: skill-router
description: >-
  Routes specialized tasks (coding, editing/media, UI design, AI agents,
  security/testing, 3D/games, marketing, business, GIS) to categorized
  specialist skills in ~/.gemini/config/skills-library/. Use when a task needs
  domain-specific expertise beyond the active everyday skills.
---

# Skill Library Router

Active everyday skills live in `C:\Users\mdnik\.gemini\config\skills\`.
Specialized domain skills live in `C:\Users\mdnik\.gemini\config\skills-library\<category>\`
so they are only loaded when needed for that specific type of work.

## Category Map

| Task Type | Folder in `skills-library/` |
| :--- | :--- |
| Software engineering, backend/frontend, DevOps, DB, APIs, CodeRabbit review/autofix/config, Context7 docs lookup | `coding/` |
| Video, audio, SFX/sound design (`earshot`, `real-sound`), TTS (`chatterbox-tts`), video inspection (`eyes`), image prompts, short-video editing | `editing-and-media/` |
| UI/UX design, accessibility, brand, visual polish, Mobbin UI patterns & screen redesign | `design-and-ui/` |
| AI engineering, RAG, prompts, multi-agent systems | `ai-and-agents/` |
| Security audits, pen-testing, QA, E2E testing, CodeRabbit security | `security-and-testing/` |
| Technical writing, docs, translation, notes | `documents-and-writing/` |
| Unity, Unreal, Godot, Roblox, Blender, XR/3D | `game-and-3d/` |
| SEO, social media, growth, paid media | `marketing-and-growth/` |
| Sales, finance, legal, pricing, PM | `business-sales-finance/` |
| GIS, cartography, academic research, statistics | `gis-and-academic/` |
| Healthcare, support, other niche domains | `specialized/` |
| WhatsApp messaging, QR linking, sending files/PDFs to WhatsApp | Active skill: `C:\Users\mdnik\.gemini\config\skills\whatsapp\SKILL.md` |

## How to Use
1. Check `C:\Users\mdnik\.gemini\config\skills-library\INDEX.md` or list the matching category folder.
2. Read only the relevant `<skill-name>\SKILL.md` for the current task.
3. Never bulk-load unrelated categories.
