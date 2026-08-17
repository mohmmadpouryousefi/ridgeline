# Ridgeline

A dark, cinematic product landing page built as a **single self-contained HTML file** — no build step, no framework, no dependencies. Every visual is CSS and SVG: the sunset ridge, the flying shopper, the product mocks, the analytics dashboard, the closing valley. Nothing is a bitmap.

The hero is wrapped in a WebGL displacement effect that shears the page into offset, colour-fringed tiles as the cursor sweeps across it.

![The hero section](docs/preview-hero.jpg)

---

## Attribution and scope

**The layout is a study.** The composition and section structure are modelled on a landing page designed by
**[Daksh (@dakshpixelup)](https://x.com/dakshpixelup)**, found via
[Collect UI](https://collectui.com/designs/landing-page-ui-design-inspiration/86c8f951-b532-4b35-9b8e-da3e844ee479).
Credit for the design thinking belongs there.

**Everything else here is original.** The brand, name, wordmark, headlines and body copy were written for this
repository. No assets from the source were used — that design's walkthrough is a video whose imagery is
rendered 3D/AI artwork, and none of it appears here. Every visual was rebuilt from scratch in CSS and SVG,
which is the whole point of the exercise.

**Ridgeline is not a real company.** The product, the customer logos in the "trusted by" strip
(Fernwood, Orbit, quilt, arc/os, Strata), the testimonial and its author, the store names in the product mocks,
and every metric on the page are fictional placeholders written to demonstrate the layout. Nothing here
describes a real product, customer, or endorsement.

The displacement effect is a port of **Canvas UI — Displacement** (`@canvas-ui/displacement-react`).

---

## Preview

| | |
|---|---|
| ![Displacement effect](docs/preview-displacement.jpg) | ![Analytics dashboard](docs/preview-analytics.jpg) |
| Cursor sweep shearing the hero | Analytics dashboard, drawn in CSS |

![Closing call to action](docs/preview-finale.jpg)

---

## Quick start

There is no build. Open the file:

```sh
open index.html
```

Or serve it locally, which is preferable so the web fonts and WebGL context behave exactly as they would in production:

```sh
npm start
```

That runs `npx serve .` on <http://localhost:3000>.

---

## What's in it

**Sections** — preloader with a masked logo reveal, hero, scroll-driven manifesto, an auto-advancing
"how it works" panel, customer story, feature bento, analytics dashboard, use-case accordion, FAQ, closing CTA and footer.

**Everything is drawn, not photographed.** The sunset ridge is a rotated, masked, blurred linear gradient
composited in `screen`. The shopper is a hand-built SVG silhouette. The dashboard, the browser windows, the
floating product cards and the glowing coin scene are all CSS.

**Motion** — a text-scramble effect on section labels, scroll reveals, an animated bar chart and counting KPIs,
a typing URL field, and a parallaxed hero.

**Accessibility and robustness**
- `prefers-reduced-motion` is honoured throughout: the preloader resolves immediately, counters snap to their
  final values instead of animating, and the displacement simulation never runs.
- Scroll reveals and the dashboard counters have fallbacks for fast scrolls and deep links, where
  `IntersectionObserver` alone would skip them and leave content invisible.
- No horizontal overflow at 1440 / 1024 / 768 / 390 px.

---

## The displacement effect

The hero is wrapped in a vanilla-JS port of Canvas UI's `Displacement` component. Sweep the cursor across it
quickly and the cells shear apart, then relax back into place.

![Displacement effect](docs/preview-displacement.jpg)

### Important: this effect depends on an API no browser ships yet

The upstream component captures its children through the experimental **html-in-canvas** API
(`<canvas layoutsubtree>`, `ctx.drawElementImage()`, `canvas.requestPaint()`). As of Chrome 151 that API is
unavailable even behind `--enable-experimental-web-platform-features`.

So this port keeps two capture paths:

1. **Native** — if a browser ever exposes html-in-canvas, the hero is moved inside the source canvas and
   captured directly, exactly as upstream does.
2. **Fallback** — otherwise the shader is fed a texture rasterised from the hero. Rather than restate the
   hero's gradients in JavaScript, the rasteriser reads geometry, gradient stops, masks, transforms and
   typography straight off the live CSSOM, so it tracks the stylesheet (media queries included) instead of
   drifting from it.

The fallback adds one uniform, `uRestMask`. With it, the output canvas is **fully transparent while the field
is at rest**, so the untouched CSS hero shows through and only displaced cells are painted from the raster.
At rest the page is pixel-identical to having no effect at all.

If WebGL2 is unavailable, the output canvas removes itself and the hero renders normally.

### Configuration

Set in the `CONFIG` object in the last `<script>` block of `index.html`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `grid` | number | 50 | Cells across the width of the wrapped area. |
| `cellAspect` | number | 1 | Width to height ratio of each cell. 1 is square, higher is wider. |
| `radius` | number | 0.1 | Radius of the cursor influence as a fraction of the grid. |
| `strength` | number | 0.1 | How hard cursor movement pushes cells around (0 to 1). |
| `threshold` | number | 1000 | Minimum cursor speed in CSS px/s before cells react. Slow movement leaves the page alone. |
| `relaxation` | number | 0.9 | How slowly cells return to rest. Closer to 1 lingers longer. |
| `shift` | number | 1 | Multiplier on how far displaced cells shift the content. |
| `aberration` | number | 1.5 | Chromatic aberration inside each displaced cell. 0 disables it. |
| `grain` | number | 0.1 | Film grain over displaced cells. 0 disables it. |
| `grainSize` | number | 1 | Grain speck size multiplier. |
| `grainSpeed` | number | 1 | How fast the grain shimmers. |
| `scramble` | number | 1 | Random cell scramble on load that relaxes into place. 0 disables it. |

`window.heroDisplacement` exposes `setOptions()`, `resize()`, `repaint()`, `stats()` and `destroy()` for
tweaking and diagnostics from the console.

### Known limitations

- **`threshold: 1000` means slow cursor movement does nothing.** You have to flick across the hero to see the
  effect. This is by design, not a bug.
- **`scramble: 1` is loud on load** — cells are displaced by up to 80% of the viewport for about a second,
  layered on top of the hero's own entrance animation. Set `scramble: 0` to disable it.
- **The fallback raster is a redraw, not a pixel capture.** CSS pseudo-elements can't be reproduced through the
  CSSOM, so the small marks before "quilt", "arc/os" and "STRATA" are absent from displaced tiles, as is
  `backdrop-filter` on the hero badge. Everything else is reproduced.

---

## Project structure

```
.
├── index.html                     # the entire page: markup, styles, scripts
├── docs/                          # README preview images
├── .github/workflows/deploy.yml   # GitHub Pages deployment
├── package.json                   # local dev server convenience only
└── LICENSE
```

`index.html` is organised as three `<script>` blocks: page interactions, the Displacement engine, and the hero
rasteriser that feeds it.

---

## Browser support

Needs a modern evergreen browser. **WebGL2** is required for the displacement effect only — without it the page
renders normally, minus the shear.

Fonts (Newsreader, Inter, Poppins) load from Google Fonts, with a local fallback stack. Offline, typography
falls back gracefully but is not pixel-identical.

---

## License

[MIT](LICENSE) — code, copy and artwork in this repository.

The underlying **layout and composition** are modelled on someone else's design, so that part is not mine to
license. See [Attribution and scope](#attribution-and-scope).
