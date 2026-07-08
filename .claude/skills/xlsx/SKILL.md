---
name: xlsx
description: "Create, edit, style, and analyze Excel .xlsx spreadsheets in Python using openpyxl (cells, formulas, number formats, fonts/fills/borders, conditional formatting, data validation, charts, named ranges, freeze panes) and pandas (read_excel, to_excel, multi-sheet ExcelWriter). Covers formula evaluation limits and recalculation via data_only or LibreOffice headless."
---

# Working with Excel (.xlsx) Spreadsheets

This skill builds, edits, styles, and analyzes Excel `.xlsx` workbooks from Python. Reach for **openpyxl** when you need cell-level control — styling, formulas, conditional formatting, data validation, native charts, named ranges, freeze panes. Reach for **pandas** when the task is tabular data analysis or bulk read/write across sheets. The two compose cleanly: pandas can write through the openpyxl engine, then you drop to openpyxl for formatting. Use this skill whenever the deliverable is a spreadsheet a human will open in Excel, Google Sheets, or LibreOffice.

## When to use / When NOT to use

**Use when:**
- Generating a report, template, or dashboard as a real `.xlsx` file with formatting, formulas, or charts.
- Reading an existing workbook to extract, transform, or summarize data.
- Bulk-writing DataFrames to one or many sheets.
- Adding conditional formatting, dropdowns (data validation), named ranges, or frozen headers.

**Do NOT use when:**
- The output should be `.csv` — use `pandas.to_csv` / the `csv` module; no Excel engine needed.
- You must *evaluate* Excel formulas in Python — openpyxl does not compute formula results (see "Formulas are not evaluated"). Compute in Python/pandas, or recalc with LibreOffice.
- The file is legacy `.xls` (BIFF) — openpyxl is `.xlsx`/`.xlsm` only; use `xlrd`/`pyexcel` or convert first.
- You need pixel-perfect Excel features openpyxl lacks (pivot tables it can read but not build, some macro/VBA behavior).

## Setup

```bash
pip install openpyxl pandas
```

openpyxl is the default engine pandas uses for `.xlsx`, so installing both is enough.

## Workflow

1. **Decide the tool.** Cell-level formatting/formulas/charts → openpyxl. Tabular analysis or bulk I/O → pandas (optionally hand off to openpyxl for styling afterward).
2. **For new files:** create a `Workbook`, write data (prefer `ws.append(row_list)` for row-by-row), then apply styles, formats, and features.
3. **For existing files:** `load_workbook(path)`; use `data_only=True` only when you want cached formula *results*, not the formulas themselves.
4. **Apply formatting** via `openpyxl.styles` objects (immutable — assign a fresh object per cell or reuse a `NamedStyle`).
5. **Set number formats** on cells that hold currency, percentages, dates, or large integers — this is display only and does not change the stored value.
6. **Add features** as needed: freeze panes, auto-filter, conditional formatting, data validation, charts, named ranges.
7. **Save** with `wb.save(path)`. If the workbook contains formulas that downstream consumers must see computed, set `wb.calculation.fullCalcOnLoad = True` before saving and/or recalc with LibreOffice (below).
8. **Verify:** reopen the file (or run LibreOffice headless) and confirm structure, values, and formatting are correct.

## openpyxl essentials

```python
from openpyxl import Workbook, load_workbook

wb = Workbook()
ws = wb.active
ws.title = "Sales"

# Writing cells — three equivalent styles
ws["A1"] = "Region"
ws.cell(row=1, column=2, value="Revenue")
ws.append(["North", 1200])          # append a whole row at the next free row
ws.append(["South", 980])

# Reading
print(ws["A1"].value)               # "Region"
for row in ws.iter_rows(min_row=2, values_only=True):
    print(row)                       # ('North', 1200), ('South', 980)

wb.create_sheet("Summary")           # add another sheet
del wb["Summary"]                    # remove a sheet
wb.save("report.xlsx")
```

For very large files, use `Workbook(write_only=True)` (append rows only) or `load_workbook(path, read_only=True)` to stream and keep memory flat.

### Formulas (written as strings)

```python
ws["C1"] = "Total"
ws["C2"] = "=B2*1.1"                 # openpyxl stores the string; Excel computes it on open
ws["B4"] = "=SUM(B2:B3)"
```

