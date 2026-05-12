# Pattern 5 deep-dive: PR writeup for reviewers

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the page-head with mono PR-meta strip, the TL;DR with clay left border, the before/after panel pair (where "after" earns the olive accent), the collapsible file tour with new/mod/del badges and inline syntax-highlighted diffs, the numbered focus list, the checklist-style test plan, the connected-step rollout strip, and the sticky table of contents that anchors the whole thing.

## The principle: write for the reviewer who hasn't touched this code in six months

A PR writeup isn't a changelog. The reviewer doesn't need a list of files that changed — `git diff` already tells them that. What they need is the *shape* of the change: why it exists, what the world looks like before and after, where to spend the thirty minutes they're going to give you, and which parts you're least sure about. The prompt on the canonical page says it plainly: "they haven't touched the notification code in six months." Everything in the layout serves that reviewer.

That shapes a specific order. Motivation first (one TL;DR paragraph, clay-bordered, because if the reviewer reads nothing else this is what they need). Then Before/After panels — the *behaviour* contrast, not the code contrast, so the reviewer can decide whether they agree with the diagnosis before they evaluate the cure. Then the file tour, ordered "for reading, not alphabetically" — start at the new thing, then the call site, then the plumbing. Then explicit focus pointers: "here are the three places I want fresh eyes." Then evidence the change works (test plan). Then how it lands in production (rollout). The page treats reviewing as a finite, scarce resource and rations the reviewer's attention deliberately.

## Page shell

The page is a constrained main column (1040px max) with a sticky 240px table-of-contents to the right. Below 900px the TOC vanishes and the layout collapses to a single column.

```html
<body>
  <div class="page">
    <header class="page-head">
      <div class="eyebrow">Pull request · Birchline</div>
      <h1>#312 — Move notification delivery onto a queue</h1>
      <div class="pr-meta">
        <span class="stat"><strong>9</strong> files</span>
        <span class="stat"><span class="add">+418</span> / <span class="del">−190</span></span>
        <span class="stat">branch <strong>notify-queue</strong> → <strong>main</strong></span>
        <span class="stat">author <strong>@priya</strong></span>
      </div>
      <div class="prompt-box">
        <span class="label">Prompt</span>
        [the prompt that generated this page]
      </div>
    </header>

    <div class="layout">
      <main>
        <div class="tldr">...</div>
        <section id="why">...</section>
        <section id="tour">...</section>
        <section id="focus">...</section>
        <section id="tests">...</section>
        <section id="rollout">...</section>
      </main>

      <nav class="toc">
        <div class="t-head">In this PR</div>
        <a href="#why">Why</a>
        ...
      </nav>
    </div>
  </div>
</body>
```

```css
body {
  font-family: var(--sans);
  background: var(--ivory);
  color: var(--gray-700);
  line-height: 1.55;
  padding: 56px 32px 120px;
  -webkit-font-smoothing: antialiased;
}

.page { max-width: 1040px; margin: 0 auto; }

.layout {
  display: grid;
  grid-template-columns: 1fr 240px;
  gap: 48px;
  align-items: start;
}
@media (max-width: 900px) { .layout { grid-template-columns: 1fr; } .toc { display: none; } }

section { margin-bottom: 56px; scroll-margin-top: 24px; }
h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 25px;
  color: var(--slate);
  margin-bottom: 14px;
  letter-spacing: -0.01em;
}
p.lede { font-size: 15.5px; max-width: 680px; margin-bottom: 12px; }
p + p.lede { margin-top: 12px; }
```

Two details worth lingering on. `scroll-margin-top: 24px` on every `section` means that when the reviewer clicks a TOC link, the section heading doesn't pin itself to the very top edge of the viewport — there's a 24px gap above it, which is what your eye actually wants. And `padding: 56px 32px 120px` on `body` puts a generous 120px below the rollout strip so the last section isn't flush against the bottom edge after a scroll-to-anchor.

## Header and PR-meta strip

The header has four parts: the small uppercase eyebrow ("Pull request · Birchline"), the serif title with the PR number and one-line summary, a mono-font meta strip with the file/line/branch/author stats, and the prompt box.

