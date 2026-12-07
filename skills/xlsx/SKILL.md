---
name: xlsx
description: >-
  Create, edit, and clean spreadsheets (.xlsx, .csv, .tsv) with Excel formulas,
  formatting, charts, and messy-data repair. Use when working with tabular data
  or Excel workbooks.
---

# Spreadsheet (.xlsx / .csv / .tsv) Workflow

Use `openpyxl` and `pandas` via `run_command` for spreadsheet creation, editing, and data cleaning.

## Prerequisites
```powershell
python -c "import openpyxl, pandas" 2>$null; if ($LASTEXITCODE -ne 0) { pip install openpyxl pandas }
```

## Best Practices
- **Formulas over hardcoded values**: Write real Excel formulas (`=SUM(B2:B10)`, `=AVERAGE(...)`, `=IF(...)`) so totals update dynamically.
- **Formatting**: Apply clean header fills/bold fonts, number formats (`#,##0.00`, `0.0%`, `yyyy-mm-dd`), freeze top header rows (`ws.freeze_panes = "A2"`), and auto-fit column widths with padding.
- **Charts**: Use `openpyxl.chart` (`BarChart`, `LineChart`, `PieChart`) with explicit data/category `Reference` objects.
- **Messy-data repair**: When cleaning `.csv`/`.tsv`/`.xlsx` files, inspect encoding, delimiter, trailing whitespace, mixed date/number formats, and duplicate rows with `pandas` before writing the cleaned output.

## Verification
Re-open the saved workbook with `openpyxl` (`data_only=False` to verify formulas and `ws.max_row` / `ws.max_column` to verify dimensions).
