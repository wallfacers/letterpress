# Pattern 6 deep-dive: Module map

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the main-plus-sticky-sidebar shell, the SVG request-flow diagram with its `hot` node convention, the numbered walkthrough where steps mirror diagram nodes, the per-step file-location header with a dim line-range, the collapsible source-snippet pattern with custom triangle disclosure, the syntax-highlighted dark code blocks with three named spans (`dim` / `kw` / `str`), the key-files panel and the clay-bordered gotchas panel in the aside, and the small JS rule that keeps at most one snippet open at a time so the page stays scannable.

## The principle: show the shape before the lines

When somebody opens an unfamiliar package, the first cost they pay isn't reading code — it's locating it. A module map flips the usual order: the diagram comes first and names the players, the numbered walkthrough then visits them in request order, and the source for each step is folded away behind a disclosure so the page reads as a story rather than a wall of code. The reader sees the shape of the system in one glance, decides which step matters, and only then expands the source.

The canonical example traces one cookie-based auth request through five files — `AuthProvider.tsx` → `routes/session.ts` → `middleware/auth.ts` → `lib/sessionStore.ts` → `migrations/004_sessions.sql`. The middleware step is marked `hot` in both the diagram and the walkthrough because it is the single trust boundary: every protected route mounts behind it. That one visual emphasis tells the reader "if you only read one file, read this one" without a sentence ever saying so. The pattern is built around that one move — let the layout do the prioritising.

## Page shell

The whole page is a two-column grid: main content on the left, sticky aside on the right, with a header that spans both columns.

```html
<body>
<div class="page">
  <header>
    <div class="repo-line">birchline/web · architecture note</div>
    <h1>How authentication flows through the codebase</h1>
    <p class="summary">
      Birchline uses cookie-based sessions: the browser never holds a bearer token directly...
    </p>
  </header>

  <main>
    <h2 style="margin-top:0">Request path</h2>
    <div class="diagram-panel"> <!-- SVG flow diagram --> </div>

    <h2>Callstack walkthrough</h2>
    <div class="step">...</div>
    <div class="step hot">...</div>
    <!-- ... -->
  </main>

  <aside>
    <div class="panel"> <!-- Key files --> </div>
    <div class="gotchas"> <!-- Clay-bordered warning panel --> </div>
  </aside>
</div>
</body>
```

```css
body {
  background: var(--ivory);
  color: var(--gray-700);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.65;
  padding: 48px 24px 80px;
}

.page {
  max-width: 1080px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 40px;
}

@media (max-width: 960px) {
  .page { grid-template-columns: 1fr; }
}
```

A few choices here are worth lingering on. `minmax(0, 1fr)` on the main column is the standard trick to prevent long pre/SVG content from forcing the grid to overflow its container — without the `0` minimum, an unbreakable `<pre>` will push the column wider than 1fr nominally allows. The `280px` aside is narrow enough that file paths in mono font wrap predictably, wide enough that the gotchas can hold a sentence per line. The 960px breakpoint collapses to one column before the aside gets uncomfortably narrow; below that it just stacks under the main content. Note also the asymmetric body padding (`48px 24px 80px`) — a little more space at the bottom so the final step doesn't kiss the viewport edge.

## Header

The header is intentionally austere: a mono repo line, a serif h1, and a single dense summary paragraph that names the moving parts in line with inline `<code>` references.

```html
<header>
  <div class="repo-line">birchline/web · architecture note</div>
  <h1>How authentication flows through the codebase</h1>
  <p class="summary">
    Birchline uses cookie-based sessions: the browser never holds a bearer token directly. Every authenticated request hits <code>/api/*</code>, passes through a single <code>verifyToken()</code> middleware, and resolves to a <code>Session</code> row that downstream handlers read off <code>req.ctx</code>. The middleware is the only place that talks to the session store, which is the only place that talks to the <code>sessions</code> table — so there's exactly one trust boundary to reason about.
  </p>
</header>
```

