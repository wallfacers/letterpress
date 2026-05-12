# Pattern 9 deep-dive: Animation sandbox

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the live stage with the toggleable interaction, the runtime `--ease` token swap that retunes every transition at once, the choreography of nested delays that turns one click into a five-beat micro-celebration, the CSS-only confetti that costs zero JS, the keyframe timeline that documents the choreography, and the dark-pre copy-paste snippet that lets the design hand off straight to engineering.

## The principle: tune the motion in the place you can feel it

A motion design lives or dies on milliseconds and easing curves you can't read off a spec. A 280ms transition feels alive; the same transition at 600ms feels broken. A `cubic-bezier(0.34, 1.56, 0.64, 1)` overshoot feels like a tiny win; `linear` feels like a checkbox toggled on a tax form. You cannot pick these values from a list — you have to watch them happen, ideally side by side, on the actual UI element you're tuning.

This pattern is the workbench for that work. One real, clickable instance of the component lives on a stage; a small side panel swaps the easing curve at runtime by writing to a CSS custom property; a horizontal timeline documents the choreography so the designer can see *why* the motion lands; and a dark code block at the bottom is exactly what an engineer needs to paste into a stylesheet. The artifact does one job — tune one micro-interaction — and it does it with no scroll, no tabs, no modal.

## Page shell

A single centered column, 1080px wide, with four stacked sections: header, the bench (stage + easing panel side by side), the keyframe timeline, and the copy-paste snippet.

```html
<body>
<div class="wrap">

  <header>
    <div class="eyebrow">Birchline / prototype / micro-interaction</div>
    <h1>Task completed</h1>
    <p class="sub">
      A single click should feel like a tiny win. Circle fills, check draws,
      label strikes, a small burst, then the row quietly steps back. Click
      the row to play; click again to reset.
    </p>
  </header>

  <div class="bench">
    <div class="stage"> ... </div>
    <aside class="panel"> ... </aside>
  </div>

  <section class="timeline"> ... </section>
  <section class="snippet"> ... </section>

</div>
<script> ... </script>
</body>
```

```css
:root {
  --ivory: #FAF9F5;
  --slate: #141413;
  --clay: #D97757;
  --oat: #E3DACC;
  --olive: #788C5D;
  --gray-50: #F0EEE6;
  --gray-200: #D1CFC5;
  --gray-500: #87867F;
  --gray-800: #3D3D3A;
  --white: #ffffff;
  --serif: ui-serif, Georgia, "Times New Roman", serif;
  --sans: system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
  /* swapped at runtime by the easing panel */
  --ease: cubic-bezier(0.34, 1.56, 0.64, 1);
}
* { box-sizing: border-box; }
html, body {
  margin: 0;
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  font-size: 14px;
  line-height: 1.5;
}
.wrap {
  max-width: 1080px;
  margin: 0 auto;
  padding: 48px 32px 64px;
}
header { margin-bottom: 28px; }
.eyebrow {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
}
h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 30px;
  letter-spacing: -0.01em;
  margin: 6px 0 4px;
}
.sub {
  color: var(--gray-500);
  max-width: 560px;
}
```

The `--ease` variable on `:root` is the load-bearing trick of the whole page. Every transition and animation on the page references `var(--ease)`; when the user clicks an easing-curve preset, JS rewrites that one variable, and every motion on the page retunes simultaneously. No JS animation library, no per-element class swaps — just a single CSS custom property change cascading through the stylesheet.

The header is conventional: mono eyebrow ("Birchline / prototype / micro-interaction") frames the artifact as a prototype in a project; serif h1 names the interaction in plain language ("Task completed"); a single-paragraph sub-line in `var(--gray-500)` describes the choreography in beats, ending with the play instruction. The 560px max-width on `.sub` keeps the prose line length readable even though the page below it runs to 1080px.

## The bench: stage on the left, easing panel on the right

