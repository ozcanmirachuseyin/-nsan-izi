---
name: algorithmic-art
description: "Create original generative/algorithmic art with p5.js: seeded randomness (randomSeed/noiseSeed) for reproducible output, Perlin-noise flow fields, particle systems, recursive subdivision, L-systems, circle packing, Voronoi (d3-delaunay), HSB color harmony, parameter knobs (lil-gui), and high-res PNG export via pixelDensity/saveCanvas."
---

# Algorithmic Art with p5.js

Build **original** generative artwork in the browser with [p5.js](https://p5js.org). This skill covers a reproducible workflow: a seeded-randomness foundation so any piece can be regenerated pixel-for-pixel, a set of battle-tested generative techniques (flow fields, particle systems, recursive subdivision, L-systems, circle packing, Voronoi), an HSB-based approach to color harmony, a "knobs" pattern for interactive parameter exploration, and high-resolution still export. Use it whenever someone asks for generative, algorithmic, procedural, or "creative-coding" visuals and wants the result to be tweakable and reproducible.

## When to use / When NOT to use

**Use when:**
- The request is for generative/algorithmic/procedural art, creative coding, or "make something with p5.js / processing."
- The output should be explorable (sliders, seeds, variations) or reproducible (same seed → same image).
- You need flow fields, particle systems, fractals/L-systems, packing, tiling, or noise-driven form.
- The user wants a high-resolution PNG for print or a live interactive sketch.

**Do NOT use when:**
- The user wants to **replicate a specific existing artwork or a named artist's signature piece**. Refuse that; instead offer an *original* piece that explores similar techniques. Never reproduce a copyrighted work.
- The task is data visualization with real datasets (use a charting tool/skill), UI work, or a game — those have better-fit tools.
- Photorealistic image generation is wanted (that is a diffusion-model task, not creative coding).

## Core principles

1. **Determinism first.** Call `randomSeed(seed)` and `noiseSeed(seed)` at the top of your generation step. Then use p5's `random()` and `noise()` for *every* stochastic decision. Never use `Math.random()`, `Date.now()`, or `millis()` inside generation — they are unseedable and break reproducibility. Store the seed in the filename so any image can be regenerated.
2. **Parameters as data.** Put every magic number in a single `PARAMS` object. This makes exploration, GUI wiring, and A/B comparison trivial.
3. **Regenerate, don't accumulate.** A `reset()`/`generate()` function should reseed and rebuild from scratch so changing a knob gives a clean, comparable result.
4. **Originality.** Compose your own rules, palettes, and compositions. Draw on *techniques* freely; never clone a specific piece.

## Workflow

1. **Scaffold** an `index.html` + `sketch.js` (below). Load p5 from a CDN. Open in a browser or serve with `python3 -m http.server`.
2. **Define `PARAMS`** — canvas size, seed, counts, noise scale, palette, alpha, etc. One object, all the knobs.
3. **Write `generate(seed)`** that calls `randomSeed(seed)`/`noiseSeed(seed)`, clears the background, and builds the piece deterministically.
4. **Pick a technique** from the cookbook and implement its rule set. Keep the rule small; richness comes from iteration + noise, not complexity.
5. **Choose a palette** with the HSB harmony helper. Set `colorMode(HSB, 360, 100, 100, 100)` so hue math and alpha layering are natural.
6. **Add knobs** with `lil-gui` (or p5 `createSlider`) wired to re-run `generate`. Bind keys: `s` = save, `r` = new random seed.
7. **Iterate** by nudging one parameter at a time; save seeds you like.
8. **Export high-res** via `pixelDensity()` (crisp print resolution) and `saveCanvas()`.
9. **Verify** against the Quality checklist — especially: same seed reproduces exactly.

## Project scaffold

`index.html`:

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <script src="https://cdn.jsdelivr.net/npm/p5@1.11.2/lib/p5.min.js"></script>
  </head>
  <body>
    <script src="sketch.js"></script>
  </body>
</html>
```

Serve it locally so `saveCanvas` and modules work reliably:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

## Runnable flow-field sketch

A Perlin-noise flow field: thousands of particles are advected through an angle field derived from `noise()`, laying down faint strokes that accumulate into flowing structure. This is complete and runs as `sketch.js` with the scaffold above.

```js
const PARAMS = {
  seed: 12345,
  particleCount: 2500,
  noiseScale: 0.0016,   // spatial frequency of the field
  step: 1.4,            // particle speed (px/frame)
  turbulence: 2.0,      // how many full turns the angle can sweep
  strokeAlpha: 6,       // low alpha → density builds slowly
  baseHue: 215,         // deep blue base
};

let particles = [];

function setup() {
  createCanvas(1000, 1000);
  pixelDensity(1);                    // 1 while exploring; bump up for export
  colorMode(HSB, 360, 100, 100, 100);
  generate(PARAMS.seed);
}

function generate(seed) {
  randomSeed(seed);
  noiseSeed(seed);
  background(PARAMS.baseHue, 30, 8);  // near-black blue
  const palette = harmonize(PARAMS.baseHue, 'analogous');
  particles = [];
  for (let i = 0; i < PARAMS.particleCount; i++) {
    particles.push({
      x: random(width),
      y: random(height),
      life: random(40, 260),
      hue: random(palette),           // pick a harmonized hue
    });
  }
}

function draw() {
  strokeWeight(1);
  for (const p of particles) {
    // noise() returns 0..1; map to an angle that can wrap several turns
    const angle = noise(p.x * PARAMS.noiseScale, p.y * PARAMS.noiseScale)
                * TWO_PI * PARAMS.turbulence;
    const vx = cos(angle) * PARAMS.step;
    const vy = sin(angle) * PARAMS.step;

    stroke(p.hue, 55, 92, PARAMS.strokeAlpha);
    line(p.x, p.y, p.x + vx, p.y + vy);

    p.x += vx; p.y += vy; p.life--;
    // respawn when it dies or leaves the frame → keeps the field alive
    if (p.life < 0 || p.x < 0 || p.x > width || p.y < 0 || p.y > height) {
      p.x = random(width);
      p.y = random(height);
      p.life = random(40, 260);
    }
  }
}

function keyPressed() {
  if (key === 's' || key === 'S') saveCanvas('flowfield-' + PARAMS.seed, 'png');
  if (key === 'r' || key === 'R') { PARAMS.seed = floor(random(1e6)); generate(PARAMS.seed); }
}

// --- color harmony helper (HSB hues) ---
function harmonize(baseHue, scheme = 'analogous') {
  const wrap = h => (h % 360 + 360) % 360;
  const offsets = {
    analogous: [0, 30, -30, 60],
    complementary: [0, 180],
    triadic: [0, 120, 240],
    'split-complementary': [0, 150, 210],
  }[scheme] || [0];
  return offsets.map(o => wrap(baseHue + o));
}
```

Press `r` for a new seed, `s` to save. Because everything derives from `random()`/`noise()` after seeding, seed `12345` always produces the identical image.

## Technique cookbook

Each is a small rule you drop into `generate()`.

**Particle system with vector physics.** Use `p5.Vector` for position/velocity/acceleration; apply forces (gravity, curl noise, attractors) and integrate:

```js
const p = { pos: createVector(x, y), vel: createVector(0, 0), acc: createVector(0, 0) };
function step(p, force) {
  p.acc.add(force);
  p.vel.add(p.acc).limit(4);
  p.pos.add(p.vel);
  p.acc.mult(0);
}
```

**Recursive subdivision** (organic Mondrian-like partitions):

```js
function subdivide(x, y, w, h, depth) {
  if (depth <= 0 || (random() < 0.35 && depth < 5)) {
    fill(random(harmonize(200)), 60, 90);
    rect(x, y, w, h);
    return;
  }
  if (random() < 0.5) {
    const s = random(0.3, 0.7) * w;
    subdivide(x, y, s, h, depth - 1);
    subdivide(x + s, y, w - s, h, depth - 1);
  } else {
    const s = random(0.3, 0.7) * h;
    subdivide(x, y, w, s, depth - 1);
    subdivide(x, y + s, w, h - s, depth - 1);
  }
}
```

**L-systems** (fractal plants, curves). Expand a string, then turtle-draw it:

```js
function expand(axiom, rules, iterations) {
  let s = axiom;
  for (let i = 0; i < iterations; i++) {
    let next = '';
    for (const ch of s) next += rules[ch] ?? ch;
    s = next;
  }
  return s;
}
// Fractal plant. F=draw forward, +/- turn ±25°, [ push state, ] pop state.
const sentence = expand('X', { X: 'F+[[X]-X]-F[-FX]+X', F: 'FF' }, 5);
function turtle(sentence, len, ang) {
  for (const ch of sentence) {
    if (ch === 'F') { line(0, 0, 0, -len); translate(0, -len); }
    else if (ch === '+') rotate(ang);
    else if (ch === '-') rotate(-ang);
    else if (ch === '[') push();
    else if (ch === ']') pop();
  }
}
```

**Circle packing** — drop non-overlapping circles, grow each until it touches a neighbor or edge:

```js
const circles = [];
function tryAddCircle() {
  for (let attempt = 0; attempt < 800; attempt++) {
    const c = { x: random(width), y: random(height), r: 1 };
    if (circles.some(o => dist(c.x, c.y, o.x, o.y) < c.r + o.r + 2)) continue;
    let growing = true;
    while (growing) {
      c.r += 1;
      if (c.x - c.r < 0 || c.x + c.r > width || c.y - c.r < 0 || c.y + c.r > height) growing = false;
      if (circles.some(o => dist(c.x, c.y, o.x, o.y) < c.r + o.r)) growing = false;
    }
    circles.push(c);
    return true;
  }
  return false;
}
// in generate(): for (let i = 0; i < 700; i++) tryAddCircle();
```

**Voronoi / Delaunay.** p5 has no built-in Voronoi — use the tiny, battle-tested [`d3-delaunay`](https://github.com/d3/d3-delaunay). Add `<script src="https://cdn.jsdelivr.net/npm/d3-delaunay@6/dist/d3-delaunay.min.js"></script>` to the HTML, then:

```js
const points = Array.from({ length: 120 }, () => [random(width), random(height)]);
const delaunay = d3.Delaunay.from(points);
const voronoi = delaunay.voronoi([0, 0, width, height]);
for (let i = 0; i < points.length; i++) {
  const cell = voronoi.cellPolygon(i);   // array of [x, y] vertices
  if (!cell) continue;
  fill((i * 7) % 360, 55, 88);
  beginShape();
  for (const [vx, vy] of cell) vertex(vx, vy);
  endShape(CLOSE);
}
```

## Color harmony with HSB

Set `colorMode(HSB, 360, 100, 100, 100)` in `setup()`. HSB makes harmony arithmetic (rotate the hue) and layered translucency (low alpha) intuitive. Start from one `baseHue`, derive companions with the `harmonize()` helper above, and hold saturation/brightness in a tight range for cohesion. Vary **value/brightness** for depth and reserve one accent hue for contrast. Building density with many low-alpha strokes (as in the flow field) yields richer color than opaque fills.

## Interactive parameter exploration (knobs)

Wire `PARAMS` to a GUI so every knob re-runs `generate()`. [`lil-gui`](https://lil-gui.georgealways.com/) (the maintained successor to dat.gui) is the standard. Add `<script src="https://cdn.jsdelivr.net/npm/lil-gui@0.19/dist/lil-gui.umd.min.js"></script>`, then:

```js
function buildGUI() {
  const gui = new lil.GUI();
  gui.add(PARAMS, 'seed').onFinishChange(() => generate(PARAMS.seed));
  gui.add(PARAMS, 'particleCount', 200, 6000, 100).onFinishChange(() => generate(PARAMS.seed));
  gui.add(PARAMS, 'noiseScale', 0.0004, 0.006).onFinishChange(() => generate(PARAMS.seed));
  gui.add(PARAMS, 'turbulence', 0.5, 4).onFinishChange(() => generate(PARAMS.seed));
  gui.add(PARAMS, 'baseHue', 0, 360, 1).onFinishChange(() => generate(PARAMS.seed));
}
```

No-dependency alternative: p5's `createSlider(min, max, value, step)` plus `slider.input(() => generate(PARAMS.seed))`.

## High-resolution export

Two independent levers, use together for print:

- **`pixelDensity(n)`** in `setup()` renders the canvas at `n×` internal resolution. A `1000×1000` canvas at `pixelDensity(4)` exports a `4000×4000` PNG. Keep density low (1) while exploring for speed; raise it only for the final render, since draw cost scales with `n²`.
- **`saveCanvas(filename, 'png')`** writes the current frame. For deterministic vector-like line work you can also render at a larger `createCanvas` size directly.

```js
function exportHiRes() {
  pixelDensity(4);
  generate(PARAMS.seed);     // re-render at full density
  // for static pieces the image is done after generate(); for animations, save after enough frames
  saveCanvas('art-' + PARAMS.seed, 'png');
  pixelDensity(1);
}
```

For animation frame sequences use `saveFrames('frame', 'png', durationSec, fps)` and assemble with `ffmpeg`.

## Quality checklist

- [ ] **Reproducible:** running with the same seed produces a pixel-identical image; the seed appears in the export filename.
- [ ] **No unseeded randomness:** zero use of `Math.random()`, `Date.now()`, or `millis()` inside generation — only p5 `random()`/`noise()` after `randomSeed`/`noiseSeed`.
- [ ] **Original:** the piece is not a copy of any specific existing/named artwork; it expresses its own rules and palette.
- [ ] **Parameterized:** all magic numbers live in `PARAMS`; changing a knob re-runs `generate()` cleanly.
- [ ] **Runs clean:** loads from the CDN scaffold with no console errors; `s` saves and `r` reseeds.
- [ ] **Color is intentional:** HSB mode set; palette derived from a harmony scheme, not random per-shape hues (unless that is the concept).
- [ ] **Export-ready:** `pixelDensity` raised for the final render and the exported PNG is the intended resolution.
- [ ] **Composition:** deliberate use of negative space, contrast, and focal structure — not uniform noise edge to edge.
- [ ] **Performance:** particle/element counts and `pixelDensity` kept sane so the sketch stays interactive while exploring.
