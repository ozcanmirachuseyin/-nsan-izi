---
name: canvas-design
description: "Create original, beautiful static visual designs — posters, one-pagers, social cards, book/album covers, flyers — grounded in real design theory (grid, hierarchy, modular type scale, color 60-30-10, contrast), authored as self-contained HTML/CSS or SVG and rendered to high-DPI PNG/PDF with headless Chromium via Playwright (page.screenshot / page.pdf). Use for poster, cover, social card, one-pager, flyer, print-ready design export."
---

# Canvas Design

Produce polished, original static visual designs — posters, one-pagers, social cards, book/album covers, flyers, event graphics — by authoring the artwork as self-contained HTML/CSS (or SVG) and rendering it to high-resolution PNG and print-ready PDF with headless Chromium via Playwright. This skill pairs a disciplined design process (concept → grid → hierarchy → type → color → refine) with a reliable production pipeline. Use it whenever the deliverable is a fixed-canvas visual meant to be looked at, printed, or posted — not an interactive UI, not a data chart, and not a copy of an existing artist's work.

## When to use / When NOT to use

**Use when the user asks for:**
- A poster, flyer, event graphic, or announcement
- A social card (Open Graph 1200x630, Instagram 1080x1080 / 1080x1350, story 1080x1920)
- A book cover, album cover, zine, or magazine-style one-pager
- A résumé, certificate, menu, or print-ready PDF at a specific paper size
- Any "make it look good and export a PNG/PDF" fixed-canvas request

**Do NOT use when:**
- The task is an interactive web page or app UI — build that directly, not as a flat export.
- The core deliverable is a data visualization (chart/graph/dashboard) — use the `dataviz` skill.
- The user wants to reproduce, trace, or closely imitate a specific living artist's or brand's copyrighted style/artwork. Decline that and offer an original piece "inspired by" a *movement* or *era* (Bauhaus, Swiss/International Typographic Style, Art Deco, brutalism) instead of a person.

## Design principles (apply these, don't just read them)

**Layout & grid**
- Choose a canvas and set generous margins first (a "safe area"). A margin of 6–10% of the short edge is a safe default; print needs bleed (3mm) plus a safe margin.
- Lay content on a column grid (a 12-col grid subdivides cleanly into 2/3/4/6). Align every element to grid lines — nothing floats arbitrarily.
- Use the **rule of thirds** or golden ratio to place focal points off-center; dead-center is static and often weaker.
- **Whitespace is a design element**, not wasted space. When unsure, add more space and remove elements. Group related items (proximity) and separate unrelated ones.
- Maintain **consistent alignment** — pick left or a strong axis and commit. Ragged, mixed alignment reads as amateur.

**Visual hierarchy**
- Establish 3 levels: primary (the one thing seen first), secondary, tertiary. Drive hierarchy with size, weight, color, and space — in that priority order.
- A useful ratio: the headline should be dramatically larger than body (often 4–10x on a poster). Timid contrast in scale is the most common failure.

**Typography**
- Build a **modular type scale** from one base size and one ratio. Common ratios: 1.200 (minor third), 1.250 (major third), 1.333 (perfect fourth), 1.414 (√2), 1.618 (golden). Each step = previous × ratio.
- Pair at most two families: e.g. an expressive display face for the headline + a neutral, highly legible face for body (or one strong family used across weights). Contrast the two (serif+sans, or heavy+light), don't pick two similar faces.
- Body copy `line-height` ≈ 1.4–1.6; display/headlines tighter (1.0–1.15). Set `letter-spacing` slightly negative on large display type, slightly positive on small caps.
- Measure (line length) for body text: aim 45–75 characters.

**Color**
- Use the **60-30-10 rule**: 60% dominant/background, 30% secondary, 10% accent. The 10% accent is where you place the call-to-action or focal punch.
- Build harmonies deliberately: monochromatic (one hue, varied lightness), analogous (adjacent hues), complementary (opposite), or triadic. Pick a strategy, don't sample randomly.
- **Contrast is non-negotiable for legibility.** Text over background should meet WCAG AA: ~4.5:1 for body, ~3:1 for large text. Verify, don't eyeball.
- Prefer perceptually even color work in OKLCH/HSL over raw hex guessing; nudge lightness/chroma to build tints and shades of one seed hue.