```css
header {
  grid-column: 1 / -1;
  margin-bottom: 8px;
}

.repo-line {
  font-family: var(--mono);
  font-size: 12.5px;
  color: var(--gray-500);
  margin-bottom: 10px;
}

h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 32px;
  line-height: 1.25;
  color: var(--slate);
  margin-bottom: 16px;
}

.summary {
  max-width: 760px;
  font-size: 15.5px;
}
.summary code { font-family: var(--mono); font-size: 13px; }

h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 22px;
  color: var(--slate);
  margin: 36px 0 16px;
}
```

`grid-column: 1 / -1` lets the header span both grid columns without leaving the grid context. The summary is capped at `760px` even though the main column is wider — the diagram and code blocks can run wider, but body prose stops at a comfortable measure. The mono `repo-line` is the equivalent of a breadcrumb: it signals "this is a doc about a specific codebase" before the title even commits to a subject.

The summary paragraph is the *frame* for everything below. It states the architectural claim ("there's exactly one trust boundary") and inline-codes the four nouns the reader will see later — `/api/*`, `verifyToken()`, `Session`, `req.ctx`. By the time the diagram appears, the reader already has labels for what they'll see in the boxes.

## The SVG flow diagram

The diagram lives in a white panel with a 1.5px border, the same card chrome used throughout the design system. It uses a `viewBox` so it scales gracefully, and `overflow-x: auto` on the panel for cases where the viewport is narrower than the SVG's intrinsic width.

```css
.diagram-panel {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: #fff;
  padding: 20px;
  overflow-x: auto;
}

svg.flow { display: block; max-width: 100%; }
.flow text {
  font-family: var(--mono);
  font-size: 12px;
  fill: var(--slate);
}
.flow .sub { font-size: 10px; fill: var(--gray-500); }
.flow .box { fill: #fff; stroke: var(--gray-300); stroke-width: 1.5; }
.flow .box.hot { fill: rgba(217,119,87,0.10); stroke: var(--clay); }
.flow .arrow { stroke: var(--gray-500); stroke-width: 1.5; fill: none; }
```

Notice that the SVG node styling exactly mirrors the design system's card chrome — `1.5px` strokes, neutral fill, `var(--gray-300)` borders. The diagram doesn't look like a separate visual language; it looks like cards arranged on a grid. The `.hot` variant is a 10% clay wash with a clay stroke — same recipe used everywhere else in the system to mark "the thing to pay attention to". Compare the `.hot` value `rgba(217,119,87,0.10)` to the gotchas-panel background `rgba(217,119,87,0.06)`: both clay tints, but the diagram's hot node sits slightly stronger because it's competing with white-filled siblings for the eye.

```html
<svg class="flow" viewBox="0 0 720 280" width="720" height="280" role="img" aria-label="Authentication flow diagram">
  <defs>
    <marker id="arrowHead" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#87867F"></path>
    </marker>
  </defs>

  <!-- Row 1 -->
  <g>
    <rect class="box" x="30"  y="40" width="150" height="64" rx="10"></rect>
    <text x="105" y="68" text-anchor="middle">Browser</text>
    <text class="sub" x="105" y="84" text-anchor="middle">birchline.app</text>
  </g>
  <g>
    <rect class="box" x="245" y="40" width="150" height="64" rx="10"></rect>
    <text x="320" y="68" text-anchor="middle">/api/session</text>
    <text class="sub" x="320" y="84" text-anchor="middle">route handler</text>
  </g>
  <g>
    <rect class="box hot" x="460" y="40" width="180" height="64" rx="10"></rect>
    <text x="550" y="68" text-anchor="middle">verifyToken()</text>
    <text class="sub" x="550" y="84" text-anchor="middle">middleware/auth.ts</text>
  </g>

  <!-- Row 2 -->
  <g>
    <rect class="box" x="460" y="170" width="180" height="64" rx="10"></rect>
    <text x="550" y="198" text-anchor="middle">SessionStore</text>
    <text class="sub" x="550" y="214" text-anchor="middle">lib/sessionStore.ts</text>
  </g>
  <g>
    <rect class="box" x="245" y="170" width="150" height="64" rx="10"></rect>
    <text x="320" y="198" text-anchor="middle">Postgres</text>
    <text class="sub" x="320" y="214" text-anchor="middle">sessions table</text>
  </g>

  <!-- Arrows -->
  <line class="arrow" x1="180" y1="72"  x2="245" y2="72"  marker-end="url(#arrowHead)"></line>
  <line class="arrow" x1="395" y1="72"  x2="460" y2="72"  marker-end="url(#arrowHead)"></line>
  <line class="arrow" x1="550" y1="104" x2="550" y2="170" marker-end="url(#arrowHead)"></line>
  <line class="arrow" x1="460" y1="202" x2="395" y2="202" marker-end="url(#arrowHead)"></line>

  <text class="sub" x="212" y="62" text-anchor="middle">cookie</text>
  <text class="sub" x="560" y="140" text-anchor="start">lookup</text>
</svg>
```

