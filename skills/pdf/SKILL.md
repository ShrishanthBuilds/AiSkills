---
name: pdf
description: >-
  Create PDFs, fill PDF forms, merge, split, rotate, watermark, encrypt/decrypt,
  and run OCR on scanned PDFs. Use when generating or transforming PDF files.
---

# PDF Creation & Manipulation Workflow

Use Python libraries (`pypdf`, `reportlab`, `pymupdf` / `fitz`, `pdfplumber`) via `run_command` to create and transform PDFs.

## Prerequisites
Install missing packages as needed:
```powershell
python -c "import pypdf, reportlab" 2>$null; if ($LASTEXITCODE -ne 0) { pip install pypdf reportlab }
```
For rendering/OCR/advanced manipulation, `pymupdf` (`fitz`) or `pdfplumber` can be installed with `pip install pymupdf pdfplumber`.

## Common Operations
- **Create from scratch**: Use `reportlab` (`SimpleDocTemplate` or `canvas`) or generate HTML/CSS and print to PDF via headless browser/WeasyPrint.
- **Merge / Split / Rotate / Watermark / Encrypt**: Use `pypdf.PdfReader` and `pypdf.PdfWriter`.
- **Fill AcroForms**: Use `pypdf`'s `update_page_form_field_values` and set `NeedAppearances` when needed.
- **OCR scanned PDFs**: Convert pages to images with `pymupdf` and run `pytesseract` (if Tesseract is installed) or inspect rendered page images directly with `read_file`.

## Verification
Always verify the output PDF exists, has the expected page count (`len(PdfReader(out).pages)`), and contains expected text.