```css
/* ---------- layout ---------- */
.bench {
  display: grid;
  grid-template-columns: 1fr 240px;
  gap: 24px;
  align-items: start;
}
.stage {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  height: 360px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}
.hint {
  position: absolute;
  bottom: 14px;
  left: 50%;
  transform: translateX(-50%);
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
}
```

The grid is `1fr 240px` — the stage stretches to fill, the panel is fixed-width because the easing-curve presets need a specific amount of room and no more. `align-items: start` keeps the panel anchored to the top of the row even if the stage grows taller; without it the panel would vertically center against the 360px stage and look untethered.

The stage is 360px tall — generous enough that the confetti burst (which travels up to 34px from the row) has room to play out without clipping, and `overflow: hidden` keeps anything that does escape from spilling onto the page. The component sits dead-center via flex, with a small mono `.hint` ("click to toggle") absolutely positioned at the bottom — a quiet pointer for the first-time viewer that doesn't crowd the staged element.

## The task row — the component being animated

```html
<div class="stage">
  <div class="task" id="task">
    <div class="check">
      <svg viewBox="0 0 16 16"><path d="M3 8.5 L6.5 12 L13 4.5"/></svg>
    </div>
    <span class="label">Send weekly digest</span>
    <span class="due">Fri</span>
    <div class="confetti c1"></div>
    <div class="confetti c2"></div>
    <div class="confetti c3"></div>
    <div class="confetti c4"></div>
    <div class="confetti c5"></div>
    <div class="confetti c6"></div>
  </div>
  <div class="hint">click to toggle</div>
</div>
```

```css
/* ---------- the task row ---------- */
.task {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 18px;
  border: 1.5px solid var(--gray-200);
  border-radius: 8px;
  background: var(--white);
  width: 360px;
  max-height: 64px;
  position: relative;
  transition: max-height 280ms var(--ease) 600ms,
              opacity 280ms var(--ease) 600ms,
              padding 280ms var(--ease) 600ms,
              border-color 200ms var(--ease);
  cursor: pointer;
  user-select: none;
}
.task:hover { border-color: var(--gray-500); }
```

Notice the transition on `.task` already encodes the *delay* — `max-height`, `opacity`, and `padding` all transition with a 600ms delay, but `border-color` transitions immediately. That tells you the choreography before you read another line: the row hover-feedback is instant, but the row's "step back" (collapse + fade) waits until 600ms after the click so the celebration in front of it gets to finish. The `max-height` rather than `height` lets the row shrink without us having to know its real height up front; `user-select: none` keeps a double-click from accidentally selecting the label text while toggling.

`width: 360px` is a deliberate choice — wide enough to look like a real product row, narrow enough that the confetti particles (which fan out 6–30px from the check on the left edge) read as a burst rather than an asymmetric drift.

### The check circle

```css
.check {
  flex: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 1.5px solid var(--gray-500);
  background: var(--white);
  position: relative;
  transition: background 180ms var(--ease),
              border-color 180ms var(--ease),
              transform 260ms var(--ease);
}
.check svg {
  position: absolute;
  inset: 0;
  margin: auto;
  width: 14px;
  height: 14px;
}
.check path {
  stroke: var(--white);
  stroke-width: 2.5;
  stroke-linecap: round;
  stroke-linejoin: round;
  fill: none;
  stroke-dasharray: 20;
  stroke-dashoffset: 20;
  transition: stroke-dashoffset 220ms var(--ease) 80ms;
}
```

The empty state is a hollow circle with a 1.5px gray-500 border on a white background. The check SVG is *always* in the DOM, sized 14×14 inside the 24px circle — it's invisible at rest because `stroke-dashoffset: 20` slides the stroke entirely outside its visible path (the dash length is also 20, so the gap covers the whole stroke). When `.task.done` flips the offset to `0`, the stroke slides into view from start to end over 220ms — the classic "drawing" effect, but achieved purely with CSS and the `stroke-dasharray`/`stroke-dashoffset` pair. The 80ms delay on this transition means the check starts drawing 80ms *after* the click, giving the circle's color flash room to lead.

