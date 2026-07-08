---
name: pdf
description: "Extract, create, and manipulate PDFs in Python — read/merge/split/rotate/encrypt and edit metadata with pypdf, extract text and tables with pdfplumber, build PDFs from scratch with reportlab (canvas + platypus), fill AcroForm fields, convert HTML to PDF via weasyprint or playwright, and OCR scanned PDFs with ocrmypdf/pytesseract."
---

# PDF Extraction, Creation & Manipulation

This skill covers the common PDF tasks in Python: pulling text and tables out of existing PDFs, editing them (merge, split, rotate, encrypt, metadata, form fields), and generating new PDFs from data or HTML. The single most important move is **picking the right library for the task** — most failures come from using a page-layout tool to extract text or a merge tool to build a document. Use this skill whenever the request involves reading, transforming, or producing `.pdf` files programmatically.

## When to use / When NOT to use

**Use when the task is:**
- Extract text, tables, or word/character coordinates from a PDF.
- Merge, split, reorder, rotate, crop, watermark, encrypt/decrypt, or read/write metadata.
- Fill in an interactive (AcroForm) PDF form.
- Generate a report, invoice, or letter as a PDF from data.
- Convert an HTML page or template into a PDF.
- OCR a scanned/image-only PDF into searchable text.

**Do NOT use / reach for something else when:**
- You only need to *display* a PDF — that's a viewer concern, not this skill.
- The source is a Word/Excel/PPT file — convert with LibreOffice (`soffice --headless --convert-to pdf`) or `docx2pdf` first, then apply this skill.
- You need pixel-perfect visual diffing or rendering to images — use `pdf2image`/`pymupdf` rendering instead.
- The data is a scanned image with no text layer — text extraction returns empty; jump to the **Scanned PDFs & OCR** section first.

## Choosing the right tool

| Task | Use |
|------|-----|
| Merge / split / rotate / encrypt / metadata / crop | **pypdf** (`PdfReader`, `PdfWriter`) |
| Quick, rough text extraction | **pypdf** `page.extract_text()` |
| Accurate text, **tables**, word/char positions | **pdfplumber** |
| Fill AcroForm form fields | **pypdf** `update_page_form_field_values` |
| Build a PDF from data (report/invoice) | **reportlab** (canvas for absolute layout, platypus for flowing docs) |
| Convert HTML/CSS → PDF (static, no JS) | **weasyprint** |
| Convert HTML → PDF that needs JS / web fonts / a real browser | **playwright** (`page.pdf`) |
| Scanned/image PDF → searchable text | **ocrmypdf** (adds text layer), or **pytesseract** + `pdf2image` |

Install what you need:

```bash
pip install pypdf pdfplumber reportlab weasyprint pandas
# HTML-via-browser route:
pip install playwright && playwright install chromium
# OCR route (also needs system packages, see that section):
pip install ocrmypdf pytesseract pdf2image
```

## Workflow

1. **Classify the task** using the table above. Extraction, editing, creation, and conversion each have a different primary library — don't mix them up.
2. **Inspect the input first** (for any task reading an existing PDF): open it, print `len(reader.pages)`, and try `extract_text()` on page 0. If it comes back empty or whitespace-only, the PDF is scanned → go to OCR before anything else.
3. **For extraction:** prefer pdfplumber for anything structured (tables, columns, positions); fall back to pypdf's `extract_text()` only for quick-and-dirty text.
4. **For editing:** load with `PdfReader` / clone into `PdfWriter`, transform pages, write out. Never mutate in place — always write a new file.
5. **For creation:** choose canvas (fixed coordinates, labels, badges) vs. platypus (flowing paragraphs, tables, auto page breaks). Build a `story` list for platypus.
6. **For HTML→PDF:** use weasyprint for static HTML/CSS; use playwright only when JavaScript must run or you need Chromium's exact rendering.
7. **Verify the output** — reopen the produced PDF, check page count and that text/fields are present (see Quality checklist). Never declare done on a file you haven't reopened.

## Reading & editing with pypdf

`pypdf` (the maintained successor to PyPDF2 — import `pypdf`, not `PyPDF2`) handles structural edits. Note pypdf rotation is clockwise and coordinates are in points (72 pt = 1 inch).

