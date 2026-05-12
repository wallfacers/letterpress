# Pattern 14 deep-dive: Feature explainer

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the sidebar + main two-column shell, the sticky in-page nav with two indentation levels and a "files read" footer, the TL;DR box with its single clay accent stripe, the `<details>` collapsible step pattern with a rotating chevron summary marker, the multi-tab code panel where exactly one `<pre>` is visible at a time, the soft oat callout, and the bare-bones `<dl>` FAQ at the bottom. Plus the small JavaScript dance that swaps which tab is `.on`.

## The principle: explain code like a tour, not a textbook

The job of a feature explainer is to take someone who has heard about a feature and walk them through *how it actually works in this codebase*, file by file, so they could plausibly modify it the next day. That means three commitments. First, anchor every step in a real file path — the `where` in each `<summary>` is the part you'd point at in a screenshare. Second, lead with a TL;DR that someone can read in fifteen seconds and walk away correctly informed, then let the rest of the page reward someone who wants the depth. Third, treat code as illustration of prose, not a replacement for it: each tab in the tabbed panel exists because the explanation referred to it, not because there was code lying around.

The canonical example (rate limiting in `birchline/api`) leans into this hard. The four steps in the request path correspond to four lines of the actual middleware. The configuration tab shows the YAML you'd edit, the route file you'd touch, and the response a client would see — three perspectives on the same change. The gotchas list captures the things you'd only know after debugging this in production. Nothing on the page is decorative.

## Page shell

A two-column grid: a 200px-wide sticky sidebar nav on the left, main content on the right. The whole shell is capped at 1100px and centered. Below 920px the nav disappears entirely and the main content takes the full column.

