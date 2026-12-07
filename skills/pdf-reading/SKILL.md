---
name: pdf-reading
description: >-
  Inspect and extract content from PDFs: text, page images, tables, attachments,
  and scanned documents. Use when the user asks to read, summarize, or extract
  data from a PDF file.
---

# PDF Reading & Extraction Workflow

## Direct Inspection
- For small or visual PDFs, `read_file` can read PDFs directly.
- For large PDFs, multi-table extraction, or embedded attachments, use Python (`pdfplumber` or `pymupdf`/`fitz`) via `run_command`.

## Extraction Steps
1. Check page count and extract text per page with `pypdf` or `pymupdf`:
   ```powershell
   python -c "import pypdf; r = pypdf.PdfReader('file.pdf'); print('Pages:', len(r.pages)); print(r.pages[0].extract_text()[:1000])"
   ```
2. For structured tables, use `pdfplumber`:
   `page.extract_tables()` to get clean row/column lists.
3. For scanned/image-only PDFs where `extract_text()` returns empty strings, render pages to PNGs with `pymupdf` and inspect them visually with `read_file` or run OCR.
4. For embedded attachments, inspect `reader.trailer["/Root"]["/Names"]["/EmbeddedFiles"]` or `fitz.Document.embfile_names()`.