```python
from pypdf import PdfReader, PdfWriter

# --- Inspect ---
reader = PdfReader("input.pdf")
print(len(reader.pages))
print(reader.metadata.title, reader.metadata.author)
print(reader.pages[0].extract_text())

# --- Merge several files (PdfWriter replaces the old PdfMerger) ---
writer = PdfWriter()
for path in ["a.pdf", "b.pdf", "c.pdf"]:
    writer.append(path)               # append(path, pages=(0, 5)) for a range
writer.write("merged.pdf")
writer.close()

# --- Split into one file per page ---
reader = PdfReader("input.pdf")
for i, page in enumerate(reader.pages):
    out = PdfWriter()
    out.add_page(page)
    with open(f"page_{i + 1}.pdf", "wb") as f:
        out.write(f)

# --- Rotate page 1 by 90° clockwise ---
writer = PdfWriter(clone_from="input.pdf")
writer.pages[0].rotate(90)
writer.write("rotated.pdf")

# --- Encrypt with AES-256 ---
writer = PdfWriter(clone_from="input.pdf")
writer.encrypt("user-password", algorithm="AES-256")
writer.write("encrypted.pdf")

# --- Decrypt ---
reader = PdfReader("encrypted.pdf")
if reader.is_encrypted:
    reader.decrypt("user-password")

# --- Edit metadata (keys use the PDF /Name convention) ---
writer = PdfWriter(clone_from="input.pdf")
writer.add_metadata({"/Title": "Q3 Report", "/Author": "Finance"})
writer.write("tagged.pdf")
```

## Accurate text & table extraction with pdfplumber

`pdfplumber` is the go-to for **tables** and for anything where layout/position matters — it exposes every word, character, line, and rectangle with coordinates. Always use it as a context manager.

```python
import pdfplumber
import pandas as pd

with pdfplumber.open("report.pdf") as pdf:
    page = pdf.pages[0]

    # Layout-aware text (layout=True preserves column spacing)
    text = page.extract_text(layout=True)

    # Tables: extract_tables() -> list of tables; each table is a list of rows
    for table in page.extract_tables():
        for row in table:
            print(row)

    # Single best table straight into a DataFrame
    table = page.extract_table()
    if table:
        df = pd.DataFrame(table[1:], columns=table[0])

    # Word boxes with coordinates (dicts: text, x0, x1, top, bottom)
    words = page.extract_words()

    # Restrict to a region (x0, top, x1, bottom), e.g. a header band
    header = page.crop((0, 0, page.width, 80)).extract_text()
```

When ruled lines are missing or the grid is detected wrong, pass table settings — switch strategies to infer columns/rows from text alignment:

```python
settings = {"vertical_strategy": "text", "horizontal_strategy": "text"}
tables = page.extract_tables(table_settings=settings)
```

`"lines"` (default) uses drawn rules; `"text"` groups by word alignment; `"explicit"` lets you pass exact `explicit_vertical_lines` x-coordinates for stubborn layouts.

## Filling AcroForm fields with pypdf

First discover the field names and types, then write values. Text fields take strings; checkboxes/radios take the *on-state name* (often `/Yes`, but read `get_fields()` to confirm).

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("form.pdf")
print(reader.get_fields().keys())          # discover exact field names
# Inspect a checkbox's valid states:
print(reader.get_fields()["subscribe"].get("/_States_"))

writer = PdfWriter(clone_from=reader)
for page in writer.pages:
    writer.update_page_form_field_values(
        page,
        {"first_name": "Ada", "last_name": "Lovelace", "subscribe": "/Yes"},
        auto_regenerate=False,   # sets NeedAppearances so viewers render values
    )
writer.write("filled.pdf")
```

If a filled value doesn't show in some viewers, it's the appearance-stream issue: `auto_regenerate=False` sets the `/NeedAppearances` flag so the viewer regenerates them. To flatten (bake values in, remove interactivity), the simplest robust route is to print-to-PDF the filled file via a browser, or render+re-import; pypdf alone does not fully flatten.

## Creating PDFs with reportlab

**canvas** — absolute positioning; origin is bottom-left, units are points. Best for labels, badges, or precise placement.

```python
from reportlab.pdfgen import canvas
from reportlab.lib.pagesizes import A4
from reportlab.lib.units import cm

c = canvas.Canvas("invoice.pdf", pagesize=A4)
width, height = A4
c.setFont("Helvetica-Bold", 18)
c.drawString(2 * cm, height - 3 * cm, "Invoice #1042")     # y measured from bottom
c.setFont("Helvetica", 11)
c.drawRightString(width - 2 * cm, height - 3 * cm, "2026-07-08")
c.showPage()      # finish this page
c.save()
```

**platypus** (`SimpleDocTemplate`) — flowing layout with automatic page breaks; best for reports and invoices with paragraphs and tables.

```python
from reportlab.lib.pagesizes import letter
from reportlab.lib.styles import getSampleStyleSheet
from reportlab.lib import colors
from reportlab.platypus import (
    SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle, Image,
)

styles = getSampleStyleSheet()
doc = SimpleDocTemplate("report.pdf", pagesize=letter,
                        title="Quarterly Report")
