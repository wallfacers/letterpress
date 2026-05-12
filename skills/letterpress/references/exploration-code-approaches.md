# Pattern 1 deep-dive: Code approaches comparison

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the three-column grid that holds up to a 1100px breakpoint, the approach card with its number-badge title and one-liner subhead, the inline-highlighted code block on the slate panel, the dot-coded pros/cons table, the mono "fact chip" footer that compresses bundle/testability/reuse/SSR into one scannable row, and the clay-bordered recommendation aside that commits to a single answer instead of leaving the reader to choose.

## The principle: stake a position, don't host a buffet

When a user asks "what are the ways to do X?", the wrong answer is a list. A list invites them to read all of it, mentally weigh each option, and then ask you which one you'd pick — they leave the conversation knowing more, but no closer to a decision. The right answer is a comparison artifact that lays out the realistic options on equal visual footing, makes the tradeoffs literal (pros on the left in olive, cons on the right in clay, hard numbers in the chip row), and then ends with a recommendation that names one approach and says why it wins *for this codebase*.

The canonical example on the source page asks for "three different ways to implement debounced search for the task filter input in our React codebase". The three approaches are: inline `useEffect + setTimeout` (zero abstraction), a custom `useDebounce` hook (one new file), and a tiny external library (`use-debounce`). The recommendation picks the middle one and gives a concrete reason: Birchline already has three places that hand-roll the inline pattern, so a hook removes existing duplication without taking on a new dependency. Notice the structure — the three approaches span a *gradient* (zero, internal, external), the tradeoffs are real (not strawmen), and the recommendation is grounded in the project's situation, not in abstract software-engineering virtue. Aim for the same shape every time you build this artifact.

## Page shell

The shell is intentionally plain. No sticky toolbar, no tabs, no theme toggle — the artifact is a single decision document and shouldn't have UI chrome competing with the content. Top-level structure:

```html
<body>
  <div class="page">
    <header class="page-head">
      <div class="eyebrow">Exploration · [project context]</div>
      <h1>[Page title — usually "N ways to [verb] [noun]"]</h1>
      <div class="prompt-box">
        <span class="label">Prompt</span>
        [The prompt that produced this artifact, verbatim]
      </div>
    </header>

    <section class="approaches">
      <article class="approach">...</article>
      <article class="approach">...</article>
      <article class="approach">...</article>
    </section>

    <aside class="reco">
      <h2>Recommendation</h2>
      <p>...</p>
    </aside>
  </div>
</body>
```

Two structural rules from the source. First, the header is constrained to `max-width: 760px` while the approach grid extends to `max-width: 1360px`. Prose stays at a comfortable reading measure; the comparison gets the whole page. Second, the recommendation is an `<aside>`, not another section — semantically it sits beside the comparison, not after it, and visually it caps the document with a tonal shift (clay accent, no top border) that signals "you are now reading the conclusion".

The base reset and body styles:

```css
* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: var(--sans);
  background: var(--ivory);
  color: var(--gray-700);
  line-height: 1.55;
  padding: 56px 32px 96px;
  -webkit-font-smoothing: antialiased;
}

.page {
  max-width: 1360px;
  margin: 0 auto;
}
```

The 56/32/96 padding is asymmetric on purpose: extra room at the bottom (96px) so the recommendation aside doesn't crash into the viewport edge on shorter screens, and a generous 56px at the top so the eyebrow has air above it.

## Page header

The eyebrow is mono, uppercase, gray-500; it does two jobs in one line — anchors the artifact in a *project* ("Birchline web client") and a *category* ("Exploration"). Read together, those two slugs tell the reader exactly what kind of document this is before they read the title.

```css
header.page-head {
  margin-bottom: 48px;
  max-width: 760px;
}

.eyebrow {
  font-size: 12px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 12px;
}

h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 38px;
  line-height: 1.15;
  color: var(--slate);
  margin-bottom: 18px;
  letter-spacing: -0.01em;
}
```

The serif h1 at weight 500 (never 700) with a slightly tightened tracking (`-0.01em`) is the signature voice — confident but not loud. The headline format that works best is a plain declarative noun phrase: *"Three ways to implement debounced search"*, not *"Debounced search: A comparison of approaches"*. The leading numeral does most of the framing work.

