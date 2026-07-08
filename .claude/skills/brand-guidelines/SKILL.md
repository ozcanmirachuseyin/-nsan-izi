---
name: brand-guidelines
description: "Apply a consistent brand system to any artifact: color scales (primary/secondary/accent/neutral) with hex + WCAG contrast checks, typography pairing and scale, spacing/radius/elevation tokens, logo usage do's and don'ts, exported as CSS custom properties or a design-tokens file that other skills and artifacts consume. Use when styling pages, components, dashboards, or docs to look on-brand."
---

# Brand Guidelines

This skill turns a brand's visual identity into a small, portable set of **design tokens** — named color, typography, spacing, radius, and elevation values — and applies them consistently to whatever you produce (an HTML/React artifact, a slide deck, a component, an email, a doc). The tokens live in one place (CSS custom properties or a `tokens.json`) so every output draws from the same source of truth and reads as one system. Frame everything generically: the values below are a coherent example palette you **swap for the user's real brand values**. If the user has an existing brand (hex codes, fonts, a logo), encode those; if they don't, use the defaults here and tell them what you chose so they can adjust.

## When to use / When NOT to use

**Use when:**
- The user asks to make something "on-brand," "match our brand," "use our colors/fonts," or "look consistent."
- You are building an artifact, page, component, dashboard, deck, or document that needs a cohesive visual system.
- The user provides brand assets (hex codes, a logo, a font, a style guide) and wants them applied.
- Another skill (e.g. an artifact or dataviz builder) needs a token block to consume — produce the `:root` / `tokens.json` and hand it off.

**Do NOT use when:**
- The user wants a full logo design, illustration, or brand *creation* from scratch — this skill *applies* an identity, it doesn't invent visual marks.
- Charts are the whole job — defer color-encoding decisions to the `dataviz` skill, but still feed it the brand's categorical palette from here.
- The task has no visual surface (pure backend/data work).

## Token architecture

Use a **two-layer** model. Never reference raw hex in components — always go through a semantic token.

1. **Primitive tokens** — raw scale values, brand-agnostic names: `--indigo-600: #4f46e5`. These rarely change.
2. **Semantic tokens** — role-based aliases that point at primitives: `--color-bg`, `--color-text`, `--color-accent`. Components use *only* these, so re-theming (including dark mode) is a matter of repointing aliases.

## Workflow

1. **Gather or choose the brand inputs.** Collect: brand hex(es), heading + body typeface, logo file, and any existing rules. Missing pieces → use the defaults in this skill and state your choices.
2. **Build the color scales.** For each brand hue (primary, secondary, accent) generate a 50→950 tint/shade ramp; add one neutral ramp. Use the example below or derive ramps (see "Generating a scale").
3. **Assign semantic roles** (`bg`, `surface`, `text`, `text-muted`, `border`, `accent`, plus `success`/`warning`/`danger`/`info`).
4. **Verify contrast** for every text-on-background pair with the WCAG function below. Fix any pair under 4.5:1 (normal text) or 3:1 (large text / UI).
5. **Set typography**: pick a heading/body pairing, define weights and a modular type scale, and use fluid `clamp()` sizes.
6. **Define spacing, radius, and elevation** on consistent scales (4px spacing base, a small radius set, a 5-step shadow set).
7. **Emit the tokens** as a `:root` CSS block and/or a `tokens.json`. Add a `prefers-color-scheme` (and `[data-theme]`) override that only repoints semantic aliases.
8. **Apply and audit** against the Do's/Don'ts and the Quality checklist. Never hardcode a hex in markup once tokens exist.

## Color: example scales (swap for the brand's)

```css
:root {
  /* ---- Primitive: Primary (indigo) ---- */
  --indigo-50:#eef2ff; --indigo-100:#e0e7ff; --indigo-200:#c7d2fe;
  --indigo-300:#a5b4fc; --indigo-400:#818cf8; --indigo-500:#6366f1;
  --indigo-600:#4f46e5; --indigo-700:#4338ca; --indigo-800:#3730a3;
  --indigo-900:#312e81; --indigo-950:#1e1b4b;

  /* ---- Primitive: Secondary (teal) ---- */
  --teal-50:#f0fdfa; --teal-300:#5eead4; --teal-500:#14b8a6;
  --teal-600:#0d9488; --teal-700:#0f766e; --teal-900:#134e4a;

  /* ---- Primitive: Accent (amber) ---- */
  --amber-400:#fbbf24; --amber-500:#f59e0b; --amber-600:#d97706;

  /* ---- Primitive: Neutral (slate) ---- */
  --slate-50:#f8fafc; --slate-100:#f1f5f9; --slate-200:#e2e8f0;
  --slate-300:#cbd5e1; --slate-400:#94a3b8; --slate-500:#64748b;
  --slate-600:#475569; --slate-700:#334155; --slate-800:#1e293b;
  --slate-900:#0f172a; --slate-950:#020617;

  /* ---- Primitive: Status ---- */
  --green-600:#16a34a; --yellow-500:#eab308;
  --red-600:#dc2626;   --blue-600:#2563eb;
}
```

