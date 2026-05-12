# Pattern 11 deep-dive: SVG figure sheet

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the centred narrow-column sheet, the hand-drawn-looking SVG conventions (flat fills, 1.5–2px strokes, no shadows, no gradients), three full figure examples (a FIFO queue, an exponential-backoff timeline, a fan-out/fan-in diagram), the self-contained-SVG rule that makes per-figure downloads work, the palette-and-rules section that closes the page, and the XMLSerializer + Blob download handler.

## The principle: each figure must survive on its own

Most "SVG figure sheet" pages are really galleries — they look fine on the page, but if you crack one open and try to use it elsewhere, the colours come from a parent stylesheet, the fonts come from a Google Fonts link in the host's `<head>`, and the diagram falls apart. The figure sheet pattern fixes that by treating each SVG as a deliverable rather than a decoration. Every figure embeds its own `<style>` block with the fonts it needs, every fill and stroke is a literal hex (not a `currentColor` or `var(--token)` reference that would die on the way out), and a "Download SVG" button next to the caption hands you exactly what's on the page, byte-for-byte.

The second principle — visible in the palette-and-rules section at the bottom — is that consistency across figures is enforced by *rules*, not by abstraction. The page documents "strokes are 1.5px for neutral boxes, 2px for emphasised containers" and "all rectangles use `rx='10'`" rather than defining `.box-neutral` and `.box-emphasis` CSS classes. The rules live in the designer's head and on the rule-list at the bottom; each SVG is a flat, copy-pasteable artifact that conforms to them. That trade-off — slight redundancy in markup, total portability of output — is the whole pattern.

## Page shell

The structure is deliberately narrow and document-like: a single 760px column, header at the top, one `<figure>` per diagram, palette and rules section at the bottom, and a single `<script>` that wires up every download button via event delegation on `data-target`.

```html
<body>
  <div class="sheet">
    <header>
      <h1>Background jobs — header illustrations</h1>
      <p class="lead">Three 720×320 hand-drawn SVGs for the Birchline docs section ...</p>
      <div class="meta">720 × 320 · inline SVG · no external assets</div>
    </header>

    <figure>
      <div class="canvas">
        <svg id="ill-queue" xmlns="http://www.w3.org/2000/svg" width="720" height="320" viewBox="0 0 720 320">
          ...
        </svg>
      </div>
      <figcaption>
        <div class="cap-text">
          <div class="cap-title">Queue</div>
          <div class="cap-sub">For "How jobs are picked up" — intro page header.</div>
        </div>
        <button class="dl" data-target="ill-queue" data-filename="birchline-jobs-queue.svg">Download SVG</button>
      </figcaption>
    </figure>

    <!-- more <figure> blocks -->

    <section class="palette">...</section>
  </div>

  <script>...</script>
</body>
```

There is no sticky toolbar, no theme toggle, no tag floating in the corner. The figure sheet is closer to a print plate than a UI — it wants to read top to bottom as a documented set, not a comparison.

## Base styles and the column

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

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  -webkit-font-smoothing: antialiased;
  padding: 64px 24px 96px;
}

.sheet {
  max-width: 760px;
  margin: 0 auto;
}
```

760px is unusually narrow for an artboard-heavy page (Pattern 2 runs to 1240px), and the choice is intentional: a 720×320 SVG fits inside 760px with 20px of horizontal slack for the `figcaption` to breathe but no more. Stretching the column wider would force you to either upscale the SVGs (eroding the hand-drawn density) or leave dead margin around them. Narrow column, full-bleed figures.

Top padding of 64px and bottom padding of 96px give the page a print-like silhouette — the asymmetric bottom margin keeps the last figure from feeling glued to the window edge after a long scroll.

## Header

```css
header { margin-bottom: 56px; }

h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 34px;
  letter-spacing: -0.01em;
  margin-bottom: 10px;
}

.lead {
  font-size: 14px;
  line-height: 1.6;
  color: var(--gray-700);
  max-width: 560px;
}

.meta {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  margin-top: 18px;
}
```

The lead paragraph is clamped to 560px even though the column is 760px — readable measure (roughly 60–75 characters) for the prose, even though the figures below sit at the full 720px. The `.meta` line — `720 × 320 · inline SVG · no external assets` — is the contract the rest of the page upholds. Documenting the contract in mono, at 11px, on the page itself is part of the discipline of the pattern.

## Figure container

Every diagram lives inside `<figure>` → `.canvas` → `<svg>`, with a `<figcaption>` underneath that holds the title, subcaption, and download button.

```css
figure {
  margin: 0 0 72px 0;
}