Formulas are stored verbatim. openpyxl never runs them (see below).

### Number formats

Set `cell.number_format` — a display mask, not a value change.

```python
ws["B2"].number_format = "#,##0.00"        # 1,200.00
ws["C2"].number_format = "$#,##0.00"       # $1,320.00
ws["D2"].number_format = "0.0%"            # 12.3%  (store 0.123, not 12.3)
ws["E2"].number_format = "yyyy-mm-dd"      # dates
ws["F2"].number_format = "#,##0"           # 1,200
```

### Fonts, fills, borders, alignment

Style objects from `openpyxl.styles` are immutable — build one and assign it.

```python
from openpyxl.styles import Font, PatternFill, Border, Side, Alignment, NamedStyle

ws["A1"].font = Font(name="Calibri", size=12, bold=True, color="FFFFFF")
ws["A1"].fill = PatternFill(start_color="1F4E78", end_color="1F4E78", fill_type="solid")
ws["A1"].alignment = Alignment(horizontal="center", vertical="center", wrap_text=True)

thin = Side(style="thin", color="999999")
ws["A1"].border = Border(left=thin, right=thin, top=thin, bottom=thin)
```

Colors are hex `RRGGBB` or `AARRGGBB` (alpha first) — e.g. `"FF0000"` red, `"FFFF0000"` opaque red.

Reuse a style across many cells with `NamedStyle` (register once per workbook):

```python
header = NamedStyle(name="header")
header.font = Font(bold=True, color="FFFFFF")
header.fill = PatternFill("solid", fgColor="1F4E78")
wb.add_named_style(header)
for cell in ws[1]:                  # first row
    cell.style = "header"
```

### Column widths, row heights, freeze panes, auto-filter

```python
ws.column_dimensions["A"].width = 18       # width in character units
ws.row_dimensions[1].height = 24           # height in points
ws.freeze_panes = "A2"                      # keep row 1 visible while scrolling
ws.auto_filter.ref = "A1:C3"                # dropdown filters on the header row
```

### Conditional formatting

```python
from openpyxl.formatting.rule import CellIsRule, ColorScaleRule, DataBarRule

# Highlight cells > 1000 red
red = PatternFill(start_color="FFC7CE", end_color="FFC7CE", fill_type="solid")
ws.conditional_formatting.add(
    "B2:B3",
    CellIsRule(operator="greaterThan", formula=["1000"], fill=red,
               font=Font(color="9C0006")),
)

# Green-white-red color scale
ws.conditional_formatting.add(
    "B2:B3",
    ColorScaleRule(start_type="min", start_color="F8696B",
                   mid_type="percentile", mid_value=50, mid_color="FFEB84",
                   end_type="max", end_color="63BE7B"),
)

# Data bars
ws.conditional_formatting.add(
    "B2:B3", DataBarRule(start_type="min", end_type="max", color="638EC6"))
```

### Data validation (dropdowns and constraints)

```python
from openpyxl.worksheet.datavalidation import DataValidation

# Dropdown list — inline values must be quoted; or use a range like "=Sheet1!$H$1:$H$5"
dv = DataValidation(type="list", formula1='"Yes,No,Maybe"', allow_blank=True)
dv.prompt = "Pick one"
dv.error = "Value not in list"
ws.add_data_validation(dv)
dv.add("D2:D100")

# Numeric bound
whole = DataValidation(type="whole", operator="between",
                       formula1="1", formula2="100")
ws.add_data_validation(whole)
whole.add("E2:E100")
```

### Native charts

```python
from openpyxl.chart import BarChart, LineChart, PieChart, Reference

chart = BarChart()
chart.title = "Revenue by Region"
chart.type = "col"
chart.y_axis.title = "Revenue"
chart.x_axis.title = "Region"

data = Reference(ws, min_col=2, min_row=1, max_row=3, max_col=2)  # include header row
cats = Reference(ws, min_col=1, min_row=2, max_row=3)             # category labels
chart.add_data(data, titles_from_data=True)
chart.set_categories(cats)
ws.add_chart(chart, "E2")           # anchor top-left at E2
```

`LineChart` and `PieChart` follow the same `add_data` / `set_categories` pattern.

### Named ranges (openpyxl 3.1+)