The prompt box echoes the request that generated the artifact. This is small but load-bearing: it lets the reader verify the agent understood what was asked and lets a later reader (a teammate skimming the file) reconstruct the situation without context.

```css
.prompt-box {
  background: var(--gray-150);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 16px 20px;
  font-size: 14.5px;
  color: var(--gray-700);
}

.prompt-box .label {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  display: block;
  margin-bottom: 6px;
}
```

The `gray-150` background is two shades quieter than the white approach cards — it reads as scaffolding, not content. The mono "Prompt" label on its own line tells the eye "this is metadata about the document, not the document itself".

## Approach grid

Three columns at full width, collapsing to a single column below 1100px. Notice the breakpoint is generous: at 1100px each column still has roughly 340px of usable width, which is the floor for a code block to be comfortable. Below that, three columns would force code to wrap or scroll horizontally in every card, so the layout flips to single-column instead.

```css
.approaches {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 28px;
  margin-bottom: 56px;
}

@media (max-width: 1100px) {
  .approaches { grid-template-columns: 1fr; }
}
```

The `minmax(0, 1fr)` rather than just `1fr` is critical. Without the `minmax(0, ...)`, grid items with `pre` children that contain long lines refuse to shrink below their content width, blowing out the row. `minmax(0, 1fr)` tells the grid item it may compress to zero — and then `overflow-x: auto` on the code panel takes over and scrolls inside the card. Without this trick a single long line in one card silently widens the page on smaller screens.

The 28px gap is the right cadence for cards that are each ~430px wide; tighter (16px) makes them feel like they're touching, wider (40px) makes them feel disconnected.

## Approach card

Each approach is a vertically-stacked card with four parts in order: head (number badge + title + one-liner), code panel, tradeoffs table, chip row. The `flex-direction: column` with a uniform `gap: 20px` keeps the rhythm consistent across all three cards even when their code blocks differ in height — grid alignment would force every card to the height of the tallest, which we want; flex gap inside each card keeps internal spacing constant.

```css
.approach {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
```

The card has no shadow — separation comes from the 1.5px border and the contrast with the ivory page. No hover treatment either; these are not clickable, they're read.

### The head: number badge + title + one-liner

```html
<header class="approach-head">
  <h2><span class="num">01</span>Inline useEffect + setTimeout</h2>
  <p>Debounce logic lives directly inside the component that owns the input.</p>
</header>
```

The number badge lives *inside* the h2 as a span, not above it. That's so the title text wraps cleanly under the badge if it ever exceeds one line, instead of producing an orphaned "01" on its own line. The vertical alignment is hand-tuned (`vertical-align: 3px`) so the badge sits visually centered on the cap-height of the serif title, not on its baseline.

```css
.approach-head h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 21px;
  color: var(--slate);
  margin-bottom: 6px;
}

.approach-head .num {
  display: inline-block;
  font-family: var(--mono);
  font-size: 12px;
  background: var(--oat);
  color: var(--slate);
  padding: 2px 8px;
  border-radius: 8px;
  margin-right: 8px;
  vertical-align: 3px;
}

.approach-head p {
  font-size: 14px;
  color: var(--gray-500);
}
```

The one-liner subhead names the *shape* of the approach in concrete terms: "Debounce logic lives directly inside the component that owns the input." It's a sentence, not a fragment, and it describes structure ("lives inside the component") rather than judgment ("simple"). Reserve adjectives for the tradeoffs row.

Number the approaches `01`, `02`, `03` — two-digit, zero-padded — because the mono "01" reads as a label, while a bare "1" reads as a list bullet. The zero-pad costs nothing and gives the badge a fixed visual weight regardless of count.

### The code panel

The code block is the focal element of each card — the thing the reader actually has to evaluate. The slate background sets it apart from the white card body and acts as the canonical signal "this is code, not prose".

```css
.code {
  background: var(--slate);
  border-radius: 12px;
  padding: 18px 20px;
  overflow-x: auto;
}

.code pre {
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.65;
  color: #E8E6DE;
  white-space: pre;
}

.code .kw  { color: var(--clay); }     /* keywords */
.code .str { color: var(--olive); }    /* strings  */
.code .cm  { color: var(--gray-500); } /* comments */
.code .fn  { color: #C9B98A; }         /* identifiers, subtle warm */
```