## Workflow

1. **Clarify the brief.** Confirm: purpose/message, canvas size + orientation, output format (PNG, PDF, or both), any fixed text/logos, and mood (e.g. "calm editorial", "loud brutalist", "warm retro"). If the user names a real artist/brand to copy, redirect to an original take on a movement.
2. **Pick the canvas and units.** Decide pixel dimensions for screen (e.g. 1080x1350) or physical size for print (e.g. A4 = 210x297mm, US Letter = 8.5x11in). Set a render scale (2x–3x DPI) up front.
3. **Concept + grid.** State the single organizing idea in one sentence. Sketch the grid in CSS: margins, columns, baseline. Decide the focal point using rule-of-thirds/golden placement.
4. **Hierarchy pass.** Rank the text/elements into primary/secondary/tertiary before styling anything. Assign each a slot on the grid.
5. **Type system.** Choose the scale ratio and base size; generate the scale as CSS custom properties. Choose 1–2 font families and load them reliably (see Fonts note below).
6. **Color system.** Choose a harmony and define a small palette as CSS variables (`--bg`, `--fg`, `--accent`, plus 1–2 supports). Apply 60-30-10. Check contrast.
7. **Compose in HTML/CSS (or SVG).** Build one self-contained file sized exactly to the canvas. Keep everything inline/embedded so the render is deterministic and offline-safe.
8. **Render** to PNG and/or PDF with the Playwright script below, at the chosen DPI.
9. **Refine loop.** Open the output, critique against the checklist (alignment, hierarchy, spacing rhythm, contrast, focal clarity), adjust the HTML, re-render. Expect 2–4 iterations.

## Fonts (make rendering deterministic)

Headless Chromium only has the fonts installed on the machine. Do not rely on remote Google Fonts being fetched at render time. Two reliable options:

- Install real font files, e.g. on Debian/Ubuntu: `sudo apt-get install -y fonts-inter fonts-dejavu fonts-liberation2 fontconfig` then reference the family by name.
- Or embed a font directly with an inline `@font-face` using a base64 data URI so the file is fully self-contained:

```css
@font-face {
  font-family: "Display";
  src: url("data:font/woff2;base64,<BASE64_WOFF2_HERE>") format("woff2");
  font-weight: 700;
  font-display: block;
}
```

Always give explicit fallbacks: `font-family: "Display", "Inter", system-ui, sans-serif;`.

## Production example (HTML + Playwright, Python)

A minimal poster (`poster.html`) — Swiss-style, single accent, strong hierarchy on a grid:

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8">
<style>
  :root{
    --ratio:1.333; --base:22px;
    --s0:var(--base);
    --s1:calc(var(--base)*var(--ratio));
    --s2:calc(var(--s1)*var(--ratio));
    --s4:calc(var(--s2)*var(--ratio)*var(--ratio));
    --bg:#0e1b2a; --fg:#f4f1ea; --muted:#8ea1b6; --accent:#ff5436;
  }
  *{margin:0;box-sizing:border-box}
  html,body{width:1080px;height:1350px}          /* exact canvas */
  body{
    background:var(--bg); color:var(--fg);
    font-family:"Inter","Helvetica Neue",Arial,sans-serif;
    padding:96px;                                 /* ~9% margin */
    display:grid; grid-template-rows:auto 1fr auto; gap:48px;
    -webkit-font-smoothing:antialiased;
  }
  .kicker{font-size:var(--s0); letter-spacing:.28em; text-transform:uppercase; color:var(--accent)}
  .title{font-size:var(--s4); font-weight:800; line-height:.98; letter-spacing:-.02em; max-width:14ch}
  .title em{font-style:normal; color:var(--accent)}
  .meta{align-self:end; display:flex; justify-content:space-between; align-items:end; border-top:2px solid var(--muted); padding-top:24px}
  .meta .big{font-size:var(--s2); font-weight:700}
  .meta .sub{font-size:var(--s0); color:var(--muted); max-width:26ch; line-height:1.5}
</style></head>
<body>
  <div class="kicker">International Type Festival</div>
  <h1 class="title">Form Follows <em>Function</em></h1>
  <div class="meta">
    <div class="big">14–16 NOV<br>Hall&nbsp;C</div>
    <div class="sub">A three-day program on grids, hierarchy, and the discipline of restraint.</div>
  </div>
