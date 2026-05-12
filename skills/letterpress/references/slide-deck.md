# Pattern 13 deep-dive: Arrow-key slide deck

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the scroll-snap-driven slide shell (no `display: none` toggling, the browser's native snap engine does the work), the IntersectionObserver that keeps the counter honest, the keyboard model that treats Space/ArrowDown/ArrowRight as one intent, the six canonical slide archetypes (title, dotted list, progress list, metrics + sparkline, inverted decision card, next-week pipeline), and the typography choices (clamp() heading sizes, 780px content cap, mono eyebrows) that hold the deck together.

## The principle: a slide is a section, the deck is a document

Most "presentation tool" output goes wrong by trying to imitate Keynote — slide objects, transition engines, layout panels. A markdown-shaped deck doesn't need any of that. Each slide is just a `<section>` sized to the viewport. The page scrolls. CSS scroll-snap forces it to land on slide boundaries. Arrow keys and Space scroll programmatically. That's the whole architecture, and it inherits accessibility, deep-linking, printability, and "open in any browser" for free.

The canonical example is a Friday status deck for a platform-engineering team — six slides, four minutes, one decision to extract from the room. Titles are short enough to read at a glance, supporting copy is capped at ~520px so it never becomes a wall, one inverted slide marks the moment that needs attention, and a metrics slide does numbers + a single sparkline rather than a dashboard. The deck reads like a memo paced by the spacebar.

## Page shell

The shell is the slide stack, a fixed counter overlay, and the script that wires keyboard + IntersectionObserver. Each slide is a flex-centered section sized to `100vw` × `100vh`.

```html
<body>
  <section class="slide title-slide" id="s1">
    <div class="slide-inner">…</div>
  </section>
  <section class="slide" id="s2">
    <div class="slide-inner">…</div>
  </section>
  <!-- … sN -->

  <div id="counter">1 / 6</div>

  <script>(function(){ /* nav + observer */ })();</script>
</body>
```

Body-level styles enable smooth scrolling and the scroll-snap behavior:

```css
* { margin: 0; padding: 0; box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  font-family: var(--sans);
  background: var(--ivory);
  color: var(--slate);
  -webkit-font-smoothing: antialiased;
  scroll-snap-type: y mandatory;
  overflow-x: hidden;
}
```

`scroll-snap-type: y mandatory` on the body is the load-bearing line — vertical scrolling must end on a snap target, no in-between. Slides declare themselves as targets with `scroll-snap-align: start` and `scroll-snap-stop: always`, so any scroll input (wheel, touch, keyboard, programmatic) settles on exactly one slide and the user can't flick past one accidentally. `scroll-behavior: smooth` on `<html>` makes `scrollIntoView()` animate rather than jump, so keyboard navigation gets a frame-perfect transition without a single line of animation CSS.

## Design tokens

The deck uses the standard letterpress palette and three font stacks. These are scoped to `:root` so the slides can flip backgrounds (see the `.invert` slide) without redefining anything:

```css
:root {
  --ivory:   #FAF9F5;
  --slate:   #141413;
  --clay:    #D97757;
  --oat:     #E3DACC;
  --olive:   #788C5D;
  --gray-150:#F0EEE6;
  --gray-300:#D1CFC5;
  --gray-500:#87867F;
  --gray-700:#3D3D3A;

  --serif: ui-serif, Georgia, "Times New Roman", serif;
  --sans:  system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --mono:  ui-monospace, "SF Mono", Menlo, Consolas, monospace;
}
```

The semantic colors reuse with intent: `--olive` for "good" signals (shipped dots, downward latency delta, the sparkline), `--clay` for "needs attention" (progress fill, decision card border, leaning chip, next-week bullet marks). Keep that mapping consistent or the deck loses its semantic grip.

## Slide shell

Each slide is a centered viewport. The inner content is capped at 780px — wide enough for two columns of metrics, narrow enough that prose never crosses a comfortable line length.

```css
.slide {
  width: 100vw;
  height: 100vh;
  scroll-snap-align: start;
  scroll-snap-stop: always;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 8vh 6vw;
}

.slide-inner {
  width: 100%;
  max-width: 780px;
}

.slide.invert {
  background: var(--slate);
  color: var(--ivory);
}
```

`padding: 8vh 6vw` is viewport-relative — on a tall display the slide breathes vertically, on a narrow window it tightens. The 780px inner cap still constrains the content column, so the padding is doing margins-of-the-slide rather than gutters-around-the-text.

`.invert` is a one-line modifier that turns the slide dark. Most typography is `color: inherit` or already on `var(--ivory)`/`var(--slate)`, so only a couple of overrides are needed (e.g. the eyebrow). Use `.invert` sparingly — usually for the single slide that needs the audience to stop scrolling and pay attention. In the example deck it's the decision slide.

## Typography

The h1/h2 sizes are clamped to the viewport, the eyebrow is the only mono element on most slides, and the subtitle has its own max-width so it doesn't smear all the way to 780px.

```css
.eyebrow {
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 28px;
}
.invert .eyebrow { color: var(--gray-300); }

h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: clamp(40px, 6vw, 64px);
  line-height: 1.08;
  letter-spacing: -0.01em;
  margin-bottom: 20px;
}

h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: clamp(30px, 4vw, 42px);
  line-height: 1.15;
  letter-spacing: -0.005em;
  margin-bottom: 44px;
}

.subtitle {
  font-size: 17px;
  line-height: 1.6;
  color: var(--gray-700);
  max-width: 520px;
}

.mono { font-family: var(--mono); }
```

`clamp(40px, 6vw, 64px)` for h1 means: small windows get the 40px floor, large ones cap at 64px, in between the title scales to 6% of viewport width. The same HTML gets projected, screen-shared in a tiny Zoom tile, and previewed on a laptop — fixed sizes would look enormous on the laptop or microscopic in the Zoom tile.

The eyebrow's 0.12em letter-spacing is wider than typical small-caps because it's acting as a slide-label tag rather than running text; the extra tracking pushes it into "label" territory at a glance. Serif weight 500 (not 400) gives titles a hint more presence without crossing into 600/700, where serifs start to feel like marketing display type.

## Slide 1 — Title

The title slide breaks the standard pattern: no eyebrow, no h2. Instead it leads with a small SVG ornament, the h1 with a manual line break for rhythm, a subtitle that frames the meeting, and a mono byline strip that doubles as the meeting metadata.

```html
<section class="slide title-slide" id="s1">
  <div class="slide-inner">
    <svg class="ornament" width="56" height="56" viewBox="0 0 56 56" aria-hidden="true">
      <circle cx="28" cy="28" r="22" fill="none" stroke="#D1CFC5" stroke-width="1.5"/>
      <path d="M16 28 H40 M28 16 V40" stroke="#D97757" stroke-width="1.5" stroke-linecap="round"/>
      <circle cx="28" cy="28" r="3" fill="#141413"/>
    </svg>
    <h1>Platform Eng<br>— Week of Mar 10</h1>
    <p class="subtitle">
      What shipped, what's moving, and one decision we need from the
      room before the Birchline 2.4 cut.
    </p>
    <div class="byline">
      <span>Friday demo</span>
      <span>6 slides</span>
      <span>~4 min</span>
    </div>
  </div>
</section>
```

```css
.title-slide .slide-inner { text-align: left; }

.ornament {
  display: block;
  margin: 0 0 40px 0;
}

.byline {
  margin-top: 56px;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  display: flex;
  gap: 24px;
}
```

The ornament SVG is a circle with a crosshair plus a center dot — three colors (gray-300 outline, clay crosshair, slate dot). It reads as a "target" mark, fitting for a status deck where the question is "are we on target?". Hexes are hard-coded rather than `var()`-referenced because the SVG is pre-themed to live on ivory; if you swap the deck to dark, replace the hexes. `aria-hidden="true"` keeps screen readers from announcing decorative geometry.

The `<br>` inside the h1 is intentional — the em-dash construction wants the date on its own visual line, and a manual `<br>` is the simplest way to enforce it at any clamp() size. Avoid this in body copy (it fights with reflow); title slides are big and short and benefit from the typographer's hand.

The byline is three mono items separated by gap, no bullets or pipes. Visual rhythm — short, short, short — does the separation; the mono font tells the eye these are metadata, not prose.

## Slide 2 — Shipped (the dotted list)

A three-column grid per item: dot, body, reference. The body itself stacks a serif title over sans-serif description.

```html
<section class="slide" id="s2">
  <div class="slide-inner">
    <div class="eyebrow">Shipped this week</div>
    <h2>Three things out the door</h2>
    <ul class="ship-list">
      <li class="ship-item">
        <span class="ship-dot"></span>
        <div>
          <div class="ship-title">Bulk task import</div>
          <div class="ship-desc">
            CSV and JSON uploads now land straight into a board with
            column mapping — no more paste-and-pray.
          </div>
        </div>
        <span class="ship-ref">#4211</span>
      </li>
      <li class="ship-item">
        <span class="ship-dot"></span>
        <div>
          <div class="ship-title">Webhook retries v2</div>
          <div class="ship-desc">
            Exponential backoff with jitter; dead-letter queue surfaces
            in the workspace admin panel.
          </div>
        </div>
        <span class="ship-ref">#4188 #4203</span>
      </li>
      <li class="ship-item">
        <span class="ship-dot"></span>
        <div>
          <div class="ship-title">Postgres 16 migration</div>
          <div class="ship-desc">
            All read replicas cut over Tuesday night; zero customer-facing
            downtime, ~9% faster aggregate queries.
          </div>
        </div>
        <span class="ship-ref">#4179</span>
      </li>
    </ul>
  </div>
</section>
```

```css
.ship-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.ship-item {
  display: grid;
  grid-template-columns: 14px 1fr auto;
  column-gap: 20px;
  align-items: baseline;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--gray-150);
}
.ship-item:last-child { border-bottom: none; }

.ship-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--olive);
  margin-top: 8px;
  align-self: start;
}

.ship-title {
  font-family: var(--serif);
  font-size: 20px;
  font-weight: 500;
  margin-bottom: 6px;
}

.ship-desc {
  font-size: 14px;
  line-height: 1.55;
  color: var(--gray-700);
}

.ship-ref {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  white-space: nowrap;
  padding-top: 4px;
}
```

The dot is olive (positive signal) and sits at 8px top margin so it aligns with the title's cap height rather than the box top — the serif at 20px doesn't have its visual center where the dot's geometric center would land. `align-self: start` keeps the dot from being pulled to baseline by the grid's `align-items: baseline` row.

The 14px column is fixed; 1fr takes the body; `auto` lets the PR reference shrink to its content. `white-space: nowrap` on the reference prevents "#4188 #4203" from wrapping — these IDs are atomic units.

The hairline divider is `1px` and uses `--gray-150` (not the standard 1.5px / `--gray-300` card border). Both choices are deliberate: list dividers should be quieter than card borders, and 1.5px at this density would feel like a fence. `:last-child` removes the trailing line so the list doesn't end on a divider.

## Slide 3 — In progress (the progress list)

Same general shape as the ship list, but each item has a title-and-percent header row, a thin progress bar, and a note below.

```html
<section class="slide" id="s3">
  <div class="slide-inner">
    <div class="eyebrow">In progress</div>
    <h2>Carrying into next week</h2>
    <ul class="prog-list">
      <li class="prog-item">
        <div class="prog-head">
          <span class="prog-title">Recurring tasks engine</span>
          <span class="prog-pct">~70%</span>
        </div>
        <div class="prog-track"><div class="prog-fill" style="width:70%"></div></div>
        <p class="prog-note">
          Scheduler and RRULE parsing are done; remaining work is the
          timezone edge cases and the "skip holidays" toggle.
        </p>
      </li>
      <li class="prog-item">
        <div class="prog-head">
          <span class="prog-title">Audit log export</span>
          <span class="prog-pct">~35%</span>
        </div>
        <div class="prog-track"><div class="prog-fill" style="width:35%"></div></div>
        <p class="prog-note">
          Streaming NDJSON endpoint is up behind a flag; still wiring
          the S3 destination picker and retention policy UI.
        </p>
      </li>
    </ul>
  </div>
</section>
```

```css
.prog-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.prog-item .prog-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 10px;
}

.prog-title {
  font-family: var(--serif);
  font-size: 20px;
  font-weight: 500;
}

.prog-pct {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
}

.prog-track {
  width: 100%;
  height: 5px;
  background: var(--gray-150);
  border-radius: 3px;
  overflow: hidden;
  margin-bottom: 10px;
}

.prog-fill {
  height: 100%;
  background: var(--clay);
  border-radius: 3px;
}
```

The 5px track reads as a meter, not a button. `overflow: hidden` plus matching border-radii on track and fill prevents the fill from bleeding past the rounded ends. Width is set inline via `style="width:70%"` — for two items there's no point inventing a class system, and a glance at the markup tells you the percent.

The 40px gap is generous because each item is itself two stacked elements; smaller gap would let the second title visually merge with the first item's note. The `~` prefix in mono is honest — these are estimates, not measurements. Fill is clay rather than olive because in-progress is "needs attention", not "done"; olive lives on the shipped slide, clay lives here and on next-week markers, and the two never share a slide.

## Slide 4 — Metrics (the two-up + sparkline)

Two metric blocks side by side, with a single sparkline beneath that draws a trailing series.

```html
<section class="slide" id="s4">
  <div class="slide-inner">
    <div class="eyebrow">Metrics</div>
    <h2>Numbers we watch</h2>

    <div class="metrics">
      <div class="metric">
        <div class="metric-label">API p95 latency</div>
        <div class="metric-value">184<span style="font-size:28px">ms</span></div>
        <div class="metric-delta down">↓ 12% wk/wk</div>
      </div>
      <div class="metric">
        <div class="metric-label">Background job error rate</div>
        <div class="metric-value">0.21<span style="font-size:28px">%</span></div>
        <div class="metric-delta down">↓ 0.08pp</div>
      </div>
    </div>

    <div class="sparkline-wrap">
      <svg width="100%" height="64" viewBox="0 0 780 64" preserveAspectRatio="none" aria-hidden="true">
        <polyline
          points="0,22 110,30 220,18 330,34 440,26 550,40 660,24 780,12"
          fill="none"
          stroke="#788C5D"
          stroke-width="2"
          stroke-linejoin="round"
          stroke-linecap="round"/>
        <circle cx="780" cy="12" r="3.5" fill="#788C5D"/>
        <line x1="0" y1="63" x2="780" y2="63" stroke="#D1CFC5" stroke-width="1"/>
      </svg>
      <div class="sparkline-caption">
        p95 latency, trailing 8 days — lower is better
      </div>
    </div>
  </div>
</section>
```

```css
.metrics {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 56px;
  margin-bottom: 48px;
}

.metric-label {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 14px;
}

.metric-value {
  font-family: var(--serif);
  font-size: 52px;
  font-weight: 500;
  line-height: 1;
  letter-spacing: -0.01em;
}

.metric-delta {
  font-family: var(--mono);
  font-size: 13px;
  margin-top: 12px;
}
.metric-delta.down { color: var(--olive); }
.metric-delta.up   { color: var(--clay); }

.sparkline-wrap {
  border-top: 1px solid var(--gray-300);
  padding-top: 28px;
}

.sparkline-caption {
  font-size: 12px;
  color: var(--gray-500);
  margin-top: 10px;
}
```

`.down` is olive and `.up` is clay — but only because for *these* metrics, down is good. If you adapt this slide for a metric where up is good (revenue, sign-ups), swap the semantics per-block rather than globally. The "pp" suffix on the error-rate delta is a percentage-point note (the value moved 0.08 in percentage points, not 0.08% of itself) — worth being precise when the deck might be shared with non-engineers.

The unit (`ms`, `%`) is wrapped in its own inline span at 28px so the headline number reads at 52px and the unit is a quieter tail. Both share the serif so they sit on the same baseline.

The sparkline SVG combines `viewBox="0 0 780 64"` with `preserveAspectRatio="none"` — the "none" lets the polyline stretch to fill whatever width the slide gives it. The x values are evenly spaced at 110px intervals; y values are inverted (SVG y grows downward), and the rightmost point lands at y=12 (the highest, best value), consistent with "↓ 12% wk/wk". A `circle r="3.5"` marks the latest point and a `line` at y=63 gives the chart a thin baseline. Olive 2px stroke with rounded joins and caps reads soft.

The `preserveAspectRatio="none"` is the only way to get a stretching sparkline; the tradeoff is vertical distortion if you change the height. Keep height locked to 64px or recompute the y values.

## Slide 5 — Decision needed (inverted)

The single inverted slide. A clay-bordered card frames the question; chips below offer the options, with one of them visually leaning.

```html
<section class="slide invert" id="s5">
  <div class="slide-inner">
    <div class="eyebrow">Decision needed</div>
    <h2>One call to make</h2>

    <div class="decision-card">
      <p class="decision-q">
        Do we ship recurring tasks behind a workspace flag in 2.4, or
        hold one more week for the timezone fixes?
      </p>
      <p class="decision-context">
        Flagged rollout gets it to design partners Friday but means two
        code paths for ~2 weeks. Holding keeps a single path but slips
        the partner promise.
      </p>
    </div>

    <div class="options">
      <span class="chip lean">A — Flag it, ship Friday</span>
      <span class="chip">B — Hold for 2.5</span>
    </div>
  </div>
</section>
```

```css
.decision-card {
  border: 1.5px solid var(--clay);
  border-radius: 14px;
  padding: 36px 38px;
  background: rgba(217, 119, 87, 0.06);
}

.decision-q {
  font-family: var(--serif);
  font-size: 24px;
  line-height: 1.4;
  margin-bottom: 12px;
}

.decision-context {
  font-size: 14px;
  line-height: 1.6;
  color: var(--gray-300);
}

.options {
  display: flex;
  gap: 14px;
  margin-top: 32px;
  flex-wrap: wrap;
}

.chip {
  font-family: var(--mono);
  font-size: 12px;
  padding: 10px 18px;
  border-radius: 999px;
  border: 1px solid var(--gray-700);
  color: var(--ivory);
  background: transparent;
}
.chip.lean {
  border-color: var(--clay);
  color: var(--clay);
}
```

The card fill is `rgba(217, 119, 87, 0.06)` — clay at 6% opacity, just enough warmth to lift the card off the slate background. The 1.5px clay border is the focal element on the slide; without it the card would dissolve into the dark surface.

`.chip.lean` tells the room "this is where we're leaning". It's optional, but in a status meeting where the presenter has done the analysis, signaling the lean is honest and saves time. Don't use lean on more than one chip; it loses meaning.

The decision-context is gray-300 (not gray-700) because on a dark background, mid-tone grays read as comfortable secondary text — gray-700 would disappear. If you build many inverted slides, scope tokens for them; for a single dark slide, an explicit color value is simpler.

## Slide 6 — Next week (the dashed list)

A simple list of three serif items, each marked with a short clay rule on the left.

```html
<section class="slide" id="s6">
  <div class="slide-inner">
    <div class="eyebrow">Next week</div>
    <h2>On deck</h2>
    <ul class="next-list">
      <li>Finish recurring tasks — timezone matrix tests, then dogfood on the internal ops board.</li>
      <li>Audit log export to private beta — three workspaces lined up.</li>
      <li>Start scoping rate-limit headers for the public API; RFC draft by Thursday.</li>
    </ul>
    <div class="footnote">
      Questions → drop them in the platform channel or grab anyone after standup.
    </div>
  </div>
</section>
```

```css
.next-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.next-list li {
  font-family: var(--serif);
  font-size: 21px;
  line-height: 1.45;
  padding-left: 36px;
  position: relative;
}

.next-list li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0.55em;
  width: 18px;
  height: 1.5px;
  background: var(--clay);
}

.footnote {
  margin-top: 56px;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
}
```

An 18px clay rule replaces the bullet. `top: 0.55em` is roughly half the line-height, which puts the rule on the optical center of the first line of a 21px serif. The rule reads as "item begins here" without competing with the typography, and it picks up the clay theme used for forward-looking items.

The footnote is the deck's outro — mono + gray-500 puts it in the same visual register as the eyebrow at the top, so they bookend the slide.

## Slide counter (fixed overlay)

A single fixed element in the bottom-right corner. It updates as you navigate.

```html
<div id="counter">1 / 6</div>
```

```css
#counter {
  position: fixed;
  bottom: 22px;
  right: 28px;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  user-select: none;
  z-index: 10;
}
```

`position: fixed` keeps the counter pinned to the viewport as slides scroll past. `user-select: none` is a presenter-mode courtesy: when you swipe to highlight content, the counter shouldn't get caught in the selection. `z-index: 10` keeps it above slides; give modals/overlays a higher z-index.

## Navigation (keyboard + IntersectionObserver)

The script does two things: handle keyboard navigation, and keep the counter in sync with whatever slide the user actually lands on (including swipe, wheel, and click-to-anchor cases the script doesn't drive).

```html
<script>
  (function () {
    const slides = Array.from(document.querySelectorAll('.slide'));
    const counter = document.getElementById('counter');
    let current = 0;

    function go(i) {
      current = Math.max(0, Math.min(slides.length - 1, i));
      slides[current].scrollIntoView({ behavior: 'smooth' });
    }

    document.addEventListener('keydown', function (e) {
      if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') { e.preventDefault(); go(current + 1); }
      if (e.key === 'ArrowLeft'  || e.key === 'ArrowUp')                     { e.preventDefault(); go(current - 1); }
    });

    const obs = new IntersectionObserver(function (entries) {
      entries.forEach(function (en) {
        if (en.isIntersecting) {
          current = slides.indexOf(en.target);
          counter.textContent = (current + 1) + ' / ' + slides.length;
        }
      });
    }, { threshold: 0.6 });

    slides.forEach(function (s) { obs.observe(s); });
  })();
</script>
```

The IIFE keeps locals out of the global scope. `go(i)` clamps the index and calls `scrollIntoView` rather than touching CSS — the scroll-snap engine and smooth scrolling handle the animation. There's no "active slide" class to toggle, no transition CSS to maintain.

Keyboard model: forward and backward are intents, not specific keys.

- **Forward:** ArrowRight, ArrowDown, Space — anything a presenter clicker or casual reader might press to advance
- **Backward:** ArrowLeft, ArrowUp — both because clickers vary in which arrows they send

`e.preventDefault()` stops Space from triggering the browser's default page-scroll-by-viewport, which would compound with `scrollIntoView` and cause a glitchy double-jump. Without it, Space is erratic.

The IntersectionObserver `threshold: 0.6` fires when 60% of a slide is visible. Lower (0.3) makes the counter flicker mid-transition; higher (0.9) delays the update past when the user perceives the slide as "landed". 0.6 fires right when the new slide commits. The observer also handles non-keyboard navigation (wheel, swipe, anchor click) — the keyboard handler updates `current` immediately, and the observer confirms it; either way, the counter stays honest.

## Responsive adjustments

One small media query handles narrow viewports — collapses the metrics to a single column and moves the PR reference to a second row of the ship items:

```css
@media (max-width: 640px) {
  .metrics { grid-template-columns: 1fr; gap: 36px; }
  .ship-item { grid-template-columns: 14px 1fr; }
  .ship-ref { grid-column: 2; padding-top: 8px; }
}
```

Below 640px, an `auto` third column would either force narrow wrapping or push body content off-screen, so the reference drops to its own row beneath the body — `grid-column: 2` keeps it indented past the dot, `padding-top: 8px` separates it from the description. The metrics simplification is more obvious: two 52px serif numbers won't fit side by side on a phone. There's no breakpoint for the title slide or decision card — the clamp() heading sizes and the 780px cap handle them automatically.

## Common variations

- **More slides** — the architecture scales linearly. Each `<section class="slide">` is a snap target; the observer picks it up automatically, no registration step. Keep under ~15 for a meeting-deck; beyond that, consider Pattern 14 (Feature Explainer) with a sidebar nav.
- **Dark-first deck** — apply `.invert` styles to body, or add a `.dark` toggle and scope variant rules like Pattern 2's scoped-tokens approach.
- **Replace scroll-snap with `display: none` toggling** — the simpler approach (in the catalog skeleton) loses swipe-to-advance and `#s3` deep-linking but gains hard control over what renders. Useful for decks with heavy per-slide visuals.
- **Progress bar instead of counter** — replace the counter with `<div class="progress"><div class="progress-fill"></div></div>` and update `progress-fill.style.width = ((current+1)/slides.length * 100) + '%'` in the observer callback.
- **Different archetypes** — swap any slide body. Common substitutes: code-walkthrough slide (mono pre + margin note), quote slide (single large serif italic), image-led slide (full-bleed image + caption). Keep the shell rules untouched.

## What this pattern is *not* for

- **Long-form documents that happen to have headings** — use Pattern 14 (Feature Explainer) for explanatory writing with a sidebar nav. A deck is meant to be paced one screen at a time; a doc is meant to be skimmed and searched.
- **Dashboards or live data displays** — the metrics slide here shows one moment in time, not a real-time view. Pattern 16 (Weekly Status Report) is closer if you need a scrollable summary with many numbers; a real dashboard is outside the artifact-skill scope entirely.
- **Interactive prototypes with branching flows** — use Pattern 10 (Clickable Flow), which models discrete screens and forward/back buttons rather than a linear scroll. A slide deck is fundamentally one-dimensional; a flow is a small graph.