```css
header.page-head { margin-bottom: 44px; max-width: 820px; }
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
  font-size: 36px;
  line-height: 1.15;
  color: var(--slate);
  margin-bottom: 10px;
  letter-spacing: -0.01em;
}
.pr-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
  font-family: var(--mono);
  font-size: 12.5px;
  color: var(--gray-500);
  margin-bottom: 18px;
}
.pr-meta .stat strong { color: var(--slate); font-weight: 600; }
.pr-meta .add { color: var(--olive); }
.pr-meta .del { color: var(--clay); }
```

The whole meta strip is monospaced because it's metadata, not prose — the eye wants to scan numbers and identifiers, not read them. `+418` in olive and `−190` in clay re-use the design system's "additions are positive, deletions are caution" colour mapping. The strip wraps with `flex-wrap: wrap` so on narrower screens the stats stack onto a second line rather than overflowing horizontally.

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

The prompt box sits on `var(--gray-150)` rather than `var(--white)` so it visibly recedes — it's the *reason* this artifact exists, but it isn't the artifact itself. The mono "Prompt" label sells the framing without needing a heading.

## TL;DR box

The TL;DR sits between the header and the first section, takes its own clay left-border accent, and is the only place on the page where a 4px border is used. It's the load-bearing sentence of the whole document.

```css
.tldr {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-left: 4px solid var(--clay);
  border-radius: 12px;
  padding: 20px 24px;
  margin-bottom: 48px;
  max-width: 760px;
}
.tldr .k {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  margin-bottom: 8px;
}
.tldr p { font-size: 15px; color: var(--slate); }
```

The pattern of "1.5px border on three sides, 4px in `var(--clay)` on the left" is the design system's standard "this is the headline insight" treatment — also used for the Recommendation block in Pattern 1 and the TL;DR in Pattern 14. The `border-radius: 12px` is preserved even though the left border is 4px; the corner still curves at the 12px radius, which means the thick clay strip ends with a soft tuck rather than a hard square.

760px max-width keeps the TL;DR reading like a paragraph, not a banner — it ends well before the right edge of the main column, signalling that it's tightly focused.

## Why section: before/after panels

The `<section id="why">` opens with a `p.lede` (the slightly larger, narrower paragraph style used to set up each section) and then drops into a 2-up grid of two panels. The left panel ("Before") sits on standard `gray-300` border; the right panel ("After") earns an `olive` border and an `olive`-tinted label. The contrast is doing the work — the eye snaps to the olive panel before reading either.

```css
.ba {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin: 22px 0 4px;
}
@media (max-width: 720px) { .ba { grid-template-columns: 1fr; } }
.ba .panel {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 18px 20px;
}
.ba .panel.after { border-color: var(--olive); }
.ba .k {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  margin-bottom: 10px;
}
.ba .after .k { color: var(--olive); }
.ba ul { list-style: none; display: flex; flex-direction: column; gap: 8px; font-size: 13.5px; }
.ba li::before { content: '·'; color: var(--gray-500); margin-right: 8px; }
.ba .after li::before { color: var(--olive); }
```

Three details matter. The bullets are middle-dots (`·`) injected via `::before`, not native `list-style` discs — middle-dots align with the mono-aesthetic of the rest of the page and stay small. The "after" bullets are tinted olive too, so the colour cue threads from the border down through every line. And the lists are `font-size: 13.5px` — half a step smaller than body, because each line is a discrete claim rather than flowing prose.

One nuance about the *content* of the panels worth carrying over: each before/after line is a *behavioural* claim, not a code claim. "Sends run inline in the mutation handler" / "Handler enqueues one job per recipient, returns." "p99 on `comments.create`: 1.4 s" / "180 ms (staging)." The reviewer can agree or disagree with the framing of the problem before evaluating the implementation, which is the whole point of having this section before the file tour.

## File tour: collapsible details with badges and inline diffs

The file tour is a column of `<details>` elements styled to look like a list of cards. Each card has a summary row (path, status badge, line-count stat, chevron) and an expandable body (the *why*, optionally followed by a diff snippet). The first two files default to `open` — the most important ones, the ones the reviewer should read in detail. The rest are collapsed and invite click.