The SVG path is `M3 8.5 L6.5 12 L13 4.5` — three points: down-stroke from upper-left, then up-stroke to upper-right. The stroke is `var(--white)` because once the circle fills with olive, white is what makes the check pop.

### The label and the strikethrough

```css
.label {
  position: relative;
  font-size: 15px;
  color: var(--slate);
  transition: color 200ms var(--ease) 120ms;
}
.label::after {
  content: "";
  position: absolute;
  left: 0;
  top: 52%;
  height: 1.5px;
  width: 0;
  background: var(--gray-500);
  transition: width 240ms var(--ease) 120ms;
}
```

The strikethrough is a `::after` pseudo-element. At rest, `width: 0` makes it invisible; when `.task.done` sets it to `100%`, the pseudo grows from left edge to full width over 240ms. The 120ms delay on both the label color fade and the strikethrough means *they happen together*, 40ms after the check starts drawing — a subtle staggered cascade that reads as deliberate choreography rather than three things firing at once.

`top: 52%` rather than `50%` is the tiny optical adjustment that makes a horizontal rule look "centered" on a line of text — true 50% lands above the visual midline because letterforms hang below their baseline.

### The due-date chip

```css
.due {
  margin-left: auto;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  background: var(--gray-50);
  border: 1.5px solid var(--gray-200);
  padding: 3px 8px;
  border-radius: 8px;
  transition: opacity 200ms var(--ease) 120ms;
}
```

`margin-left: auto` pushes the due chip to the right edge of the flex row, opposite the check. When the task completes, the chip fades to `opacity: 0.35` — not gone, just stepped back. The 120ms delay keeps it in sync with the label changes, so the entire right side of the row dims as one beat.

## Confetti — six particles, CSS only

```css
/* confetti — six particles, css-only, driven by .done on the row */
.confetti {
  position: absolute;
  left: 22px;
  top: 50%;
  width: 6px;
  height: 6px;
  border-radius: 2px;
  opacity: 0;
  pointer-events: none;
}
.confetti.c1 { background: var(--clay);  }
.confetti.c2 { background: var(--olive); }
.confetti.c3 { background: var(--oat);   }
.confetti.c4 { background: var(--clay);  }
.confetti.c5 { background: var(--olive); }
.confetti.c6 { background: var(--gray-800); }
```

Six particles, each a 6×6 square with `border-radius: 2px` (slightly rounded, so they read as confetti chips rather than pixels). They start invisible (`opacity: 0`), positioned at `left: 22px; top: 50%` — that's right on top of the check circle. They are non-interactive (`pointer-events: none`) so clicks pass through them to the task row beneath.

Colors cycle through the brand palette — two clay, two olive, one oat, one gray-800. The gray-800 chip is the trick: it's the dark "accent" that prevents the burst from reading as monochrome celebration, and because it's the same dark as the slate text, the burst feels rooted in the existing palette.

```css
.task.done .confetti { animation: pop 520ms var(--ease) 200ms forwards; }
.task.done .confetti.c1 { --dx: -28px; --dy: -22px; --rot:  40deg; }
.task.done .confetti.c2 { --dx:  -6px; --dy: -34px; --rot: -60deg; }
.task.done .confetti.c3 { --dx:  18px; --dy: -26px; --rot:  90deg; }
.task.done .confetti.c4 { --dx:  30px; --dy:  -4px; --rot: -30deg; }
.task.done .confetti.c5 { --dx: -24px; --dy:  14px; --rot:  20deg; }
.task.done .confetti.c6 { --dx:  12px; --dy:  22px; --rot: -80deg; }
@keyframes pop {
  0%   { opacity: 0; transform: translate(0, 0) rotate(0) scale(0.6); }
  15%  { opacity: 1; }
  100% { opacity: 0; transform: translate(var(--dx), var(--dy)) rotate(var(--rot)) scale(1); }
}
```