### Semantic tokens (what components actually use)

```css
:root {
  --color-bg:        var(--slate-50);
  --color-surface:   #ffffff;
  --color-text:      var(--slate-900);
  --color-text-muted:var(--slate-500);
  --color-border:    var(--slate-200);

  --color-primary:      var(--indigo-600);
  --color-primary-hover:var(--indigo-700);
  --color-on-primary:   #ffffff;         /* text on a primary fill */
  --color-secondary:    var(--teal-600);
  --color-accent:       var(--amber-500);

  --color-success:var(--green-600);
  --color-warning:var(--yellow-500);
  --color-danger: var(--red-600);
  --color-info:   var(--blue-600);

  --color-focus-ring: var(--indigo-400);
}

/* Dark theme: repoint aliases only — components don't change. */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --color-bg:        var(--slate-950);
    --color-surface:   var(--slate-900);
    --color-text:      var(--slate-100);
    --color-text-muted:var(--slate-400);
    --color-border:    var(--slate-800);
    --color-primary:      var(--indigo-400);
    --color-primary-hover:var(--indigo-300);
    --color-on-primary:   var(--slate-950);
  }
}
:root[data-theme="dark"]  { color-scheme: dark;  /* …same overrides as above… */ }
:root[data-theme="light"] { color-scheme: light; }
```

### WCAG contrast check (run this before shipping)

Verify text/background pairs. Runnable in Node or the browser — no dependencies.

```js
// hex "#4f46e5" -> WCAG relative luminance
function luminance(hex) {
  const [r, g, b] = hex.replace('#', '').match(/../g)
    .map(h => parseInt(h, 16) / 255)
    .map(c => (c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
function contrast(fg, bg) {
  const L1 = luminance(fg), L2 = luminance(bg);
  return (Math.max(L1, L2) + 0.05) / (Math.min(L1, L2) + 0.05);
}
// Thresholds: >=4.5 normal text (AA), >=3 large text/UI, >=7 AAA.
console.log(contrast('#312e81', '#eef2ff').toFixed(2)); // 11.94  ✅ body text
console.log(contrast('#ffffff', '#4f46e5').toFixed(2)); // 6.68   ✅ on-primary
console.log(contrast('#f59e0b', '#ffffff').toFixed(2)); // 1.96   ❌ amber text on white — use darker
```

**Rule:** amber/yellow-family accents almost never pass as *text* on white — use them for fills/strokes and pair with `--slate-900` text, or darken to `--amber-600`.

### Generating a scale from one brand hex

If the user gives a single hex, don't eyeball tints. Either reuse a tuned ramp (Tailwind/Radix scales are good, license-friendly references) or interpolate in a perceptual space. With `chroma-js` (`npm i chroma-js`):

```js
import chroma from 'chroma-js';
const brand = '#4f46e5';
const scale = chroma.scale(['#ffffff', brand, '#000000']).mode('oklch')
  .colors(13).slice(1, 12); // ~50…950, dropping pure white/black ends
```
Then hand-tune the 500/600 step to equal the exact brand hex.

## Typography

Pick a **pairing**: a distinctive heading face + a highly legible body/UI face (or one family across both for a minimal look). Use web-safe fallbacks so output renders even offline. In self-contained artifacts, either use a system-font stack or embed the font as a `data:` URI — external font CDNs are typically blocked.

```css
:root {
  --font-heading: "Fraunces", Georgia, "Times New Roman", serif;
  --font-body:    "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, "SF Mono", Menlo, monospace;

  --weight-regular:400; --weight-medium:500; --weight-semibold:600; --weight-bold:700;
  --leading-tight:1.15; --leading-normal:1.55;
  --tracking-tight:-0.02em;

  /* Modular scale, ratio ~1.25 (major third), fluid via clamp(min, pref, max) */
  --text-xs:  clamp(0.75rem, 0.72rem + 0.15vw, 0.8rem);
  --text-sm:  clamp(0.875rem,0.84rem + 0.2vw, 0.95rem);
  --text-base:clamp(1rem,   0.95rem + 0.3vw, 1.1rem);
  --text-lg:  clamp(1.25rem,1.15rem + 0.5vw, 1.4rem);
  --text-xl:  clamp(1.6rem, 1.4rem  + 0.9vw, 1.95rem);
  --text-2xl: clamp(2rem,   1.7rem  + 1.5vw, 2.75rem);
  --text-3xl: clamp(2.6rem, 2.1rem  + 2.4vw, 3.75rem);
}
h1,h2,h3 { font-family:var(--font-heading); font-weight:var(--weight-semibold);
           line-height:var(--leading-tight); letter-spacing:var(--tracking-tight); }
body    { font-family:var(--font-body); font-weight:var(--weight-regular);
          line-height:var(--leading-normal); font-size:var(--text-base);
          color:var(--color-text); background:var(--color-bg); }
```

