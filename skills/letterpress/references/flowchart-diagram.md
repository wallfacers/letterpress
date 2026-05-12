# Pattern 12 deep-dive: Annotated flowchart

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the two-column canvas+aside layout, the hand-authored SVG with absolutely-positioned nodes and edges, the four node archetypes (process, terminal, gate diamond, success/failure tinted), the colored arrowhead markers, the click handler that swaps the side panel's title/meta/body/code, and the data dictionary that keeps narrative content out of the SVG.

## The principle: the diagram is the index, the panel carries the prose

A flowchart on its own is just a map. To actually *explain* a process — what each step runs, how long it takes, where it can short-circuit — you need a place for prose. Two failure modes are common: cramming explanations inside every node (the chart turns illegible at the size it needs to be readable as a whole), or putting the prose in a long paragraph below the chart (the reader has to keep their eye line between the figure and the text). The annotated-flowchart pattern resolves this by making the SVG a clickable table of contents and the side panel its expanded entry.

The canonical example is a deploy pipeline — twelve nodes connecting `git push main` to `Deploy complete`, with two diamond gates (tests pass? canary healthy?) that branch to failure nodes. The diagram occupies a tall narrow column (620×920 viewBox) and a sticky 300px aside renders the current selection. Click a node, the panel swaps. The pattern works for any process whose nodes have non-trivial detail: deploy pipelines, ETL flows, auth handshakes, state machines, content workflows.

## Page shell

Two columns inside a 980px sheet: a left column that holds the canvas (the SVG card) plus a small legend, and a right column with a sticky aside that renders the current step's detail.

```html
<body>
<div class="sheet">

  <header>
    <div class="eyebrow">Illustrations &amp; Diagrams · Flowchart</div>
    <h1>What happens when you <code>git push</code></h1>
    <p class="lead">
      The deploy pipeline for <code>birchline/web</code>, drawn from <code>.github/workflows/</code> and the
      Argo manifests. Click any step to see what runs, how long it usually takes, and where it can short-circuit.
    </p>
  </header>

  <div class="layout">
    <div>
      <div class="canvas">
        <svg class="flow" viewBox="0 0 620 920">
          <defs>...</defs>
          <!-- edges then nodes -->
        </svg>
      </div>
      <div class="legend">...</div>
    </div>

    <aside id="panel">
      <div class="hint">Click a step in the chart →</div>
      <h3 id="p-title">git push main</h3>
      <div class="meta" id="p-meta">trigger · 0s</div>
      <p id="p-body">...</p>
      <pre id="p-code">...</pre>
    </aside>
  </div>
</div>
<script>...</script>
</body>
```

