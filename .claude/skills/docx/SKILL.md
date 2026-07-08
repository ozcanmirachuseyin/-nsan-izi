---
name: docx
description: "Create, read, and edit Microsoft Word .docx files with python-docx and docxtpl: headings, paragraphs, runs, bold/italic/fonts, styles, tables, images (add_picture), page breaks, headers/footers, page numbers, table of contents (TOC field codes), find-and-replace across runs, extracting text, Jinja2 templates, and inspecting tracked changes and comments via oxml/XML."
---

# Working with Word (.docx) Documents

This skill covers programmatically creating, reading, and editing Microsoft Word `.docx` files in Python. The primary tool is **python-docx** (imported as `docx`) for building and manipulating documents run-by-run, plus **docxtpl** for filling Word templates with Jinja2 syntax. Reach for this skill whenever you must generate reports, fill templates, extract text, restyle content, build tables, insert images, add page numbers / a table of contents, do find-and-replace, or inspect tracked changes and comments. `.docx` is a zipped bundle of XML parts (Office Open XML); python-docx exposes the common cases with a friendly API and lets you drop to the raw XML (`docx.oxml`) for anything it doesn't wrap.

## When to use / When NOT to use

**Use when:**
- Generating `.docx` reports, letters, invoices, or contracts from data.
- Filling a designed Word template with variable data (use `docxtpl`).
- Extracting or searching text, tables, headers/footers from existing `.docx`.
- Editing formatting, inserting images/tables/page breaks, adding page numbers or a TOC field.
- Inspecting tracked changes (`w:ins`/`w:del`) or comments at the XML level.

**Do NOT use when:**
- The file is legacy binary `.doc` — python-docx cannot read it. Convert first with LibreOffice: `soffice --headless --convert-to docx file.doc`.
- You need pixel-perfect PDF output — generate the `.docx`, then convert (`libreoffice --headless --convert-to pdf out.docx` or the `docx2pdf` package).
- You only need plain text out — `docx2txt` (`pip install docx2txt`; `docx2txt.process("f.docx")`) is a one-liner that also grabs table text.
- You must *accept/reject* tracked changes reliably — that is complex XML surgery; prefer round-tripping through Word/LibreOffice.

## Setup

```bash
pip install python-docx docxtpl   # note: import name is "docx", not "python_docx"
```

```python
from docx import Document
from docx.shared import Pt, Inches, Cm, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH, WD_BREAK
from docx.enum.table import WD_TABLE_ALIGNMENT
```

## Workflow

### 1. Create a document, headings, paragraphs, and runs

```python
doc = Document()                       # new blank doc; Document("in.docx") opens existing
doc.add_heading("Quarterly Report", level=0)   # level 0 = title
doc.add_heading("Overview", level=1)

p = doc.add_paragraph("This paragraph has ")
run = p.add_run("bold + italic")       # a run is a span with uniform formatting
run.bold = True
run.italic = True
p.add_run(" and normal text.")

p2 = doc.add_paragraph("Centered, 14pt, colored.")
p2.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p2.runs[0]
r.font.size = Pt(14)
r.font.name = "Calibri"
r.font.color.rgb = RGBColor(0xC0, 0x00, 0x00)

doc.add_paragraph("First bullet", style="List Bullet")
doc.add_paragraph("First step", style="List Number")
doc.save("out.docx")
```

Key model: **Document → Paragraphs → Runs**. Formatting like bold/italic/font lives on the *run*, not the paragraph. Setting `run.bold = None` means "inherit from style"; `True`/`False` force it.

### 2. Styles

Apply a built-in or custom paragraph/character style by name; names must match those in the document's `styles.xml` ("Normal", "Heading 1", "Title", "Quote", "Intense Quote", "List Bullet", etc.).

```python
doc.add_paragraph("A quote.", style="Intense Quote")

# Define a reusable character/paragraph style
from docx.enum.style import WD_STYLE_TYPE
styles = doc.styles
mono = styles.add_style("Mono", WD_STYLE_TYPE.CHARACTER)
mono.font.name = "Consolas"
mono.font.size = Pt(10)
doc.add_paragraph().add_run("code()", style="Mono")

# Change document defaults
normal = styles["Normal"]
normal.font.name = "Georgia"
normal.font.size = Pt(11)
```