The four-class scheme is the entire syntax highlighter — no language detection, no library. Wrap by hand inside the `<pre>`:

```html
<div class="code"><pre><span class="kw">export function</span> <span class="fn">TaskSearch</span>() {
  <span class="kw">const</span> [draft, setDraft] = <span class="fn">useState</span>(<span class="str">''</span>);
  ...
}</pre></div>
```

The pairing of clay keywords and olive strings is intentional — those two are the dominant tokens in most code and they need to remain distinguishable on the slate background while echoing the page's two accent colors. Comments fade to gray-500 (the same color as the body subtext) so they recede; identifiers tinted `#C9B98A` (a warm gold not in the public token list, used only inside code) give function and component names a quiet glow without making them compete with keywords.

A few details that matter:
- `white-space: pre` is mandatory — newlines and indentation must be preserved verbatim because the `<pre>` content is written inline in the HTML rather than fetched from a syntax-highlighting library
- `overflow-x: auto` lets a long line scroll horizontally inside the slate panel rather than blowing out the card width; combined with the `minmax(0, 1fr)` on the grid this is what keeps the layout robust
- `font-size: 12.5px` and `line-height: 1.65` are a bit smaller and more spacious than typical body type — code wants more vertical air between lines because the eye scans by structure (indentation, brackets) more than by word shape

Keep each code snippet under ~15 lines if you can. Past that point the card becomes a code listing with garnish, and the comparison gets lost. If the real implementation is longer, show the essential part (the function signature and the hook body, say) and let the reader infer the surrounding boilerplate. The source page's longest snippet is the Approach 1 component at 19 lines; the others are 11 and 14. That range is the sweet spot.

You can mix two short snippets in one panel by separating them with comment lines — the source does this in Approach 2, showing the hook definition and its usage site in the same code block, separated by `// src/hooks/useDebounce.ts` and `// TaskSearch.tsx` comments. Doing so saves a tab control and keeps the comparison apples-to-apples (each card has exactly one code panel).

### The tradeoffs table

The pros/cons table is the central evaluative tool. Two columns, dot-coded — olive for pros, clay for cons — three rows of content under a header row.

```css
.tradeoffs {
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  overflow: hidden;
  font-size: 13px;
}

.tradeoffs .row {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

.tradeoffs .row + .row {
  border-top: 1.5px solid var(--gray-300);
}

.tradeoffs .cell {
  padding: 10px 14px;
}

.tradeoffs .cell:first-child {
  border-right: 1.5px solid var(--gray-300);
}

.tradeoffs .head {
  background: var(--gray-150);
  font-weight: 600;
  color: var(--slate);
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.tradeoffs .pro::before,
.tradeoffs .con::before {
  content: '';
  display: inline-block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  margin-right: 8px;
  vertical-align: 2px;
}
.tradeoffs .pro::before { background: var(--olive); }
.tradeoffs .con::before { background: var(--clay); }
```

The table is built from grid rows, not a real `<table>`, because we need the cells to wrap and align independently per row without the column-sizing constraints `<table>` imposes. Each row is its own `display: grid; grid-template-columns: 1fr 1fr`, and the inner border between cells is a `border-right` on the first cell of each row rather than a column-spanning rule — that's what lets the row's own bottom border (the `.row + .row` selector) run cleanly across both columns.

```html
<div class="tradeoffs">
  <div class="row head">
    <div class="cell">Pro</div>
    <div class="cell">Con</div>
  </div>
  <div class="row">
    <div class="cell pro">Zero new abstractions to learn</div>
    <div class="cell con">Logic duplicated everywhere search exists</div>
  </div>
  <!-- ... -->
</div>
```