.canvas {
  border: 1px solid var(--gray-300);
  border-radius: 12px;
  overflow: hidden;
  background: var(--ivory);
}

.canvas svg { display: block; width: 100%; height: auto; }

figcaption {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 24px;
  padding: 18px 4px 0;
}

.cap-text { flex: 1; }

.cap-title {
  font-family: var(--serif);
  font-size: 19px;
  font-weight: 500;
  margin-bottom: 4px;
}

.cap-sub {
  font-size: 13px;
  line-height: 1.55;
  color: var(--gray-500);
}
```

A few decisions worth calling out. The canvas uses a 1px border (not 1.5px like elsewhere in the design system) because the SVG inside is itself drawn with 1.5–2px strokes — the frame needs to be visibly thinner than the figure's own linework, or the eye starts reading the frame as part of the diagram. `overflow: hidden` plus `border-radius: 12px` clips the SVG's square corners against the rounded canvas, which is why each figure starts and ends with `<rect width="720" height="320" fill="#FAF9F5"/>` as its first child — the ivory rect fills to the clipped edges and the rounded mask reads cleanly.

The `figcaption` is a baseline-aligned flex row with `space-between` so the title sits at the left and the download button at the right, both anchored to the same baseline as the title text (not the button text). 72px of bottom margin between figures is generous; figures in a document like this need room to be considered one at a time.

## Download button

```css
.dl {
  flex-shrink: 0;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--slate);
  background: var(--gray-150);
  border: 1px solid var(--gray-300);
  border-radius: 6px;
  padding: 7px 12px;
  cursor: pointer;
}
.dl:hover { background: var(--oat); }
.dl:active { transform: translateY(1px); }
```

Mono, 11px, very quiet — the button is a utility, not a CTA. `flex-shrink: 0` keeps it from collapsing when the caption text is long. The hover state shifts the background from gray-150 to oat (warm, low-key) and the active state nudges the button down 1px to simulate a press without animating colour or shadow. No focus ring is specified here, so keyboard users get the browser default — fine for an internal tool, worth adding a `:focus-visible` outline if you ship this externally.

## Self-contained SVG conventions

Every figure starts with the same three things: a fixed `width`/`height`/`viewBox`, a `<defs>` block with an embedded `<style>` and any markers, and an opaque ivory background rect.

```html
<svg id="ill-queue" xmlns="http://www.w3.org/2000/svg"
     width="720" height="320" viewBox="0 0 720 320">
  <defs>
    <style>
      .m { font-family: ui-monospace, "SF Mono", Menlo, Consolas, monospace; font-size: 11px; }
      .s { font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; font-size: 12px; }
    </style>
    <marker id="qa" markerWidth="10" markerHeight="10" refX="8" refY="4"
            orient="auto" markerUnits="userSpaceOnUse">
      <path d="M0,0 L0,8 L8,4 z" fill="#87867F"/>
    </marker>
  </defs>

  <rect width="720" height="320" fill="#FAF9F5"/>
  ...
</svg>
```

Three rules drop out of "the SVG must survive being saved":

1. **Embed the font stacks**. The `<style>` inside `<defs>` re-declares the mono and sans stacks the parent page uses, scoped to two classes (`.m` and `.s`) used on every text node. If the SVG is opened standalone in a browser or dropped into a doc that doesn't ship those fonts, system fallback still produces something sensible.
2. **No CSS variables, only hex**. Every fill and stroke in the figure is a literal `#FAF9F5`, `#141413`, `#D97757`, etc. CSS custom properties defined on `:root` in the host page don't travel with a serialised SVG; using them would silently break exports.
3. **Background rect first**. A standalone SVG has no body colour. The first child rect, filled `#FAF9F5`, gives the exported file the same warm ivory ground that the page provides — so the saved file matches what was on the screen.

The two-class `.m` / `.s` typography rule is a small but important detail. Every text node in the figures sets a class (`class="m"` for 11px mono labels inside boxes, `class="s"` for 12px sans annotations outside) instead of inlining `font-family` and `font-size`. That way changing typography for an entire figure is one edit in `<defs>`, not a sweep across forty `<text>` nodes.