### 3. Tables

```python
data = [("Region", "Units"), ("North", "1,204"), ("South", "980")]
table = doc.add_table(rows=1, cols=2)
table.style = "Light Grid Accent 1"   # or "Table Grid" for simple borders
table.alignment = WD_TABLE_ALIGNMENT.CENTER

hdr = table.rows[0].cells
hdr[0].text, hdr[1].text = data[0]
for name, units in data[1:]:
    cells = table.add_row().cells
    cells[0].text = name
    cells[1].text = units

# Bold the header row (cell.paragraphs[0].runs)
for cell in table.rows[0].cells:
    for run in cell.paragraphs[0].runs:
        run.bold = True

# Merge cells and set column width
table.cell(0, 0).merge(table.cell(0, 1))
for row in table.rows:
    row.cells[0].width = Inches(2.5)
```

Each cell is a mini-container: `cell.text` for a quick set, or `cell.paragraphs` / `cell.add_paragraph()` for rich content.

### 4. Images

```python
doc.add_picture("chart.png", width=Inches(5))   # give width OR height to keep aspect ratio
# Center it (the picture sits in its own paragraph):
doc.paragraphs[-1].alignment = WD_ALIGN_PARAGRAPH.CENTER

# Inline in an existing paragraph:
run = doc.add_paragraph("See figure: ").add_run()
run.add_picture("icon.png", width=Cm(1))
```

### 5. Page breaks and section breaks

```python
doc.add_page_break()                        # simplest: a paragraph containing a page break
# Or a run-level break:
doc.paragraphs[-1].add_run().add_break(WD_BREAK.PAGE)

from docx.enum.section import WD_SECTION
doc.add_section(WD_SECTION.NEW_PAGE)        # new section (needed for differing headers, orientation)
```

### 6. Headers, footers, and page numbers

Headers/footers live on `section` objects. Page numbers are not exposed by python-docx — insert a `PAGE` **field code** at the XML level.

```python
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

def add_field(paragraph, field_code):
    """Insert a Word field (e.g. 'PAGE', 'NUMPAGES', 'DATE') into a paragraph."""
    run = paragraph.add_run()
    begin = OxmlElement("w:fldChar"); begin.set(qn("w:fldCharType"), "begin")
    instr = OxmlElement("w:instrText"); instr.set(qn("xml:space"), "preserve")
    instr.text = f" {field_code} "
    end = OxmlElement("w:fldChar"); end.set(qn("w:fldCharType"), "end")
    run._r.append(begin); run._r.append(instr); run._r.append(end)

section = doc.sections[0]
header_p = section.header.paragraphs[0]
header_p.text = "Confidential"
header_p.alignment = WD_ALIGN_PARAGRAPH.RIGHT

footer_p = section.footer.paragraphs[0]
footer_p.alignment = WD_ALIGN_PARAGRAPH.CENTER
footer_p.add_run("Page ")
add_field(footer_p, "PAGE")
footer_p.add_run(" of ")
add_field(footer_p, "NUMPAGES")
```

`section.different_first_page_header_footer = True` gives a distinct first-page header via `section.first_page_header`.

### 7. Table of contents (field-code approach + limitation)

python-docx has no TOC API. Insert a `TOC` field; it renders correctly but is **empty until a Word engine recomputes fields**. It populates from paragraphs styled `Heading 1..3`.

```python
def add_table_of_contents(doc):
    p = doc.add_paragraph()
    run = p.add_run()
    begin = OxmlElement("w:fldChar"); begin.set(qn("w:fldCharType"), "begin")
    instr = OxmlElement("w:instrText"); instr.set(qn("xml:space"), "preserve")
    instr.text = 'TOC \\o "1-3" \\h \\z \\u'        # heading levels 1-3, hyperlinks
    sep = OxmlElement("w:fldChar"); sep.set(qn("w:fldCharType"), "separate")
    placeholder = OxmlElement("w:t"); placeholder.text = "Update this field to build the TOC."
    end = OxmlElement("w:fldChar"); end.set(qn("w:fldCharType"), "end")
    for el in (begin, instr, sep, placeholder, end):
        run._r.append(el)

def force_field_update_on_open(doc):
    """Tell Word to recompute fields (incl. TOC/PAGE) when the file opens."""
    el = OxmlElement("w:updateFields"); el.set(qn("w:val"), "true")
    doc.settings.element.append(el)
```