```css
.file-tour { display: flex; flex-direction: column; gap: 22px; }
.file {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  overflow: hidden;
}
.file summary {
  padding: 14px 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 12px;
  list-style: none;
  background: var(--gray-150);
  border-bottom: 1.5px solid var(--gray-300);
}
.file[open] summary { border-bottom-color: var(--gray-300); }
.file:not([open]) summary { border-bottom: none; }
.file summary::-webkit-details-marker { display: none; }
```

`overflow: hidden` on the card lets the summary's grey-150 background fill the rounded top corners without bleeding past them. The two `[open]` / `:not([open])` rules make the summary's bottom border vanish when the card is collapsed (so it looks like a single rounded pill) and reappear when open (so it visually separates the summary header from the body). And we kill `list-style` on the summary plus the WebKit details-marker pseudo-element to suppress the default triangle in both Firefox and Safari.

The chevron is hand-built from two CSS borders rotated 45°:

```css
.file summary .chev {
  width: 8px; height: 8px;
  border-right: 2px solid var(--gray-500);
  border-bottom: 2px solid var(--gray-500);
  transform: rotate(-45deg);
  transition: transform .15s ease;
  flex-shrink: 0;
}
.file[open] summary .chev { transform: rotate(45deg); }
```

An 8×8 box with two adjacent borders, rotated −45° gives a right-pointing chevron; rotated +45° gives a down-pointing one. The 150 ms transition is the snap of a UI element responding to a click — not a "show off the animation" duration, just enough to confirm the cause-and-effect.

The summary's other slots — the file path, status badge, and line-count stat:

```css
.file summary .path {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--slate);
  flex: 1;
}
.file summary .badge {
  font-family: var(--mono);
  font-size: 10.5px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 2px 8px;
  border-radius: 6px;
  font-weight: 600;
}
.badge.new { background: #E4E9DC; color: #4B5C39; }
.badge.mod { background: var(--oat); color: var(--slate); }
.badge.del { background: #F3D9CC; color: #8A3B1E; }
.file summary .stat { font-family: var(--mono); font-size: 12px; }
.file summary .stat .add { color: var(--olive); }
.file summary .stat .del { color: var(--clay); }
```

The badge palette is worth a note. `new` is a desaturated olive (`#E4E9DC` background / `#4B5C39` text) — the colour family of "added," tonally muted so it doesn't shout on every new file. `mod` lives on `var(--oat)` because modified files are the most common state and oat is the most neutral accent in the palette. `del` is a desaturated clay (`#F3D9CC` background / `#8A3B1E` text) — same family as the clay accent but lightened enough that a deleted file in the list doesn't feel like a destructive alarm. These derived hues let the badges sit comfortably in a stack of six without any one of them stealing focus.

`flex: 1` on `.path` is the single line of layout glue: the path expands to fill the row, pushing the badge and stat to the right edge.

The body of each opened card:

```css
.file .file-body { padding: 18px 20px 22px; }
.file .why {
  font-size: 14.5px;
  margin-bottom: 14px;
  max-width: 680px;
}
.file .why strong { color: var(--slate); }
```

The "why" paragraph is the single load-bearing piece of writing in each file card. The pattern that works on the canonical page is to open with a bolded phrase that names the file's role in the change ("**The heart of the PR.**" "**Where the win shows up.**"), then one or two sentences that explain *why this file changed in this way*, not what changed. The bolded opener gives the reviewer a stop-or-keep-reading decision in under a second per file.

## Inline diff code blocks

Some file cards (the important ones) carry an actual diff snippet beneath the why. The page uses a hand-written highlighter — span tags around keywords, strings, comments, function names — and dedicated `.add` / `.del` row classes for green/red highlighting.

```css
.code {
  background: var(--slate);
  border-radius: 10px;
  padding: 16px 18px;
  overflow-x: auto;
}
.code pre {
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.65;
  color: #E8E6DE;
  white-space: pre;
}
.code .kw  { color: var(--clay); }
.code .str { color: var(--olive); }
.code .cm  { color: var(--gray-500); }
.code .fn  { color: #C9B98A; }
.code .add { background: rgba(120,140,93,.22); display: inline-block; width: 100%; }
.code .del { background: rgba(217,119,87,.18); display: inline-block; width: 100%; text-decoration: line-through; text-decoration-color: rgba(217,119,87,.6); }
```

