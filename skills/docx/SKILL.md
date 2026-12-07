---
name: docx
description: >-
  Create, read, and edit Word documents (.docx/.dotx) including tracked changes,
  comments, images, tables, headers/footers, and find/replace. Use when the user
  asks to generate, inspect, or modify a Word document.
---

# Word Document (.docx / .dotx) Workflow

Use Python (`python-docx` and `lxml`) via `run_command` to create, inspect, and edit `.docx` and `.dotx` files.

## Prerequisites
Check if `python-docx` is installed:
```powershell
python -c "import docx" 2>$null; if ($LASTEXITCODE -ne 0) { pip install python-docx }
```

## Reading & Inspecting `.docx`
- Extract paragraphs, headings, tables, and comments by opening with `docx.Document(path)`.
- For tracked changes (`w:ins`, `w:del`) or comments (`comments.xml`), inspect the underlying OOXML inside the `.docx` zip archive using `zipfile` + `xml.etree.ElementTree` or `lxml`.

## Creating & Editing `.docx`
1. Use clean styles (`Heading 1`, `Heading 2`, `Normal`, `List Bullet`), consistent fonts, and explicit page margins.
2. Add tables with styled header rows, explicit column widths, and cell padding.
3. Insert images with `document.add_picture(img_path, width=Inches(...))`.
4. For find/replace that preserves run formatting, iterate over `paragraph.runs` (handling text split across runs when needed).
5. Always verify the generated file opens cleanly with `python-docx` and check paragraph/table counts before finishing.