A few specifics about this SVG that aren't obvious from glancing at it:

**Two-row layout, not a straight chain.** The five nodes form a U-shape — Browser → route → middleware on the top row, then down to SessionStore, then left to Postgres. A horizontal five-step chain would force the diagram to be at least 1000px wide; the U-shape keeps it inside 720px and reads naturally as "request goes right, data comes from below". The middleware sits at the elbow of the U because it is the only node that touches both rows; that physical centrality reinforces its semantic centrality as the trust boundary.

**Each box has two text labels — a primary identifier and a sub-label in `var(--gray-500)`.** The primary is the runtime concept (`verifyToken()`, `SessionStore`); the sub is the file path or qualifier (`middleware/auth.ts`, `sessions table`). This is the same two-tier hierarchy used everywhere else on the page: name on top, location underneath. The reader can scan just the top labels to follow the flow, then drop to the sub labels when they want to know where the code lives.

**The arrowhead is a single shared `<marker>` definition.** `refX="9" refY="5"` parks the arrow tip at the line end; `orient="auto-start-reverse"` means the marker rotates to match line direction — useful if you ever flip an arrow during iteration. The arrow path `M 0 0 L 10 5 L 0 10 z` is a classic filled triangle; the fill is hardcoded to `#87867F` (the gray-500 value) rather than `currentColor` because marker fill doesn't inherit reliably across all engines.

**Edge labels (`cookie`, `lookup`) are placed as bare `<text>` elements floating near their lines.** No background fill, just the same `var(--gray-500)` `.sub` style. Two labels is the maximum the eye can absorb here; more and you'd want to switch to an actual labelled-arrow component.

**`role="img"` + `aria-label`** give the diagram a single accessible name; screen readers won't read each `<text>` element individually. That's the right tradeoff for a decorative-but-informative figure where the prose below restates everything.

## The walkthrough — one step per diagram node

The steps mirror the diagram boxes in request order. Each step is a two-column grid: a circular numbered badge on the left, the body on the right. The "hot" step (step 3, the middleware) gets a clay-tinted badge so the cross-reference between diagram and walkthrough is immediate.

```css
.step {
  display: grid;
  grid-template-columns: 44px 1fr;
  gap: 18px;
  padding: 20px 0;
  border-bottom: 1.5px solid var(--gray-150);
}
.step:last-of-type { border-bottom: none; }

.badge {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: var(--oat);
  border: 1.5px solid var(--gray-300);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--mono);
  font-weight: 600;
  color: var(--slate);
  font-size: 14px;
}
.step.hot .badge {
  background: rgba(217,119,87,0.14);
  border-color: var(--clay);
  color: var(--clay);
}
```

The badge column is `44px` but the badge itself is `34px` — that extra `10px` is breathing room around the circle so it doesn't crash into the body text on narrow viewports. The `var(--gray-150)` border between steps (`#F0EEE6`) is a hair lighter than the standard `var(--gray-300)` divider you'd use for cards; the steps are conceptually one continuous list, not separate cards, so the divider should feel like a quiet break rather than a hard cut. Last step gets `border-bottom: none` so the walkthrough doesn't end on a horizontal line floating in space.

