---
name: pptx
description: >-
  Create and edit PowerPoint presentations (.pptx), manage slide layouts,
  speaker notes, charts/tables, and extract text from slides. Use when the user
  asks to build, update, or read a PowerPoint deck.
---

# PowerPoint (.pptx) Workflow

Use `python-pptx` via `run_command` to create, edit, and extract `.pptx` presentations.

## Prerequisites
```powershell
python -c "import pptx" 2>$null; if ($LASTEXITCODE -ne 0) { pip install python-pptx }
```

## Design & Structure Guidelines
- Use a consistent 16:9 widescreen layout (`prs.slide_width = Inches(13.333)`, `prs.slide_height = Inches(7.5)`).
- Keep slides scannable: 1 clear message per slide, concise bullets, generous margins, and visual hierarchy (title, subtitle/key takeaway, body/visuals).
- Add speaker notes via `slide.notes_slide.notes_text_frame.text = ...`.
- When editing an existing template, inspect `prs.slide_layouts` first and reuse existing placeholders rather than overlapping raw text boxes.
- Extract slide text and speaker notes by iterating over `prs.slides`, `slide.shapes`, and `slide.notes_slide`.

## Verification
Verify slide count, placeholder text, and absence of empty/broken shapes by re-opening the saved `.pptx` with `python-pptx`.