The palette is the design system's accent colours mapped to syntactic roles: keywords in clay (the loud accent, used for the things that drive control flow), strings in olive (the positive-leaning accent, used for literals that "are what they say"), comments in gray-500, function calls in a warm sandy `#C9B98A`. Body text is `#E8E6DE`, which is `var(--ivory)` darkened just enough to be readable on slate without being pure white — pure-white text on a near-black background creates more visual buzz than the rest of the page is willing to spend.

The diff highlighting is the clever part. `.add` and `.del` spans wrap *entire logical lines* (everything from the start-of-line indentation through the trailing newline). `display: inline-block; width: 100%` makes the span fill the row even though it lives inside `<pre>`; the tinted background then extends edge-to-edge across the code block, not just behind the characters. `.del` adds `text-decoration: line-through` with a half-opaque clay underline colour, so removed lines read as struck-through without losing legibility.

A sample diff block:

```html
<div class="code"><pre>  <span class="kw">const</span> comment = <span class="kw">await</span> db.comments.<span class="fn">insert</span>(input);
  <span class="kw">const</span> recipients = <span class="kw">await</span> <span class="fn">resolveWatchers</span>(input.taskId, input.mentions);

<span class="del">  <span class="kw">for</span> (<span class="kw">const</span> r <span class="kw">of</span> recipients) {</span>
<span class="del">    <span class="kw">await</span> <span class="fn">sendEmail</span>(r, comment);       <span class="cm">// blocked the response</span></span>
<span class="del">    <span class="kw">await</span> <span class="fn">sendSlack</span>(r, comment);</span>
<span class="del">  }</span>
<span class="add">  <span class="kw">await</span> boss.<span class="fn">insert</span>(recipients.flatMap((r) =&gt;</span>
<span class="add">    CHANNELS.map((ch) =&gt; ({</span>
<span class="add">      name: <span class="str">'notify.deliver'</span>,</span>
<span class="add">      data: { userId: r.id, channel: ch, event: toEvent(comment) },</span>
<span class="add">      singletonKey: <span class="str">`${comment.id}:${r.id}:${ch}`</span>,  <span class="cm">// idempotent</span></span>
<span class="add">    }))));</span>
  <span class="kw">return</span> comment;</pre></div>
```

Two things to copy if you build this. First: don't paste raw diff format with `+`/`-` prefixes. The visual highlighting is doing all the work; the prefix characters would be redundant and would offset the indentation by a column. Second: keep the snippet short. The canonical worker file has ~126 added lines, but the embedded snippet shows only the 16 lines of the actual subscriber loop — the lines a reviewer needs to read in order to evaluate the *logic*, not the lines that imported types or set up constants.

## Focus section: numbered review pointers

After the file tour, the page tells the reviewer exactly where to spend their attention. Three numbered items in a column, each with a clay-circle number badge, a title, and one or two sentences. This is the section the author writes last, after they've finished the implementation and know which parts they're least sure about.

```css
.focus { display: flex; flex-direction: column; gap: 14px; max-width: 760px; }
.focus .item {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  padding: 16px 20px;
  display: flex;
  gap: 16px;
}
.focus .n {
  font-family: var(--mono);
  font-size: 13px;
  font-weight: 600;
  color: var(--white);
  background: var(--clay);
  width: 26px; height: 26px;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
  margin-top: 2px;
}
.focus .t { font-weight: 600; color: var(--slate); font-size: 15px; margin-bottom: 2px; }
.focus .d { font-size: 13.5px; color: var(--gray-500); }
.focus .d description code { font-size: 12.5px; }
```

The 26px clay circle with white-on-clay mono numerals is the "this is important" indicator — clay-on-white is a louder pairing than the design system's usual oat-on-slate, and the focus section is the one place the author is allowed to raise their voice. `margin-top: 2px` on the number compensates for the optical alignment between a circle and the cap-height of the title text beside it.

A subtle pattern in the canonical content: the third focus item is "what I deliberately did not do." That negative-scope item is doing a lot of work — it tells the reviewer not to ask "what about per-user digest batching?" and signals that the author has thought about the scope boundary. If you're prompting a model to produce this section, prompt for "three focus items including at least one explicit non-goal."

