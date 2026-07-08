---
name: dataviz
description: "Create clear, accurate, accessible data visualizations in any medium — matplotlib, plotly, D3, Recharts, SVG, HTML. Use when building any chart, graph, plot, dashboard, or KPI/stat tile. Covers choosing the right chart for the question (comparison/trend/distribution/part-to-whole/relationship), colorblind-safe categorical/sequential/diverging palettes, WCAG contrast, direct labeling, chart-junk removal, honest zero-baseline axes, and consistent light/dark styling."
---

# Data Visualization

Produce charts that are **correct first, clear second, and decorative never**. This skill is the checklist and toolkit for turning a dataset plus a question into a visualization that reads honestly, works for colorblind and low-vision viewers, and looks like one coherent system in both light and dark mode. It is medium-agnostic: the same decisions apply whether you emit matplotlib/plotly Python, a D3/Recharts component, hand-written SVG, or an HTML dashboard. Read it *before* you write the first line of chart code or pick a single color — the expensive mistakes (wrong chart form, misleading axis, color-only encoding) are the ones made in the first 30 seconds.

## When to use / When NOT to use

**Use when you are about to:**
- Draw any chart, graph, plot, sparkline, heatmap, or map.
- Build a dashboard, KPI row, stat tile, meter, or analytics panel.
- Choose colors "by series," or design a sequential/diverging scale.
- Design axes, legends, tooltips, or annotations for data.
- Review or critique an existing chart for accuracy or accessibility.

**Do NOT reach for a chart when:**
- A **single number** answers the question — show the number big, with its label and delta, not a one-bar chart.
- The audience needs **exact values to compare** across many rows — a well-formatted **table** beats a chart. (Add inline bars/sparklines to the table if trend matters.)
- You have **2–3 data points** — a sentence is often clearer than a plot.
- The "chart" would be a pie with **more than ~5 slices**, a **3D** anything, or a **dual y-axis** — see mistakes below; pick a different form instead.

## Workflow

### 1. State the question, then pick the chart *form*

Match the analytical task to the form. Position along a common scale (bars, dots, lines) is the most accurately perceived encoding; angle and area (pie, bubble) are the least. Prefer the former.

| The question is about… | Default form | Good alternatives | Avoid |
|---|---|---|---|
| **Comparison** across categories | Horizontal bar (sort by value) | Dot/lollipop plot; grouped bars (≤3 groups) | Pie; radar; many grouped bars |
| **Trend** over time | Line | Area (single series, to-zero); slope chart (2 points) | Bars for many time points; smoothing that hides data |
| **Distribution** of one variable | Histogram | Box/violin, ECDF, strip/beeswarm | Bar of raw values; hidden bin width |
| **Part-to-whole** | Stacked bar (few parts) or just show the parts | 100% stacked bar; treemap (many parts) | Pie/donut with >5 slices; nested donuts |
| **Relationship** between two variables | Scatter | Scatter + trend line; hexbin/2D-density (dense) | Connecting scatter points with a line |
| **Ranking** | Sorted horizontal bar | Bump chart (rank over time) | Unsorted bars |
| **Flow / correlation matrix** | Heatmap, Sankey | — | Rainbow-colored heatmap |

Rules of thumb: **sort** categorical bars by value (not alphabetically) unless the category has a natural order. Use **horizontal** bars when labels are long. One question per chart — if you need two, make two charts.

### 2. Encode honestly

- **Bar/area charts must start at zero.** Length encodes magnitude; a truncated baseline lies. If small differences matter, use a **dot plot** or **line chart** (whose baseline may be non-zero) — not a zoomed-in bar.
- **Never truncate or invert an axis to exaggerate.** Keep scales linear unless a log scale is genuinely warranted (wide dynamic range, multiplicative data) — and then label it as log.
- **One y-axis.** Dual axes let you manufacture any correlation by rescaling. Instead use two stacked panels sharing an x-axis, or index both series to 100 at a common start.
- Keep aspect ratio honest; don't stretch to steepen a trend. Show the data (don't over-smooth), and show **uncertainty** (error bars / CIs / bands) when it exists.
- Encode a quantity **once**. Redundant encodings (color *and* length for the same value) add noise.

### 3. Build the color system (three palette types)

Pick the palette type from the data, not from taste:

- **Categorical** — unordered groups. Use a **colorblind-safe** qualitative set and cap it at ~6–8 hues; beyond that, group the long tail into "Other" or switch to direct labels/small multiples. Default to the **Okabe–Ito** 8-color palette:

  ```
  #0072B2 blue    #E69F00 orange   #009E73 green   #D55E00 vermillion
  #CC79A7 purple  #56B4E9 sky      #F0E442 yellow  #000000 black
  ```

- **Sequential** — ordered low→high. Use a **perceptually uniform** ramp: `viridis`, `cividis`, `mako`, or ColorBrewer `Blues`/`YlGnBu`. Never `jet`/rainbow (perceptually non-uniform, invents false boundaries).
- **Diverging** — a meaningful midpoint (0, a target, an average). Use `RdBu`, `BrBG`, or `PuOr` and **center the scale on the midpoint** so equal deviations get equal color intensity on both sides.

Never rely on color alone. Redundantly encode with **direct text labels**, **line style / markers**, ordering, or shape so the chart survives grayscale printing and color vision deficiency. Reserve one saturated **accent** color for the series that matters and mute the rest to gray.

### 4. Verify accessibility (run the numbers)

Check contrast against the actual background, don't eyeball it. WCAG targets: **≥ 3:1** for graphical elements, thick lines, and large text; **≥ 4.5:1** for normal-size text/labels. Correct implementation:

```python
def _srgb_to_lin(c):
    c /= 255
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def relative_luminance(hex_color):
    h = hex_color.lstrip("#")
    r, g, b = (int(h[i:i+2], 16) for i in (0, 2, 4))
    return 0.2126*_srgb_to_lin(r) + 0.7152*_srgb_to_lin(g) + 0.0722*_srgb_to_lin(b)

def contrast_ratio(fg, bg):
    l1, l2 = relative_luminance(fg), relative_luminance(bg)
    return (max(l1, l2) + 0.05) / (min(l1, l2) + 0.05)

assert contrast_ratio("#0072B2", "#FFFFFF") >= 3.0   # series line vs light bg
assert contrast_ratio("#333333", "#FFFFFF") >= 4.5   # axis label vs light bg
```

Also: simulate deuteranopia/protanopia (the Okabe–Ito set is built to stay distinct). Keep font sizes ≥ 11px effective, and never encode meaning in red-vs-green alone.

### 5. Strip chart junk; label directly

Every pixel should carry information. Remove: heavy gridlines, chart borders, background fills, drop shadows, 3D, redundant tick marks, and decorative icons.

- **Direct labeling beats a legend.** Put the series name at the end of its line or on/beside its bar in the series color — the eye never has to round-trip to a legend. Use a legend only when direct labels would overlap.
- Keep gridlines faint (low-contrast, one direction) or drop them and label values directly.
- Show only the ticks you need; format them for humans (`1.2M`, `$4.5k`, `12%`), not `1200000`.
- Drop the top and right spines.

Clean matplotlib bar chart — zero baseline, de-junked, direct value labels, no legend:

```python
import matplotlib.pyplot as plt

cats   = ["Mobile", "Desktop", "Tablet", "Kiosk"]
values = [61, 27, 9, 3]
order  = sorted(range(len(values)), key=lambda i: values[i])  # sort ascending for barh
cats   = [cats[i] for i in order]
values = [values[i] for i in order]

fig, ax = plt.subplots(figsize=(6, 3.2))
bars = ax.barh(cats, values, color="#0072B2")          # length from 0 = honest

for s in ("top", "right", "bottom"):
    ax.spines[s].set_visible(False)
ax.tick_params(bottom=False)
ax.set_xticks([])                                       # values shown directly instead
ax.set_xlim(0, max(values) * 1.12)

for bar, v in zip(bars, values):                        # direct labels, no legend/axis
    ax.text(v + max(values)*0.01, bar.get_y() + bar.get_height()/2,
            f"{v}%", va="center", ha="left", fontsize=11, color="#333333")

ax.set_title("Sessions by device", loc="left", fontsize=13, pad=10)
fig.tight_layout()
fig.savefig("sessions.png", dpi=200, bbox_inches="tight")
```

Recharts line chart — thin single-direction grid, no chart junk, series colored from the palette, room at the right for end-of-line direct labels:

```jsx
import {
  LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, LabelList,
  ResponsiveContainer,
} from "recharts";

const COLORS = { north: "#0072B2", south: "#D55E00" };

// render the series name once, at its final point, in the series color
const endLabel = (color, name) => ({ x, y, index, data }) =>
  index === data.length - 1
    ? <text x={x + 8} y={y} dy={4} fill={color} fontSize={12}>{name}</text>
    : null;

export function RevenueTrend({ data }) {
  return (
    <ResponsiveContainer width="100%" height={320}>
      <LineChart data={data} margin={{ top: 16, right: 72, bottom: 8, left: 8 }}>
        <CartesianGrid stroke="var(--grid)" vertical={false} />
        <XAxis dataKey="month" tickLine={false} axisLine={false} />
        <YAxis tickLine={false} axisLine={false} width={36}
               tickFormatter={(v) => `$${v}k`} />
        <Tooltip />
        <Line type="monotone" dataKey="north" stroke={COLORS.north}
              strokeWidth={2.5} dot={false}>
          <LabelList content={endLabel(COLORS.north, "North")} />
        </Line>
        <Line type="monotone" dataKey="south" stroke={COLORS.south}
              strokeWidth={2.5} dot={false}>
          <LabelList content={endLabel(COLORS.south, "South")} />
        </Line>
      </LineChart>
    </ResponsiveContainer>
  );
}
```

### 6. Make it work in light *and* dark

Do not hardcode `#000` text on `#fff`. Drive every color through a token so one theme swap re-skins the whole chart, and keep series hues at readable contrast on both backgrounds:

```css
:root            { --fg:#1a1a1a; --muted:#555; --grid:#e6e6e6; --bg:#ffffff; }
@media (prefers-color-scheme: dark) {
  :root          { --fg:#f2f2f2; --muted:#a8a8a8; --grid:#333333; --bg:#141414; }
}
```

For dark backgrounds, slightly **desaturate/lighten** series colors and thin the gridlines; a color tuned for white can vibrate on black. Re-run the contrast check (step 4) against *both* background tokens. In matplotlib, set `figure.facecolor`, `axes.facecolor`, text and tick colors from the theme rather than relying on defaults, and always export with `bbox_inches="tight"` so the figure background matches its container.

### 7. Title, annotate, and give context

- Write a **descriptive, takeaway title** ("Mobile now drives 61% of sessions"), not a topic label ("Sessions").
- **Annotate the point that matters** — an arrow/note on the peak, the launch date, the threshold line — so the reader sees the "so what" without hunting.
- State **units, time range, sample size (n=), and source** in a subtitle or footnote.
- Order legend/stack entries to match the visual order of the data (topmost line → topmost legend entry).

### 8. Verify before shipping

Render it, look at it, and read the numbers back off the chart to confirm they match the data. Screenshot in both themes. If a value looks wrong, it probably is — check the aggregation, not just the styling.

## Common mistakes to avoid

- **Truncated bar baseline** — the #1 way charts mislead. Bars → always zero.
- **Pie/donut with many slices** — angle/area comparison is imprecise; use a sorted bar. Never a 3D pie.
- **Dual y-axes** — spurious correlation machine; use indexed series or stacked panels.
- **Rainbow (`jet`) for continuous data** — invents banding; use `viridis`/`cividis`.
- **Red/green as the only distinction** — invisible to ~8% of men; add labels/shape.
- **Legend the eye must chase** — direct-label instead.
- **Over-smoothing / cherry-picked ranges** — show the data and the full relevant window.
- **Encoding the same value twice** (color = length) — pick one.
- **More than ~7 categorical colors** — group the tail or use small multiples.

## Quality checklist

- [ ] The chart form matches the question (comparison/trend/distribution/part-to-whole/relationship), and a table/single number wasn't the better answer.
- [ ] Bar and area charts start at **zero**; no axis is truncated, inverted, or (silently) log; there is a single y-axis.
- [ ] Categorical colors are **colorblind-safe** (Okabe–Ito or equivalent), ≤ ~7 hues; sequential uses `viridis`/ColorBrewer; diverging is **centered on its midpoint**.
- [ ] Meaning is never carried by **color alone** — direct labels, line style, order, or shape back it up.
- [ ] Text/labels meet **≥ 4.5:1** contrast and graphical marks **≥ 3:1**, verified with `contrast_ratio`, against the real background(s).
- [ ] Chart junk removed: no 3D, no heavy grid/borders/shadows; spines trimmed; ticks formatted for humans.
- [ ] **Direct labeling** used where it beats a legend; series colors match between marks and labels.
- [ ] Colors run through **theme tokens**; verified legible in **both light and dark**.
- [ ] Title states the **takeaway**; units, time range, n, and source are present; the key point is annotated.
- [ ] Rendered and eyeballed — values on the chart match the underlying data.