The hot variant lifts the clay opacity from `0.10` (the diagram hot box) to `0.14` (the badge). The badge is smaller and surrounded by neutral content, so it needs more saturation to register at the same visual weight as the diagram node — same colour, denser application.

### The step-loc header

Every step opens with a mono file-path line, with the line range in a dimmed span. This is the single most important detail in the walkthrough — it gives the reader a copy-pasteable pointer to the actual code.

```html
<div class="step-loc">
  src/middleware/auth.ts<span class="range"> :14-31</span>
</div>
```

```css
.step-loc {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--slate);
  margin-bottom: 6px;
}
.step-loc .range { color: var(--gray-500); }
```

The path is in `var(--slate)` (full strength) and the range is in `var(--gray-500)` (dim). This two-tone treatment is borrowed from how IDE breadcrumbs render path-plus-position: the path is the *what*, the range is the *where within*, and the dimmed range stops it from competing with the path for scan attention. The leading space inside the span (`<span class="range"> :14-31</span>`) preserves the gap between path and range without needing a margin rule.

### Step body prose

The body paragraph is a single block of regular prose with inline `<code>` calls for identifiers. The source code reaches inline-code styling through inline `style` attributes (`style="font-family:var(--mono);font-size:12.5px"`) on each `<code>` tag — that's because there's no global inline-code rule defined, only the `.summary code` rule which would not match here. If you're reproducing this pattern, it's cleaner to lift a global rule:

```css
p code, .step-body code, .gotchas code {
  font-family: var(--mono);
  font-size: 12.5px;
}
```

The 12.5px size is deliberately just a fraction smaller than the surrounding 15px prose; inline code should read as a different *register* (tighter, machine-like) without forcing the line height to bulge.

```css
.step-body p { margin-bottom: 10px; }
```

That single `margin-bottom` is all the rhythm the step body needs — a paragraph or two, then the disclosure.

### Disclosure with custom triangle

The source snippet is wrapped in `<details>` with a custom-styled `<summary>`. The native disclosure marker is hidden; a CSS pseudo-element renders a small triangle that rotates when open.

```css
details.snippet { margin-top: 6px; }
details.snippet summary {
  list-style: none;
  cursor: pointer;
  font-size: 12.5px;
  color: var(--gray-500);
  font-family: var(--mono);
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 0;
  user-select: none;
}
details.snippet summary::-webkit-details-marker { display: none; }
details.snippet summary::before {
  content: "▸";
  font-size: 10px;
  transition: transform 0.15s ease;
}
details.snippet[open] summary::before { transform: rotate(90deg); }
```

Three details (no pun intended) make this work cleanly:

- `list-style: none` removes the marker in Firefox and Chromium; `::-webkit-details-marker { display: none }` covers older Safari. Both are needed for cross-browser parity.
- The `▸` character is a black right-pointing pointer (U+25B8). It's not a triangle font glyph that varies by typeface — the same character renders consistently in nearly every font. Using a real character (rather than an SVG or an unicode arrow) means it inherits colour and weight automatically.
- The rotation transition (`0.15s ease`) is fast enough that the reader doesn't notice it, but slow enough that the chevron feels like it *responds* rather than teleports. Anything over `0.2s` starts to feel sluggish for a disclosure.

`user-select: none` on the summary stops accidental text selection when double-clicking to toggle.

### The source-snippet code block

Each snippet is a dark `<pre>` with hand-rolled syntax highlighting using three classed `<span>`s: `dim` for comments, `kw` for keywords, `str` for strings.

```css
pre.code {
  background: var(--slate);
  color: #E8E6DC;
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.7;
  border-radius: 8px;
  padding: 14px 16px;
  overflow-x: auto;
  margin-top: 10px;
}
pre.code .dim { color: var(--gray-500); }
pre.code .kw  { color: #C9B98A; }
pre.code .str { color: #A8BC8C; }
```

The colour choices are restrained on purpose. The base text is `#E8E6DC` — a warm off-white that doesn't fight the ivory page background when your eye jumps between them. Keywords are `#C9B98A` (a muted goldenrod) and strings are `#A8BC8C` (a muted olive). Both sit in the same desaturation band as the rest of the design system; they read as *informative variations* rather than the rainbow you'd get from a default IDE theme. Comments use `var(--gray-500)` — the same neutral grey used elsewhere — so they consistently mean "not load-bearing".

