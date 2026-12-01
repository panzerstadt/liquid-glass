<img width="1172" height="656" alt="Screenshot 2026-11-27 at 17 34 04" src="https://github.com/user-attachments/assets/dc3bf532-1b11-4e21-9375-7453442f04e0" />

# Liquid Glass

A single-file WebGL2 implementation of the "liquid glass" material — the thing Apple ships in
iOS 26 — written from scratch with no libraries and no build step. Every pane, button, slider
handle and sheet on the page is the same fragment shader.

Open `index.html` in a browser. That's the whole install.

**Where it stands.** Shipped defaults: `rim 1.0px · depth 0.140 · plateau 28px · curve 1.00 ·
frost 0% · fill 6.0% · A 94°×0.85 · B 265°×0.45 · tint 42%`, and `frostbend 1` for the frost
sample (see §3a). Tuned by eye on an iPhone (Safari,
3x, 375×664) and checked on desktop; the surface mapping, DPR and clipping paths are
resolution-independent, and `?debug=1` exists for the next device that disagrees. Known limits are
listed at the end of the aliasing section: the sheet's glass must stay at device resolution, and a
frozen lock screen or a video behind the glass is out of reach — the shader can only refract what it
can draw or sample.

![The shader layer only — no DOM text, so you can see the material itself](docs/shader-only.jpg)

*The canvas layer alone. The labels and sliders are DOM painted on top; this is what the shader
produces underneath them.*

```
liquid-glass/
├── index.html      the shader, the page, the controls
├── img/            four photo backdrops
└── docs/           a render of the shader layer on its own
```

---

## Contents

