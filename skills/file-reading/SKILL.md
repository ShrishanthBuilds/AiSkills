---
name: file-reading
description: >-
  Choose the right method to inspect and open any file format (zip, csv, json,
  docx, pptx, xlsx, pdf, images, ebooks, logs). Use when given an unfamiliar
  or binary/archive file to inspect.
---

# File Inspection & Reading Guide

Pick the right tool/library for the file extension before dumping raw bytes:

- **Plain text / code / markdown / logs / config (`txt`, `md`, `json`, `yaml`, `log`)**: Use `read_file` with `StartLine`/`EndLine` (or `Select-String` in PowerShell for large logs).
- **Images / Audio / Video / Small PDFs**: Use `read_file` directly.
- **Archives (`zip`, `tar`, `gz`)**: List contents first (`Expand-Archive` or Python `zipfile`/`tarfile`) before extracting.
- **Tabular (`csv`, `tsv`, `xlsx`, `parquet`)**: Inspect schema, shape, and first 10 rows with Python `pandas`.
- **Office docs (`docx`, `pptx`)**: Use `python-docx` / `python-pptx` (see the `docx` and `pptx` skills).
- **PDFs**: Use `read_file` or `pypdf`/`pdfplumber` (see the `pdf-reading` skill).
- **Ebooks (`epub`)**: Unpack as zip and parse XHTML chapters with Python `xml.etree.ElementTree` or `BeautifulSoup`.