## Figure A — Queue (FIFO with worker)

The first figure illustrates how jobs are picked up: five rounded rectangles standing in a row labelled "job 5" through "job 1", an arrow from the head of the queue to a wider "worker" box on the right.

```html
<!-- queue label -->
<text x="60" y="96" class="s" fill="#87867F">queue</text>

<!-- five job rects -->
<g>
  <rect x="60"  y="110" width="70" height="100" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="95"  y="164" text-anchor="middle" class="m" fill="#3D3D3A">job 5</text>

  <rect x="140" y="110" width="70" height="100" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="175" y="164" text-anchor="middle" class="m" fill="#3D3D3A">job 4</text>

  <rect x="220" y="110" width="70" height="100" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="255" y="164" text-anchor="middle" class="m" fill="#3D3D3A">job 3</text>

  <rect x="300" y="110" width="70" height="100" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="335" y="164" text-anchor="middle" class="m" fill="#3D3D3A">job 2</text>

  <!-- head of queue, highlighted -->
  <rect x="380" y="110" width="70" height="100" rx="10" fill="#D97757" stroke="#141413" stroke-width="2"/>
  <text x="415" y="164" text-anchor="middle" class="m" fill="#FAF9F5">job 1</text>
</g>

<!-- arrow to worker -->
<line x1="458" y1="160" x2="522" y2="160" stroke="#87867F" stroke-width="1.5" marker-end="url(#qa)"/>

<!-- worker -->
<rect x="530" y="90" width="130" height="140" rx="10" fill="#E3DACC" stroke="#141413" stroke-width="2"/>
<text x="595" y="156" text-anchor="middle" class="m" fill="#141413">worker</text>
<text x="595" y="172" text-anchor="middle" class="m" fill="#87867F">pool=4</text>

<!-- annotations -->
<text x="415" y="234" text-anchor="middle" class="s" fill="#87867F">next to run</text>
<text x="60"  y="258" class="s" fill="#87867F">Jobs are pulled FIFO; the worker leases one at a time.</text>
```

The layout grammar this figure establishes recurs in every diagram:

- **Neutral element**: gray-150 fill (`#F0EEE6`), gray-700 stroke (`#3D3D3A`), 1.5px wide. Used for jobs in queue, shards in fan-out, anything that's structural background.
- **Focus element**: clay fill (`#D97757`), slate stroke (`#141413`), 2px wide. Used for the head of the queue — the one job about to run.
- **Container element**: oat fill (`#E3DACC`), slate stroke (`#141413`), 2px wide. Used for the worker and the enqueue source — distinct from "data" elements; these are processes.
- **Arrow**: 1.5px gray-500 line with a small filled-triangle marker at the head.
- **Inline labels** inside boxes: 11px mono, gray-700 (or ivory if reversed on a clay/olive fill).
- **Off-figure annotations**: 12px sans, gray-500. Always quieter than the inline labels.