The choreography lives in three pieces: a single shared keyframe (`pop`) that maps from `(0, 0)` to `(var(--dx), var(--dy))`, six per-particle declarations that set the destination vector, and a 200ms delay on the animation so the burst lands *after* the check completes drawing and the strikethrough is mid-sweep.

This is the elegant move: rather than six keyframe blocks (one per particle), there's *one* keyframe that reads its destination from CSS custom properties scoped to each particle. The `c1` chip flies to `(-28px, -22px)` with a 40deg rotation; `c2` arcs straight up to `(-6px, -34px)` with a counter-rotation; the six destinations together form a rough circle of varied trajectories, none of them too symmetric to look mechanical.

Each particle also scales from 0.6 to 1.0 as it travels, and fades from 0 at start to 1 at 15% of the animation, then back to 0 at the end. The early `opacity: 1` keyframe means the particles snap into view almost immediately, then drift to their destination while fading — they don't ease *in*, they pop in and ease out. That asymmetry sells the "burst" feel; a symmetric fade would look like a gentle blossom rather than confetti.

520ms with a 200ms delay means the burst finishes at 720ms — comfortably before the row's 600ms-delayed collapse begins to take effect at around 880ms (600ms + 280ms transition). The timing leaves a small gap where the celebration is over but the row hasn't yet stepped back, which reads as a moment of completion rather than a continuous animation.

## The done-state cascade

```css
/* ---------- done state ---------- */
.task.done .check {
  background: var(--olive);
  border-color: var(--olive);
  transform: scale(1.12);
  animation: settle 380ms var(--ease) forwards;
}
@keyframes settle {
  0%   { transform: scale(0.8); background: var(--clay); border-color: var(--clay); }
  55%  { transform: scale(1.18); }
  100% { transform: scale(1); background: var(--olive); border-color: var(--olive); }
}
.task.done .check path { stroke-dashoffset: 0; }
.task.done .label { color: var(--gray-500); }
.task.done .label::after { width: 100%; }
.task.done .due { opacity: 0.35; }
.task.done {
  max-height: 44px;
  padding-top: 8px;
  padding-bottom: 8px;
  opacity: 0.6;
}
```

The `settle` keyframe is the signature of the whole interaction and worth reading carefully:

- **0%** — the circle is at 80% scale, painted clay (warm orange). This is the "flash" — a moment of warm, attention-grabbing color.
- **55%** — peaks at 118% scale, color in transition. The overshoot is what makes the motion feel springy without needing a spring physics library.
- **100%** — settles at 100% scale, painted olive (calm green). The flash is gone; the final state is calm.

This is a deliberate two-color story: the *act* of completing is warm (clay), the *state* of being complete is calm (olive). Most checkbox animations skip the flash and go straight to green; this one uses the brief clay moment to make the completion feel like an event, then settles to the steady-state color so the completed row reads as inert when you look at it later.

The `animation` (with `forwards`) lives alongside a `transition` on the same `.check` element — the animation runs the springy color/scale path, and the transition handles the simpler color reset when `.task.done` is removed. The two coexist cleanly because they target different properties at different moments.

The row's `max-height: 44px` collapse (from 64px) with `padding-top: 8px; padding-bottom: 8px` (from 14px 18px) is the "step back" — a 20px height reduction over 280ms with a 600ms delay. The `opacity: 0.6` fade happens on the same timeline. Together they tell the user "this task is no longer the focus; it's done, you can move on" — without removing the row from the DOM.

## The easing panel

```html
<aside class="panel">
  <h2>Easing</h2>
  <p>Swaps <code>--ease</code> across every transition so you can feel the difference.</p>
  <button class="ease-btn" data-ease="linear">
    Linear
    <code>linear</code>
  </button>
  <button class="ease-btn" data-ease="cubic-bezier(0.16, 1, 0.3, 1)">
    Ease-out
    <code>cubic-bezier(.16, 1, .3, 1)</code>
  </button>
  <button class="ease-btn active" data-ease="cubic-bezier(0.34, 1.56, 0.64, 1)">
    Spring
    <code>cubic-bezier(.34, 1.56, .64, 1)</code>
  </button>
</aside>
```