Example markup, lifted verbatim from the canonical page:

```html
<pre class="code"><span class="dim">// src/middleware/auth.ts</span>
<span class="kw">export async function</span> verifyToken(req, res, next) {
  <span class="kw">const</span> raw = req.signedCookies[<span class="str">'fw_sid'</span>];
  <span class="kw">if</span> (!raw) <span class="kw">return</span> res.status(401).end();

  <span class="kw">const</span> session = <span class="kw">await</span> SessionStore.get(raw);
  <span class="kw">if</span> (!session || session.expiresAt &lt; Date.now()) {
    <span class="kw">return</span> res.status(401).end();
  }

  req.ctx = { session };
  next();
}</pre>
```

Three things to note about how the snippet is authored:

- The first line is *always* a `<span class="dim">// path/to/file</span>` comment that restates the file path. Even though the path already appears in the step-loc header above, repeating it inside the code block means the snippet is meaningful when copied to a chat or pasted elsewhere — a snippet without a path is a snippet without a home.
- The `<pre>` content has no leading newline and the closing `</pre>` sits right after the last line. Any whitespace inside `<pre>` is rendered; an opening newline would create a blank first line.
- Special characters that would break HTML parsing (`<`, `>`, `&`) are escaped to `&lt;`, `&gt;`, `&amp;`. The `<` in `session.expiresAt &lt; Date.now()` is the canonical example.
- The highlighting is narrowly scoped — only keywords, strings, and comments get colour. Identifiers, operators, and punctuation all use the base text colour. That keeps the page calm; full token-level highlighting would make every line shout.

### Putting one step together

Here's the third step (the hot one) end to end, showing how all these pieces compose:

```html
<div class="step hot">
  <div class="badge">3</div>
  <div class="step-body">
    <div class="step-loc">src/middleware/auth.ts<span class="range"> :14-31</span></div>
    <p>This is the trust boundary. <code style="font-family:var(--mono);font-size:12.5px">verifyToken</code> reads the signed <code style="font-family:var(--mono);font-size:12.5px">fw_sid</code> cookie, asks <code style="font-family:var(--mono);font-size:12.5px">SessionStore</code> to resolve it, and either populates <code style="font-family:var(--mono);font-size:12.5px">req.ctx.session</code> or responds 401. Every protected route in the app is mounted behind this function, so changing its behaviour changes auth globally.</p>
    <details class="snippet" open>
      <summary>show source</summary>
<pre class="code"><span class="dim">// src/middleware/auth.ts</span>
<span class="kw">export async function</span> verifyToken(req, res, next) {
  <span class="kw">const</span> raw = req.signedCookies[<span class="str">'fw_sid'</span>];
  <span class="kw">if</span> (!raw) <span class="kw">return</span> res.status(401).end();

  <span class="kw">const</span> session = <span class="kw">await</span> SessionStore.get(raw);
  <span class="kw">if</span> (!session || session.expiresAt &lt; Date.now()) {
    <span class="kw">return</span> res.status(401).end();
  }

  req.ctx = { session };
  next();
}</pre>
    </details>
  </div>
</div>
```

The hot step is the only one that ships with `open` on its `<details>` — the rest stay collapsed by default. That single attribute is how the page foregrounds "this is the source you should read first" without any prose telling the reader so.

## The aside — key files + gotchas

The aside is sticky so it stays in view as the reader scrolls through the walkthrough. Two panels: a neutral list of key files at the top, a clay-bordered gotchas panel below.

```css
aside {
  position: sticky;
  top: 24px;
  align-self: start;
}
```

`align-self: start` is the unsung hero here — without it, grid items default to `stretch`, which would make the aside as tall as the main column and break the sticky behaviour (sticky elements can't stick within a container that's exactly as tall as the viewport-relative content). With `align-self: start`, the aside is only as tall as its own content, and `position: sticky` can do its job.

### Key files panel

