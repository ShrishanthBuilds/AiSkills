---
name: frontend-design
description: >-
  Design distinctive, polished web UIs with intentional typography, layout,
  colour palettes, motion, and accessibility—avoiding generic AI templates.
  Use when building or styling web pages, components, dashboards, or apps.
---

# Frontend Design Guidelines

Build interfaces that feel deliberately crafted rather than generic boilerplate:

1. **Typography & Hierarchy**: Pair a distinct display font with a clean body font, use clear size/weight contrast, tight tracking on large headings, and comfortable line height (`1.5`–`1.65`) on body text.
2. **Colour & Surface**: Commit to a cohesive palette (1 primary surface, 1 elevated surface, 1 strong accent, subtle borders). Ensure WCAG AA contrast (`>= 4.5:1` for normal text).
3. **Layout & Spacing**: Use an explicit spacing scale, generous whitespace, asymmetric or bento grids where appropriate, and responsive breakpoints (mobile, tablet, desktop) without horizontal overflow.
4. **Interaction & Polish**: Add crisp hover/focus-visible states, smooth micro-transitions (`150ms–250ms ease`), empty/loading/error states, and keyboard navigation.
5. **Verification**: When building a live web UI, preview and visually inspect it in a browser (via the `browser` subagent) to catch layout, contrast, or console issues.