**Limitation:** the TOC only fills once fields update — either the user opens in Word and presses `F9`/"Update Field", `force_field_update_on_open` triggers it on next open (Word may prompt), or you post-process headlessly: `libreoffice --headless --convert-to docx --calc out.docx` / re-save through LibreOffice to bake it in.

### 8. Find-and-replace across runs

The pitfall: a phrase is often split across multiple runs (e.g. `"Hello "` + `"World"`), so a naive `run.text.replace(...)` misses matches spanning run boundaries. Replace at the paragraph level; note this collapses per-run formatting within the matched paragraph.

```python
def replace_text(paragraph, search, replace):
    if search not in paragraph.text:
        return
    # Rebuild: keep first run's formatting, drop the rest.
    new_text = paragraph.text.replace(search, replace)
    for r in paragraph.runs[1:]:
        r.text = ""
    if paragraph.runs:
        paragraph.runs[0].text = new_text
    else:
        paragraph.add_run(new_text)

def replace_everywhere(doc, search, replace):
    for p in doc.paragraphs:
        replace_text(p, search, replace)
    for t in doc.tables:
        for row in t.rows:
            for cell in row.cells:
                for p in cell.paragraphs:
                    replace_text(p, search, replace)
    for section in doc.sections:                     # headers/footers too
        for hf in (section.header, section.footer):
            for p in hf.paragraphs:
                replace_text(p, search, replace)
```

To preserve mixed formatting inside a matched paragraph, use the maintained **`python-docx-replace`** package (`pip install python-docx-replace`; `docx_replace(doc, key=value)`), or better, use a **template with docxtpl** (step 10) so placeholders sit in their own runs by design.

### 9. Reading / extracting text from an existing document

```python
doc = Document("in.docx")

for p in doc.paragraphs:            # NOTE: excludes text inside tables, headers, footers, text boxes
    print(p.text)

for table in doc.tables:
    for row in table.rows:
        print([cell.text for cell in row.cells])

for section in doc.sections:
    print(section.header.paragraphs[0].text)
```

`doc.paragraphs` walks only the top-level body. For a truly complete dump including tables interleaved in order, iterate the body's child elements:

```python
from docx.table import Table
from docx.text.paragraph import Paragraph

def iter_block_items(parent):
    for child in parent.element.body.iterchildren():
        if child.tag == qn("w:p"):
            yield Paragraph(child, parent)
        elif child.tag == qn("w:tbl"):
            yield Table(child, parent)

for block in iter_block_items(doc):
    if isinstance(block, Paragraph):
        print(block.text)
    else:
        print("[table]", block.rows[0].cells[0].text)
```

For a fast, everything-included plain-text extraction (tables, text boxes), `docx2txt.process("in.docx")` is often simplest.

### 10. Templates with docxtpl

Design a `.docx` in Word with Jinja2 placeholders in the body/headers/footers, then render. This is the cleanest way to keep complex layout intact while injecting data.

Template content (typed directly into Word):
```
Dear {{ name }},
Your balance is {{ balance }}.
{% for item in items %}- {{ item.label }}: {{ item.qty }}
{% endfor %}
```

For repeating **table rows**, put the loop tag inside a cell using the row tag `{%tr for row in rows %}` … `{%tr endfor %}` (also `{%tc %}` for columns, `{%p %}` for paragraphs).

```python
from docxtpl import DocxTemplate, InlineImage
from docx.shared import Mm

tpl = DocxTemplate("template.docx")
context = {
    "name": "Ada",
    "balance": "$1,240.00",
    "items": [{"label": "Widget", "qty": 3}, {"label": "Gadget", "qty": 1}],
    "logo": InlineImage(tpl, "logo.png", width=Mm(30)),   # {{ logo }} in the template
}
tpl.render(context)
tpl.save("filled.docx")
```

Use `jinja_env` for custom filters, and always escape/validate user data. `docxtpl` builds on python-docx, so `tpl.docx` exposes the underlying `Document` for further edits after rendering.