```css
.panel {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: #fff;
  padding: 18px 20px;
  margin-bottom: 20px;
}

.panel h3 {
  font-family: var(--sans);
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--gray-500);
  margin-bottom: 12px;
}

.key-files { list-style: none; padding: 0; }
.key-files li { margin-bottom: 12px; }
.key-files li:last-child { margin-bottom: 0; }
.key-files .path {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--slate);
  display: block;
  margin-bottom: 2px;
  word-break: break-all;
}
.key-files .desc {
  font-size: 12.5px;
  color: var(--gray-500);
  line-height: 1.45;
}
```

```html
<div class="panel">
  <h3>Key files</h3>
  <ul class="key-files">
    <li>
      <span class="path">src/middleware/auth.ts</span>
      <span class="desc">Single entry point for request authentication.</span>
    </li>
    <li>
      <span class="path">src/lib/sessionStore.ts</span>
      <span class="desc">LRU + Postgres session lookup; only DB caller.</span>
    </li>
    <li>
      <span class="path">src/server/routes/session.ts</span>
      <span class="desc">Returns the current session to the client.</span>
    </li>
    <li>
      <span class="path">src/server/routes/login.ts</span>
      <span class="desc">Exchanges credentials for a cookie via SessionStore.create.</span>
    </li>
    <li>
      <span class="path">src/app/providers/AuthProvider.tsx</span>
      <span class="desc">Client-side context that mirrors the server session.</span>
    </li>
    <li>
      <span class="path">db/migrations/004_sessions.sql</span>
      <span class="desc">Schema for the sessions table and indexes.</span>
    </li>
  </ul>
</div>
```

Two things worth flagging:

- The h3 is the uppercase-mini-label treatment used across the design system for sidebar headings — `11px`, `letter-spacing: 0.08em`, `var(--gray-500)`. It's a label, not a title; it should sit quietly above its content.
- `word-break: break-all` on the path is a defensive measure for very long file paths. Without it, an unbroken path can push the aside wider than its 280px column and break the grid. `break-all` allows breaking anywhere in the path; `break-word` would only break at word boundaries, which mono-path strings rarely have.

Notice the panel includes one file (`login.ts`) that doesn't appear in the walkthrough — it's listed because a reader investigating auth will eventually need it. The sidebar is a *map of relevant code*, slightly broader than the *path of one request*. That asymmetry is intentional: the walkthrough is a story, the sidebar is a directory.

### Gotchas panel

The gotchas panel uses the same chrome as the key-files panel but swaps the neutral border for clay and adds a soft clay-tinted background.

```css
.gotchas {
  border: 1.5px solid var(--clay);
  border-radius: 12px;
  background: rgba(217,119,87,0.06);
  padding: 18px 20px;
}
.gotchas h3 {
  font-family: var(--sans);
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--clay);
  margin-bottom: 10px;
}
.gotchas ul { list-style: none; padding: 0; }
.gotchas li {
  position: relative;
  padding-left: 16px;
  font-size: 13px;
  margin-bottom: 8px;
}
.gotchas li::before {
  content: "";
  position: absolute;
  left: 0; top: 8px;
  width: 5px; height: 5px;
  background: var(--clay);
  border-radius: 2px;
}
.gotchas code { font-family: var(--mono); font-size: 11.5px; }
```

```html
<div class="gotchas">
  <h3>Gotchas</h3>
  <ul>
    <li>The LRU in <code>SessionStore</code> is per-process. Revoking a session only clears the local cache — other workers may serve it for up to 60s until their TTL lapses.</li>
    <li><code>verifyToken</code> compares <code>expiresAt</code> against <code>Date.now()</code>, but the column is <code>timestamptz</code>. The driver returns a <code>Date</code>, so the comparison works, but don't refactor it to a raw string without adjusting the check.</li>
  </ul>
</div>
```

The clay background `rgba(217,119,87,0.06)` is the lightest tint of clay used anywhere in the system — barely a wash. It's enough to signal "this panel is different" without making the panel scream. The custom square bullet (a 5×5 clay square, `border-radius: 2px` for a slightly softened corner) replaces the disc bullet that an `<ul>` would otherwise render; it visually echoes the clay dots used in metric strips and recommendations elsewhere in the system.