```html
<body>
  <div class="page">
    <nav>
      <div class="label">On this page</div>
      <a href="#tldr">TL;DR</a>
      <a href="#path">Request path</a>
      <a href="#path" class="l2">1. Identify</a>
      <!-- ...more l2 entries... -->
      <a href="#config">Configuring a route</a>
      <a href="#gotchas">Gotchas</a>
      <a href="#faq">FAQ</a>
      <div class="files">
        <div class="label">Files read</div>
        <code>middleware/ratelimit.ts</code>
        <!-- ...more files... -->
      </div>
    </nav>

    <main>
      <header>
        <div class="eyebrow">Research &amp; Learning · feature summary</div>
        <h1>How rate limiting works in <code>birchline/api</code></h1>
        <div class="tldr" id="tldr">…</div>
      </header>

      <h2 id="path">The request path, step by step</h2>
      <details open>…</details>
      <details>…</details>
      <!-- more details -->

      <h2 id="config">…</h2>
      <div class="tabs" data-tabs>…</div>
      <div class="callout">…</div>

      <h2 id="gotchas">…</h2>
      <ul>…</ul>

      <h2 id="faq">…</h2>
      <dl class="faq">…</dl>
    </main>
  </div>
  <script>…</script>
</body>
```

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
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
  grid-template-columns: 200px minmax(0, 1fr);
  gap: 48px;
}
@media (max-width: 920px) { .page { grid-template-columns: 1fr; } nav { display: none; } }
```

A few decisions worth pulling out. `padding: 56px 24px 120px` on the body gives the page a generous top breath and a deliberately tall bottom margin — the last thing on the page is an FAQ, and FAQ content tends to bleed against the viewport edge if you don't push it up. The `minmax(0, 1fr)` for the main column is the standard guard against grid blowout when a long code block or a long unbroken token would otherwise force the column wider than `1fr` intends. And 920px is chosen as the breakpoint not by feel but because below it the 200px sidebar starts squeezing the prose column below comfortable measure (~640px of usable width).

The sidebar disappearing entirely on narrow viewports rather than reflowing above the content is the deliberate choice: at phone widths the side nav becomes scroll-position chrome, not navigation, so it has no job to do and just costs you a screenful.

## Sidebar nav

The nav is sticky from `top: 32px` so it stops below the body's 56px top padding with a little extra room. `align-self: start` is critical — without it, in a CSS Grid row, the nav would stretch the full height of the main column and the sticky behavior would fight the grid.

```html
<nav>
  <div class="label">On this page</div>
  <a href="#tldr">TL;DR</a>
  <a href="#path">Request path</a>
  <a href="#path" class="l2">1. Identify</a>
  <a href="#path" class="l2">2. Bucket lookup</a>
  <a href="#path" class="l2">3. Consume</a>
  <a href="#path" class="l2">4. Reject</a>
  <a href="#config">Configuring a route</a>
  <a href="#gotchas">Gotchas</a>
  <a href="#faq">FAQ</a>
  <div class="files">
    <div class="label">Files read</div>
    <code>middleware/ratelimit.ts</code>
    <code>lib/tokenBucket.ts</code>
    <code>config/limits.yaml</code>
    <code>routes/*.ts</code>
  </div>
</nav>
```

```css
nav {
  position: sticky;
  top: 32px;
  align-self: start;
  font-size: 13px;
}
nav .label {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 12px;
}
nav a {
  display: block;
  padding: 5px 0 5px 12px;
  border-left: 2px solid var(--gray-300);
  color: var(--gray-700);
  text-decoration: none;
}
nav a:hover { color: var(--slate); border-color: var(--slate); }
nav a.l2 { padding-left: 24px; font-size: 12.5px; color: var(--gray-500); }
nav .files {
  margin-top: 28px;
  border-top: 1px solid var(--gray-300);
  padding-top: 16px;
}
nav .files code {
  display: block;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  padding: 3px 0;
}
```

Each link is a block with a 2px left border that re-uses as the indentation rail — when you hover, the text and the border both darken to `var(--slate)` in lockstep, which gives a faint suggestion of a TOC scroll-position indicator without any JS. The `.l2` modifier doubles the left padding (12px → 24px) and shrinks the type half a point, so sub-bullets read as a child indentation level rather than a separate list.

Notice the four sub-items under "Request path" all link to `#path` rather than to their own anchors. That's deliberate: the four steps live inside `<details>` elements, and from the nav's perspective you want the user landed at the top of the section so they can choose which step to expand. Linking each sub-item to its own anchor would scroll past three of the four steps every time.

The "Files read" footer is the explainer-specific flourish. It tells the reader exactly which files the agent had to read to write this page. That's a trust signal — it's saying "here's the surface area I covered; if you find something wrong, it's probably in one of these four files". It's set apart with `margin-top: 28px` and a 1px top hairline, and the file paths are in mono, gray-500, small (11px). It reads as metadata, not as a list to act on.

## Header and TL;DR

```css
header { margin-bottom: 12px; }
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
  font-size: 32px;
  color: var(--slate);
  letter-spacing: -0.01em;
  margin-bottom: 14px;
}
.tldr {
  border: 1.5px solid var(--gray-300);
  border-left: 3px solid var(--clay);
  border-radius: 10px;
  background: #fff;
  padding: 16px 18px;
  margin-bottom: 8px;
}
.tldr b { color: var(--slate); }
```

Eyebrow, h1, TL;DR — the same opener used everywhere in the system. The h1 includes inline `<code>` for the repo name (`birchline/api`), which inherits the serif font *size* (32px) and color (slate) but switches to mono via the global `code { font-family: var(--mono); font-size: 13px; }` rule. Wait — the global rule sets `font-size: 13px`, which would shrink the inline code inside the h1 to look like a footnote. That's actually fine here because the surrounding serif at 32px gives the code an interesting type-contrast affordance: the repo name reads as a small typewritten tag inside the prose title. If you want the code to track the h1 size, override locally with `h1 code { font-size: inherit; }`.

The TL;DR is the page's signature element: a single 3px clay left border against an otherwise gray-300 1.5px box. The asymmetric border is the load-bearing detail. Most boxes on the page (details, tabs, callout) share the same 1.5px gray-300 frame; the clay stripe says "this one is the important one, read it first". Use `<b>` inside (not `<strong>`) because the visual job is *typographic weight*, not semantic emphasis — `.tldr b { color: var(--slate); }` darkens the "TL;DR —" lead-in to match the headline color.

## H2 section headers and body prose

```css
h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 22px;
  color: var(--slate);
  margin: 40px 0 14px;
  scroll-margin-top: 24px;
}
p { margin-bottom: 12px; max-width: 680px; }
code { font-family: var(--mono); font-size: 13px; }
```

`scroll-margin-top: 24px` on the h2 is the one detail you have to actively remember. Without it, when a sidebar link jumps to `#config`, the h2 lands flush against the top of the viewport with no breathing room. With it, the h2 gets a 24px buffer above so the section header feels "landed" rather than "stuck to the ceiling". The whole page only needs this on `h2` because that's the only thing the nav links to.

Paragraphs are capped at 680px even inside a column that can run wider. That keeps measure comfortable (~70-80 characters at this font size) and means the reader's eye doesn't have to swing across the full content column on every line.

## The collapsible step pattern

This is the central interaction on the page. Four `<details>` blocks, each with a serif summary, a mono `where:line-number` tag pushed to the right, and a body paragraph hidden until expanded. The first one (`open` attribute) is expanded by default; the rest are collapsed.

```html
<details open>
  <summary>1 · Identify the caller <span class="where">middleware/ratelimit.ts:21</span></summary>
  <div class="body">
    <p>The middleware first reduces the request to a <code>bucketKey</code>: API key if an
      <code>Authorization</code> header is present, otherwise the client IP (via the
      <code>x-forwarded-for</code> chain, trusting only our own LB). Anonymous IP traffic gets a much
      lower default tier.</p>
  </div>
</details>
```

```css
details {
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  background: #fff;
  margin: 14px 0;
  overflow: hidden;
}
summary {
  list-style: none;
  cursor: pointer;
  padding: 14px 16px;
  font-family: var(--serif);
  font-size: 16px;
  color: var(--slate);
  display: flex;
  align-items: baseline;
  gap: 10px;
}
summary::-webkit-details-marker { display: none; }
summary::before {
  content: "▸";
  color: var(--clay);
  font-family: var(--sans);
  font-size: 12px;
  transition: transform 120ms;
}
details[open] summary::before { transform: rotate(90deg); }
summary .where {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  margin-left: auto;
}
details .body { padding: 0 16px 16px; }
details .body p { font-size: 14px; }
```

Several small details here that add up to the polish. First, the native marker is killed twice — `list-style: none` for Firefox-style browsers, `::-webkit-details-marker { display: none }` for older WebKit. Then a custom marker is recreated using `::before` with the Unicode right-pointing triangle (`▸`, U+25B8) in clay. When the `[open]` attribute appears on the parent, the same triangle rotates 90 degrees via CSS, with a 120ms transition that lands on the sweet spot between "snappy" and "noticeable". Crucially, the rotation is *transform-only* — no character swap, no JS, no jank.

Second, the summary uses `display: flex` with `align-items: baseline` and `gap: 10px`, then the `.where` span uses `margin-left: auto` to push itself to the right edge. This is the cleanest way to do a "title left, metadata right" row without resorting to `justify-content: space-between` (which would also stretch the gap if you added a third child).

Third, the body paragraph is one font-size step smaller than the rest of the page (14px vs 15px). This is the visual signal that you're inside an expandable disclosure, not in the main flow. It works because the eye keys off relative size, not absolute.

Fourth, `overflow: hidden` on `details` keeps the rounded corners clean when the body expands — without it, the body's bottom-left corner can paint over the parent's border radius. (Minor point: this also means you can't position anything outside the details element, but for this layout that's never needed.)

The step numbering is in the summary text itself ("1 · Identify the caller") rather than via a CSS counter. That's a deliberate choice — `<details>` aren't an ordered list, and if you reordered them you'd want to consciously renumber rather than let the layout silently reflow. The middot (`·`, U+00B7) is the standard separator throughout this design system: it's quieter than a hyphen and more semantically neutral than a colon.

## The tabbed code panel

A three-tab code viewer, one of which is visible at a time. Two parallel arrays — one of buttons, one of `<pre>` blocks — get the same `.on` class toggled in lockstep.

```html
<div class="tabs" data-tabs>
  <div class="tabbar">
    <button class="on" data-t="0">limits.yaml</button>
    <button data-t="1">route.ts</button>
    <button data-t="2">client response</button>
  </div>
<pre class="on"><span class="cm"># config/limits.yaml</span>
default:
  rate: 100/min
  burst: 120

<span class="hl">search.query</span>:
  rate: 20/min
  burst: 40
  key: api_key        <span class="cm"># or: ip</span></pre>
<pre><span class="cm">// routes/search.ts</span>
router.post(
  "/search",
  <span class="hl">rateLimit("search.query")</span>,
  handler,
);</pre>
<pre>HTTP/1.1 429 Too Many Requests
Retry-After: 17
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 0

{ "error": "rate_limited", "retry_after": 17 }</pre>
</div>
```

```css
.tabs {
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  background: #fff;
  margin: 16px 0 8px;
  overflow: hidden;
}
.tabbar {
  display: flex;
  border-bottom: 1px solid var(--gray-300);
  background: var(--gray-150);
}
.tabbar button {
  appearance: none;
  border: none;
  background: none;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  padding: 10px 16px;
  cursor: pointer;
  border-right: 1px solid var(--gray-300);
}
.tabbar button.on {
  background: #fff;
  color: var(--slate);
  border-bottom: 2px solid var(--clay);
  margin-bottom: -1px;
}
.tabs pre {
  display: none;
  margin: 0;
  padding: 16px 18px;
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.6;
  color: var(--slate);
  overflow-x: auto;
}
.tabs pre.on { display: block; }
.hl { color: var(--clay); }
.cm { color: var(--gray-500); }
```

The trick that makes the active tab feel "lifted out of the bar" is `margin-bottom: -1px` on `.tabbar button.on`. The tabbar has a 1px bottom border. The active tab paints its own 2px clay bottom border *and* steps down by 1px so the bottom 1px of its content area overlaps and hides the tabbar's hairline. Net effect: the active tab visually connects with the white pane below it, while inactive tabs still sit above the hairline. This is the same maneuver used in macOS-style tab bars going back decades; it survives because nothing else looks quite as right.

Whitespace inside `<pre>` matters. The HTML is written so that the opening `<pre class="on">` immediately abuts the first content character — no newline, no indentation. If you put a line break between `<pre>` and the first line of code, browsers honor it as a leading blank line. Watch for this when authoring; it's the single most common reason a code block "looks off".

Syntax highlighting is hand-rolled via two utility classes: `.hl` (clay) for the thing the reader should notice — the route key, the function call — and `.cm` (gray-500) for comments. No library, no tokenizer. For a code block in an explainer page, this is plenty: you only need to pull the eye to two or three tokens per snippet. A real syntax highlighter would be louder and add noise to what's meant to be a calm reference.

The three tabs are deliberately three *perspectives on the same change*: the YAML you'd edit, the route file you'd touch, the response a client would see. That's the explainer trick — instead of three unrelated code samples, the tabs are linked by being three views of "what configuring a limit looks like end to end". When you adapt this pattern, ask yourself: are these tabs three angles on one thing? If they're three unrelated things, you want three separate code blocks instead, with prose between them.

### Tab-switching JS

```javascript
document.querySelectorAll("[data-tabs]").forEach(box => {
  const btns = box.querySelectorAll("button");
  const panes = box.querySelectorAll("pre");
  btns.forEach(b => b.addEventListener("click", () => {
    btns.forEach(x => x.classList.remove("on"));
    panes.forEach(x => x.classList.remove("on"));
    b.classList.add("on");
    panes[+b.dataset.t].classList.add("on");
  }));
});
```

Notable choices here. The outer loop iterates over `[data-tabs]` containers, so the same script handles multiple tabbed panels on one page without any per-instance wiring. Inside each container, `box.querySelectorAll("pre")` finds only the panes within that container, so events don't cross-contaminate.

The mapping from button to pane is positional via `data-t` on each button — `+b.dataset.t` coerces the string to a number, and `panes[n]` picks the nth `<pre>`. This is simpler than using `id` references and harder to break by reordering: as long as the buttons and the panes are in the same order, it works. The button-to-pane "linking" is just array index, not string equality.

Three lines could fail invisibly if you got the order wrong. They don't, and a test would consist of clicking each tab and verifying its `<pre>` shows. If you wanted to be paranoid you could use `data-t` to look up `box.querySelector(`pre[data-t="${b.dataset.t}"]`)`, but for an inline script that's overkill.

## The oat callout

A soft tip box rendered in the warm oat tone, used here for the "actually, you can skip the YAML entirely" tip immediately after the config example.

```html
<div class="callout">
  <span class="ico">★</span>
  <div>If you only need the default tier, you don't need a YAML entry at all — just wrap the handler in
    <code>rateLimit()</code> with no argument. The route name is inferred from the path.</div>
</div>
```

```css
.callout {
  display: flex;
  gap: 12px;
  border: 1.5px solid var(--oat);
  background: rgba(227,218,204,0.35);
  border-radius: 10px;
  padding: 14px 16px;
  margin: 18px 0;
  font-size: 14px;
}
.callout .ico { color: var(--clay); font-weight: 600; }
```

The 35%-opacity fill of oat (the hex value `rgba(227,218,204,0.35)` is the oat token at 35% alpha) is the key. A solid oat fill would compete with the main page; a 35% wash blends into the ivory background to feel like the section is gently warmed rather than boxed off. The 1.5px border in solid oat gives just enough edge that the box still reads as a discrete element.

The icon (`★`) is a single Unicode glyph in clay. That's the only saturated color in the whole callout — the box itself is warm but quiet, and the icon is the focal punch. If you switch the callout's intent (e.g., a "watch out" warning), swap the icon (`▲` or `⚠`) and consider darkening to clay for the border too. For positive notes, swap to `var(--olive)` for both border and icon.

## Gotchas list

A bare `<ul>` with inline-style overrides for indent and item spacing, capped at the same 680px measure as paragraphs.

```html
<ul style="padding-left:20px; max-width:680px;">
  <li style="margin-bottom:8px;"><b>Limits are per-process in dev.</b> The Redis client falls back to an
    in-memory map when <code>REDIS_URL</code> is unset, so local testing won't reflect real cluster
    behaviour.</li>
  <li style="margin-bottom:8px;"><b>Burst ≠ rate.</b> <code>burst</code> is the bucket capacity; a caller
    idle for a minute can fire <code>burst</code> requests instantly even if <code>rate</code> is low.</li>
  <li><b>Streaming responses count once.</b> The token is consumed at request start; a 30-second SSE
    stream still costs one token.</li>
</ul>
```

The styles here are inline — `padding-left: 20px` for the bullet indent (because the global `* { padding: 0 }` reset wiped the default), `max-width: 680px` to match paragraph measure, and `margin-bottom: 8px` on each item except the last. Inline-styling a list like this is a pragmatic choice for a single-use page; if you have several lists, lift them into a `.gotchas-list` class.

Each item leads with a bolded one-clause headline, then a sentence of explanation. This is the gotcha pattern: the reader should be able to scan the bold parts and walk away knowing *what* the three traps are; if any look surprising, the sentence after explains *why*. Don't write more than two sentences per gotcha — if it needs more, it deserves its own section.

## FAQ as a definition list

```html
<dl class="faq">
  <dt>How do I exempt internal traffic?</dt>
  <dd>Set <code>x-birchline-internal: 1</code> from the caller; the middleware checks it against the
    mTLS peer name and skips the bucket entirely.</dd>

  <dt>Where do I see who's getting limited?</dt>
  <dd>Every <code>429</code> emits a <code>ratelimit.rejected</code> metric tagged with route and key
    type. There's a Grafana panel under <em>API → Health</em>.</dd>

  <dt>Can a single user have a higher limit?</dt>
  <dd>Yes — add their API key under <code>overrides:</code> in the YAML. Overrides are reloaded without
    a deploy.</dd>
</dl>
```

```css
dl.faq { margin-top: 8px; }
dl.faq dt {
  font-family: var(--serif);
  font-size: 16px;
  color: var(--slate);
  margin-top: 18px;
}
dl.faq dd { font-size: 14px; margin: 4px 0 0; max-width: 640px; }
```

A `<dl>` (description list) is the semantically right element for a Q&A pair — `<dt>` for the term/question, `<dd>` for the definition/answer. The serif question + sans answer at one step smaller (14px vs 15px) creates a visual mini-rhythm: a question lands as a tiny header, the answer reads as condensed body text. No bullets, no card frames, no expand/collapse mechanism — at three to five items it would be over-engineering.

The 18px top margin on each `<dt>` gives the questions breathing room from one another. The 640px measure on `<dd>` is even tighter than the paragraph cap (680px) because FAQ answers tend to be short and the slight narrowing reads as "more compact than body text". `margin: 4px 0 0` on the `<dd>` glues the answer to its question with only 4px gap, so each pair reads as a unit.

## Common variations

- **More than ~6 nav items**: introduce a third level (`.l3` with `padding-left: 36px`) and consider replacing the static border-left rail with a JavaScript scroll-spy that highlights the active section. The visual primitive is already there — you just toggle a `nav a.active { color: var(--slate); border-color: var(--clay); }` rule based on `IntersectionObserver`.
- **Multiple feature surfaces on one page**: keep the same shell but turn each h2 section into a self-contained mini-explainer (TL;DR + steps + tabs). Useful for comparing two related features (auth vs rate limiting) side by side without splitting into two pages.
- **No collapsibles** — if you have only two or three steps, drop `<details>` and render them as plain h3 + paragraph blocks. The collapsible affordance earns its keep at four or more steps; below that it's friction.
- **Tabbed panel for languages instead of perspectives**: same markup, but the tabs are `cURL / TypeScript / Python` showing the same API call. Keep `.cm` and `.hl` consistent across panes so a reader switching tabs sees the same shape highlighted in each.
- **No FAQ** — if the gotchas section already covers the surprise space, skip the FAQ entirely. The page should end on whatever closes the loop, not on a "what did I miss" filler section.

## What this pattern is *not* for

- **Teaching a concept from scratch** — use Pattern 15 (Concept Explainer) when the reader needs to understand *what something is* before they can act, with an interactive demo as the centerpiece. Pattern 14 assumes the reader already knows what a rate limiter does and wants to know how this one is wired up.
- **Reviewing a specific change** — use Pattern 4 (Annotated Pull Request) when the unit of explanation is a diff with line-by-line notes. Feature explainer is about steady-state behavior; PR annotation is about *this commit*.
- **Mapping unfamiliar code structurally** — use Pattern 6 (Module Map) when the question is "what does this package look like" rather than "how does this feature work". Module Map leads with an SVG box-and-arrow diagram; Feature Explainer leads with prose because the unit of understanding is a request path, not a file graph.
