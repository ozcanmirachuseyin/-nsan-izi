---
name: pptx
description: "Create, read, and edit PowerPoint .pptx presentations with python-pptx: build title/content decks, add textboxes, pictures, shapes, tables, native charts, speaker notes, colors and fonts; extract all text from a deck; merge or split decks. Use for any PowerPoint, slide, deck, or .pptx generation or parsing task."
---

# Building and Editing PowerPoint Decks with python-pptx

This skill covers programmatic creation, reading, and editing of PowerPoint `.pptx` files using the `python-pptx` library. Use it whenever you need to generate a deck from data, populate a branded template, extract text/notes from an existing presentation, add native (editable) charts and tables, or merge/split decks. It emphasizes the parts of the API people get wrong: layout and placeholder indices are **template-dependent**, text lives in a `text_frame → paragraphs → runs` hierarchy, and there is no built-in "copy slide."

## When to use / When NOT to use

**Use when:**
- Generating slides programmatically from data, JSON, or a report.
- Filling a corporate `.pptx` template's placeholders.
- Extracting all text, tables, or speaker notes from an existing deck.
- Adding native charts (bar/line/pie that stay editable in PowerPoint), tables, images, or shapes.
- Merging several decks into one, or pulling a subset of slides out.

**Do NOT use when:**
- You need pixel-perfect fidelity conversion from another format (use LibreOffice `soffice --headless` instead).
- You need to *render* slides to PNG/PDF (python-pptx does not render; shell out to LibreOffice: `soffice --headless --convert-to pdf deck.pptx`).
- You must preserve every effect while copying slides between files — relationship-linked parts (images, charts) break on raw XML copy; see the merge caveats below.

## Setup

```bash
pip install python-pptx   # imports as `pptx`; current versions need Python 3.8+
```

Core imports used throughout:

```python
from pptx import Presentation
from pptx.util import Inches, Pt, Emu          # EMU units: 914400 EMU = 1 inch
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN, MSO_ANCHOR
from pptx.enum.shapes import MSO_SHAPE
from pptx.chart.data import CategoryChartData
from pptx.enum.chart import XL_CHART_TYPE, XL_LEGEND_POSITION
```

## Workflow

### 1. Open or create a presentation

```python
prs = Presentation()                 # blank deck using the built-in default template
prs = Presentation("template.pptx")  # start from an existing/branded template
```

Starting from a template inherits its theme, fonts, colors, and slide layouts — always prefer this for branded output.

### 2. Discover layouts and placeholders BEFORE using indices

Layout order and placeholder `idx` values are defined by the template, not by python-pptx. The built-in default happens to be: `0` Title Slide, `1` Title and Content, `2` Section Header, `3` Two Content, `4` Comparison, `5` Title Only, `6` Blank, `7` Content w/ Caption, `8` Picture w/ Caption — **but a custom template can differ entirely.** Print them first:

```python
for i, layout in enumerate(prs.slide_layouts):
    print(i, layout.name)
    for ph in layout.placeholders:
        print("   idx", ph.placeholder_format.idx, ph.placeholder_format.type, "-", ph.name)
```

Accessing a placeholder `idx` that a layout doesn't have raises `KeyError`. Never assume title is `0` and body is `1` without checking.

### 3. Add a title + content slide

```python
slide = prs.slides.add_slide(prs.slide_layouts[1])   # Title and Content
slide.shapes.title.text = "Quarterly Results"        # convenience for the title placeholder

body = slide.placeholders[1]        # the content/body placeholder for this layout
tf = body.text_frame
tf.text = "First bullet"            # sets the first paragraph

p = tf.add_paragraph()
p.text = "Second bullet"
p.level = 1                         # indent level (0-4) drives the template's bullet style
```

Setting `shape.text = "..."` replaces all paragraphs with a single one. For mixed formatting within a line, build **runs**.

### 4. Fine-grained text formatting via runs

A `text_frame` holds `paragraphs`; each paragraph holds `runs`; **font styling lives on the run** (or on `paragraph.font` as a default).