```python
from openpyxl.workbook.defined_name import DefinedName

# Workbook-scoped name pointing at an absolute reference
wb.defined_names.add(DefinedName("TaxRate", attr_text="Sales!$B$1"))

# Then reference it in a formula
ws["C2"] = "=B2*TaxRate"

# Sheet-scoped name
ws.defined_names.add(DefinedName("LocalTotal", attr_text="Sales!$B$4"))
```

## Formulas are not evaluated — this is the #1 gotcha

openpyxl **stores** formula strings but never computes them. Consequences:

- Right after writing `ws["B4"] = "=SUM(B2:B3)"`, reading `ws["B4"].value` returns the string `"=SUM(B2:B3)"`, not a number.
- To read the **cached result** of a formula (the value Excel last saved), open with `data_only=True`:

  ```python
  wb = load_workbook("report.xlsx", data_only=True)
  print(wb["Sales"]["B4"].value)   # 2180  — but None if the file was never opened/saved by Excel
  ```

  A file that openpyxl itself created has no cached results, so `data_only=True` yields `None` for formula cells until a real spreadsheet app opens and saves it.

- To force a recalculation so the cache is populated:

  1. Set `wb.calculation.fullCalcOnLoad = True` before saving so any app recalculates on open, **and/or**
  2. Recalc headlessly with LibreOffice, which opens, recomputes, and re-saves:

     ```bash
     libreoffice --headless --calc --convert-to xlsx \
       --outdir /path/out /path/report.xlsx
     ```

     Then reopen the output with `data_only=True` to read computed values.

- If you need results **in Python** without a spreadsheet app, compute them yourself (pandas/plain Python) rather than relying on formula strings.

## pandas for analysis and bulk I/O

```python
import pandas as pd

# Read one sheet (engine defaults to openpyxl for .xlsx)
df = pd.read_excel("data.xlsx", sheet_name="Sheet1")

# Read all sheets at once -> dict {sheet_name: DataFrame}
sheets = pd.read_excel("data.xlsx", sheet_name=None)

# Write a single DataFrame
df.to_excel("out.xlsx", sheet_name="Results", index=False)

# Write multiple DataFrames to multiple sheets
with pd.ExcelWriter("multi.xlsx", engine="openpyxl") as writer:
    summary.to_excel(writer, sheet_name="Summary", index=False)
    detail.to_excel(writer, sheet_name="Detail", index=False)

# Append/replace a sheet in an existing workbook
with pd.ExcelWriter("out.xlsx", engine="openpyxl",
                    mode="a", if_sheet_exists="replace") as writer:
    extra.to_excel(writer, sheet_name="Extra", index=False)
```

### Hand off from pandas to openpyxl for styling

Inside an `ExcelWriter` block, `writer.book` is the openpyxl `Workbook` and `writer.sheets[name]` is the `Worksheet`, so you can format after writing:

```python
with pd.ExcelWriter("styled.xlsx", engine="openpyxl") as writer:
    df.to_excel(writer, sheet_name="Report", index=False)
    ws = writer.sheets["Report"]
    ws.freeze_panes = "A2"
    for cell in ws[1]:
        cell.font = Font(bold=True)
    ws.column_dimensions["A"].width = 24
```

## Quality checklist

- [ ] Chose openpyxl vs pandas deliberately (cell control vs tabular I/O), and used the right engine.
- [ ] Did NOT assume openpyxl evaluates formulas; used `data_only=True` for cached results and/or LibreOffice recalc when computed values are required.
- [ ] Number formats applied where values are currency/percent/date/large-int, and percentages stored as fractions (0.12, not 12).
- [ ] Style objects assigned per cell (or via `NamedStyle`); colors are valid `RRGGBB`/`AARRGGBB` hex.
- [ ] Chart `Reference` ranges include the header row only where `titles_from_data=True`, and categories are set separately.
- [ ] Data validation added to the worksheet (`ws.add_data_validation`) before `dv.add(range)`; list values quoted.
- [ ] Named ranges use `wb.defined_names.add(DefinedName(...))` (3.1+ API) with absolute `Sheet!$A$1` references.
- [ ] File saved with `wb.save(...)` or the `ExcelWriter` context closed; reopened to verify values and formatting.
- [ ] For large files, considered `read_only`/`write_only` modes to bound memory.
- [ ] Output extension is `.xlsx` (or `.xlsm` for macros); not attempting legacy `.xls` with openpyxl.