```css
/* ---------- easing panel ---------- */
.panel {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  padding: 18px;
}
.panel h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 16px;
  margin: 0 0 4px;
}
.panel p {
  margin: 0 0 14px;
  font-size: 12px;
  color: var(--gray-500);
}
.ease-btn {
  display: block;
  width: 100%;
  text-align: left;
  background: var(--gray-50);
  border: 1.5px solid var(--gray-200);
  border-radius: 8px;
  padding: 10px 12px;
  margin-bottom: 8px;
  font-family: var(--sans);
  font-size: 13px;
  color: var(--slate);
  cursor: pointer;
}
.ease-btn:hover { border-color: var(--gray-500); }
.ease-btn.active {
  border-color: var(--clay);
  background: #FBF1EC;
}
.ease-btn code {
  display: block;
  font-family: var(--mono);
  font-size: 10px;
  color: var(--gray-500);
  margin-top: 2px;
}
```

Three preset buttons stacked vertically: Linear, Ease-out, Spring. Each button has a plain-English name on top and the actual `cubic-bezier(...)` value in a small mono `code` block below — so the designer browsing presets sees both the human label *and* the raw value they'll need to copy into code. The active button is marked with a clay border and the lightened clay tint `#FBF1EC` (an off-white pink, calm enough not to compete with the white panel above it).

The presets are not arbitrary — they form a three-point taxonomy of motion:

- **Linear** is the control. It's there so you can feel how dead motion looks compared to either curve.
- **Ease-out** (`cubic-bezier(0.16, 1, 0.3, 1)`) is the safe choice — fast start, gentle landing, no overshoot. Most product motion lives here.
- **Spring** (`cubic-bezier(0.34, 1.56, 0.64, 1)`) is the personality choice. The `1.56` second control point pulls the curve *above* `y = 1`, creating overshoot — the circle scales past 1.18 before settling, the confetti shoots farther than `var(--dx)`/`var(--dy)` would suggest before snapping back. This is what makes the interaction feel like a "tiny win" rather than a system acknowledgment.

The default is Spring (it carries the `.active` class in markup), because the designer's point is *use this one* — but they've left Linear and Ease-out in so you can test that belief yourself.

## The keyframe timeline

```html
<section class="timeline">
  <h2>Keyframes</h2>
  <div class="track">
    <div class="key k1"><em>fill</em><span>0ms</span></div>
    <div class="key k2"><em>check</em><span>80ms</span></div>
    <div class="key k3"><em>strike</em><span>120ms</span></div>
    <div class="key k4"><em>confetti</em><span>200ms</span></div>
    <div class="key k5"><em>collapse</em><span>600ms</span></div>
  </div>
</section>
```

```css
/* ---------- timeline ---------- */
.timeline {
  margin-top: 28px;
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  padding: 22px 22px 30px;
}
.timeline h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 16px;
  margin: 0 0 18px;
}
.track {
  position: relative;
  height: 2px;
  background: var(--gray-200);
  margin: 20px 8px 0;
}
.key {
  position: absolute;
  top: -5px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--clay);
  border: 1.5px solid var(--white);
  box-shadow: 0 0 0 1.5px var(--clay);
  transform: translateX(-50%);
}
.key span {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  white-space: nowrap;
  font-family: var(--mono);
  font-size: 10px;
  color: var(--gray-800);
}
.key em {
  position: absolute;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  white-space: nowrap;
  font-style: normal;
  font-size: 11px;
  color: var(--gray-500);
}
.k1 { left: 0%;   }
.k2 { left: 13%;  }
.k3 { left: 20%;  }
.k4 { left: 33%;  }
.k5 { left: 100%; background: var(--olive); box-shadow: 0 0 0 1.5px var(--olive); }
```