The arrow marker is defined once in `<defs>` and referenced via `marker-end="url(#qa)"`. The marker has `markerUnits="userSpaceOnUse"` so its size is fixed in viewBox units (not scaled by the line's stroke width), and `refX="8" refY="4"` positions the marker's tip exactly where the line terminates — without `refX`, the arrowhead overshoots the end of the line.

A small detail that sells the FIFO direction: the jobs are numbered "job 5" on the *left* and "job 1" on the *right*, with the arrow leaving from job 1 toward the worker. That feels backwards on first read, which is the point — the most recently enqueued job is at the back of the line, the oldest at the front. The "next to run" annotation under the clay rect, in gray-500 sans, removes any ambiguity for readers who don't catch the numbering.

## Figure B — Retry with backoff

The second figure shows exponential backoff on a timeline: four "try" points along a horizontal axis, three failed (clay circle with an X), one successful (olive circle with a checkmark), with dashed arcs above the axis showing the growing wait between attempts.

```html
<!-- timeline axis -->
<line x1="60" y1="190" x2="660" y2="190" stroke="#D1CFC5" stroke-width="1.5"/>
<text x="60" y="214" class="s" fill="#87867F">t = 0</text>
<text x="660" y="214" text-anchor="end" class="s" fill="#87867F">time →</text>

<!-- attempts: exponential spacing at x = 100, 170, 310, 590 -->
<!-- attempt 1 (fail) -->
<circle cx="100" cy="190" r="8" fill="#FAF9F5" stroke="#D97757" stroke-width="2"/>
<line x1="96" y1="186" x2="104" y2="194" stroke="#D97757" stroke-width="1.5"/>
<line x1="104" y1="186" x2="96" y2="194" stroke="#D97757" stroke-width="1.5"/>
<text x="100" y="222" text-anchor="middle" class="m" fill="#3D3D3A">try 1</text>

<!-- attempt 2 (fail) -->
<circle cx="170" cy="190" r="8" fill="#FAF9F5" stroke="#D97757" stroke-width="2"/>
<line x1="166" y1="186" x2="174" y2="194" stroke="#D97757" stroke-width="1.5"/>
<line x1="174" y1="186" x2="166" y2="194" stroke="#D97757" stroke-width="1.5"/>
<text x="170" y="222" text-anchor="middle" class="m" fill="#3D3D3A">try 2</text>

<!-- attempt 3 (fail) -->
<circle cx="310" cy="190" r="8" fill="#FAF9F5" stroke="#D97757" stroke-width="2"/>
<line x1="306" y1="186" x2="314" y2="194" stroke="#D97757" stroke-width="1.5"/>
<line x1="314" y1="186" x2="306" y2="194" stroke="#D97757" stroke-width="1.5"/>
<text x="310" y="222" text-anchor="middle" class="m" fill="#3D3D3A">try 3</text>

<!-- attempt 4 (success) -->
<circle cx="590" cy="190" r="9" fill="#788C5D" stroke="#141413" stroke-width="1.5"/>
<path d="M585,190 L589,194 L596,185" fill="none" stroke="#FAF9F5" stroke-width="1.5" stroke-linecap="round"/>
<text x="590" y="222" text-anchor="middle" class="m" fill="#3D3D3A">try 4</text>
```

The x-coordinates 100, 170, 310, 590 carry the entire conceptual load of the figure. Spacing is 70, 140, 280 — each gap doubles, which is what exponential backoff *means*. You could caption the diagram "exponential" without any spacing cue, but the eye reads the doubling before the eye reads the labels; the figure communicates structurally, not just symbolically.

The fail icon is built from three primitives: a 16px-diameter ivory circle with a 2px clay stroke, plus two crossing 1.5px clay lines forming an X. The X is drawn as two `<line>` elements with deliberately offset endpoints (`x1="96" y1="186"` to `x2="104" y2="194"` for one diagonal, the mirror for the other), giving an X that's centred on the circle and doesn't poke beyond its edges. Building the X from two simple lines (instead of a more compact `<path d="M-4,-4 l8,8 M4,-4 l-8,8">`) costs a few lines of markup but is easier to tweak; if the X needs to be larger, you adjust four numbers per circle, not a path command.

The success icon is the same idea inverted: a slightly larger (r=9) olive-filled circle with a slate stroke, with an ivory checkmark on top, drawn as `<path d="M585,190 L589,194 L596,185">`. The checkmark path is three coordinates — start, corner, finish — with `stroke-linecap="round"` so the ends don't end abruptly. The corner doesn't need `stroke-linejoin="round"` because the angle there is sharp enough that the default mitre looks right.

```html
<!-- dashed backoff arcs (loop back over the gap) -->
<path d="M 100 182 Q 135 130 170 182" fill="none" stroke="#87867F" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="135" y="124" text-anchor="middle" class="m" fill="#87867F">+1s</text>

<path d="M 170 182 Q 240 110 310 182" fill="none" stroke="#87867F" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="240" y="104" text-anchor="middle" class="m" fill="#87867F">+2s</text>

<path d="M 310 182 Q 450 80 590 182" fill="none" stroke="#87867F" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="450" y="74" text-anchor="middle" class="m" fill="#87867F">+4s</text>

<!-- annotation -->
<text x="60" y="262" class="s" fill="#87867F">Each failure waits twice as long before re-queuing; jitter not pictured.</text>
```

The backoff arcs are quadratic Béziers — `Q cx cy x y` — anchored at `y=182` (just above each circle's top edge at y=182, since the circles sit at cy=190 with r=8) and rising to a control point above. The control-point y values get progressively higher: 130, 110, 80. The arcs aren't drawn to be geometrically accurate parabolas of doubling area; they're tuned to *look* like increasing pauses. The longest gap (try 3 → try 4) gets the highest, longest arc; the eye reads that as "the most waiting", and that's enough.

`stroke-dasharray="4 4"` — four-on, four-off dashes — is the universal "this is not a real path, this is a relationship" signal. Solid lines in this figure are the axis and the X-marks (things that are concretely happening); dashed lines are the implied waits between events. Same width (1.5px), same colour (gray-500), but dashed reads as soft.

The labels on each arc (`+1s`, `+2s`, `+4s`) sit at the apex of the arc with `text-anchor="middle"`. They're in mono (11px) not sans, because they're numeric values — same typography as a code label. The closing annotation "Each failure waits twice as long before re-queuing; jitter not pictured." is in sans 12px gray-500, the standard off-figure-annotation style, and it explicitly disclaims a detail the figure doesn't show (jitter), which is the right move for a docs illustration.

## Figure C — Fan-out / fan-in

The third figure compresses two related patterns into one image: a single source on the left fans out to four shards in the middle, which converge into a single merge box on the right.

```html
<defs>
  <style>
    .m { font-family: ui-monospace, "SF Mono", Menlo, Consolas, monospace; font-size: 11px; }
    .s { font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; font-size: 12px; }
  </style>
  <marker id="fa" markerWidth="9" markerHeight="9" refX="7" refY="3.5" orient="auto" markerUnits="userSpaceOnUse">
    <path d="M0,0 L0,7 L7,3.5 z" fill="#87867F"/>
  </marker>
</defs>

<rect width="720" height="320" fill="#FAF9F5"/>

<!-- source -->
<rect x="60" y="128" width="110" height="64" rx="10" fill="#E3DACC" stroke="#141413" stroke-width="2"/>
<text x="115" y="158" text-anchor="middle" class="m" fill="#141413">enqueue</text>
<text x="115" y="172" text-anchor="middle" class="m" fill="#87867F">batch()</text>

<!-- fan-out arrows: from (170,160) to four shard boxes at x=300 -->
<line x1="170" y1="160" x2="296" y2="64"  stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>
<line x1="170" y1="160" x2="296" y2="128" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>
<line x1="170" y1="160" x2="296" y2="192" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>
<line x1="170" y1="160" x2="296" y2="256" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>

<!-- four shard boxes -->
<g>
  <rect x="300" y="44"  width="120" height="40" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="360" y="69"  text-anchor="middle" class="m" fill="#3D3D3A">shard 0</text>

  <rect x="300" y="108" width="120" height="40" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="360" y="133" text-anchor="middle" class="m" fill="#3D3D3A">shard 1</text>

  <rect x="300" y="172" width="120" height="40" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="360" y="197" text-anchor="middle" class="m" fill="#3D3D3A">shard 2</text>

  <rect x="300" y="236" width="120" height="40" rx="10" fill="#F0EEE6" stroke="#3D3D3A" stroke-width="1.5"/>
  <text x="360" y="261" text-anchor="middle" class="m" fill="#3D3D3A">shard 3</text>
</g>

<!-- converge arrows to merge -->
<line x1="420" y1="64"  x2="546" y2="160" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>
<line x1="420" y1="128" x2="546" y2="160" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>
<line x1="420" y1="192" x2="546" y2="160" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>
<line x1="420" y1="256" x2="546" y2="160" stroke="#87867F" stroke-width="1.5" marker-end="url(#fa)"/>

<!-- merge box -->
<rect x="550" y="128" width="110" height="64" rx="10" fill="#788C5D" stroke="#141413" stroke-width="2"/>
<text x="605" y="158" text-anchor="middle" class="m" fill="#FAF9F5">merge</text>
<text x="605" y="172" text-anchor="middle" class="m" fill="#E3DACC">await all</text>

<!-- annotations -->
<text x="232" y="42"  class="s" fill="#87867F">fan-out</text>
<text x="486" y="42"  text-anchor="end" class="s" fill="#87867F">fan-in</text>
<text x="60"  y="300" class="s" fill="#87867F">Parent job spawns N children, then blocks on a completion barrier.</text>
```

The figure relies on visual *symmetry* to teach the concept. The four fan-out arrows all originate from the same point — `(170, 160)`, the right-middle edge of the source box — and terminate at the left-middle edges of the four shard boxes at x=296. The four fan-in arrows mirror that: they originate at the right edges of the shards at x=420 and converge at `(546, 160)`, the left-middle edge of the merge box. The diagram reads as "split then join" because the geometry is literally that — diverging then converging beams.

A separate marker (`fa`) is defined in this figure's `<defs>` rather than reusing `qa` from the queue figure, because each SVG must be standalone. Two figures, two markers, both filled `#87867F` with slightly different proportions (queue's `qa` is 10×10, fan-out's `fa` is 9×9 — a touch smaller since this figure has eight arrows in close quarters and a larger arrowhead would crowd).

The merge box is filled `#788C5D` (olive) — same as the success circle in the retry figure. The rule from the palette section: "olive marks success / done". The merge step is success in this diagram because it's where the children rejoin into a complete result. Ivory text on the olive ("merge") and oat text below it ("await all") get enough contrast on the darker fill; the oat second line is intentionally one step quieter, hinting that "await all" is a sub-label, not the main name.

The "fan-out" and "fan-in" annotations sit above the diagram at y=42, centred over the half of the figure they describe (x=232 for fan-out, x=486 with `text-anchor="end"` for fan-in). They're in gray-500 sans 12px — annotation typography, not label typography. The bottom-of-figure summary line at y=300 sits just above the canvas's bottom edge; that placement is a habit worth keeping consistent across figures — the explanatory caption inside the figure (rather than outside) keeps the meaning bonded to the image when the SVG is exported.

## Palette and rules section

The figure sheet closes with a documented palette swatch grid and a bulleted rule-list. This isn't decoration — it's the *contract* future figures should follow, made visible.

```css
.palette {
  border-top: 1px solid var(--gray-300);
  padding-top: 36px;
  margin-top: 8px;
}

.palette h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  margin-bottom: 18px;
}

.swatches {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(112px, 1fr));
  gap: 10px;
  margin-bottom: 32px;
}

.swatch {
  border: 1px solid var(--gray-300);
  border-radius: 8px;
  overflow: hidden;
  background: #fff;
}

.swatch-chip {
  height: 44px;
}

.swatch-meta {
  padding: 8px 10px 10px;
}

.swatch-name {
  font-size: 12px;
  color: var(--gray-700);
}

.swatch-hex {
  font-family: var(--mono);
  font-size: 10px;
  color: var(--gray-500);
}
```

`grid-template-columns: repeat(auto-fill, minmax(112px, 1fr))` is the right call for a swatch grid: it fits as many 112px-wide columns as it can, then stretches each to fill remaining space. The grid reflows naturally on narrow viewports without media queries, and 112px is the smallest size at which the hex code reads cleanly underneath the chip.

```html
<div class="swatches">
  <div class="swatch">
    <div class="swatch-chip" style="background:#FAF9F5"></div>
    <div class="swatch-meta">
      <div class="swatch-name">ivory</div>
      <div class="swatch-hex">#FAF9F5</div>
    </div>
  </div>
  <!-- slate / clay / olive / oat / gray-150 / gray-300 / gray-500 -->
</div>
```

Eight swatches in source order: ivory, slate, clay, olive, oat, gray-150, gray-300, gray-500. The order matters — semantic colours first (the ones with names like "clay" and "olive"), neutrals after. Notice that `gray-700` is in `:root` but not in the swatch grid; the page documents the *figure palette*, not the whole token set. Tokens used only in body text don't earn a swatch.

```css
.notes {
  font-size: 13px;
  line-height: 1.7;
  color: var(--gray-700);
  list-style: none;
}

.notes li {
  padding-left: 18px;
  position: relative;
  margin-bottom: 6px;
}

.notes li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0.65em;
  width: 8px;
  height: 1px;
  background: var(--gray-500);
}
```

```html
<ul class="notes">
  <li>Strokes are 1.5px for neutral boxes, 2px for emphasised containers.</li>
  <li>All rectangles use <code>rx="10"</code>; no drop shadows or gradients.</li>
  <li>Labels inside boxes are 11px mono; annotations outside are 12px sans, gray-500.</li>
  <li>Clay marks "the thing in focus"; olive marks "success / done".</li>
  <li>Each SVG carries its own <code>&lt;style&gt;</code> block so the download stands alone.</li>
</ul>
```

The `::before` pseudo-element renders a small horizontal dash — 8px wide, 1px tall, gray-500 — as the bullet. It's anchored at `top: 0.65em` so it lines up with the optical mid-line of the text, not its baseline. The dash bullet reads as a typographic em-dash rather than a graphical bullet point; it suits the document register of the page.

These five rules are the entire style guide. Future figures on the same project should be assessable in a glance: stroke widths conform, corner radii match, label typography is consistent, semantic colour use is preserved, and each SVG is self-contained.

## Download interaction

One script handles all download buttons via attribute lookup.

```html
<script>
  document.querySelectorAll('.dl').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var svg  = document.getElementById(btn.dataset.target);
      var src  = new XMLSerializer().serializeToString(svg);
      var blob = new Blob([src], { type: 'image/svg+xml;charset=utf-8' });
      var url  = URL.createObjectURL(blob);
      var a    = document.createElement('a');
      a.href = url;
      a.download = btn.dataset.filename || 'illustration.svg';
      a.click();
      setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
    });
  });
</script>
```

The mechanism is four moves: `XMLSerializer().serializeToString(svg)` turns the live DOM SVG node back into a string (with all current attributes, including any that JavaScript might have mutated since render); `new Blob([src], { type: 'image/svg+xml;charset=utf-8' })` wraps it in a typed blob; `URL.createObjectURL(blob)` produces a temporary `blob:` URL the browser can follow; a synthetic `<a>` with `download="..."` is clicked programmatically to trigger the file save dialog.

The 1000ms `setTimeout` before `URL.revokeObjectURL(url)` matters. Revoking immediately after `a.click()` can race with the browser's save handler — some browsers fetch the blob URL asynchronously after the click, and revoking too early breaks the download. One second is comfortably past the point any browser cares.

Notice the script doesn't reach into the SVG to inject anything — no namespace fixup, no style inlining, no font embedding. That works *only* because the SVGs already obey the self-contained rule: the `xmlns` attribute is on the `<svg>` element, the `<style>` block is in `<defs>`, every fill is a literal hex. If you broke any of those rules, the serialised output would render wrong when saved.

The button's `data-target` attribute (the id of the SVG to serialise) and `data-filename` attribute (the desired filename, defaulting to `illustration.svg`) keep the markup readable — no per-button onclick handlers, no script blocks per figure.

## Common variations

- **More than three figures** — keep the single-column layout; resist the urge to introduce a grid. Each figure deserves the column-width. If the page has more than ~8 figures, add an in-page TOC at the top using anchor links to each `<figure id="...">`.
- **Different canvas sizes** — pick one aspect ratio and stick to it. The 720×320 here is wide-banner; for square spot illustrations use 400×400, for portrait diagrams 480×640. Mixing aspect ratios within a sheet breaks the visual rhythm.
- **Inline annotations vs. caption-only** — this page does both: annotations live inside the SVG ("Jobs are pulled FIFO..."), and the `figcaption` carries a docs-context sub-line ("For 'How jobs are picked up' — intro page header."). For technical figures, keep the explanation *inside* the SVG so it travels with the export.
- **Adding a "copy SVG" button** — alongside Download, a second button that copies the serialised SVG string to the clipboard is a one-line addition: `navigator.clipboard.writeText(src)`. Useful when the figure is destined for paste into another doc, not a file.
- **Light/dark variants** — if the figures need to work on a dark background, duplicate each `<figure>` block rather than introducing dark-mode CSS. The SVGs are concrete artifacts; one set for light, one for dark, both downloadable. Adding `currentColor` and CSS tokens here would defeat the standalone-export contract.

## What this pattern is *not* for

- **Interactive diagrams** — if the figure should respond to clicks (highlight a step, reveal a panel), use Pattern 12 (Annotated Flowchart). The figure sheet treats each SVG as a static export; turning one interactive breaks the "download is what you see" contract.
- **A single hero diagram in a longer document** — when there's one figure embedded in prose, just write the SVG inline in the document and skip the sheet scaffolding. The figure sheet earns its layout cost only when there are ≥3 figures with shared rules.
- **Tuning a single illustration** — for iterating on one diagram (sizing, colours, stroke weights), use Pattern 9 (Animation Sandbox) adapted for static parameters, or just edit the SVG in a vector editor. The figure sheet is for *delivering* a finished set, not exploring one.