## Test plan: checklist with done state

The test plan is a vertical stack of checklist rows. Done ones get an olive check, undone ones show an empty square — the colour design system's positive-action accent doing the job of a unicode check mark.

```css
.tests { display: flex; flex-direction: column; gap: 10px; max-width: 760px; }
.test {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  padding: 13px 18px;
  font-size: 14px;
}
.test .check {
  width: 18px; height: 18px;
  border-radius: 5px;
  flex-shrink: 0;
  margin-top: 2px;
  border: 1.5px solid var(--gray-300);
}
.test.done .check {
  background: var(--olive);
  border-color: var(--olive);
  position: relative;
}
.test.done .check::after {
  content: '';
  position: absolute;
  left: 5px; top: 2px;
  width: 5px; height: 9px;
  border-right: 2px solid var(--white);
  border-bottom: 2px solid var(--white);
  transform: rotate(40deg);
}
.test .label { color: var(--slate); }
.test .note { color: var(--gray-500); font-size: 13px; margin-top: 2px; }
```

The check mark is the same trick as the chevron: a 5×9 box with two adjacent white borders rotated 40°, positioned with `left: 5px; top: 2px` inside an 18×18 olive square. 40° rather than 45° because a checkmark looks more "settled" leaning slightly less than a perfect diagonal — try both and the difference is small but the 40° version reads as more confident.

Each row supports a two-line content area: a `.label` (the test in one phrase) and an optional `.note` (the smaller-grey caveat or supplementary detail). The note is set in `gray-500` and one point smaller, so it reads as commentary attached to the test rather than as part of it.

The pattern that works on the canonical page: most tests are `done`, but at least one is left unchecked with a `.note` explaining when it will be done ("will do during the 10% ramp"). The visual contrast between checked and unchecked rows tells the reviewer "I've already done the work I'm asking you to trust me on; here's what's still ahead."

## Rollout: connected step strip

The last section is a horizontal strip of three connected step cards — internal → 10% → 100% — sharing a single rounded perimeter. Below 720px they unstack into individual rounded cards with separators above each one.

```css
.rollout { display: flex; gap: 0; max-width: 780px; }
@media (max-width: 720px) { .rollout { flex-direction: column; } }
.rollout .step {
  flex: 1;
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  padding: 16px 18px;
  position: relative;
}
.rollout .step:first-child { border-radius: 12px 0 0 12px; }
.rollout .step:last-child { border-radius: 0 12px 12px 0; }
.rollout .step + .step { border-left: none; }
@media (max-width: 720px) {
  .rollout .step, .rollout .step:first-child, .rollout .step:last-child { border-radius: 12px; }
  .rollout .step + .step { border-left: 1.5px solid var(--gray-300); margin-top: 10px; }
}
.rollout .step .pct {
  font-family: var(--mono);
  font-size: 22px;
  font-weight: 600;
  color: var(--clay);
  margin-bottom: 6px;
}
.rollout .step .d { font-size: 13px; color: var(--gray-500); }
.rollout .step .when { font-family: var(--mono); font-size: 11px; color: var(--gray-500); text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 8px; }
```

The "connected pill" effect comes from three rules. `gap: 0` keeps the cards flush. `.rollout .step + .step { border-left: none; }` removes the doubled-up vertical border between adjacent cards (so the shared edge reads as one line, not two). And the `:first-child`/`:last-child` rules carve the outer corners only, leaving the inner edges square — three cards visually merge into one rounded rectangle with two vertical dividers inside.

The mobile breakpoint is the inverse: every card regains its full rounded corner, the left border comes back, and the cards stack vertically with a 10px gap. `.rollout .step, .rollout .step:first-child, .rollout .step:last-child { border-radius: 12px; }` re-applies the radius to all four corners on every card, overriding the desktop carve-out rules.

The `.pct` value (the percentage or word that labels the phase) is in clay, mono, and large enough to scan as a number at a glance — "10%" reads in a single fixation. The `.when` label above it ("Day 0", "Day 2", "Day 4") is the schedule grounding; tiny, mono, uppercase, gray-500.

## The sticky table of contents