A horizontal track with five keys positioned by percentage, each annotated with a label *above* the track (the beat — fill, check, strike, confetti, collapse) and a timestamp *below* (the millisecond value). The final key — `collapse` at 600ms / 100% — is painted olive instead of clay, signalling that the row has reached its resting state. Every other key is clay, the "active" color of the celebration sequence.

The trick that makes the keys read as a single visual unit is the double-stroke: a 1.5px white border *inside*, then a `box-shadow: 0 0 0 1.5px var(--clay)` outside. That gives each dot a clay ring with a tiny white halo, which separates it visually from the gray track behind it.

The percentage positions (`0%`, `13%`, `20%`, `33%`, `100%`) are not exactly proportional to the timestamps — they're spaced for legibility. The first four events happen in the first 200ms, which is 33% of the total 600ms; if they were laid out proportionally, the four labels would crash into each other on the left third of the track. Bumping them out to `0/13/20/33%` gives each label `em` enough room to breathe while still grouping them visually on the left side of the track, opposite the collapse-at-100% key on the right.

Reading the timeline tells the choreography in one glance: four fast, overlapping events (fill / check / strike / confetti at 0 / 80 / 120 / 200ms) followed by a long quiet pause and then the row stepping back at 600ms. Designers and engineers can both look at this and know exactly what the interaction does without watching it play.

## The snippet — dark code block, hand-off ready

```html
<section class="snippet">
  <h2>Copy-paste CSS</h2>
<pre><span class="c">/* circle: clay flash, settle to olive with spring overshoot */</span>
<span class="k">.task.done .check</span> {
  animation: settle 380ms <span class="v">cubic-bezier(.34,1.56,.64,1)</span> forwards;
}
<span class="k">@keyframes settle</span> {
  0%   { transform: scale(.8);  background: <span class="v">#D97757</span>; }
  55%  { transform: scale(1.18); }
  100% { transform: scale(1);   background: <span class="v">#788C5D</span>; }
}

<span class="c">/* checkmark draws via stroke-dashoffset, 80ms delay */</span>
<span class="k">.check path</span>        { stroke-dasharray: 20; stroke-dashoffset: 20;
                     transition: stroke-dashoffset 220ms var(--ease) 80ms; }
<span class="k">.task.done path</span>    { stroke-dashoffset: 0; }

<span class="c">/* strikethrough grows left → right */</span>
<span class="k">.label::after</span>      { width: 0; transition: width 240ms var(--ease) 120ms; }
<span class="k">.task.done .label::after</span> { width: 100%; }

<span class="c">/* row steps back after the celebration */</span>
<span class="k">.task.done</span>         { max-height: 44px; opacity: .6;
                     transition-delay: 600ms; }</pre>
</section>
```

```css
/* ---------- snippet ---------- */
.snippet {
  margin-top: 28px;
}
.snippet h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 16px;
  margin: 0 0 10px;
}
pre {
  background: var(--gray-800);
  color: var(--gray-50);
  border-radius: 12px;
  padding: 18px 20px;
  font-family: var(--mono);
  font-size: 12px;
  line-height: 1.7;
  overflow-x: auto;
  margin: 0;
}
pre .c { color: var(--gray-500); }
pre .k { color: var(--clay); }
pre .v { color: #B8C99D; }
```

A dark code block — `gray-800` background, `gray-50` text — using three inline-class syntax highlights: `.c` for comments (gray-500), `.k` for selectors (clay), and `.v` for values (a muted leaf-green `#B8C99D`). The block deliberately reproduces only the essential four rules — settle keyframe, checkmark draw, strikethrough, row collapse — not the full stylesheet. This is what makes the artifact a *handoff*: an engineer can read this and have everything they need to reconstruct the interaction, and a designer can read this and verify their intent survived translation.

The dark background is intentional — it visually marks the snippet as "code, not content", and the contrast against the ivory page makes it the obvious thing to copy. The clay-on-dark for selectors and leaf-green for values together cite the same palette used in the interaction itself, so the code block feels like part of the same design system rather than a generic syntax-highlighted box.