### 11. Tracked changes and comments (XML-level)

python-docx has **no high-level API** for revisions or comments — they live in the raw OOXML. Inspect (don't naively strip) them.

Tracked changes are `w:ins` (insertions) and `w:del` (deletions) elements wrapping runs:

```python
doc = Document("reviewed.docx")
ns = qn  # helper for namespaced tags
insertions = doc.element.body.findall(".//" + qn("w:ins"))
deletions  = doc.element.body.findall(".//" + qn("w:del"))
for ins in insertions:
    author = ins.get(qn("w:author"))
    text = "".join(t.text or "" for t in ins.findall(".//" + qn("w:t")))
    print(f"INSERTED by {author}: {text!r}")
for d in deletions:
    # deleted text lives in <w:delText>, not <w:t>
    text = "".join(t.text or "" for t in d.findall(".//" + qn("w:delText")))
    print(f"DELETED by {d.get(qn('w:author'))}: {text!r}")
```

Comments live in a separate package part, `word/comments.xml`, referenced from the body by `w:commentRangeStart/End` and `w:commentReference`. Read them directly from the zip:

```python
import zipfile
from lxml import etree

W = "http://schemas.openxmlformats.org/wordprocessingml/2006/main"
NS = {"w": W}
with zipfile.ZipFile("reviewed.docx") as z:
    if "word/comments.xml" in z.namelist():          # absent when there are no comments
        tree = etree.fromstring(z.read("word/comments.xml"))
        for c in tree.findall("w:comment", NS):
            author = c.get(f"{{{W}}}author")
            text = "".join(c.itertext()).strip()
            print(f"COMMENT by {author}: {text}")
```

**Accepting/rejecting** revisions means unwrapping `w:ins` (keep children) and removing `w:del` subtrees — error-prone; if fidelity matters, round-trip through Word or LibreOffice (`soffice` macro / "Accept All") instead.

## Dropping to the XML for anything unsupported

When python-docx lacks an API (shading, exact borders, fields, floating shapes, custom spacing), build elements with `OxmlElement` + `qn` and append them, or read/patch parts via the `docx.oxml` tree (`doc.element`, `paragraph._p`, `run._r`, `cell._tc`). Example — cell background shading:

```python
def shade_cell(cell, hex_fill="D9E2F3"):
    tcPr = cell._tc.get_or_add_tcPr()
    shd = OxmlElement("w:shd")
    shd.set(qn("w:val"), "clear")
    shd.set(qn("w:fill"), hex_fill)
    tcPr.append(shd)
```

Learn the exact tag/attribute names by unzipping a Word-authored sample (`unzip -o sample.docx -d sample/`) and reading `word/document.xml` — Word's own output is the authoritative schema reference.

## Quality checklist

- [ ] Installed via `pip install python-docx` but imported as `import docx` / `from docx import Document`.
- [ ] Formatting (bold/italic/font/size/color) is set on **runs**, not paragraphs; sizes wrapped in `Pt()`, lengths in `Inches`/`Cm`, colors in `RGBColor`.
- [ ] Style names passed as strings exactly match styles present in the document (e.g. "Heading 1", "Table Grid", "List Bullet").
- [ ] Images given a single `width` or `height` so aspect ratio is preserved.
- [ ] Find-and-replace handles text split across runs and also covers tables and headers/footers; noted the per-run formatting caveat (or used docxtpl/`python-docx-replace`).
- [ ] TOC and PAGE fields inserted as field codes, with a documented note that they populate only after Word/LibreOffice updates fields (`force_field_update_on_open` or a headless re-save).
- [ ] Text extraction that must be complete iterates body children (tables interleaved) and/or headers/footers, not just `doc.paragraphs`.
- [ ] Templates render with `docxtpl`, table loops use `{%tr %}`, and images use `InlineImage`.
- [ ] Tracked changes read from `w:ins`/`w:del` (deleted text via `w:delText`); comments read from `word/comments.xml` with a guard for its absence.
- [ ] Legacy `.doc` converted to `.docx` before opening; final PDF (if any) produced via LibreOffice/`docx2pdf`.
- [ ] `doc.save("out.docx")` (or `tpl.save(...)`) called, and the file reopens cleanly in Word/LibreOffice without a repair prompt.