story = [
    Paragraph("Quarterly Report", styles["Title"]),
    Spacer(1, 12),
    Paragraph("Revenue grew 12% quarter over quarter.", styles["BodyText"]),
    Spacer(1, 12),
]

data = [["Item", "Qty", "Price"],
        ["Widget", "4", "$40"],
        ["Gadget", "2", "$30"]]
table = Table(data, hAlign="LEFT")
table.setStyle(TableStyle([
    ("BACKGROUND", (0, 0), (-1, 0), colors.HexColor("#22384f")),
    ("TEXTCOLOR",  (0, 0), (-1, 0), colors.white),
    ("FONTNAME",   (0, 0), (-1, 0), "Helvetica-Bold"),
    ("ALIGN",      (1, 0), (-1, -1), "RIGHT"),
    ("GRID",       (0, 0), (-1, -1), 0.5, colors.grey),
    ("ROWBACKGROUNDS", (0, 1), (-1, -1), [colors.white, colors.HexColor("#f2f4f7")]),
]))
story.append(table)
# story.append(Image("logo.png", width=120, height=40))
doc.build(story)   # long content flows onto new pages automatically
```

`TableStyle` cell ranges are `(col, row)` with `-1` meaning last. Use `Paragraph` inside table cells when you need wrapping text.

## HTML to PDF

**weasyprint** — pure-Python, no browser; excellent CSS support including `@page`. Ideal for templated reports. It does **not** run JavaScript.

```python
from weasyprint import HTML, CSS

HTML(string="<h1>Report</h1><p>Body copy.</p>").write_pdf(
    "out.pdf",
    stylesheets=[CSS(string="@page { size: A4; margin: 2cm } h1 { color: #22384f }")],
)
HTML(filename="page.html").write_pdf("from_file.pdf")   # relative asset paths resolve
HTML("https://example.com").write_pdf("from_url.pdf")
```

**playwright** — drives real Chromium; use when the page needs JavaScript, web fonts, or must match browser rendering exactly. `page.pdf()` works only in headless Chromium.

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://example.com", wait_until="networkidle")
    # or: page.set_content(html_string, wait_until="networkidle")
    page.pdf(path="out.pdf", format="A4", print_background=True,
             margin={"top": "1cm", "bottom": "1cm"})
    browser.close()
```

## Scanned PDFs & OCR

Text extraction returns empty on image-only (scanned) PDFs. Detect it, then add a real text layer.

```python
from pypdf import PdfReader
reader = PdfReader("scan.pdf")
needs_ocr = not (reader.pages[0].extract_text() or "").strip()
```

**Preferred: ocrmypdf** — adds an invisible, searchable text layer while keeping the original image, so downstream pdfplumber/pypdf extraction just works. Requires system Tesseract and Ghostscript.

```bash
# Debian/Ubuntu: apt install tesseract-ocr ghostscript
ocrmypdf --language eng --deskew scanned.pdf searchable.pdf
```

**Alternative: pytesseract + pdf2image** — when you only want the raw text, not a new PDF. Requires system `tesseract-ocr` and `poppler-utils`.

```python
from pdf2image import convert_from_path   # needs poppler
import pytesseract                        # needs tesseract-ocr binary

pages = convert_from_path("scan.pdf", dpi=300)   # 300 dpi improves accuracy
text = "\n\n".join(pytesseract.image_to_string(img, lang="eng") for img in pages)
```

Add languages with `--language eng+deu` (ocrmypdf) / `lang="eng+deu"` (pytesseract) after installing the matching `tesseract-ocr-<lang>` data packages.

## Quality checklist

- Correct library for the task per the selection table — not a merge tool doing extraction, or vice versa.
- Imported `pypdf` (not the abandoned `PyPDF2`); used `PdfWriter` rather than the deprecated `PdfMerger`.
- Reopened the produced file and verified page count, and that expected text/tables/form values are actually present.
- For scanned input: confirmed text is empty *before* OCR, and confirmed it's extractable *after*.
- reportlab: remembered origin is bottom-left; called `showPage()`/`save()` (canvas) or `doc.build()` (platypus); table `(col, row)` ranges are correct.
- Form filling: field names taken from `get_fields()`, checkbox on-state values verified, `NeedAppearances` handled so values render.
- HTML→PDF: used weasyprint for static content, playwright only when JS is required; `print_background=True` set if CSS backgrounds must appear.
- pdfplumber opened as a context manager (`with ... as pdf`); table settings tuned if the auto-detected grid was wrong.
- No in-place mutation of the source PDF — always wrote a new output file.
- Noted required system dependencies (Tesseract, Ghostscript, poppler, `playwright install chromium`) whenever the code relies on them.