```python
tf = slide.placeholders[1].text_frame
tf.clear()                          # keeps one empty paragraph
p = tf.paragraphs[0]
p.alignment = PP_ALIGN.LEFT

run = p.add_run()
run.text = "Revenue up "
run.font.size = Pt(18)
run.font.name = "Calibri"

hot = p.add_run()
hot.text = "42%"
hot.font.bold = True
hot.font.size = Pt(18)
hot.font.color.rgb = RGBColor(0xC0, 0x39, 0x2B)   # RGBColor takes 0-255 ints
```

`text_frame.word_wrap = True` and `text_frame.auto_size = None` help control overflow.

### 5. Free-floating textboxes, images, shapes

Position/size use length objects (`Inches`, `Pt`, `Emu`); a slide is 10 x 7.5 inches by default (16:9 templates are 13.333 x 7.5).

```python
# Textbox
box = slide.shapes.add_textbox(Inches(1), Inches(1), Inches(4), Inches(1))
box.text_frame.text = "Free-floating label"

# Picture — pass width OR height alone to preserve aspect ratio
slide.shapes.add_picture("logo.png", Inches(8), Inches(0.3), height=Inches(0.8))

# Auto shape with solid fill and outline
shp = slide.shapes.add_shape(MSO_SHAPE.ROUNDED_RECTANGLE,
                             Inches(1), Inches(3), Inches(3), Inches(1))
shp.fill.solid()
shp.fill.fore_color.rgb = RGBColor(0x1F, 0x77, 0xB4)
shp.line.color.rgb = RGBColor(0x0B, 0x3D, 0x66)
shp.line.width = Pt(1.5)
shp.text_frame.text = "KPI"
```

### 6. Tables

`add_table` returns a `GraphicFrame`; the table is on `.table`.

```python
rows, cols = 3, 2
gf = slide.shapes.add_table(rows, cols, Inches(1), Inches(1.5), Inches(6), Inches(2))
table = gf.table
table.cell(0, 0).text = "Metric"
table.cell(0, 1).text = "Value"
table.cell(1, 0).text = "Revenue"
table.cell(1, 1).text = "$4.2M"

cell = table.cell(0, 0)
cell.text_frame.paragraphs[0].runs[0].font.bold = True
table.columns[0].width = Inches(3)
table.rows[0].height = Inches(0.5)
# merge: table.cell(0, 0).merge(table.cell(0, 1))
```

### 7. Native (editable) charts

Charts stay editable in PowerPoint because the data is embedded.

```python
chart_data = CategoryChartData()
chart_data.categories = ["Q1", "Q2", "Q3", "Q4"]
chart_data.add_series("2024", (19.2, 21.4, 16.7, 24.1))
chart_data.add_series("2025", (22.0, 23.9, 20.1, 27.8))

gf = slide.shapes.add_chart(
    XL_CHART_TYPE.COLUMN_CLUSTERED,
    Inches(1), Inches(1.5), Inches(8), Inches(5),
    chart_data,
)
chart = gf.chart
chart.has_legend = True
chart.legend.position = XL_LEGEND_POSITION.BOTTOM
chart.legend.include_in_layout = False
plot = chart.plots[0]
plot.has_data_labels = True
plot.data_labels.number_format = '0.0'
```

Useful `XL_CHART_TYPE` values: `COLUMN_CLUSTERED`, `BAR_CLUSTERED`, `LINE`, `LINE_MARKERS`, `PIE`, `XY_SCATTER`, `AREA`. For pie charts use a single series. For scatter/bubble use `XyChartData`/`BubbleChartData` instead of `CategoryChartData`.

### 8. Speaker notes

```python
notes = slide.notes_slide.notes_text_frame      # creates the notes slide on first access
notes.text = "Emphasize the 42% YoY jump; pause for questions."
```

### 9. Save

```python
prs.save("out.pptx")
```

### 10. Read / extract text from an existing deck

Walk shapes recursively (grouped shapes nest), and handle tables, charts, and notes separately from plain text frames.