The dot indicators are CSS pseudo-elements, not text bullets, so they sit on a precise pixel grid (6×6, `vertical-align: 2px` to ride the x-height of the row's text). Pros are olive and cons are clay — the same green/orange pairing the design system uses everywhere for positive/negative signals. A reader who has seen one letterpress artifact already knows what those dots mean before reading the words.

The content rule that matters most: each row should be a *pair* — the pro and con on the same row should address the same axis. In the source:

| Pro | Con |
|---|---|
| Zero new abstractions to learn | Logic duplicated everywhere search exists |
| Easy to step through in devtools | Two pieces of state for one conceptual value |
| No dependency or bundle change | Delay constant is buried in component body |

The first row is about *learning cost vs. duplication* — both about abstraction overhead. The second is about *legibility from two angles* — easy to debug, but conceptually muddled. The third is about *cost vs. discoverability of the parameter*. When the pairs align like this, the table reads as three real tradeoffs rather than a six-item brain-dump split arbitrarily down the middle. Aim for three pairs per card; four starts to feel exhaustive, two feels thin.

Avoid praise words ("elegant", "clean", "beautiful") and avoid vague faults ("hard to maintain"). Be concrete: "Two pieces of state for one conceptual value" is a real concern that names what the cost is; "harder to read" doesn't.

### The chip row

The chips are the quantitative summary — facts that don't fit in the prose tradeoffs because they have units. Each chip is `Label: value` where the value is bolded in slate against the gray-700 default text.

```css
.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.chip {
  font-family: var(--mono);
  font-size: 11.5px;
  background: var(--gray-150);
  border: 1.5px solid var(--gray-300);
  color: var(--gray-700);
  padding: 5px 10px;
  border-radius: 8px;
  white-space: nowrap;
}

.chip strong { color: var(--slate); font-weight: 600; }
```

```html
<div class="chips">
  <span class="chip">Bundle impact: <strong>+0 kb</strong></span>
  <span class="chip">Testability: <strong>medium</strong></span>
  <span class="chip">Reuse: <strong>low</strong></span>
  <span class="chip">SSR safe: <strong>yes</strong></span>
</div>
```

Two things worth noting. First, `white-space: nowrap` on each chip keeps the label and value together — a chip should never break mid-content. The chip row itself uses `flex-wrap: wrap` so chips reflow onto multiple lines on narrow viewports, but each chip stays intact. Second, the four axes are *the same across all three approaches*, in the same order. That's what makes them comparable at a glance — you can run your eye down the bundle-impact chip across the three cards (+0 kb, +0.2 kb, +1.4 kb) without having to find it in each card separately.

Pick 3-5 axes that are genuinely orthogonal and quantifiable for the comparison at hand. The source uses Bundle impact / Testability / Reuse / SSR safe — four axes that any front-end-codebase decision could reasonably evaluate. Other useful axes by domain:

- **Backend code**: Latency, Memory, Cache-friendly, Migration complexity
- **Data pipelines**: Throughput, Backpressure-safe, Idempotent, Cost ($/run)
- **API design**: Versioning cost, Backwards-compat, Client effort, Cache TTL
- **Algorithms**: Time complexity, Space complexity, Average case, Worst case

Keep the values short — one word, a number with a unit, or a yes/no. "Maybe with caveats" is not a chip value; that's a tradeoff row.

## Recommendation

The recommendation is the document's closing move. It's set apart visually by a 4px clay left border and the absence of a top/right/bottom border (the right and bottom corners are rounded, the left and top are square because the border bleeds off the page edge of the card). The asymmetric corner radius `0 12px 12px 0` is what produces that "page-edge tab" feel.

```css
.reco {
  border-left: 4px solid var(--clay);
  background: var(--white);
  border-radius: 0 12px 12px 0;
  padding: 24px 28px;
  max-width: 860px;
}

.reco h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 22px;
  color: var(--slate);
  margin-bottom: 10px;
}

.reco p {
  font-size: 15px;
  margin-bottom: 8px;
}

.reco code {
  font-family: var(--mono);
  font-size: 0.92em;
  background: var(--gray-150);
  padding: 1px 6px;
  border-radius: 4px;
}
```

The `max-width: 860px` is wider than the header's 760px and narrower than the full grid's 1360px — it's the comfortable reading width for two paragraphs of prose, slightly wider than the header because the recommendation is doing more work and earns more horizontal room.

Inline `code` inside the recommendation uses a pale gray-150 chip background — the same color as the prompt box, intentional repetition — at 92% of the surrounding text size, with 4px corners. The slight scale-down keeps the code from feeling boxy against the prose; the 4px corners are tighter than the 8px chip radius so it reads as "highlighted inline text" rather than "embedded chip".

```html
<aside class="reco">
  <h2>Recommendation</h2>
  <p>
    Go with <strong>approach 02, the custom <code>useDebounce</code> hook</strong>.
    Birchline already has three places that hand-roll the inline pattern
    (task filter, command palette, member picker), so extracting one
    shared hook removes duplication without taking on a new dependency.
  </p>
  <p>
    Revisit approach 03 only if we later need <code>maxWait</code> or
    <code>flush()</code> semantics — the library earns its bundle cost
    once the requirements outgrow a ten-line hook.
  </p>
</aside>
```

Three rhetorical moves in the source recommendation that you should copy:

1. **Name the winner explicitly in the first clause** — "Go with approach 02, the custom `useDebounce` hook". Don't make the reader hunt for the verdict.
2. **Ground the reason in the specific codebase, not in software-engineering virtue** — "Birchline already has three places that hand-roll the inline pattern" is a concrete observation about *this* codebase. "Hooks promote reusability" is a platitude that wouldn't earn the recommendation slot.
3. **Tell the reader when to revisit the alternative** — the second paragraph gives the conditions under which approach 03 becomes the right call (`maxWait` or `flush()` semantics). That respects the reader's autonomy: you're not foreclosing the alternative, you're naming the threshold where it would beat your current pick.

If you genuinely can't pick a winner — if the tradeoffs are real and depend on a value the user hasn't told you — say that, and name the missing input. "I'd pick 02 if mobile data costs matter; 03 if the team prefers maintained dependencies over hand-rolled code. Which weight is more important to you?" is a legitimate recommendation. *"It depends on your needs"* is not.

## Interactions / Animations / JS

None. This pattern has no JavaScript and no animations — it's a static decision document. The lack of motion is itself a design choice: a comparison artifact is for considered reading, not exploration. Tabs, accordions, or filters would let the reader hide parts of the comparison, which defeats the point of the side-by-side layout.

If you find yourself wanting interactivity here, you probably want Pattern 9 (Animation Sandbox), Pattern 10 (Clickable Flow), or Pattern 14 (Feature Explainer) instead — those are the patterns built for hands-on engagement. Pattern 1's job is to compress a decision into a single rendered surface so the reader can take it in at one glance.

## Common variations on this pattern

- **Two approaches instead of three** — when the design space genuinely has two poles (e.g., monorepo vs. polyrepo, server-side vs. client-side render). The grid becomes `repeat(2, minmax(0, 1fr))`. Don't pad to three by inventing a hybrid — false thirds dilute the comparison.
- **Four approaches** — only when the axes are clearly orthogonal (e.g., four database choices with different durability/throughput/cost profiles). At four, the columns get tight; consider widening `.page` to `max-width: 1600px` and dropping `font-size` on the code panel to 12px, or stack into 2×2 instead of 1×4. Beyond four, switch to a comparison *table* (one row per option, columns for the axes) — the card layout breaks down.
- **No code blocks** — when the comparison is architectural or product-shaped rather than implementation-shaped. Replace `.code` with a small SVG diagram of the data flow, or a bulleted list of the moving parts. The tradeoffs table and chip row carry the rest of the load.
- **Add a "what-if" sidebar** — for high-stakes decisions (database choice, deployment platform), append a section after the recommendation that walks through 2-3 plausible future scenarios and notes which approach holds up under each. Style it like the tradeoffs table but with scenario rows instead of pro/con pairs.
- **Swap the chip row for a tiny bar chart** — when one axis dominates the decision (cost, latency, bundle size), replace the four-chip strip with a horizontal bar showing each approach's value on that axis, scaled to the worst case. Each card still owns its row of the chart, but the visual scaling makes the magnitude pop.

## What this pattern is *not* for

- **Comparing visual or stylistic alternatives** — use Pattern 2 (Visual Design Directions) when the differences are in tone, color, layout, or motion. Pattern 1 is for technical differences: algorithms, libraries, file structure, performance characteristics.
- **Documenting a single chosen approach in depth** — use Pattern 3 (Implementation Plan) once the decision is made. Pattern 1's job is to *make* the decision; Pattern 3's is to *execute* it.
- **Exploring an unfamiliar codebase to understand which approach is already in use** — use Pattern 6 (Module Map) or Pattern 14 (Feature Explainer). Those patterns describe what exists; this pattern compares what could.