A narrow rail to the right of `main`, sticky-positioned so it follows the reader as they scroll. The visual treatment is restrained — a single 1.5px left border, no card, no background — because the TOC is a navigation aid, not a competing content surface.

```css
.toc {
  position: sticky;
  top: 32px;
  border-left: 1.5px solid var(--gray-300);
  padding-left: 18px;
  font-size: 13px;
}
.toc .t-head {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  margin-bottom: 10px;
}
.toc a { display: block; color: var(--gray-700); text-decoration: none; padding: 4px 0; }
.toc a:hover { color: var(--clay); }
.toc .sub { padding-left: 12px; color: var(--gray-500); font-size: 12.5px; }
```

`top: 32px` is the sticky offset — once the TOC reaches 32px from the viewport top it pins there. The `.sub` class on indented entries (the per-file links nested under "File-by-file") drops the colour to `gray-500` and the size by half a point, so the hierarchy is visible without a tree of bullet markers. The hover state lifts the link to clay — the only place hover-colour appears on the page, used here to signal interactivity in a section that's otherwise purely structural.

Pair this with `scroll-margin-top: 24px` on every section (set in the global section rule above) and you get a TOC click that drops the section's heading 24px below the viewport top — close to the top, but with a breath of background showing above it. That breath matters; without it, the heading feels stuck and the reader's eye can't tell whether it landed on the right anchor.

## Interactions

There is no JavaScript on this page. Every interactive element — the collapsible file cards, the chevron rotation, the TOC anchors, the link hover state — uses native HTML or CSS:

- `<details>` / `<summary>` handles the open/close state of file cards. The chevron rotation is keyed off `.file[open] summary .chev` rather than a class toggle, so the browser does the state management.
- TOC anchors are plain `<a href="#section-id">`. The browser handles the scroll; `scroll-margin-top` handles the offset.
- Hover colour on TOC links is a one-line CSS rule.

This is deliberate. A PR writeup is fundamentally a *document*, and documents should work without JS. If a reviewer opens this in a stripped-down browser, an email preview, or as a saved HTML file, nothing breaks.

If you do need to add JS later — for example, a "copy as markdown" button on the rollout schedule, or a filter that hides done test rows — keep it strictly additive. The page must still be readable and navigable with JS disabled.

## Common variations

- **More than one author / co-author** — extend the `pr-meta` strip with additional `<span class="stat">` entries. The flex-wrap rule already handles overflow.
- **Architecture / RFC writeups** instead of code-change writeups — drop the file tour, expand the before/after into a longer narrative section, and put a diagram (Pattern 12: Annotated Flowchart) where the file tour was. The TL;DR, focus, and rollout sections stay.
- **Reviewer assignments** — add a small row of avatar pills above the TL;DR ("review requested from @ada, @lin"). Use the same `mono` font and `oat` background as the file-tour badges.
- **Inline review status** — if you want to show how the review is going, add a status badge next to the title: "draft" (oat), "in review" (clay), "approved" (olive), "merged" (gray-500). Same badge palette as the file-status pills.
- **Stack of related PRs** — replace the single TOC with a stack of PR cards in the rail ("part 1/3 · this PR", "part 2/3 · follow-up", "part 3/3 · cleanup"). The author's stacked-PR strategy then shows in the navigation itself.
- **Risk callouts** — for changes that touch sensitive surfaces, slot a `.gotchas`-style panel (from Pattern 6) between the file tour and the focus section, with the clay-on-clay-tint border treatment.

## What this pattern is *not* for

- **Reviewing someone else's PR** — that's Pattern 4 (Annotated Pull Request), where the diff is the main surface and margin notes carry the commentary. Pattern 5 is the *author*'s framing of their own change.
- **Documenting an unfamiliar codebase** — use Pattern 6 (Module Map) when the goal is to teach someone the shape of a module. Pattern 5 assumes the reviewer knows the codebase and just hasn't seen the change.
- **Tracking the rollout after merge** — once the PR lands, the rollout-step strip is the wrong shape for ongoing monitoring. Use Pattern 16 (Weekly Status Report) for that.
- **Comparing two implementation candidates** — use Pattern 1 (Code Approaches Comparison) when the choice is still open. Pattern 5 ships one implementation and explains it; it doesn't argue for the choice.
