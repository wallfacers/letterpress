# Pattern 15 deep-dive: Concept explainer

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the main+sticky-aside layout, the live SVG demo with deterministic hashing so values are stable across reloads, the slider+button control cluster, the dot-underlined glossary terms that highlight the right `<dt>` on hover, the bad/good comparison table, the readout that surfaces a quantitative claim ("17%" moved) so the demo earns its place, and the small color-coding system that lets a single SVG carry the entire argument.

## The principle: the demo is the argument

A concept explainer fails when the prose tells you what's true and the diagram just decorates the paragraph. It succeeds when you can read the prose, drag a slider, and *watch the claim be true* — and then, when you cannot help yourself, drag another slider and discover an edge case the prose didn't mention. The canonical example here is consistent hashing: the lead paragraph asserts that naive `hash mod N` moves "almost all" keys while consistent hashing moves "roughly K/N." The demo's readout reports exact numbers — "5 (15%) moved on last change" — every time you remove or add a node. The claim becomes checkable in one click.

Two structural commitments follow from that stance. First, the demo gets the centerpiece slot — first viewport, full-width-minus-glossary, surrounded by white space — because if the demo is buried below the fold the reader closes the tab before reaching it. Second, every term that has a precise technical meaning is dotted-underlined and wired to the glossary, so a reader who doesn't know "successor" or "vnode" never has to decide between scrolling away or guessing. The page reads top-to-bottom for the curious, but supports random-access reading for the careful — exactly the shape concept material needs.

## Page shell

Two regions: a `<main>` column with the prose, demo, table, and follow-up, and a `<aside>` glossary that sticks to the top of the viewport on wide screens and falls below the main column on narrow ones.

```html
<body>
  <div class="page">
    <main>
      <div class="eyebrow">Research & Learning · concept explainer</div>
      <h1>Consistent hashing, in one ring</h1>
      <p class="lead">[the claim, in plain prose with inline <code> for the formula]</p>

      <h2>The trick: hash onto a circle, not a line</h2>
      <p>[the mental model, with <span class="term" data-term="..."> on technical words]</p>

      <div class="demo">
        <div class="demo-grid">
          <svg class="ring" id="ring" viewBox="0 0 260 260"></svg>
          <div class="controls">
            <!-- sliders, buttons, readout -->
          </div>
        </div>
      </div>
      <p style="font-size:13px; color:var(--gray-500);">[caption interpreting the demo]</p>

      <h2>Versus <code>mod N</code></h2>
      <table>[bad/good comparison]</table>

      <h2>Where you'll meet it</h2>
      <p>[real-world grounding, more glossary terms]</p>
    </main>

    <aside>
      <div class="label">Glossary</div>
      <dl id="gloss">
        <dt data-g="ring">Ring</dt>
        <dd>[definition]</dd>
        <!-- ... -->
      </dl>
    </aside>
  </div>
</body>
```

The page-level CSS:

```css
body {
  background: var(--ivory);
  color: var(--gray-700);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.65;
  -webkit-font-smoothing: antialiased;
  padding: 56px 24px 120px;
}
.page {
  max-width: 1100px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 240px;
  gap: 48px;
}
@media (max-width: 960px) { .page { grid-template-columns: 1fr; } aside { order: 2; position: static; } }
```

Three things to notice. `1100px` is narrower than the dashboard-style 1240px container you'd use for a metrics page — explainers want prose, and prose wants line lengths in the 60–80 character zone. The aside is `240px` fixed, not a fraction, because the glossary's job is steady reference; it shouldn't stretch with the viewport. And the breakpoint at `960px` does two things in one rule: collapses the grid and reorders the aside below the main content, so on a phone the reader gets the demo before the glossary. `align-self: start` on the aside (set later) is what allows `position: sticky` inside a grid cell to work — without it the aside would stretch to the row height and never stick.

## Header and prose typography

The header pattern is consistent across the catalog: a mono eyebrow tag, a serif h1, and a `.lead` paragraph that does the heavy lifting of stating the claim.