- [The idea in one paragraph](#the-idea-in-one-paragraph)
- [1. The shape: a tray, not a lens](#1-the-shape-a-tray-not-a-lens)
- [2. The material: refraction, dispersion, fill](#2-the-material-refraction-dispersion-fill)
- [3. Frost: a flat plane](#3-frost-a-flat-plane)
- [4. Drawing: one surface per draw call](#4-drawing-one-surface-per-draw-call)
- [5. Layering glass over DOM content](#5-layering-glass-over-dom-content)
- [6. Chrome: sliders made of the same material](#6-chrome-sliders-made-of-the-same-material)
- [Aliasing: why the blurb is clean and the sheet used to not be](#aliasing-why-the-blurb-is-clean-and-the-sheet-used-to-not-be)
- [Pitfalls: symptom → cause → rule](#pitfalls-symptom--cause--rule)
- [Scroll-edge glass on phones: the four ways it goes wrong](#scroll-edge-glass-on-phones-the-four-ways-it-goes-wrong)
- [For agents: the non-negotiables](#for-agents-the-non-negotiables)
- [Controls](#controls)
- [Performance](#performance)

---

## The idea in one paragraph

Glass is not a blur. A blur has no edge, no depth and no direction. Glass is a **solid with a
curved edge**: light passing through the middle is barely deflected, light passing near the rim is
bent hard, and the rim catches the light sources as a thin bright line. So you do not blur a
rectangle — you displace your sampling coordinate by the **gradient of a height field** that is
flat in the interior and falls off over a fixed band at the edge, then add a specular rim. Everything
else in this file (frost, dispersion, lights, the two-canvas layering) decorates that one idea.

---

## 1. The shape: a tray, not a lens

The first version of this shader displaced the backdrop along the **gradient of the distance field**.
It looked like a lens, and it had a fatal flaw: down the centre of any long shape the "nearest edge"
direction flips across the medial axis, so the displacement reverses and prints a **seam — a spine**
straight down the middle of the pill.

The fix is to stop using the distance field as the surface. Use a **height field**:

```glsl
float sdr(vec2 p, vec2 b, float r){          // rounded-rect signed distance
  vec2 q = abs(p) - b + r;
  return length(max(q,0.0)) + min(max(q.x,q.y),0.0) - r;
}

float shortSide = min(b.x, b.y);
float bevelW    = min(uBevelPx*uPxP, shortSide*0.30);   // width of the fillet
float s         = clamp(-dSmooth/bevelW, 0.0, 1.0);     // 0 at the outer edge, 1 at the plateau
float prof      = pow(max(sin(s*PI), 0.0), uCurve);     // the fillet's cross-section
float push      = min(uDepth, bevelW*0.26/max(uCurve,1.0)) * prof;
```

Three consequences, all of them the point:

- **The interior is exactly flat.** `prof` is 0 across the whole plateau, so displacement there is
  0 — not small, *zero*. Nothing in the middle can crease, because nothing in the middle is doing
  anything.
- **`uCurve` sets how the fillet meets the plateau.** Exponent 1 leaves at a linear slope and looks
  like a chamfer; 2 and up leave with zero slope, so the join is smooth (C1/C2) and the pane reads as
  one curved sheet rather than a beveled box.
- **`dSmooth` is a 5-tap blurred distance field.** The sharp SDF still has a hint of the medial axis
  in it; blurring it before taking the profile stops that from modulating the fillet width.

The `0.30` cap matters on small surfaces: at `0.45`, a 22px-tall slider bead spends 2 × 9.9px on
bevel, the two bands meet in the middle, the plateau vanishes and the bead renders as a doubled
ring — a hollow donut instead of a capsule. `0.30` always leaves a flat interior, and it only binds
on surfaces smaller than ~3× the bevel width.

The push is **capped** at `bevelW·0.26/curve`. This is not cosmetic: displacement is a *translation*
of the sample coordinate, and past a certain amplitude the map stops being monotonic — neighbouring
pixels sample in reverse order and the rim corrugates into a fold. If you widen the bevel or increase
depth, re-derive that cap rather than raising it.

> **This is what a baked displacement map does too.** Normal maps for glass are neutral grey in the
> middle and carry values only inside a fixed-width band at the edge. Same model, one texture instead
> of one function. If you are doing this in CSS with `feImage` + `feDisplacementMap`, the map is a
> rounded rectangle of horizontal gradient inside the rim band and flat grey inside.

---

## 2. The material: refraction, dispersion, fill

Sampling the backdrop through the displacement:

```glsl
vec2 duv  = vec2(-n.x/a, -n.y) * push;   // bend inward, aspect-corrected
vec2 base = uv + duv;
```

`n` is the SDF normal, and it is only trustworthy **near the rim**. Deep inside a long shape it flips
across the medial axis, so it is never used for anything except this thin band and the specular.

**Dispersion.** Real glass refracts red and blue by different amounts. The offset must be **radial
about the optical centre**:

```glsl
vec2 cab = (base - 0.5) * 0.0018;        // zero at the centre, grows toward the edges
o.r = bg(base + cab).r;
o.g = bg(base).g;
o.b = bg(base - cab).b;
```

Scaling the coordinate instead (`uv*1.0016`) offsets about the *origin*: the error grows with
distance from the top-left corner, clamps at the border, and paints rainbow streaks along the canvas
edge that look exactly like a bug in the blur.

**Fill.** Pure refraction over a busy photo is unreadable where text sits on top. `uFill` mixes a
cool white-blue into the pane (`mix(o, vec3(0.87,0.91,1.0), fill)`). Keep it low — 4–5% is enough to
lift text; 10%+ starts to look like frosted plastic rather than glass.

**Lights.** Two directional lights, movable, each with an angle and an intensity:

```glsl
float key   = pow(max(dot(n, uLA), 0.0), 1.35) * 1.45 * uIA;
float sec   = pow(max(dot(n, uLB), 0.0), 1.20) * 0.95 * uIB;
float glint = pow(max(dot(n, uLA),0.0), 14.0)*uIA + pow(max(dot(n,uLB),0.0),14.0)*uIB*0.6;
```

The rim highlight is **tinted with the backdrop's own colour** and given a small per-channel spread,
so it is never flat white:

```glsl
float spread = 1.0 + 0.14*uCA;
vec3 rimTint = mix(vec3(0.97,0.98,1.0), clamp(o*2.0,0.0,1.0), 0.75*uCA);
o += rimTint * vec3(1.0-exp(-hi*spread), 1.0-exp(-hi), 1.0-exp(-hi/spread));
```

One rule that cost a lot of debugging: **never use the SDF normal for broad shading.** Any term that
covers a whole pane — a diffuse lift, a gradient, a "light from above" wash — will print the corner
bisectors of the rounded rectangle as an X or an hourglass, because the nearest-edge field is
discontinuous along them. Broad shading uses a linear ramp across the shape
(`vec2 np = pl/b`), and the SDF normal stays inside the rim band.

---

## 3. Frost: a flat plane

Frosting has nothing to do with curvature. It is what happens *through* the pane, so it must not be
parameterised by the shape at all:

```glsl
float fr = uFrost * uFrostPx * uPxP;          // constant radius, no distance-field term
vec3 c0 = bgFrost(uv, fr, uFrost*uFrostLod);  // sampled at the UNDISPLACED uv
```

Four separate mistakes live in those two lines:

1. **Radius × distance field.** Scaling the kernel by `smoothstep(0,depth,d)` makes the blur follow
   the bevel and draws bands along it.
2. **Sample at the displaced uv.** Sampling the blur through the refraction smears it along the edge.
3. **Mips alone.** A coarse mip level upsampled bilinearly is a grid of huge interpolated quads —
   visible as **diagonal facets** across the pane, not as a blur.
4. **A lod argument that never reaches `textureLod`.** A backdrop helper that returns
   `textureLod(tex, uv, 0.0)` regardless of its lod parameter makes every blur tap a *sharp* sample:
   the disc then paints a rosette of the underlying detail that reads as streaky seams.

The blur that works is a **16-tap golden-angle disc over a pre-blurred mip**:

```glsl
float ilod = clamp(log2(max(rad*uRes.y,1.0)) - 1.9, 0.0, 3.5);  // ~1 texel per tap
vec3 s = bg(uv, ilod);
for(int i=0;i<15;i++){
  float fi = float(i)+0.5;
  float a  = fi*2.39996;                 // golden angle: no visible rings
  float rr = sqrt(fi/15.0)*rad;          // even coverage of the disc
  s += bg(uv + vec2(cos(a)/aspect, sin(a))*rr, ilod);
}
```

**Frost does three things, and they must be one slider**:

- **Blur** — the disc above.
- **Chroma drain.** Blur removes high-frequency contrast while flat colour regions survive, so
  chroma appears to *increase*. Mix toward luma on a curve:
  `mix(o, vec3(lum), clamp(sqrt(f)*0.62 + 0.22*f, 0.0, 1.0))` with Rec.709 weights.
- **Scatter lift.** A frosted pane catches light on the side facing a lamp:
  `o += lightColour * frost * k * faceLit`, where `faceLit` is a **linear ramp across the shape**
  (never the SDF normal — see above).

---

## 3a. Frost that keeps the lens (`?frostbend=`)

The flat-plane sample above is right about the *radius* and the *kernel*, and wrong about one thing:
at high frost it also flattens the material. The pane stops bending the backdrop, so a frosted pane
reads as a rectangle of mist with a bright rim rather than as glass. Sampling the blurred backdrop at
the **displaced** point instead restores the curvature at any frost, and pays for it with the smear
along the bevel that the flat plane was avoiding:

```glsl
vec3 c0 = bgFrost(base, fr, uFrost*uFrostLod);   // uFrostBend = 1: wet lens
vec3 c0 = bgFrost(uv,   fr, uFrost*uFrostLod);   // uFrostBend = 0: flat plane (previous default)
```

Branch on the uniform rather than mixing both, so a pure mode still costs one 16-tap disc:

```glsl
if (uFrostBend > 0.99)      c0 = bgFrost(base, fr, uFrost*uFrostLod);
else if (uFrostBend < 0.01) c0 = bgFrost(uv,   fr, uFrost*uFrostLod);
else                        c0 = mix(bgFrost(uv, fr, uFrost*uFrostLod),
                                     bgFrost(base, fr, uFrost*uFrostLod), uFrostBend);
```

Default is **1**. `?frostbend=0` gives the old behaviour for comparison, and the knob is printed in
the copied config line only when it differs from the default, per the "every control is a URL
parameter" rule. Note this is a look decision, not a correctness one: the smear is real, and it is
most visible on a long pane at a high depth.

---

## 4. Drawing: one surface per draw call

The first working version looped over an array of surfaces inside the fragment shader. That is a trap:

- every pixel pays for every surface, because `glass()` gets inlined once per iteration;
- 24 surfaces was enough to lose the WebGL context outright on a software renderer.

Draw each surface as its **own scissored draw call** instead:

```js
gl.enable(gl.SCISSOR_TEST);
gl.scissor(x0, y0, x1-x0, y1-y0);
gl.uniform4f(U.panel, cx, cy, hx, hy);   // this surface, in p-space
gl.drawArrays(gl.TRIANGLES, 0, 3);       // one full-screen triangle
```

Two details that are easy to get wrong:

- **`discard` outside the shape.** The scissor is a *rectangle*; without `if(cov <= 0.002) discard;`
  the corners of the box re-composite a sharp backdrop over whatever was painted underneath, which
  shows up as dark squares around small overlay elements.
- **Clip children to their scroll container.** A shader-drawn knob inside an `overflow:auto` panel
  still has a viewport rect when it scrolls out, so it keeps painting glass over the page. Intersect
  each child's device-pixel box with the container's, and skip the draw when the intersection is
  empty.

Painter order is explicit: list surfaces big-to-small and draw in order. The list *is* the z-order.

---

## 5. Layering glass over DOM content

This is the part that decides whether the whole thing feels real, and it is an architecture question,
not a shader question.

**The constraint.** One canvas sits behind all the DOM. A shader can only blur what it can sample, and
it cannot sample the DOM. So glass drawn in that canvas can never blur *text* rendered above it — the
text sits on top and stays perfectly sharp no matter how frosted the glass is. Conversely, any CSS
`backdrop-filter` above the canvas blurs **everything beneath the element**, which includes the
canvas — so the glass blurs its own rim, its bevels and its handles.

You cannot have both with one canvas. You need a **depth band**:

| z | layer | what lives there |
|---|---|---|
| 0 | `#gl` canvas | backdrop photo + the panels that sit *under* other panels |
| 6 | card DOM | the text of those panels |
| 7 | `#frost` div | `backdrop-filter: blur(...)` — blurs the text behind the sheet |
| 8 | `#glf` canvas | the sheet's own glass: pane, handles, buttons |
| 9 | sheet DOM | the sheet's labels and sliders |
| 10 | floating buttons | icons above their own glass |

The front canvas draws with `uOverlay = 1`, which changes what `main()` outputs:

```glsl
if(uOverlay > 0.5){ outA = cov*uAlpha*uPanelA; col = glassColour*outA; }   // premultiplied
else             { col = mix(backdrop, glassColour, cov*uPanelA);          /* opaque canvas */ }
```

`uAlpha ≈ 0.9` keeps ~10% of the blurred layer visible through the pane, so it still reads as
translucent glass instead of an opaque card. **That alpha is what sells it.**

Two details in that branch are load-bearing. The colour is written **premultiplied**, and the context
is created with `premultipliedAlpha: true` — the browser's default path — because straight alpha
forces an extra conversion at composite time and thin bright rims are where that shows. And
`uPanelA`, the surface's own opacity, multiplies the alpha **in both branches**: it was once only on
the back canvas, so anything fading on the sheet (a scroll-edge fade, a closing drawer) stayed at full
strength until the scissor dropped it — it blinked instead of fading.

Two more pieces make it behave:

- **Position the blur layer to the sheet, and only enable it on real overlap.** On desktop the panels
  never overlap; the layer stays at `opacity:0` and the view is pixel-identical to the single-canvas
  build.
- **Fade the sheet's backdrop when it opens.** A card behind the sheet should step back — smaller,
  dimmer, out of focus — and its *glass* must fade with it. The shader reads each surface's computed
  `opacity` every frame and uses it as `uPanelA`, so CSS transitions and canvas glass stay in lockstep.

**How many canvases?** One per depth *band*, not per layer. Two covers almost every UI (content
below, chrome above); three if a sheet can open over a sheet. Each canvas is a separate WebGL context
(memory, and mobile browsers cap live contexts around 8–16), and each `backdrop-filter` is a
full-screen readback per frame. For more layers than that, move the blur into the shader — render the
scene to an offscreen framebuffer, blur it once into a texture, and let each glass layer sample it —
which costs the DOM text but scales without limit.

---

## 6. Chrome: sliders made of the same material

A slider is a DOM `<input type=range>` with an **invisible native thumb** (still hit-testable) plus a
positioned element that the shader paints glass into:

```css
input[type=range]::-webkit-slider-thumb{ background:transparent; border:0; }  /* keeps the hit area */
.slider .knob{ position:absolute; width:34px; height:22px; border-radius:99px; }
```

The knob is a **capsule**, so the shader's corner radius must be allowed to equal half the short side
(`r = min(uPanelR, min(b.x,b.y))`) — a `0.92` safety cap makes it a rounded rect that never quite
looks like a pill.

Two geometry traps:

- **The thumb cannot reach the track's ends.** The centre is `17px + (100% − 34px)·u`, not `u·100%`.
  Use that one expression for the track's fill stop *and* the knob's position, or the white line ends
  a few pixels away from the bead.
- **The input sits a couple of pixels inside its wrapper** (UA margin). Measure the input's rect in
  JS and write the knob's position in pixels; do not trust `%` in two different containing blocks.

The track's white fill runs to the thumb's centre and terminates in a small dot — the dot is DOM, so
it stays crisp above the glass.

**Scroll edges: clip inside the glass, then fade.** The sheet is a shell with `overflow:hidden` and an
inset scroller (`.pscroll`, 8px on phones) carries the content, so a half-scrolled row is cut *inside*
the pane instead of flush against its rim; the shader clips child surfaces to that same box. On top of
that sits a 16px ramp at each end, and it has to exist twice — `mask-image` on the scroller fades the
DOM, and `rectOf` applies the same ramp to each child surface's alpha, because the beads are canvas,
not DOM. Keep the band widths equal and the scroller's padding ≥ that band, or the first and last rows
sit permanently half-faded.

---

## Aliasing: why the blurb is clean and the sheet used to not be

Four separate causes, each found by reading pixels rather than looking at a screenshot.

**1. Never cap the render scale below `devicePixelRatio`.** The first build rendered at
`min(dpr, 2.5)`. On a 3x phone that is an 83% canvas, upscaled 1.2x by the compositor while the DOM
text beside it is drawn natively — every shader edge looks soft and stair-stepped, and nothing in the
shader can fix it. Render at `min(devicePixelRatio, 3)`, bounded only by a pixel budget per canvas.

**2. One coordinate system: the canvas' own `getBoundingClientRect()`.** Mapping DOM rects through
`innerWidth`/`innerHeight` while the canvas follows the *layout* viewport means the two disagree
whenever Safari's toolbars move, and every pane is scaled and shifted. Divide by the canvas box you
measured; `window.__map()` prints DOM size against drawn size per surface and they must agree.

**3. The two canvases are composited by different halves of the engine — that is the whole story.**
The blurb is drawn on `#gl`, below the DOM: its coverage is blended into the backdrop *inside the
shader* (`mix(backdrop, glass, cov)`), the canvas is exactly device resolution, and it is composited
1:1, so the ramp that was computed is the ramp that reaches the screen. The sheet and the round
button live on `#glf`, *above* the DOM, because they must frost the page without softening their own
rim; that layer only carries alpha and the browser does the final blend. Two consequences:

- A backing store larger than its CSS box is minified by the compositor with a plain bilinear sample
  and no mipmaps. That resampling lands on the brightest, highest-contrast feature in the page — the
  rim — and lays a fresh staircase on it. Supersampling the overlay made it *worse*, measurably, while
  the back canvas stayed clean. Keep the overlay at 1:1. If supersampling is ever needed, render to an
  offscreen FBO and do the downsample as a shader pass; do not hand the compositor a bigger canvas.
- Write the overlay **premultiplied** and create the context with `premultipliedAlpha: true` (the
  browser's default path). Straight alpha forces an extra conversion at composite time, and thin
  bright rims are exactly where that shows.

**4. In-shader, three things are worth their cost:**

- **Coverage: 4 SDF taps on a rotated quarter-pixel grid.** The analytic ramp is ~1 px wide, so on the
  45-degree part of a corner the coverage quantises — visible at any DPR. Four taps grade the
  boundary; the cost is three extra distance evaluations inside the scissor.
- **The normal's stencil belongs in device pixels** (1–2 px), not in CSS px. A floor of 2.6e-3 in
  p-space is ~2.2 CSS px — 6.6 device px on a 3x phone — and on a 22px bead that quantises the rim
  into bands along the curve. A rounded-rect SDF has a smooth gradient away from the medial axis, so
  a small stencil is safe.
- **Floor the specular gaussian to ~1.3 device px — and gate it to the rim.** At `rim 1.0px` the lip
  is 0.22·rimW ≈ 0.4 CSS px wide, i.e. thinner than a pixel, and strobes as it follows a curve.
  Widening it is right, but the wider tail then reaches `tr = 1`, the flat plateau, where the only
  modulator left is `lit` — which multiplies the SDF normal, whose interior value flips across each
  corner's medial axis. That prints the X / hourglass across the whole pane. The floor and the gate
  `1 - smoothstep(0.85, 1.0, tr)` are a pair: ship them together.

**How to check any of this.** Read the alpha ramp across an edge (values grading 0 → 230 over 2–3
device px, not 0 → 230 in one step), compare the upper and lower plateau brightness against the left
and right (an X shows up as a difference of ~20/255), and diff a surface's DOM rect against
`window.__map()`.

### The split stack is the default, not an upgrade

Assume the page will have a drawer. Every app shell that wants glass grows one — a settings panel, a
sheet, a popover, a search overlay — and the day it appears the single-canvas architecture is wrong.
Users say it plainly: *"glass surface overlap always happens, so make it the default implementation
instead of a single layer surface."* Scaffold the depth band from the first commit, and treat a
single-canvas page as the exception that has to be justified (no control ever opens over content).

**Surface contract.** A surface is a record, not an element. If it cannot fill all five fields it is
not ready to draw:

```
{ el,      // the DOM box that defines it
  role,    // "under" | "above"  -> decides which canvas paints it
  z,       // CSS paint order; draw lowest first, children after parents, floating buttons last
  clip,    // parent scroller, MANDATORY for any surface inside overflow:auto/hidden
  open(),  // false => rect zeroed, nothing drawn (closed drawer, scrolled-out row)
  alpha }  // per-surface multiplier; apply it on BOTH canvases
```

Four of those five exist to stop "errant panels": `role` stops a sheet being painted under its own
text, `z` stops the glass stacking opposite to the CSS, `clip` stops a row painting outside the panel
it scrolled out of, `open()` stops a slab appearing where the element is hidden.

**The covered content must recede, and the fade has to reach the shader.** While the sheet is open:
`transform:scale(.97)` about the top edge, `opacity:.5`, `filter:blur(.3px)`, ~220ms. That fade lives
on a wrapper element, so `getComputedStyle(child).opacity` still reports `1` — multiply the wrapper's
factor into each *under* surface's alpha explicitly, or the text fades while its glass stays solid and
the sheet looks pasted on. 0.3px of blur is the whole effect; 1.3px reads as the page dissolving.

**If the second context cannot be created, fall back — do not leave a hole.** A constrained driver can
return `null` from the second `getContext("webgl2")`, and the page then looks like the sheet was never
drawn. Assert it, hide the front canvas, and give the sheet a CSS `backdrop-filter` + ~72% scrim: a
worse material, but the sheet still covers what is behind it.

## Pitfalls: symptom → cause → rule

| Symptom | Cause | Rule |
|---|---|---|
| Seam / spine down the middle of a long shape | displacement from the SDF gradient flips across the medial axis | displace by a height field with a flat plateau; use the SDF normal only in the rim band |
| Rim corrugates / folds | push exceeded the monotonic limit of the sample map | cap push at `bevelW·0.26/curve` |
| Rainbow streaks along the canvas edges | chromatic offset by scaling the uv (offsets about the origin) | offset radially about `uv = 0.5` |
| Diagonal facets in a frosted pane | bilinear upsampling of a coarse mip | 16-tap disc over a pre-blurred level |
| Streaky rosette in a frosted pane | the blur helper dropped its lod argument, so every tap was sharp | verify the lod actually reaches `textureLod` |
| Bands following the bevel | frost radius / lod scaled by the distance field | frost is a flat plane: constant radius, constant lod, undisplaced uv |
| Frost looks like a blurry photo | blur without chroma drain and scatter | one slider: blur + desaturate + lit-side lift |
| X / hourglass across a *plain* pane at a thin rim (1px) | the specular lip's gaussian tail was widened by the device-pixel floor, so it survived to `tr=1` — the plateau — where the only modulator left is `lit`, which multiplies the SDF normal; that normal flips across each corner's medial axis | gate the rim bands to `1-smoothstep(0.85,1.0,tr)`: exactly zero in the plateau, untouched where the bands live |
| X / hourglass across a frosted pane | broad shading driven by the SDF normal (corner bisectors) | shade broad areas with a linear ramp across the shape |
| Dark squares around small overlay glass | scissor box corners re-composite the backdrop | `discard` outside the shape's coverage |
| Glass keeps painting after scrolling out of its panel | the canvas is fixed, the element's rect is not clipped | intersect with the scroll container's box each frame |
| The sheet blurs its own rim and handles | `backdrop-filter` on the element blurs the canvas beneath it | front canvas above the DOM, blur layer between them |
| Text behind glass stays perfectly sharp | the canvas is below the DOM and cannot sample it | put the blur above the text and the glass above the blur |
| Every pane is 15–20% too large and drifts up on iOS, fine on desktop | the surface mapping divides by `innerWidth`/`innerHeight` while the `position:fixed` canvas follows the layout viewport — the two disagree once Safari's toolbars are showing | map every surface through the **canvas's own `getBoundingClientRect()`** (`VIEW`), never through the window |
| Whole canvas looks soft / stair-stepped next to crisp text | DPR capped below `devicePixelRatio` (2.5 on a 3× phone), so the browser upscales the canvas 1.2× | render at `min(devicePixelRatio, 3)`, bounded by a ~6M-pixel budget per canvas |
| Small controls read as a hollow doubled ring | `bevelW` capped at `0.45 × shortSide`: on a 22px bead the two bevels (2 × 9.9px) meet in the middle and the plateau vanishes | cap at `0.30 × shortSide` — the plateau always survives, so the bead is a capsule, not a donut |
| The back-canvas glass looks clean but the sheet and the round button look stepped | the overlay canvas is composited by the browser over the DOM, and a backing store larger than its CSS box is minified by the compositor with plain bilinear sampling, no mips — resampling the brightest edge in the page, the rim. The back canvas is always 1:1 with the device and never resampled | keep the overlay at device resolution (`ss=1`); supersampling a DOM-composited layer needs an offscreen FBO and a box downsample, not a bigger canvas |
| The whole page shifts as you scroll on iOS | the *document* scrolls, so Safari collapses its chrome mid-gesture and the layout viewport — fixed elements included — re-resolves | lock `html{height:100%;overflow:hidden}` and scroll the body (`height:100dvh; overflow-y:auto`); the chrome then never animates and the viewport is one size for the session |
| A hard-edged tinted rectangle sits inside the sheet | the blur layer is composited even at frost 0, and its radius (22px) need not match the panel's (26px) | switch `backdrop-filter` off entirely below ~2% frost; set the layer's radius from the panel's computed style |
| Glass panels do not move with the page when you scroll; they sit still until the window is resized | the canvases are `position:fixed`, so glass is painted at screen coordinates — and nothing redraws during a scroll | redraw on every `scroll`/`wheel`/`touchmove` with a ~14-frame tail for momentum; park the loop when nothing changed; call a dirty-marker from every input (sliders, drawer toggle, `fonts.ready`, `ResizeObserver`). A fixed canvas with no frame loop is a page whose glass is bolted to the viewport |
| Some panels are missing entirely until you resize the window | the page drew once, before the fetched content or the fonts had settled, so those surfaces measured 0×0 and were skipped; only `resize` ever drew again | pump 3–4 frames at startup, redraw on `document.fonts.ready` and on a body `ResizeObserver`, then park |
| An automated check reports `opacity: 1` where the rule says `.5` | a hidden/occluded tab freezes CSS transitions (the computed value never leaves its start), while WebGL keeps running | set `el.style.transition='none'`, force a redraw, then re-read — never diagnose a layering bug from a frozen transition |
| The sheet is open but its contents show through, crisply | single canvas under the DOM; or a second canvas that failed to create and was never asserted | the depth band above; assert the front context and fall back to a CSS layer if it is null |

| A frosted scroll-edge pane stops dead at Safari's toolbar on one page, while another page visibly runs under it | one page owns the viewport (nested scroller, `height: 100dvh`) and clips at its own box; the other lets the document scroll, so iOS paints it under the bar | `viewport-fit=cover`, then `lvh` on **html, body and the shell together** — `100lvh` on the shell alone is clipped away by `body { height: 100%; overflow: hidden }` |
| The bottom pane is invisible on a phone but correct on the desktop | the shell is taller than the visible viewport by `lvh − dvh` (≈40px on an iPhone), so a pane anchored to the scroller's bottom spends that much of itself in the strip behind the bar | anchor to the **visible** edge instead: `bottom: calc(100lvh - 100dvh - N)`. No overhang, nothing hidden |
| Content hard-cuts where the pane ends, and pushing the far edge lower changes nothing | nothing paints below `lvh`: the document cannot scroll there and the scroller's ancestors clip at their own boxes | size the far edge to `lvh − dvh` at most, and spend everything else on **height**. Safari's toolbar floats *inside* `dvh`, so cover upward, never downward |
| The lit rim reads as a divider between two static blocks | at either extreme of a scroller nothing is crossing the boundary | hide the rim at `scrollTop 0` and at scroll end (`no-rim` on the edge element; scroll + resize + `ResizeObserver`) |

---

## Scroll-edge glass on phones: the four ways it goes wrong

Read this before tuning a scroll edge on iOS; it is the section that cost the most rounds to learn.

1. **`viewport-fit=cover` first.** Without it the layout ends above the chrome and there is nothing
   to paint into — safe-area insets stay `0px` and every "paint under the bar" change is invisible.
2. **`lvh`, and on all three boxes.** `svh` = smallest, `dvh` = tracks the chrome, `lvh` = includes
   the area behind it. `dvh` stops exactly where the bar begins, which is the hard stop. Setting
   `100lvh` on the shell alone does nothing while `html, body { height: 100% }` — that percentage is
   the *dynamic* height and `overflow: hidden` clips the difference.
3. **Anchor the pane to the visible edge, not to the scroller's bottom.** The two differ by
   `lvh − dvh`. A pane anchored with a negative `bottom` is spending its height on the strip behind
   the bar; a pane this small then disappears entirely. `bottom: calc(100lvh - 100dvh - N)` with
   `height: N` is the shape that works, and it is self-documenting.
4. **Keep the band small and let it be a band.** Once the pane is anchored correctly it does not need
   height to survive clipping — 30–40px reads as a clean scroll edge. Buying depth with a negative
   offset is buying surface that does not exist.

**Debug protocol** (an iPhone has no inspector without a Mac):

- ship `?debug=1` on day one, printing `inner`/`visual` viewport, `visualViewport.offsetTop`,
  `documentElement.clientHeight`, measured `100svh`/`100dvh`/`100lvh`, shell and body heights, and
  `env(safe-area-inset-bottom)`. `lvh − dvh` is the number every one of these bugs turns on
- read it as: `shell h == dvh` → the unit is not applying; `shell h == lvh` → applied, and what is
  left is **sizing**, not clipping
- never diagnose from a screenshot. Measure the element's box and the viewport together: a 56px pane
  whose edge sits 40px below the visible bottom leaves 16px on screen, which reads as a hard cut
  while nothing is clipped at all
- change one number per round trip and say which one moved; "lower the pane" can mean the top, the
  far edge, or the fade length, and all three are different knobs (`height` moves the top,
  `bottom` moves the far edge, `height − |bottom|` is the depth)

---

## For agents: the non-negotiables

If you are extending this file, these are the invariants. Breaking one produces something that looks
almost right, which is worse than broken.

1. **Displacement comes from a height field with a zero-weight plateau**, never from the raw SDF
   gradient.
2. **The SDF normal is used only inside the rim band** — specular and thin displacement. Never for
   diffuse or any full-surface shading.
3. **Frost is parameterised by frost alone.** Constant kernel radius, constant mip level, sampled at
   the undisplaced uv.
4. **Dispersion offsets radially about `uv = 0.5`.**
5. **One glass surface per draw call**, scissored to its box, with `discard` outside its coverage.
6. **Surfaces inside a scrolling container are clipped to it** every frame — and to the *inset*
   scroller, not the glass shell, so nothing is sliced by the rim.
7. **The painter order of the surface list *is* the z-order** — keep it in step with the CSS
   `z-index` values.
8. **Glass that must stay crisp sits on a canvas above the blur layer**, not below it.
9. **`uAlpha < 1` on the front canvas** — an opaque front canvas kills the illusion of depth.
10. **Per-surface alpha must be applied on *both* canvases.** The front branch originally wrote
    `cov*uAlpha` and ignored `uPanelA`, so anything faded on the sheet — a scroll-edge fade, a closing
    drawer — stayed at full strength until the scissor dropped it: it blinked instead of fading. The
    back canvas mixed `cov*uPanelA`, which is why the bug only showed above the DOM.
11. **A scroll-edge fade is two mechanisms, not one.** The scroller's `mask-image` fades the DOM; the
    glass is on a canvas and needs the same ramp applied per surface in `rectOf` (`FADE`, 16px). Ship
    them with the same band width and keep the scroller's padding ≥ that band, or the first and last
    rows sit permanently half-faded at rest.
12. **Port the material, not the demo — and never the backdrop.** The reusable unit is `glass()`, the
    per-surface draw, the rect mapping and the parameter set. The photos, the procedural field, the
    guide lines, the `?bg=` picker and the parallax are lab staging: see
    [Never copy the backdrop](#never-copy-the-backdrop) below. Both violations have already happened —
    a host page shipped with `img/bg2.jpg` behind it, and another with the parallax, which made the
    whole page breathe under the cursor.
14. **A fixed canvas must redraw while the page scrolls.** Glass is painted at screen coordinates, so
    the DOM scrolls out from under it. Without a frame loop the panels are welded to the viewport and
    only jump into place when something else triggers a draw. Redraw per scroll frame with a short
    tail, mark dirty from every mutation, and park the loop when nothing changed.
13. **Every new control must be a URL parameter too** (`?frost=`, `?recede=`, `?sheet=`, `?dpr=`,
    `?ss=`, `?inset=`, `?pad=`, `?bg=`, `?still=`, `?lite=`). It is the only way to hand a look to
    someone else or to reproduce a bug.

### Never copy the backdrop

The backdrop is staging. It exists so a lens has something to bend, it is not part of the technique,
and it is the first thing that gets carried across — a host page without a backdrop looks unfinished,
so the demo's own is the obvious thing to drop in. **Do not copy any of it:**

- `img/bg1.jpg … img/bg4.jpg`, or a symlink to this repo's `img/` directory;
- the procedural field body in `bg()`: its three colour lobes, `gridAA()`, and the two horizontal guide
  lines. Those lines are *measuring instruments* — a straight line through a lens is how refraction is
  proved at all — not decoration;
- the backdrop picker, its thumbnails and the `?bg=` token;
- the pointer/scroll parallax (`uPtr` → `uPar`). In a host page the entire UI drifts as the cursor
  moves, which reads as a bug, not as glass.

A host page brings a backdrop **it owns**, drawn by the same shader:

- same `bg()` signature, `uUseTex = 0`, colours from the host's own palette or data (its domains, its
  categories, its graph), a vignette, and per-pixel grain so an 8-bit gradient cannot band;
- no `uTime`, no `uPar`: a static field lets the frame park, so an idle page costs nothing;
- or no backdrop at all, with the page's own content as the backdrop.

Only the shader can supply it. A fragment shader cannot sample the DOM or a CSS gradient, so a CSS
backdrop is never refracted and the two layers visibly disagree — a hand-off that looks like a broken
shader and is really a layering mistake.

Check the absence instead of trusting the intention:

```
grep -c "img/" page.html        # must be 0
grep -n "uPar" page.html        # must be 0, or fed a constant 0
```

plus no image network requests, and no reference to a path outside the page's own directory.

**Then expect the material to look weaker, and plan for it.** Clear glass over a *smooth* field has
nothing to refract and nothing to tint from: the frost is a no-op, the rim is a 3px highlight on
near-black, and a large panel reads as bare text while a small bar or pill still reads fine. This is
the physics working, not a tuning miss, and it is the moment people reach for rim width, frost, or a
baked per-surface wash — none of which fixes it, and the last one produces the "this panel has a
colour, it isn't pure glass" complaint. Two honest remedies:

- give the host backdrop **low-frequency structure derived from the host's own data** (a graph, a
  spread of areas), so every surface has something to bend;
- or keep glass on **floating chrome** — a bar, a capsule, a round button — and let content panels be
  flat.

Decide which before writing the page, and say which in the README.

Verification habits that paid for themselves here:

- **Copy settings must be generated from a table, never hand-written**: the template silently
  dropped every knob added after it (`inset`, `pad`, `ss`), and the backdrop was never in it, so a
  tuned look came back missing half its values.
- `?debug=1` prints the canvas box, the window box and the effective scale — the fastest way to see a
  viewport disagreement on a device you cannot attach a debugger to.
- `window.__map()` returns every surface as `{dom, css, a}`: the DOM size, the size the shader will
  draw, and the alpha it will use (opacity × scroll fade). `dom` and `css` must agree to two decimals;
  if they do not, the mapping is wrong, not the material.
- `?still=1` renders one frame — cheap for screenshots and for comparing two settings.
- Read back computed values (opacity, filter, knob offsets) instead of eyeballing a screenshot;
  transitions make an immediate read lie.
- `node --check` on the extracted script catches the self-inflicted bracket errors before the browser
  does.

---

## Controls

Every knob is exposed both in the drawer and as a query parameter.

| Param | Range | Default | What it does |
|---|---|---|---|
| `rim` | 0.5–8 px | 1.0 | width of the specular band |
| `dep` | 0–0.14 | 0.140 | refraction depth |
| `bevel` | 4–90 px | 28 | plateau→bevel width (the "tray") |
| `curve` | 0.5–4 | 1.00 | fillet profile exponent |
| `frost` | 0–1 | 0 | blur + chroma drain + scatter, one slider |
| `fill` | 0–0.30 | 0.060 | how much white-blue is mixed into the pane |
| `ca` | 0–1 | 0.42 | dispersion / rim tint |
| `aa`,`ai` | 0–360°, 0–3.5 | 94°, 0.85 | key light angle and intensity |
| `ba`,`bi` | 0–360°, 0–3.5 | 265°, 0.45 | fill light angle and intensity |
| `dpr` | 0.75–4 | `min(devicePixelRatio, 3)` | render scale (lower it on slow machines) |
| `ss` | 1–3 | 1 | supersampling of the glass layer only — see the aliasing section before raising it |
| `inset` | 0–4 px | 1 | the drawn silhouette is inset this far inside its layout box |
| `pad` | 0–24 px | 8 | scissor padding, so the rim's outer AA ramp is never cut |
| `still` | flag | — | draw one frame and stop |
| `lite` | flag | — | disable CSS backdrop filters (software rendering) |
| `recede` | 0–8 px | 0.3 | blur applied to the card behind an open sheet |
| `sheet` | 0–10 px | frost×5 | blur of the sheet's own backdrop |
| `bg` | `bg1`–`bg4`, `grid` | `bg2` | preview backdrop — an environment, not part of the material |

---

## Performance

- One full-screen triangle per surface, scissored, so cost scales with the *area of glass*, not the
  number of surfaces.
- Frost is the expensive path: 16 texture fetches per glass pixel. It is free at `frost=0`.
- Two WebGL contexts. The second one only exists so the sheet can be composited above the DOM.
- `backdrop-filter` on the sheet is a full-screen blur pass per frame. It is the first thing to drop
  on a slow device (that is what `?lite=1` does).
- On a software renderer (CI, headless), `?dpr=0.5&lite=1&still=1` is about the only combination that
  stays interactive.

---

No dependencies, no build step, one file.