```python
def iter_shapes(shapes):
    for shape in shapes:
        yield shape
        if shape.shape_type == 6:          # MSO_SHAPE_TYPE.GROUP
            yield from iter_shapes(shape.shapes)

def extract_text(path):
    prs = Presentation(path)
    for i, slide in enumerate(prs.slides, start=1):
        print(f"--- Slide {i} ---")
        for shape in iter_shapes(slide.shapes):
            if shape.has_text_frame:
                for para in shape.text_frame.paragraphs:
                    line = "".join(run.text for run in para.runs)
                    if line.strip():
                        print(line)
            if shape.has_table:
                for row in shape.table.rows:
                    print(" | ".join(c.text for c in row.cells))
        if slide.has_notes_slide:
            note = slide.notes_slide.notes_text_frame.text
            if note.strip():
                print("[notes]", note)
```

Note `shape.has_text_frame`, `shape.has_table`, and `shape.has_chart` guard access — reading `.text_frame` on a picture raises.

### 11. Merge or split decks (copy slides) — with caveats

python-pptx has **no supported slide-copy API.** The common deep-copy-of-XML recipe works for text/shapes but **breaks relationship-linked parts** (images, embedded charts, hyperlinks) because their `r:embed`/`r:id` references point at relationships that don't exist in the destination file. Best-effort copy:

```python
import copy

def copy_slide(src_slide, dest_prs, blank_layout_idx=6):
    dest = dest_prs.slides.add_slide(dest_prs.slide_layouts[blank_layout_idx])
    for ph in list(dest.shapes):                       # strip layout placeholders
        ph._element.getparent().remove(ph._element)
    for shape in src_slide.shapes:
        dest.shapes._spTree.append(copy.deepcopy(shape._element))
    return dest
```

For **reliable** merges, prefer one of:
- Rebuild slides in the destination by re-reading content and re-adding pictures with `add_picture`, tables, and charts (no broken relationships).
- Use a maintained helper that copies related parts too, e.g. the `python-pptx-templater`/`pptx-merge` style utilities, or clone-and-delete: open a **copy** of the source file and delete the unwanted slides (this preserves all relationships). Delete a slide by index:

```python
xml_slides = prs.slides._sldIdLst
slides = list(xml_slides)
xml_slides.remove(slides[index])     # removes the reference; keeps parts orphaned but valid
```

Splitting is the clone-and-delete pattern: copy the file N times, in each keep only the desired slide range.

## Template-driven layout warnings

- **Layout indices are not portable.** `slide_layouts[1]` is "Title and Content" only in the default template; always enumerate (step 2) for custom templates.
- **Placeholder idx varies.** Title is commonly `idx 0`, body `idx 1`, but "Two Content" and "Comparison" layouts add `idx 3/4`. Match by `placeholder_format.type` (e.g. `PP_PLACEHOLDER.TITLE`, `.BODY`, `.PICTURE`) when writing template-agnostic code.
- **Once you set a placeholder's text, it stays a placeholder** (inherits template formatting). Deleting it and adding a textbox loses that inheritance.
- **Fonts/colors may come from the theme.** Setting `font.color.rgb` overrides the theme; to *use* a theme color set `font.color.theme_color = MSO_THEME_COLOR.ACCENT_1`.
- **Slide size** lives on `prs.slide_width` / `prs.slide_height`; set both when creating 16:9 vs 4:3 from scratch.

## Quality checklist

- [ ] Enumerated `slide_layouts` and each layout's placeholders instead of hard-coding indices for a non-default template.
- [ ] Guarded every `.text_frame` / `.table` / `.chart` access with the matching `has_*` check when reading.
- [ ] Used runs (not just `shape.text`) wherever a line needs mixed bold/size/color.
- [ ] All positions/sizes use `Inches`/`Pt`/`Emu`, not bare numbers.
- [ ] `RGBColor` given 0-255 integers (hex like `0xC0` is fine); charts use `CategoryChartData` (or `XyChartData` for scatter).
- [ ] Images added with a single dimension (or none) when aspect ratio must be preserved.
- [ ] Speaker notes written via `slide.notes_slide.notes_text_frame`.
- [ ] For merges/splits: verified images and charts survived, or rebuilt/clone-and-deleted instead of raw XML deep-copy.
- [ ] Called `prs.save(...)` and confirmed the file opens (optionally validate by re-opening with `Presentation(path)` and counting `len(prs.slides.__iter__.__self__._sldIdLst)` or iterating slides).
- [ ] If a render/PDF was requested, shelled out to LibreOffice since python-pptx cannot render.