```css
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
  font-size: 33px;
  color: var(--slate);
  letter-spacing: -0.01em;
  margin-bottom: 12px;
}
.lead { max-width: 640px; margin-bottom: 8px; }
h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 22px;
  color: var(--slate);
  margin: 40px 0 12px;
}
p { margin-bottom: 12px; max-width: 680px; }
code { font-family: var(--mono); font-size: 13px; }
```

The `max-width: 680px` on `p` (and `640px` on `.lead`) is the most consequential decision here. The grid gives the main column up to `~820px` of usable width, but a paragraph at full width becomes hard to scan — capping the measure at ~80 characters keeps the rhythm comfortable while leaving slack on the right for inline elements (an aside callout, an inline figure, a marginalia note) if you want to add them later. The `<code>` tag drops to `13px` so inline `hash(key) mod N` doesn't bulge the line height.

H2 gets `margin: 40px 0 12px` — generous space *above* to separate sections, tight space *below* to bind the heading to its first paragraph. This is the standard typographic move: heading and its paragraph are one unit, separated from the next unit.

## Glossary terms inline

```css
.term {
  border-bottom: 1.5px dotted var(--clay);
  cursor: help;
  color: var(--slate);
}
```

A glossary term is just a `<span class="term" data-term="node">nodes</span>` in the prose. The dotted-clay underline is the affordance: it says "this word is defined somewhere if you need it" without screaming. `cursor: help` (the question-mark cursor) confirms on hover. The `data-term` attribute names the target — the JS hover handler uses it to find the matching `<dt data-g="...">` in the glossary and highlight it.

This pattern beats tooltips for a few reasons. Tooltips block the surrounding text and disappear when you try to read the rest of the sentence. A sidebar glossary stays put — once you've hovered "node" and seen the `<dt>` flash clay in the aside, you can continue reading the sentence and let your eyes drift right when you need the definition again. The dotted line is heavier than the typical 1px because the page uses 1.5px borders throughout; matching that weight keeps the underline from looking accidental.

## The demo panel

The demo is wrapped in a `.demo` card and laid out as a two-column grid: SVG ring on the left, controls and readout on the right.

```css
.demo {
  border: 1.5px solid var(--gray-300);
  border-radius: 14px;
  background: #fff;
  padding: 24px;
  margin: 12px 0 8px;
}
.demo-grid {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 28px;
  align-items: center;
}
@media (max-width: 760px) { .demo-grid { grid-template-columns: 1fr; } }
```