Body padding `56px 24px 96px` leaves room above the header and a generous tail after the chart so the sticky aside isn't fighting a hard bottom boundary. The 980px max-width keeps line lengths in the lead paragraph readable and gives the layout grid room to breathe.

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  -webkit-font-smoothing: antialiased;
  padding: 56px 24px 96px;
}
.sheet { max-width: 980px; margin: 0 auto; }
```

## Header conventions

Standard letterpress header: eyebrow in mono uppercase, serif h1 at weight 500 with a tight letter-spacing, a one-paragraph lead that doubles as the "how to read this" instruction. The lead leaves the reader knowing exactly what's clickable.

```css
header { margin-bottom: 40px; }
.eyebrow {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 10px;
}
h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 34px;
  letter-spacing: -0.01em;
  margin-bottom: 12px;
}
.lead {
  font-size: 14.5px;
  line-height: 1.6;
  color: var(--gray-700);
  max-width: 640px;
}
.lead code { font-family: var(--mono); font-size: 13px; }
```

Inline `<code>` inside the h1 (`git push`) and inside the lead (`birchline/web`, `.github/workflows/`) makes the diagram feel like it comes from a real repo. The 640px lead cap keeps prose comfortable while the diagram below stretches the full column.

## The two-column layout

```css
.layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  gap: 32px;
  align-items: start;
}
@media (max-width: 920px) { .layout { grid-template-columns: 1fr; } }
```

`minmax(0, 1fr)` on the left column is the load-bearing trick — without the `0` minimum, the SVG's intrinsic size could refuse to shrink and push the aside off-screen on smaller viewports. The aside is a fixed 300px because its contents are prose at a known size; the canvas takes everything else. `align-items: start` lets the aside hug the top of its grid cell rather than stretching to match the canvas height. Below 920px the columns stack — the aside drops below the chart, which is acceptable on narrow viewports where sticky behavior is less useful anyway.

## The canvas card and SVG sizing

The canvas is a single white card holding one SVG. The SVG declares its own coordinate system (`viewBox="0 0 620 920"`) and renders at the column width via `width: 100%`. Because the viewBox aspect ratio is fixed, the chart scales proportionally without distortion — vertical room is implied by the 920 viewBox height.

```css
.canvas {
  border: 1.5px solid var(--gray-300);
  border-radius: 14px;
  background: #fff;
  padding: 28px;
  overflow-x: auto;
}
svg.flow { display: block; width: 100%; height: auto; }
```

`overflow-x: auto` on the canvas is a safety net: if the chart's intrinsic minimum width somehow exceeds the column, the user gets a horizontal scrollbar rather than a clipped diagram. In practice the SVG scales freely thanks to the viewBox, so the scrollbar never appears.

## SVG type styles

Three text classes ride inside the SVG: default node labels (mono, 12px, slate), `.sub` for the small caption under each label (10px, gray-500), and `.lbl` for edge labels like "pass" or "fail → status" (10px, gray-500). `pointer-events: none` on text is essential — without it, clicking on a node's label would catch the click on the `<text>` element instead of bubbling to the `<g class="node">`, breaking the handler.

```css
.flow text {
  font-family: var(--mono);
  font-size: 12px;
  fill: var(--slate);
  pointer-events: none;
}
.flow .sub { font-size: 10px; fill: var(--gray-500); }
.flow .lbl { font-size: 10px; fill: var(--gray-500); }
```

Mono is the right choice here: nodes hold technical content (workflow names, image tags, durations) and the monospace tells the reader at a glance that what they're reading is identifier-like, not prose.

## The four node archetypes

Four shape conventions encode meaning before the reader has parsed any words. A normal `.node` is a white rounded rectangle. `.node.term` is the terminal pill — same rectangle, but with a much larger corner radius (22px) so the silhouette reads as a capsule. `.node.gate` is a diamond drawn as a `<path>`. `.node.ok` and `.node.bad` tint the rectangle olive or rust to mark success/failure terminals or side-effect failure nodes.

```css
.node rect       { fill: #fff; stroke: var(--gray-300); stroke-width: 1.5; rx: 8; }
.node.term rect  { fill: var(--gray-150); rx: 22; }
.node.gate path  { fill: #fff; stroke: var(--gray-300); stroke-width: 1.5; }
.node.ok rect    { fill: rgba(120,140,93,0.12); stroke: var(--olive); }
.node.bad rect   { fill: rgba(176,74,63,0.10); stroke: var(--rust); }
```

Notice that `.term` overrides `rx` to 22 — set the rect to a 44px height and 22 effectively becomes "fully rounded". Notice also that `.ok` and `.bad` use *very* low opacity tints (12% and 10%) — they hint at color without competing with the prose. The borders carry the actual signal: olive for success, rust for failure.

The hover and active states are the interaction tells:

```css
.node { cursor: pointer; transition: transform 120ms ease; }
.node:hover { transform: translateY(-1px); }
.node.active rect,
.node.active path { stroke: var(--clay); stroke-width: 2; }
```

The 1px lift on hover is small enough not to disrupt the diagram's geometry but large enough that the cursor change is reinforced by a visible response. The 120ms transition matches the design system's standard interaction duration — fast enough to feel responsive, slow enough not to read as a snap.

The `.active` rule is the visual link between the node and the side panel: a 2px clay outline says "this is the node whose detail you're currently reading". Clay is the design system's accent and is reserved for this kind of focus state — it's louder than olive/rust so it always wins the visual hierarchy.

## Edges and arrowheads

Edges are `<path>` elements with the `.edge` class. Three variants: plain (gray-500 stroke), `.yes` (olive, for the success branch out of a gate), `.no` (rust, dashed, for the failure branch).

```css
.edge       { stroke: var(--gray-500); stroke-width: 1.5; fill: none; marker-end: url(#arrow); }
.edge.no    { stroke: var(--rust); stroke-dasharray: 4 4; marker-end: url(#arrow-rust); }
.edge.yes   { stroke: var(--olive); marker-end: url(#arrow-olive); }
```

`fill: none` is critical — without it, any curved path would fill its enclosed area opaque white and obscure the diagram beneath. The `stroke-dasharray: 4 4` on `.no` is the second signal that this is a failure branch; combined with the rust color and rust arrowhead, the eye reads "exception path" without needing a label.

Each edge variant needs its own arrowhead marker, because SVG markers don't inherit `currentColor` reliably across browsers when applied via `marker-end`. The convention is to declare three markers in `<defs>`, one per color:

```html
<defs>
  <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
    <path d="M0,0 L10,5 L0,10 z" fill="#87867F"/>
  </marker>
  <marker id="arrow-rust" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
    <path d="M0,0 L10,5 L0,10 z" fill="#B04A3F"/>
  </marker>
  <marker id="arrow-olive" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
    <path d="M0,0 L10,5 L0,10 z" fill="#788C5D"/>
  </marker>
</defs>
```

The `refX="9"` places the marker's anchor near the tip of the triangle so the arrowhead lands *at* the target rather than past it. `orient="auto-start-reverse"` lets the same marker work whether it's a `marker-end` or `marker-start`, future-proofing for diagrams that need bidirectional flow.

## The edge geometry

Edges are hand-positioned. Vertical edges between stacked nodes are simple straight lines; the failure branches are quadratic-bezier curves that arc around the main column. Here is the full edge list with the labels that accompany them:

```html
<!-- edges -->
<path class="edge" d="M310,56 L310,92"/>
<path class="edge" d="M310,140 L310,176"/>
<path class="edge" d="M310,224 L310,262"/>
<path class="edge yes" d="M310,326 L310,368"/>
<text class="lbl" x="320" y="350">pass</text>
<path class="edge no" d="M268,294 C190,294 150,294 150,212 L150,212"/>
<text class="lbl" x="138" y="260" fill="#B04A3F">fail → status</text>
<path class="edge" d="M310,416 L310,452"/>
<path class="edge" d="M310,500 L310,538"/>
<path class="edge yes" d="M310,602 L310,644"/>
<text class="lbl" x="320" y="626">healthy</text>
<path class="edge no" d="M352,570 C470,570 470,690 392,720"/>
<text class="lbl" x="448" y="636" fill="#B04A3F">canary fails</text>
<path class="edge" d="M310,692 L310,730"/>
<path class="edge" d="M310,778 L310,816"/>
```

A few things to notice about the geometry. The main spine sits at `x=310` (centered in the 620-wide viewBox), and every vertical edge connects `(310, y1)` to `(310, y2)` where y1 is the bottom edge of the source node and y2 is the top edge of the destination. The cubic-bezier failure branches use control points that pull the curve sideways before delivering it to the failure node — `M268,294 C190,294 150,294 150,212` starts at the gate's left vertex, sweeps out to x=150, and lands on top of the status node at (150, 212).

Edge labels are inline `fill="#B04A3F"` for failure branches to match the rust stroke. The "pass" and "healthy" labels stay in the default `.lbl` gray; the labels exist mostly to disambiguate the diamond's two exits.

The order matters: edges are drawn first, then nodes. SVG paints in document order, so nodes drawn after edges sit on top, hiding the small overlap where the arrow ends.

## The nodes, drawn

Each node is a `<g class="node ...">` containing its shape (a `<rect>` for boxes, a `<path>` for diamonds) and one or two `<text>` elements. The `data-k` attribute is the lookup key into the detail dictionary.

```html
<!-- nodes -->
<g class="node term" data-k="push">
  <rect x="230" y="12" width="160" height="44"/>
  <text x="310" y="38" text-anchor="middle">git push main</text>
</g>

<g class="node" data-k="ci">
  <rect x="210" y="92" width="200" height="48"/>
  <text x="310" y="112" text-anchor="middle">CI · lint + typecheck</text>
  <text class="sub" x="310" y="128" text-anchor="middle">~2 min · ci.yml</text>
</g>

<g class="node" data-k="test">
  <rect x="210" y="176" width="200" height="48"/>
  <text x="310" y="196" text-anchor="middle">Unit + integration tests</text>
  <text class="sub" x="310" y="212" text-anchor="middle">~6 min · 3 shards</text>
</g>

<g class="node gate" data-k="gate-tests">
  <path d="M310,262 L352,294 L310,326 L268,294 Z"/>
  <text x="310" y="298" text-anchor="middle">pass?</text>
</g>

<g class="node bad" data-k="status">
  <rect x="60" y="176" width="180" height="48"/>
  <text x="150" y="196" text-anchor="middle">Post failure status</text>
  <text class="sub" x="150" y="212" text-anchor="middle">slack #deploys</text>
</g>

<g class="node" data-k="build">
  <rect x="210" y="368" width="200" height="48"/>
  <text x="310" y="388" text-anchor="middle">Build + push image</text>
  <text class="sub" x="310" y="404" text-anchor="middle">ghcr.io/birchline/web</text>
</g>

<g class="node" data-k="canary">
  <rect x="210" y="452" width="200" height="48"/>
  <text x="310" y="472" text-anchor="middle">Argo canary 5%</text>
  <text class="sub" x="310" y="488" text-anchor="middle">10 min soak</text>
</g>

<g class="node gate" data-k="gate-canary">
  <path d="M310,538 L352,570 L310,602 L268,570 Z"/>
  <text x="310" y="574" text-anchor="middle">SLO ok?</text>
</g>

<g class="node" data-k="promote">
  <rect x="210" y="644" width="200" height="48"/>
  <text x="310" y="664" text-anchor="middle">Promote 25 → 50 → 100%</text>
  <text class="sub" x="310" y="680" text-anchor="middle">~8 min</text>
</g>

<g class="node bad" data-k="rollback">
  <rect x="392" y="700" width="170" height="48"/>
  <text x="477" y="720" text-anchor="middle">Auto-rollback</text>
  <text class="sub" x="477" y="736" text-anchor="middle">revert image tag</text>
</g>

<g class="node" data-k="smoke">
  <rect x="210" y="730" width="200" height="48"/>
  <text x="310" y="750" text-anchor="middle">Smoke tests in prod</text>
  <text class="sub" x="310" y="766" text-anchor="middle">playwright · 90s</text>
</g>

<g class="node ok term" data-k="done">
  <rect x="230" y="816" width="160" height="44"/>
  <text x="310" y="843" text-anchor="middle">✅ Deploy complete</text>
</g>
```

A few details worth pulling out. The terminal nodes (`push` and `done`) are 160×44 — narrower and shorter than the process nodes (200×48) — which reinforces their role as the bookends of the chart. The main-spine process nodes all share `x="210" width="200"`, so their left and right edges align vertically; this is what makes the spine read as a column rather than a stack of boxes drifting at slightly different x-coordinates.

The diamond `path` is drawn with four absolute points: top, right, bottom, left, then `Z` to close. The two diamonds in this chart both sit centered on the spine (`x=310` at top and bottom, `x=268/352` at the left/right vertices). The label sits two-thirds down the diamond at `y=298` and `y=574` — visually centered, not mathematically centered, because the diamond's wider middle gives the label room.

The two failure nodes (`status` and `rollback`) live off-spine: `status` at x=60–240 to the left, `rollback` at x=392–562 to the right. They're tinted with `.bad` so the rust stroke reinforces "this is the unhappy path".

The terminal success node has both `.ok` and `.term` classes — the larger rx from `.term` plus the olive tint from `.ok` makes it read unambiguously as "success state, end of flow". The checkmark emoji inside the label is a small concession to clarity; an unadorned "Deploy complete" would work too.

## The legend

A small legend sits below the canvas with four chips matching the four node archetypes. The chips are pure CSS (no SVG repeat).

```html
<div class="legend">
  <span><i class="chip"></i> process step</span>
  <span><i class="chip gate"></i> decision</span>
  <span><i class="chip ok"></i> terminal success</span>
  <span><i class="chip bad"></i> failure path</span>
</div>
```

```css
.legend {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
  margin-top: 18px;
  font-size: 12px;
  color: var(--gray-700);
}
.legend span { display: inline-flex; align-items: center; gap: 8px; }
.chip { width: 22px; height: 14px; border: 1.5px solid var(--gray-300); border-radius: 4px; background: #fff; }
.chip.gate { transform: rotate(45deg); width: 12px; height: 12px; border-radius: 2px; }
.chip.ok   { background: rgba(120,140,93,0.12); border-color: var(--olive); }
.chip.bad  { background: rgba(176,74,63,0.10); border-color: var(--rust); }
```

The `.chip.gate` reuse is clever — same div, just rotated 45 degrees and resized down, and you have a tiny diamond that matches the in-chart shape. Reusing a single base class with modifier classes (`.ok`, `.bad`, `.gate`) keeps the legend visually faithful to the diagram without duplicating SVG markup.

## The side panel (aside)

The aside is the prose half of the artifact. It declares five slots — hint, title, meta, body, code — and the click handler swaps their contents.

```html
<aside id="panel">
  <div class="hint">Click a step in the chart →</div>
  <h3 id="p-title">git push main</h3>
  <div class="meta" id="p-meta">trigger · 0s</div>
  <p id="p-body">A push or merge to <code>main</code> fires the <code>deploy</code> workflow. Pushes to other branches stop after CI and never reach the image build.</p>
  <pre id="p-code">on:
  push:
    branches: [main]</pre>
</aside>
```

```css
aside {
  position: sticky;
  top: 24px;
  border: 1.5px solid var(--gray-300);
  border-radius: 14px;
  background: #fff;
  padding: 20px 20px 22px;
}
aside .hint {
  font-size: 12px;
  color: var(--gray-500);
  margin-bottom: 14px;
}
aside h3 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  margin-bottom: 6px;
}
aside .meta {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  margin-bottom: 14px;
}
aside p {
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--gray-700);
  margin-bottom: 12px;
}
aside pre {
  font-family: var(--mono);
  font-size: 11.5px;
  line-height: 1.55;
  background: var(--gray-150);
  border: 1px solid var(--gray-300);
  border-radius: 8px;
  padding: 10px 12px;
  white-space: pre-wrap;
  color: var(--slate);
}
```

`position: sticky` with `top: 24px` is what makes the panel stay visible as the reader scrolls a long chart. The 24px offset keeps a small breathing space between the panel's top edge and the viewport — without that gap the panel feels glued to the chrome.

The five-slot layout — eyebrow-hint, serif title, mono meta line, prose body, mono code block — is a complete unit of explanation. Each slot does one job, and the consistent slot list across all twelve entries trains the reader to know where to look for each kind of information.

`white-space: pre-wrap` on the pre block preserves indentation in the code but still wraps long lines — important because the panel is only 300px wide and many real config snippets have lines wider than that.

## The data dictionary

The narrative content lives outside the SVG in a JS object keyed by `data-k`. Each entry has the four fields the panel renders. Keeping prose in JS instead of in the SVG keeps both readable: the SVG holds geometry, the dictionary holds language.

```javascript
const DETAIL = {
  push: {
    title: "git push main",
    meta: "trigger · 0s",
    body: "A push or merge to <code>main</code> fires the <code>deploy</code> workflow. Pushes to other branches stop after CI and never reach the image build.",
    code: "on:\n  push:\n    branches: [main]"
  },
  ci: {
    title: "CI · lint + typecheck",
    meta: "github actions · ~2 min",
    body: "Runs ESLint and <code>tsc --noEmit</code> in parallel. This is the only job that also runs on pull-request branches, so it stays fast on purpose.",
    code: "jobs:\n  lint:\n    run: pnpm lint && pnpm typecheck"
  },
  test: {
    title: "Unit + integration tests",
    meta: "github actions · ~6 min · 3 shards",
    body: "Vitest unit suite plus the API integration tests against an ephemeral Postgres. Sharded three ways; the slowest shard gates the pipeline.",
    code: "strategy:\n  matrix:\n    shard: [1, 2, 3]\nrun: pnpm test --shard ${{ matrix.shard }}/3"
  },
  "gate-tests": {
    title: "Tests pass?",
    meta: "decision",
    body: "Any shard failing short-circuits here. Nothing is built, and a red status is posted back to the PR and to <code>#deploys</code>.",
    code: "needs: [test]\nif: success()"
  },
  status: {
    title: "Post failure status",
    meta: "side-effect · ~5s",
    body: "The <code>notify</code> job posts the failing shard's summary to Slack and sets the commit status to <code>failure</code>. Pipeline ends.",
    code: "uses: slackapi/slack-github-action@v1\nwith:\n  channel: '#deploys'"
  },
  build: {
    title: "Build + push image",
    meta: "github actions · ~4 min",
    body: "Docker buildx with layer caching. Tags the image with the short SHA and pushes to GHCR. This is the first step that produces an artifact.",
    code: "tags: ghcr.io/birchline/web:${{ github.sha }}"
  },
  canary: {
    title: "Argo canary 5%",
    meta: "argo rollouts · 10 min soak",
    body: "Argo shifts 5% of traffic to the new ReplicaSet and watches the error-rate and p95 SLOs for ten minutes before deciding.",
    code: "steps:\n  - setWeight: 5\n  - pause: { duration: 10m }\n  - analysis: slo-check"
  },
  "gate-canary": {
    title: "Canary healthy?",
    meta: "decision · analysis template",
    body: "The <code>slo-check</code> analysis compares error rate and p95 against the previous revision. Either metric breaching for two consecutive intervals fails the gate.",
    code: "successCondition: result.error_rate < 0.5\n               && result.p95_ms < 800"
  },
  promote: {
    title: "Promote 25 → 50 → 100%",
    meta: "argo rollouts · ~8 min",
    body: "Three more weight steps with a short pause between each. The same analysis runs at every step, so a late regression still aborts.",
    code: "- setWeight: 25\n- pause: { duration: 2m }\n- setWeight: 50\n- pause: { duration: 2m }\n- setWeight: 100"
  },
  rollback: {
    title: "Auto-rollback",
    meta: "argo rollouts · ~30s",
    body: "On a failed analysis Argo flips traffic back to the stable ReplicaSet and marks the rollout <code>Degraded</code>. A page goes to the on-call.",
    code: "abort:\n  scaleDownDelaySeconds: 30"
  },
  smoke: {
    title: "Smoke tests in prod",
    meta: "github actions · ~90s",
    body: "A tiny Playwright suite hits the public URL: load the homepage, sign in with a synthetic account, create and delete one record.",
    code: "run: pnpm playwright test smoke/\nenv:\n  BASE_URL: https://birchline.app"
  },
  done: {
    title: "Deploy complete",
    meta: "terminal · ~30 min total",
    body: "Commit status flips to <code>success</code>, the rollout is marked <code>Healthy</code>, and the SHA is recorded as the new stable revision.",
    code: "✓ web@a1b9e3f live on prod"
  }
};
```

The meta field is doing a lot of work: it conveys the technology (`github actions`, `argo rollouts`), the type of step (`decision`, `terminal`, `trigger`, `side-effect`), and the cost (`~2 min`, `~30s`, `~30 min total`). Three pieces of structured metadata in a single mono-formatted line, separated by `·` middots — far more legible than a table.

The body field uses inline `<code>` liberally — `slo-check`, `#deploys`, `Degraded`, `success`. The body is HTML, not text, which is why `B.innerHTML = d.body` is the right call below. The title and meta are plain text and use `textContent`.

The code field is a `\n`-separated string. Because the code block uses `white-space: pre-wrap`, the newlines render as line breaks and the indentation is preserved.

## The click handler

Twelve lines of plain JS wire the nodes to the panel. The handler:

1. Finds all nodes and the four panel slot elements once at load
2. On every node click: clears `.active` from all nodes, sets it on the clicked one, looks up the detail entry, and writes each field into its slot
3. Sets the initial active node by selecting the `push` node and adding `.active` so the page never opens in a "nothing selected" state

```javascript
const nodes = document.querySelectorAll(".node");
const T = document.getElementById("p-title");
const M = document.getElementById("p-meta");
const B = document.getElementById("p-body");
const C = document.getElementById("p-code");

nodes.forEach(n => {
  n.addEventListener("click", () => {
    nodes.forEach(x => x.classList.remove("active"));
    n.classList.add("active");
    const d = DETAIL[n.dataset.k];
    if (!d) return;
    T.textContent = d.title;
    M.textContent = d.meta;
    B.innerHTML = d.body;
    C.textContent = d.code;
  });
});
document.querySelector('.node[data-k="push"]').classList.add("active");
```

A few details worth noting. The `if (!d) return` guard means you can add a node with no detail entry and it simply won't update the panel — useful while authoring. Using `textContent` for title and meta is a small XSS-hygiene reflex even though all content is hard-coded; only the body uses `innerHTML` because it deliberately contains markup. The final line bootstraps the initial state by adding `.active` to the push node — but doesn't fire its click handler, because the panel's initial HTML already matches the `push` entry. (If you ever break that invariant by changing the panel's initial content, dispatching a `click` event on the push node instead of just adding the class is the more robust pattern.)

## Why no panel-content animation

Tempting to fade the panel out and back in on every click. Don't. The panel update is the *answer* to a click — making the reader wait through a transition before reading the answer adds latency without communicating anything. The node's clay outline transition already provides the "I heard you" feedback. Instantaneous panel updates are correct.

## Common variations

- **Horizontal flow** — for shorter pipelines (3-6 nodes), rotate the spine to horizontal. Same node shapes, same edge conventions, just `width > height` viewBox and edges along the x-axis. Use this when the steps fit on one row at a comfortable size; otherwise the vertical column scales better.
- **Multiple parallel branches** — fan out from a gate into 2-4 parallel lanes that re-merge later. Place the lanes at `x = 100, 250, 400, 550` and let edges curve out and back in. The active-state styling still works because nodes are independent of layout.
- **Subgraph clusters** — wrap related nodes in a labelled rounded-rectangle "swimlane" drawn as a `<rect>` behind the nodes. Use a 1px dashed gray-300 stroke for the lane, and a small mono label in the lane's top-left.
- **Time scale on the side** — for a real timeline (not just an ordering), add a y-axis with minute markers along the left edge of the canvas. Useful when "how long this step takes" is the headline question.
- **Severity instead of success/failure** — for non-pipeline diagrams (auth flows, content workflows), recolor the success/failure nodes to whatever your axis is: e.g., olive for "user action", clay for "system action", oat for "external service".

## What this pattern is *not* for

- **State machines with lots of bidirectional transitions** — when arrows cross and double back, the geometry gets unreadable. Use a force-directed graph library or switch to a state-transition table.
- **Sequence diagrams** — when the question is "who calls whom in what order", use Pattern 11 (SVG Figure Sheet) with a sequence-diagram figure, not a flowchart. Sequence diagrams have time on the y-axis; flowcharts have control flow.
- **Pure data flow without decisions** — when there are no gates and no failure paths, the diamonds and rust tints are unused. Use a simpler ASCII-style boxes-and-arrows diagram, or describe it in prose with a small inline SVG.
- **More than ~20 nodes** — the side panel approach assumes the reader will click through most of the nodes. Past 20, the chart becomes a wall and the panel becomes a chore. Break into multiple charts (one per phase) or switch to Pattern 14 (Feature Explainer) with collapsible sections.