The gotchas font weight on the h3 is `700` rather than `600` (which the key-files h3 uses). That's a small, deliberate uplift — the gotchas heading needs to register as slightly more urgent than the neutral "Key files" label without being any larger.

Gotchas content should be *specific, actionable surprises* — not general best practices. Both items in the canonical example tell the reader something they cannot infer by reading the code: that the LRU is per-process (a fact about deployment), and that the `Date.now()` comparison depends on driver behaviour (a fact about the library version). These are the kinds of details that bite when you refactor.

## The one-snippet-open invariant

A small script enforces that opening one details element closes all the others. This keeps the walkthrough scannable — you can't accidentally leave four snippets expanded and lose the through-line of the page.

```html
<script>
  // Keep at most one snippet open at a time so the walkthrough stays scannable.
  var snippets = document.querySelectorAll('details.snippet');
  snippets.forEach(function (d) {
    d.addEventListener('toggle', function () {
      if (!d.open) return;
      snippets.forEach(function (other) {
        if (other !== d) other.open = false;
      });
    });
  });
</script>
```

Three things make this work:

- The `toggle` event fires on `<details>` whenever the open state changes, both on open and on close. The early-return `if (!d.open) return;` skips the close case — we only need to act when something opens.
- Closing another `<details>` by setting `other.open = false` fires a new toggle event on that element, but since we early-return on close, the handler does nothing. No infinite loop.
- Using `var` and `function` rather than `const` and arrows is the style choice on the original page. Either works; the cited form has the slight advantage of running in older browsers without transpilation.

If you want the hot step to *stay* open even when other steps are opened, add a check: `if (other !== d && !other.classList.contains('always-open')) other.open = false;` and apply `class="always-open"` to the hot snippet. The canonical page doesn't do this, but it's a small extension worth knowing about.

## Common variations

- **More than one hot path** — if two boxes deserve emphasis (e.g., a request flow that *and* an asynchronous worker path), use `.hot` for the primary trust boundary and introduce a `.warm` variant with a lower clay opacity (`rgba(217,119,87,0.05)` fill, dashed clay stroke) for the secondary. Don't promote three things; if you find yourself wanting three, the diagram has lost its prioritisation and probably needs to be split into two diagrams.
- **Sequence diagram instead of flow diagram** — for protocols (handshakes, retries) where time matters, swap the U-shape SVG for vertical lanes with horizontal message arrows. Keep all the chrome — the same `.box`, `.box.hot`, `.arrow` classes, the same marker-end — only the layout differs.
- **Deeper walkthrough** — for packages with more than 5-7 steps, group steps under sub-headings inside the walkthrough (e.g., "Inbound auth", "Token refresh", "Sign out") with `h3` between groups. The same `.step` and `.step.hot` styling carries through.
- **No sidebar** — on narrow embeds (e.g., inside a chat panel under 720px wide), drop the aside, move the key-files into a panel at the end of `main`, and move the gotchas to just below the diagram so they're seen before the source. The 960px media query already collapses the grid to one column; you can omit the aside entirely for hard-narrow contexts.
- **Cross-link diagram nodes to walkthrough steps** — add `id="step-3"` to the relevant `.step` and wrap each diagram `<g>` in a `<a href="#step-3">`. The SVG anchor will scroll-jump and CSS `:target` can briefly highlight the destination step. Useful when the walkthrough is long.

## What this pattern is *not* for

- **Reviewing changes in a PR** — use Pattern 4 (Annotated Pull Request). Module map is about understanding a *static* shape; PR annotation is about reasoning over a *diff*.
- **Documenting all states of one component** — use Pattern 8 (Component Variants). Module map traces flow across files; Component Variants is a contact sheet for a single unit.
- **A general code tour without a hot path** — if every file is equally important, you're not building a map, you're building a directory. Use Pattern 14 (Feature Explainer) with its tabbed snippets and sidebar nav; it suits "walk me through this codebase" better than "trace one request".