The `14px` radius (a touch larger than the page's standard `12px`) makes the demo card read as a discrete artifact — slightly more "instrument" than the surrounding prose blocks. `align-items: center` vertically centers the ring against the taller controls column, which lands the readout near the ring's lower-third — close enough to scan together. The breakpoint at `760px` collapses to a single column before the page itself collapses (`960px`), so on a tablet the demo gets its own stacked layout while the prose+glossary side-by-side still works.

### The SVG ring

```css
svg.ring { display: block; width: 100%; max-width: 320px; }
.ring .track { fill: none; stroke: var(--gray-300); stroke-width: 14; }
.ring .arc   { fill: none; stroke-width: 14; transition: stroke-dasharray 300ms ease; }
.ring .node  { stroke: #fff; stroke-width: 2; transition: cx 300ms, cy 300ms, opacity 200ms; }
.ring .key   { fill: var(--slate); transition: cx 300ms, cy 300ms; }
.ring .lbl   { font-family: var(--mono); font-size: 10px; fill: var(--gray-500); }
```

Five primitives, each in its own class so the JS only sets `d`, `cx`, `cy`, and `fill` — never style. `.track` is the unowned background ring (gray-300), drawn once. `.arc` is an owned segment, colored per-node, sharing the same `stroke-width: 14` so an arc visually replaces a stretch of track. `.node` is a small filled circle on the ring with a 2px white stroke that prevents node and arc colors from blurring into each other at the joins. `.key` is a smaller (radius 3.5) dot at a smaller radius (78 vs 100), filled with its owner's color so the visual mapping "key inherits node color" is immediate. `.lbl` is the small "0" label at the top of the ring.

Transitions are scoped to the properties that change during interaction: `stroke-dasharray` on arcs (for any future dash-based animation), `cx`/`cy` on nodes and keys (so when a node is added at a random position, the keys near it slide across to their new owner), and `opacity` on nodes (for fade-in). `300ms` is long enough that you see the rebalancing happen but short enough that rapid slider drags don't lag. The keys transition at the same `300ms` so a node and its newly-acquired keys arrive at the same moment.

### Why a ring (and not a bar)

The whole point of consistent hashing is that the hash space wraps. A bar diagram could show the same data but would hide the wrap with an arrow that says "and then back to the start"; a ring makes the topology native — there is no start. The `viewBox="0 0 260 260"` is square; the ring has center `(130, 130)`, radius `100` for nodes and arcs, and radius `78` for keys (close enough to the ring that the visual ownership is unambiguous, far enough inside that keys never overlap nodes). The "0" label sits above the ring at `y=18`, anchoring the orientation.

### Controls

```css
.controls { font-size: 13px; }
.controls .row { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
.controls label { width: 64px; color: var(--gray-500); font-family: var(--mono); font-size: 11px; }
.controls .val { font-family: var(--mono); font-size: 12px; color: var(--slate); width: 28px; }
.controls input[type=range] { flex: 1; accent-color: var(--clay); }
.controls button {
  appearance: none;
  border: 1.5px solid var(--gray-300);
  background: var(--gray-150);
  border-radius: 6px;
  font-family: var(--mono);
  font-size: 11px;
  padding: 6px 10px;
  cursor: pointer;
  margin-right: 6px;
}
.controls button:hover { background: var(--oat); }
```

Each control row is `label | slider | value`. The label is mono, gray-500, and fixed-width (`64px`) so two stacked rows align — "nodes" and "keys" sit in the same column even though they're different lengths. The value readout is also fixed-width (`28px`) so the slider doesn't shift sideways as the digit count changes (e.g. `8` → `32`). Sliders use `accent-color: var(--clay)` which is the cheapest way to brand a native `<input type=range>` — modern browsers color the thumb and the filled track in one property.

Buttons are deliberately understated: small (`6px 10px` padding), mono font at `11px`, gray-150 background with gray-300 border, oat on hover. They sit below the sliders rather than beside them because the three actions (`remove a node`, `add a node`, `reset`) are discrete events while the sliders are continuous parameters — different verbs deserve different layouts. The hover state goes to `oat` rather than `clay` because the buttons aren't the primary call to action; the sliders are.

```html
<div class="controls">
  <div class="row">
    <label>nodes</label>
    <input id="nSlider" type="range" min="2" max="8" value="4">
    <span class="val" id="nVal">4</span>
  </div>
  <div class="row">
    <label>keys</label>
    <input id="kSlider" type="range" min="10" max="60" value="32" step="2">
    <span class="val" id="kVal">32</span>
  </div>
  <div>
    <button id="rm">remove a node</button>
    <button id="add">add a node</button>
    <button id="reset">reset</button>
  </div>
  <div class="readout" id="readout">
    <b>4</b> nodes · <b>32</b> keys · <span class="moved">—</span> moved on last change
  </div>
</div>
```

Slider ranges are picked for visibility: `2–8` nodes is the band where you can still count arcs by eye and where the "1 in N+1 moved" claim is most legible (at 32 nodes you'd struggle to *see* an arc shift). Keys `10–60` step `2` gives ~25 distinct steps — fine-grained enough to feel continuous but not so fine that you can't drag back to "32" precisely.

### The readout

```css
.readout {
  border-top: 1px solid var(--gray-300);
  margin-top: 16px;
  padding-top: 14px;
  font-size: 13px;
}
.readout b { color: var(--slate); }
.moved { color: var(--clay); font-family: var(--mono); }
```

The readout is the quantitative payoff: `4 nodes · 32 keys · 5 (15%) moved on last change`. Counts are bold-slate (the numbers you control); the moved count is clay-mono (the number you discover). The dividing rule on top separates "controls" from "consequence" — the part the user changes from the part the demo reports back.

This element is what makes the page an *explainer* rather than a toy. Without it, the demo would be a pretty animation; with it, the demo earns the lead paragraph's claim every time you click "remove a node." Always include something like this in a concept demo — a single number, a single percent, a single class label — that converts the live state into evidence for the prose.

## Caption below the demo

```html
<p style="font-size:13px; color:var(--gray-500); max-width:640px;">
  Colored arcs show ownership. Removing a node hands its arc to its clockwise neighbor; every dot outside
  that arc keeps its color. That's the whole idea.
</p>
```

One paragraph, gray-500, smaller than body — clearly secondary, clearly tied to the demo above. The sentence pattern is *visual claim → behavioral claim → punchline*: tells you how to read the picture, tells you what the picture does when you interact, and then collapses the whole concept into "that's the whole idea." If you can write that last clause for your own demo, the explainer is doing its job.

## The comparison table

```css
table {
  border-collapse: collapse;
  width: 100%;
  max-width: 640px;
  font-size: 13.5px;
  margin: 12px 0;
}
th, td { text-align: left; padding: 10px 12px; border-bottom: 1px solid var(--gray-300); }
th { font-family: var(--mono); font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em; color: var(--gray-500); font-weight: 500; }
td.bad { color: #B04A3F; }
td.good { color: var(--olive); }
```

```html
<table>
  <thead><tr><th></th><th>hash mod N</th><th>consistent hashing</th></tr></thead>
  <tbody>
    <tr><td>Keys moved when N→N+1</td><td class="bad">~ (N−1)/N of all keys</td><td class="good">~ 1/(N+1)</td></tr>
    <tr><td>Hot-spot risk</td><td class="good">even by construction</td><td>uneven — fix with <span class="term" data-term="vnode">virtual nodes</span></td></tr>
    <tr><td>Lookup cost</td><td class="good">O(1)</td><td>O(log N) (binary search on ring)</td></tr>
    <tr><td>Used by</td><td>array sharding, simple LB</td><td>Dynamo, Cassandra, Memcached clients, Envoy</td></tr>
  </tbody>
</table>
```

This is the page's most important honesty move: the table doesn't only say "consistent hashing wins." Row 2 says naive `mod N` is actually better for hot-spot risk (and consistent hashing only catches up via vnodes). Row 3 says `mod N` is `O(1)` while consistent hashing is `O(log N)`. The page is selling consistent hashing but admits the tradeoffs in the same table — that earns the reader's trust for the rest of the argument.

The visual treatment supports the honesty. `td.bad` is `#B04A3F` (a darker rust, distinct from the clay used elsewhere) and `td.good` is `var(--olive)`. Cells without a class stay default gray-700 — neutral facts. The mono uppercase headers (`hash mod N`, `consistent hashing`) read as labels rather than competing prose. `border-bottom: 1px solid var(--gray-300)` between rows (only — no vertical borders, no outer border) gives the table breathing room while keeping rows readable; the lighter weight here than elsewhere on the page (1px not 1.5px) is intentional, because dense table rules read heavy fast.

Note the `<span class="term" data-term="vnode">` inside a cell — terms work inside the table the same as in prose, so hovering "virtual nodes" still highlights the right glossary entry.

## The glossary aside

```css
aside {
  position: sticky;
  top: 32px;
  align-self: start;
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: #fff;
  padding: 18px 18px 8px;
}
aside .label {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 12px;
}
aside dl dt {
  font-family: var(--serif);
  font-size: 15px;
  color: var(--slate);
  margin-top: 0;
}
aside dl dd {
  font-size: 12.5px;
  line-height: 1.5;
  color: var(--gray-700);
  margin: 2px 0 14px;
}
aside dl dt.hl, aside dl dt.hl + dd {
  background: rgba(217,119,87,0.10);
  margin-left: -8px;
  margin-right: -8px;
  padding-left: 8px;
  padding-right: 8px;
  border-radius: 4px;
}
```

```html
<aside>
  <div class="label">Glossary</div>
  <dl id="gloss">
    <dt data-g="ring">Ring</dt>
    <dd>The hash function's output range, treated as a circle so the value after <code>max</code> is <code>0</code>.</dd>
    <dt data-g="node">Node</dt>
    <dd>A server placed on the ring at <code>hash(node_id)</code>. Owns every key between it and its anticlockwise neighbor.</dd>
    <dt data-g="arc">Arc</dt>
    <dd>The stretch of ring a node owns. Removing a node merges its arc into the next node's.</dd>
    <dt data-g="vnode">Virtual node</dt>
    <dd>Placing each physical node at many ring positions so arcs are small and evenly sized.</dd>
    <dt data-g="successor">Successor</dt>
    <dd>The first node clockwise from a given point — the owner of any key landing there.</dd>
  </dl>
</aside>
```

A few small choices that punch above their weight:

- **Serif `<dt>`, sans `<dd>`** — the term reads as a heading-of-itself, the definition reads as body. The shift in family is enough; no weight change needed.
- **`top: 32px`** on the sticky aside, not `top: 0` — the glossary breathes a little space from the viewport edge instead of touching it, which feels less like a chrome bar and more like a notebook margin.
- **The `.hl` highlight bleeds outside the `dt`/`dd` content box** via `margin-left/-right: -8px` and matching `padding`. That bleed is what makes the highlight feel like "the row is selected" rather than "the text is selected" — same trick the GitHub diff viewer uses for hovered comment threads.
- **`aside dl dt.hl + dd`** highlights the *adjacent definition* along with the term. Using the adjacent-sibling combinator means no JS has to touch the `<dd>` — find the `<dt>`, toggle `.hl`, and CSS does the rest.
- **Definitions stay short** — every `<dd>` is under three lines, because if a glossary entry needs a paragraph the term probably needs its own section. Glossary entries are confirmations, not lectures.

## Interactions

### Deterministic hashing

```javascript
function h(s) {
  let x = 2166136261;
  for (let i = 0; i < s.length; i++) { x ^= s.charCodeAt(i); x = (x * 16777619) >>> 0; }
  return x / 4294967296;
}
```

FNV-1a hash, returns a fraction in `[0, 1)`. Stable across reloads — `h("node-0")` is always the same number. That's deliberate: the demo's initial state ("4 nodes, 32 keys") looks identical every time the page loads, so a reader who returns to the page sees the same arrangement they reasoned about before. The randomness comes only from explicit user actions: `add a node` calls `Math.random()` for the new node's position, and `remove a node` picks a random index to remove.

The 8-color palette is fixed too:

```javascript
const COLORS = ["#D97757", "#788C5D", "#6A8CAF", "#C2A83E", "#B04A3F", "#87867F", "#3D6E6E", "#A67C52"];
const CX = 130, CY = 130, R = 100, RKEY = 78;
const TAU = Math.PI * 2;
```

Clay, olive, sky, mustard, rust, gray, teal, tan — earthy, medium-saturation, all visually distinct against the white card and against each other. None of them is pure red or pure green; the palette feels of a piece with the ivory/oat design language even though the colors aren't all design-system tokens. `RKEY = 78` puts keys at 78% of the node radius — close enough to read as "on the same ring," far enough to never overlap.

### Coordinate math

```javascript
function pt(r, t) { return [CX + r * Math.sin(t * TAU), CY - r * Math.cos(t * TAU)]; }
```

Convert a position `t` in `[0, 1)` to `(x, y)` on a circle of radius `r`. The trick is using `sin` for x and `-cos` for y so `t=0` lands at the top of the ring (12 o'clock) and increases clockwise — matching the "walk clockwise from the key to find its owner" rule in the prose. If this used the math-textbook convention (cos x, sin y, anticlockwise from 3 o'clock) the visual mental model would fight the verbal one.

### Ownership lookup

```javascript
function ownerOf(t) {
  const sorted = [...nodes].sort((a, b) => a.t - b.t);
  for (const n of sorted) if (n.t >= t) return n;
  return sorted[0];
}
```

The literal algorithm: sort nodes by position, walk forward, return the first node at or past the key's position; if you fall off the end, wrap to the first node (the smallest position). Linear scan, fine for a demo with 12 nodes. A real implementation would use binary search (the `O(log N)` row in the table); the demo trades performance for legibility because the code that runs *is* the explanation.

### Arc path math

```javascript
function arcPath(t0, t1) {
  const [x0, y0] = pt(R, t0), [x1, y1] = pt(R, t1);
  let d = t1 - t0; if (d <= 0) d += 1;
  const large = d > 0.5 ? 1 : 0;
  return `M ${x0} ${y0} A ${R} ${R} 0 ${large} 1 ${x1} ${y1}`;
}
```

SVG arc paths need a `large-arc-flag` (the `${large}` term) telling the renderer whether to take the short or long way around. If `t1 - t0 > 0.5` (more than half the ring), take the long arc; otherwise short. The `if (d <= 0) d += 1` handles the wrap case — when an arc straddles the `t=0` line, `t1 - t0` would be negative, so add 1 to put it back in `[0, 1)`. The final `1` is the sweep-flag (always clockwise — matching the rest of the model).

### Rendering

```javascript
function render(moved) {
  const sorted = [...nodes].sort((a, b) => a.t - b.t);
  let svg = `<circle class="track" cx="${CX}" cy="${CY}" r="${R}"/>`;

  for (let i = 0; i < sorted.length; i++) {
    const cur = sorted[i];
    const prev = sorted[(i - 1 + sorted.length) % sorted.length];
    svg += `<path class="arc" stroke="${cur.color}" d="${arcPath(prev.t, cur.t)}"/>`;
  }
  for (const k of keys) {
    const o = ownerOf(k.t);
    const [x, y] = pt(RKEY, k.t);
    svg += `<circle class="key" r="3.5" cx="${x}" cy="${y}" fill="${o.color}"/>`;
  }
  for (const n of sorted) {
    const [x, y] = pt(R, n.t);
    svg += `<circle class="node" r="9" cx="${x}" cy="${y}" fill="${n.color}"/>`;
  }
  svg += `<text class="lbl" x="${CX}" y="18" text-anchor="middle">0</text>`;
  ring.innerHTML = svg;

  readout.innerHTML =
    `<b>${nodes.length}</b> nodes · <b>${keys.length}</b> keys · ` +
    `<span class="moved">${moved == null ? "—" : moved + " (" + Math.round(moved / keys.length * 100) + "%)"}</span> moved on last change`;
}
```

The render strategy is deliberately blunt: rebuild `ring.innerHTML` from scratch every frame. No diffing, no element reuse. This works because the SVG is small (a few hundred nodes worst case) and because CSS transitions on `cx`/`cy` don't survive innerHTML rebuilds — but that's fine, because the visible elements (nodes, keys) keep their identity through `fill` color and the CSS transitions only need to animate between the *previous* and *current* DOM state, which happens via the new elements being mounted with new coordinates.

The draw order is intentional: track (background ring) → arcs (colored ownership) → keys (small dots) → nodes (large dots on top). Nodes draw last so they sit visually above the arc joins, where the 2px white stroke creates a clean separation between adjacent colors.

The readout's percent calc — `Math.round(moved / keys.length * 100)` — is the quantitative payoff. After every node change, the user sees not just *how many* keys moved but *what fraction*. Watching that fraction stay near `1/(N+1)` across many node operations is the experiential proof that the lead paragraph wasn't lying.

### Tracking what moved

```javascript
function diffAndRender() {
  let moved = 0;
  for (const k of keys) {
    const o = ownerOf(k.t).id;
    if (lastOwner[k.id] && lastOwner[k.id] !== o) moved++;
    lastOwner[k.id] = o;
  }
  render(moved);
}
```

`lastOwner` is the diff state: a map from key-id to the id of the node that owned it before the change. After each rebalance, count how many keys changed owners, then store the new owner map. The `if (lastOwner[k.id] && ...)` guard handles the first render where there's nothing to compare against.

### Reset and wiring

```javascript
function reset() {
  buildNodes(+nSlider.value);
  buildKeys(+kSlider.value);
  lastOwner = {};
  for (const k of keys) lastOwner[k.id] = ownerOf(k.t).id;
  nVal.textContent = nSlider.value;
  kVal.textContent = kSlider.value;
  render(null);
}

nSlider.oninput = () => { nVal.textContent = nSlider.value; buildNodes(+nSlider.value); diffAndRender(); };
kSlider.oninput = () => { kVal.textContent = kSlider.value; buildKeys(+kSlider.value); lastOwner = {}; for (const k of keys) lastOwner[k.id] = ownerOf(k.t).id; render(null); };
document.getElementById("rm").onclick = () => { if (nodes.length > 2) { nodes.splice(Math.floor(Math.random() * nodes.length), 1); diffAndRender(); } };
document.getElementById("add").onclick = () => { if (nodes.length < 12) { const i = nodes.length; nodes.push({ id: "n" + Date.now(), t: Math.random(), color: COLORS[i % COLORS.length] }); diffAndRender(); } };
document.getElementById("reset").onclick = reset;

reset();
```

A few small but instructive choices:

- `+nSlider.value` — the unary plus coerces the slider's string value to a number. Same as `parseInt` but shorter; works because `Number("4") === 4`.
- The keys slider resets `lastOwner` and calls `render(null)` rather than `diffAndRender()`. Adding/removing keys isn't a rebalance of the *node* assignment, so showing a "moved" count would be misleading; `null` shows the em-dash placeholder instead.
- `if (nodes.length > 2)` and `if (nodes.length < 12)` bound the remove/add buttons so the demo can't degenerate to one node (no comparison possible) or explode past the color palette.
- `"n" + Date.now()` generates a fresh id for added nodes that won't collide with the deterministic `"n0"`/`"n1"`/... ids — important because `lastOwner` is keyed by node id and reusing an id would silently misattribute keys.
- `reset()` at the end of the script is the bootstrap. No `DOMContentLoaded` listener because the `<script>` tag is at the end of `<body>`, after all the DOM elements exist.

### Glossary hover wiring

```javascript
document.querySelectorAll(".term").forEach(el => {
  const g = el.dataset.term;
  el.addEventListener("mouseenter", () => document.querySelector(`dt[data-g="${g}"]`)?.classList.add("hl"));
  el.addEventListener("mouseleave", () => document.querySelector(`dt[data-g="${g}"]`)?.classList.remove("hl"));
});
```

Find every `.term` in the prose, look up its `data-term`, and on hover toggle `.hl` on the matching `<dt>`. The optional chaining (`?.classList`) silently no-ops if the term name doesn't match any glossary entry — defensive against typos in the markup. `mouseenter`/`mouseleave` rather than `mouseover`/`mouseout` because the former don't bubble through descendants; you want one event per real entry, not one per child of the span.

The CSS does the visual work via the adjacent-sibling combinator (`dt.hl + dd`), so the JS only ever toggles one class on one element. That's the cleanest wiring you can manage for "hovering A also highlights B's adjacent C."

## Common variations

- **Different demo geometries** — the ring works for hashing; a number line works for binary search; a 2D grid works for k-means; a graph works for routing algorithms. Whatever the data structure, the spatial layout should match its topology, and the controls should let you manipulate the structure (add a node, raise k, shuffle inputs) rather than just scrub time.
- **A `<details>` "show me the code" section after each demo step** — the demo proves the behavior visually; the collapsed code block proves it's not hand-waving. Match Pattern 14's tabbed-code conventions if you reach for multiple language examples.
- **Multiple demos per page** — for richer concepts (e.g., "consensus algorithms"), each section can have its own `.demo` block. Keep them small (~200px tall), keep them visually consistent, and use the same controls vocabulary across them so each new demo doesn't add cognitive load.
- **A "play / pause" timeline instead of sliders** — useful for time-evolving systems (gossip protocols, leader election). Replace the slider row with a transport bar; keep the readout pattern so the user can still see a quantitative claim update.
- **Worked example as preset buttons** — instead of (or alongside) free sliders, expose `[3 nodes, 12 keys]`, `[8 nodes, 60 keys]`, `[edge case: 2 nodes very close]` as preset buttons. The presets become walkthrough steps the prose can link to.

## What this pattern is *not* for

- **Showing all states of a single component** — use Pattern 8 (Component Variants). Concept explainers teach *why something is true*; component sheets show *what something looks like*.
- **Comparing implementations of the same concept** — use Pattern 1 (Code Approaches Comparison). The explainer assumes you already know which concept you're explaining and want the reader to understand it; comparison pages help the reader choose between concepts.
- **Documenting a feature in a specific codebase** — use Pattern 14 (Feature Explainer). The concept explainer is for portable ideas (hashing, consensus, gradient descent); the feature explainer is for "how does authentication work in *our* repo."
- **A tutorial with sequential steps** — if the reader's job is to follow N steps in order to produce an artifact, use a stepper (Pattern 10 — Clickable Flow). Concept explainers reward random-access reading; tutorials require linear progress.