**Typography do's:** limit to 2 families; keep body ≥16px; use weight and size (not color) for primary hierarchy; cap measure at ~65–75ch (`max-width: 68ch`).

## Spacing, radius, elevation

```css
:root {
  /* 4px base, geometric-ish steps */
  --space-1:.25rem; --space-2:.5rem; --space-3:.75rem; --space-4:1rem;
  --space-6:1.5rem; --space-8:2rem;  --space-12:3rem;  --space-16:4rem;

  --radius-sm:.25rem; --radius-md:.5rem; --radius-lg:.875rem;
  --radius-xl:1.25rem; --radius-full:9999px;

  --shadow-xs:0 1px 2px rgba(15,23,42,.06);
  --shadow-sm:0 1px 3px rgba(15,23,42,.10), 0 1px 2px rgba(15,23,42,.06);
  --shadow-md:0 4px 12px rgba(15,23,42,.10);
  --shadow-lg:0 12px 28px rgba(15,23,42,.14);
  --shadow-focus:0 0 0 3px var(--color-focus-ring);
}
```
Use spacing tokens for *all* padding/margin/gap so rhythm stays consistent. Elevation should be monotonic — bigger shadow = closer to the user; don't mix ad-hoc shadow values.

## Logo usage do's and don'ts

- **Clear space:** keep padding around the mark ≥ the height of a key letterform (or `--space-4` minimum). Never crowd it.
- **Minimum size:** define a floor (e.g. 24px tall for icon mark, 120px for wordmark) below which it isn't rendered.
- **Placement/contrast:** put the correct logo variant on its background — light logo on dark, dark logo on light; verify with the contrast function.
- **Don't:** stretch/skew, recolor outside approved variants, add drop shadows/outlines/gradients, rotate, place on a busy photo without a scrim, or reconstruct it from parts.
- Provide an `<img>` with descriptive `alt` and, for artifacts, embed the logo as a `data:` URI (external hosts are blocked in sandboxed artifacts).

## Exporting a tokens file other skills consume

Emit a framework-agnostic `tokens.json` (W3C Design Tokens shape) so a dataviz/artifact skill can read the same values:

```json
{
  "color": {
    "primary":   { "$type": "color", "$value": "#4f46e5" },
    "secondary": { "$type": "color", "$value": "#0d9488" },
    "accent":    { "$type": "color", "$value": "#f59e0b" },
    "categorical": ["#4f46e5","#0d9488","#f59e0b","#dc2626","#2563eb","#7c3aed"]
  },
  "font":   { "heading": "Fraunces", "body": "Inter" },
  "radius": { "md": "0.5rem" },
  "space":  { "base": "0.25rem" }
}
```

To apply in a **React/JSX artifact**, inject the same variables via a style object or a `<style>` string and reference `var(--…)` in `className`/inline styles — do not scatter literal hex values in JSX.

## Quality checklist

- [ ] Every color used in markup goes through a **semantic token**; no raw hex in components.
- [ ] All text/background pairs pass WCAG **AA** (≥4.5:1 body, ≥3:1 large/UI) — verified with the `contrast()` function, including in dark mode.
- [ ] Amber/yellow/light accents are used as fills/strokes, not as low-contrast text.
- [ ] Dark theme overrides **only** repoint semantic aliases; primitives and components are untouched.
- [ ] At most two type families; body ≥16px; heading/body pairing set with fallbacks; artifact fonts are system stacks or embedded (no blocked external CDN).
- [ ] Spacing, radius, and elevation come from the token scales — no ad-hoc pixel values.
- [ ] A visible focus style (`--shadow-focus` / `--color-focus-ring`) exists on interactive elements.
- [ ] Logo respects clear space, minimum size, correct variant for its background, and none of the "don'ts."
- [ ] Tokens are emitted as a reusable `:root` block and/or `tokens.json`; the file path is shared so other skills/artifacts can consume it.
- [ ] If defaults were used instead of the user's real brand, that substitution is stated explicitly.