</body></html>
```

Render script (`render.py`) — one context per DPI, both PNG and PDF:

```python
from pathlib import Path
from playwright.sync_api import sync_playwright

HTML = Path("poster.html").resolve().as_uri()   # file:// URL

with sync_playwright() as p:
    browser = p.chromium.launch()               # PDF requires headless Chromium

    # --- PNG at 2x DPI, exact canvas size ---
    ctx = browser.new_context(
        viewport={"width": 1080, "height": 1350},
        device_scale_factor=2,                  # 2x = crisp; use 3 for print-from-screen
    )
    page = ctx.new_page()
    page.goto(HTML, wait_until="networkidle")
    page.evaluate("document.fonts.ready")       # ensure fonts loaded before capture
    page.screenshot(path="poster.png")          # element/full-page options below
    ctx.close()

    # --- Print-ready PDF (vector text, exact paper size) ---
    page2 = browser.new_page()
    page2.goto(HTML, wait_until="networkidle")
    page2.emulate_media(media="screen")         # apply screen CSS, not print defaults
    page2.pdf(
        path="poster.pdf",
        width="1080px", height="1350px",        # or format="A4"
        print_background=True,
        margin={"top": "0", "right": "0", "bottom": "0", "left": "0"},
    )
    browser.close()
print("wrote poster.png and poster.pdf")
```

Setup: `pip install playwright && playwright install chromium`.

**Useful variants**
- Capture only one element: `page.locator(".card").screenshot(path="card.png")`.
- Full scrolling canvas taller than the viewport: `page.screenshot(path=..., full_page=True)`.
- Transparent PNG: set `body{background:transparent}` and `page.screenshot(path=..., omit_background=True)`.
- Print at true physical size: size the body in `mm`/`in`, use `page.pdf(format="A4", print_background=True)`; add `@page{size:A4;margin:0}` and a 3mm bleed if a printer requires it.
- Higher-res PNG for large-format print: bump `device_scale_factor` to 3–4 (watch memory).

**Node equivalent** (if the project is JS): `const { chromium } = require('playwright')`, then `await page.pdf(...)` / `await page.screenshot(...)` with the same options.

## SVG alternative

For crisp geometric/logo-style work, author an `.svg` (vector shapes, `<text>`, gradients) and render it the same way: load the SVG file in Playwright and `screenshot`/`pdf`. Convert text to paths only if the target machine lacks the font. SVG is ideal when you need infinite scalability and precise vector control; HTML/CSS is better for text-heavy editorial layouts and flexbox/grid composition.

## Common failure modes to avoid

- Weak scale contrast (headline barely bigger than body) — push the ratio harder.
- Everything centered and evenly spaced — commit to an alignment axis and asymmetry.
- Too many fonts/colors — cap at 2 families, ~4 colors.
- Text touching edges — respect the margin/safe area on all sides.
- Blurry export — you forgot `device_scale_factor`; PNG at 1x looks soft.
- Missing glyphs / fallback fonts appearing — the font wasn't installed/embedded; use `document.fonts.ready` and verify the family renders.
- Copying a real artist — always produce original work informed by movements, not individuals.

## Quality checklist

- [ ] Canvas is the exact requested size; margins/safe area respected on all four sides (bleed added if print).
- [ ] Every element aligns to the grid; focal point placed intentionally (thirds/golden), not dead-center by accident.
- [ ] Clear 3-level hierarchy — the primary element is unmistakably first, with bold size contrast.
- [ ] Type uses one modular scale and ≤2 families; line-height and measure are comfortable; display type has tightened tracking.
- [ ] Palette follows 60-30-10 with a single decisive accent; ≤4 colors.
- [ ] Text/background contrast meets WCAG AA (~4.5:1 body, ~3:1 large) — verified, not guessed.
- [ ] Fonts load deterministically (installed or embedded); no fallback/tofu glyphs in the output.
- [ ] PNG rendered at ≥2x DPI (crisp); PDF at correct physical size with `print_background=True` and vector text.
- [ ] Design is original — inspired by movements/eras, not a copy of any specific artist or brand.
- [ ] Opened the exported file and did at least one refine pass against this list.