## JavaScript — the whole thing in 15 lines

```html
<script>
  var task = document.getElementById('task');
  task.addEventListener('click', function () {
    task.classList.toggle('done');
  });

  var root = document.documentElement;
  var buttons = document.querySelectorAll('.ease-btn');
  buttons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      buttons.forEach(function (b) { b.classList.remove('active'); });
      btn.classList.add('active');
      root.style.setProperty('--ease', btn.dataset.ease);
    });
  });
</script>
```

Two handlers, total. The first toggles `.done` on the task row — that one class flip drives the entire five-beat choreography because CSS knows what to do with it. The second walks the easing buttons: on click, clear `.active` from all, set it on the clicked one, and write the new easing value to `--ease` on `:root`. That `setProperty` call is what retunes every transition on the page simultaneously.

There is no animation library. There is no requestAnimationFrame. There is no state machine. The motion lives entirely in CSS, and JS exists only to flip a class and write a variable. That's the whole reason this pattern is fast to build and fast to iterate — every change is a CSS tweak, reloaded instantly.

## Interaction model

Click the row once: it transitions to `.done`, the choreography plays, the row collapses and dims.

Click it again: `.done` is removed; every transition runs *in reverse* automatically. The check stays drawn until `stroke-dashoffset` slides back to 20 over 220ms; the circle un-fills; the strikethrough retracts from 100% to 0; the row grows back from 44px to 64px. The confetti animation does *not* play in reverse — animations only run forward when their trigger class is added — and that's correct: confetti is a celebration, and reversing it would look bizarre. By using `animation` for the confetti and `transition` for everything else, the choreography is designed to be elegant in both directions.

The 600ms delay on the row's collapse means that when you reset, the row's `max-height` doesn't start growing back until 600ms after the click. This is a small flaw in the symmetry — on undo, you'd want the row to expand *first* and the check to un-draw *after*. The simplest fix is to swap the transition delays between the `.task` rule and a `.task:not(.done)` rule, but for a tuning sandbox where the goal is feeling the motion in one direction, the trade-off is fine.

## Common variations

- **More than three presets** — the panel scales to five or six easing curves before it starts feeling crowded at 240px wide. Past that, switch the panel to a 2-column inner grid, or move it below the stage as a horizontal strip.
- **Slider for duration** — replace the easing buttons with a range input bound to a `--dur` custom property. Same architecture: one CSS variable, every transition references it, JS writes to `:root`. Pair with mono value readouts beside each slider.
- **Multiple interactions on one page** — stack benches vertically with mono section headers ("Task complete", "Task delete", "Task assign"). Each bench has its own stage, panel, timeline, and snippet — no cross-coupling needed.
- **Different micro-interactions** — the choreography (circle settle, stroke draw, line grow, confetti burst, row collapse) generalizes to any "thing happens" moment: send button → flying envelope, save → pulse + checkmark, delete → red flash then collapse. Keep the timeline-of-keyframes pattern; designers will read it the same way regardless of the motion.
- **Reduced-motion fallback** — wrap the whole done-state block in `@media (prefers-reduced-motion: no-preference)` and provide a stripped-down version (instant color change, no scale, no confetti, no collapse delay) for users who request less motion. Worth doing before handoff; easy to add to the snippet.

## What this pattern is *not* for

- **Comparing radically different motion approaches side by side** — use Pattern 2 (Visual Design Directions) with four stages showing four different micro-interactions (subtle / bouncy / instant / explosive). This pattern is about tuning *one* interaction, not picking between philosophies.
- **Documenting a finished motion system** — use Pattern 7 (Living Design System) with sections for tokens and easing curves. The sandbox is for the active tuning session; the design system is the snapshot after the tuning is done.
- **Building a real animation editor** — if the user needs to drag bezier handles, scrub a timeline, or export frame-by-frame, that's a custom tool, not a sandbox. This pattern's discipline is *one component, three presets, one snippet*; anything more is a different artifact.
