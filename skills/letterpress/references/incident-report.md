# Pattern 17 deep-dive: Incident timeline / post-mortem

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the mono incident ID + serif title pairing, the row of severity/status/duration pills, the dark TL;DR panel that carries the headline answer above the fold, the dot-and-rail timeline with three dot variants (neutral, impact-start, mitigated), the inline diff panel for showing the offending change, the impact table with right-aligned mono values, the checkbox-driven action-items list with done-state strikethrough, and the right-side fixed TOC that only appears once there's room for it.

## The principle: write it so someone in five months can act on it in five minutes

A post-mortem has three readers. The exec who needs the headline in fifteen seconds. The on-call from a sibling team who needs to know if it could happen to them. The author themselves, six months from now, trying to remember which action items shipped. The layout targets all three by stacking content in *escalating commitment*: a TL;DR you can read in a breath, then the timeline that tells the story, then the root cause with the diff that proves it, then the impact numbers, then the actions someone owns.

Visual restraint matters here as much as structure. An incident page should not feel dramatic — drama already happened. The page uses one dark panel (the TL;DR) and two accent colors (clay for impact-start, olive for mitigated) and nothing else loud. Pills carry tiny metadata in 12px, the timeline rail is a 2px gray line, and the action items use the same checkbox affordance you'd find on a TODO app. The document is calm in inverse proportion to the event it describes. If your reader's heart rate goes up when they open it, you've failed.

## Page shell

The body is a single 820px column on an ivory background, with the navigation TOC sitting outside that column on screens wide enough to host it. There is no sticky header — the page reads top-to-bottom, not as an app surface.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>INC-2025-0412 — Elevated 502s on task sync</title>
  <style>/* see below */</style>
</head>
<body>
  <nav class="toc">…</nav>
  <div class="page">
    <header>…</header>
    <div class="tldr" id="tldr">…</div>
    <section id="timeline">…</section>
    <section id="root-cause">…</section>
    <section id="impact">…</section>
    <section id="actions">…</section>
    <footer>…</footer>
  </div>
</body>
</html>
```

The `<title>` is itself part of the design — `INC-2025-0412 — Elevated 502s on task sync` survives being pasted into Slack, bookmarked, or grepped from a tab list. Keep the ID prefix.

## Design tokens and base layout

Every color, radius, and border in the page resolves to a CSS variable on `:root`. Reusing these tokens (rather than hand-coding hex codes deeper in the page) is what keeps the whole document feeling like it came from one place even though it carries five different content patterns. Copy these verbatim into any incident artifact:

```css
:root {
  --ivory: #FAF9F5;
  --slate: #141413;
  --clay: #D97757;
  --oat: #E3DACC;
  --olive: #788C5D;
  --rust: #B04A3F;
  --gray-100: #F0EEE6;
  --gray-300: #D1CFC5;
  --gray-500: #87867F;
  --gray-700: #3D3D3A;
  --white: #FFFFFF;

  --serif: ui-serif, Georgia, serif;
  --sans: system-ui, -apple-system, sans-serif;
  --mono: ui-monospace, 'SF Mono', Menlo, monospace;

  --radius-panel: 12px;
  --radius-row: 8px;
  --border: 1.5px solid var(--gray-300);
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  padding: 56px 24px 120px;
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

.page {
  max-width: 820px;
  margin: 0 auto;
}
```

`--rust` is defined but never used — keep it; it's the right token for a "still degraded" status pill on unresolved incidents. `--radius-panel: 12px` is the radius for the TL;DR card, the diff panel, the impact table, and the actions list — keeping them on the same radius is what makes a long document feel like one object. The body's `120px` bottom padding keeps the footer from feeling jammed against the viewport edge. `scroll-behavior: smooth` on `<html>` is the only motion in the entire document, and exists so the TOC clicks glide instead of jump.

## Header: ID, title, and pill row

The header carries five pieces of metadata in two type styles. The incident ID is mono and gray; the title is a 36px serif at weight 500; the meta row below is a flex-wrap of pills that fall to a second line if the viewport is narrow.

```html
<header>
  <div class="inc-id">INC-2025-0412</div>
  <h1>Elevated 502s on task sync</h1>
  <div class="meta-row">
    <span class="pill sev">SEV-2</span>
    <span class="pill resolved">Resolved</span>
    <span class="pill neutral"><span class="k">Duration</span> <span class="v">47 min</span></span>
    <span class="pill neutral"><span class="k">Detected</span> <span class="v">Apr 12 &middot; 14:07</span></span>
    <span class="pill neutral"><span class="k">Owner</span> <span class="v">Devon Park</span></span>
  </div>
</header>
```

```css
header {
  margin-bottom: 32px;
}
.inc-id {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--gray-500);
  letter-spacing: 0.02em;
  margin-bottom: 8px;
}
h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 36px;
  letter-spacing: -0.01em;
  margin: 0 0 18px;
  line-height: 1.2;
}
.meta-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px 12px;
}
.pill {
  display: inline-flex;
  align-items: baseline;
  gap: 6px;
  font-family: var(--sans);
  font-size: 12px;
  font-weight: 600;
  border-radius: 999px;
  padding: 5px 12px;
  line-height: 1;
}
.pill .k {
  font-weight: 400;
  opacity: 0.75;
}
.pill.sev {
  background: var(--clay);
  color: var(--white);
  letter-spacing: 0.03em;
}
.pill.resolved {
  background: var(--olive);
  color: var(--white);
}
.pill.neutral {
  background: var(--gray-100);
  color: var(--gray-700);
  border: var(--border);
}
.pill.neutral .v {
  font-family: var(--mono);
}
```

The pill row does more work than it looks. The two colored pills (`sev` clay, `resolved` olive) communicate *status* — what happened, what state we're in — in a single horizontal line. The three neutral pills carry *facts* — duration, detection time, owner — in a `<key> <value>` shape where the key is dimmed and the value is mono. The 999px radius reads as label rather than button; the 12px size keeps them in their place beneath the 36px headline.

SEV-2 in clay rather than rust is deliberate: SEV-2 is "service degraded" not "service down" — clay is warm and serious without being alarming. Reserve `var(--rust)` for SEV-1/SEV-0. For "investigating" pills, swap the clay for `var(--gray-700)` with white text — same shape, less heat.

## TL;DR: the dark panel

The single most important block on the page. It's the only dark element, which means every reader's eye lands on it first.

```html
<div class="tldr" id="tldr">
  <div class="tldr-label">TL;DR</div>
  <p>
    A config rollout lowered the database connection-pool limit on the
    <code>sync-worker</code> tier from 64 to 8, exhausting connections under
    normal afternoon load. The sync API returned 502s for roughly 21% of
    requests over 47 minutes. We mitigated by reverting the config and
    cycling the worker fleet; no data was lost.
  </p>
</div>
```

```css
.tldr {
  background: var(--slate);
  color: var(--ivory);
  border-radius: var(--radius-panel);
  padding: 22px 26px;
  margin-bottom: 48px;
}
.tldr-label {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--oat);
  margin-bottom: 10px;
}
.tldr p {
  margin: 0;
  font-size: 15.5px;
  line-height: 1.65;
}
.tldr code {
  font-family: var(--mono);
  font-size: 13.5px;
  background: rgba(250, 249, 245, 0.12);
  padding: 1px 5px;
  border-radius: 4px;
}
```

The label uses `var(--oat)` against slate — readable but quieter than ivory, so it doesn't compete with the prose. Inline code uses `rgba(250, 249, 245, 0.12)` instead of a solid background because solid panels-within-panels start to look architectural; a 12% ivory wash just dims the literal slightly.

The TL;DR body should follow a four-clause shape: *what changed* → *what failed* → *how many were affected* → *how it was mitigated, what was lost*. If your TL;DR can't fit in two-to-four sentences, the incident probably needs decomposing into linked sub-incidents. The `margin-bottom: 48px` is twice the section gap below — that extra breathing room signals the headline-answer is done and the story is about to start.

## Section headers and rules

Every section after the TL;DR uses the same h2-plus-hr opening, which gives the document a predictable visual rhythm.

```css
section {
  margin-bottom: 52px;
  scroll-margin-top: 24px;
}
h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 24px;
  letter-spacing: -0.01em;
  margin: 0 0 6px;
}
hr.rule {
  border: none;
  border-top: 1px solid var(--gray-300);
  margin: 0 0 22px;
}
p { margin: 0 0 14px; }
code.inline {
  font-family: var(--mono);
  font-size: 13px;
  background: var(--gray-100);
  padding: 1.5px 5px;
  border-radius: 4px;
}
```

`scroll-margin-top: 24px` matters for TOC clicks: the heading lands 24px below the viewport top instead of flush with it, giving the eye a beat of context. The `<hr class="rule">` is a 1px line — thinner than the 1.5px panel borders — because it's separating headline from body, not enclosing a card. The 22px gap below the rule makes it feel like part of the header rather than a divider.

## The timeline

The hero of the page. A vertical rail with dots, mono time pills, and a short body for each event.

```html
<section id="timeline">
  <h2>Timeline</h2>
  <hr class="rule">
  <div class="timeline">

    <div class="tl-entry">
      <span class="tl-dot"></span>
      <span class="tl-time">14:02</span>
      <div class="tl-body">
        Config change <code class="inline">cfg-9a12</code> promoted to
        production via the standard rollout pipeline.
      </div>
    </div>

    <div class="tl-entry">
      <span class="tl-dot impact"></span>
      <span class="tl-time">14:06</span>
      <div class="tl-body">
        <strong>Impact starts.</strong> Sync workers begin queueing on pool
        checkout; p95 latency climbs past 4s and the load balancer starts
        returning 502s.
      </div>
    </div>

    <div class="tl-entry">
      <span class="tl-dot"></span>
      <span class="tl-time">14:07</span>
      <div class="tl-body">
        Alert fires: <code class="inline">sync_5xx_rate &gt; 2%</code> for 60s.
        On-call (Devon) acknowledges.
      </div>
    </div>

    <div class="tl-entry">
      <span class="tl-dot"></span>
      <span class="tl-time">14:18</span>
      <div class="tl-body">
        Initial hypothesis is a bad deploy of the API service; last two
        application deploys are rolled back with no effect.
      </div>
    </div>

    <div class="tl-entry">
      <span class="tl-dot"></span>
      <span class="tl-time">14:31</span>
      <div class="tl-body">
        Mira joins and notices pool-wait saturation in the worker dashboard.
        Investigation pivots to infra config rather than app code.
      </div>
    </div>

    <div class="tl-entry">
      <span class="tl-dot mitigated"></span>
      <span class="tl-time">14:44</span>
      <div class="tl-body">
        <strong>Mitigated.</strong> <code class="inline">cfg-9a12</code>
        reverted; worker fleet cycled. 5xx rate drops below 0.2% within
        three minutes.
      </div>
    </div>

    <div class="tl-entry">
      <span class="tl-dot"></span>
      <span class="tl-time">14:49</span>
      <div class="tl-body">
        Monitors green for 5 minutes. Incident declared resolved; status
        page updated.
      </div>
    </div>

  </div>
</section>
```

```css
.timeline {
  position: relative;
  padding: 4px 0 4px 16px;
}
.timeline::before {
  content: "";
  position: absolute;
  left: 16px;
  top: 8px;
  bottom: 8px;
  width: 2px;
  background: var(--gray-300);
}
.tl-entry {
  position: relative;
  padding: 0 0 22px 28px;
}
.tl-entry:last-child {
  padding-bottom: 0;
}
.tl-dot {
  position: absolute;
  left: -5px;
  top: 6px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--gray-500);
  border: 2px solid var(--ivory);
  box-sizing: content-box;
}
.tl-dot.impact { background: var(--clay); }
.tl-dot.mitigated { background: var(--olive); }
.tl-time {
  display: inline-block;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-700);
  background: var(--gray-100);
  border: 1px solid var(--gray-300);
  border-radius: 6px;
  padding: 2px 8px;
  margin-bottom: 6px;
}
.tl-body {
  font-size: 14px;
  color: var(--gray-700);
}
.tl-body strong {
  color: var(--slate);
  font-weight: 600;
}
```

### How the rail and the dots align

The rail is a 2px-wide pseudo-element absolutely positioned at `left: 16px`, running from `top: 8px` to `bottom: 8px` so it stops short of the first and last dots rather than poking out. Each `.tl-entry` has `padding-left: 28px`, pushing the body content to the right of the rail. The dot sits at `left: -5px` inside the entry — that math (`16px - 5px - 12px/2`) centers the 12px dot exactly over the 2px rail.

Two details make the dots feel intentional. `border: 2px solid var(--ivory)` creates a "halo" that hides the rail line behind the dot — so the rail visibly stops at each event rather than crossing through it. `box-sizing: content-box` matters: the 2px border adds to the 12px width rather than eating into it, giving a final 16px-outer / 12px-inner dot. Switch to `border-box` and the colored disc shrinks and the dot stops aligning.

### The three dot states

Default dots are `var(--gray-500)` — quiet checkpoints. `.tl-dot.impact` is `var(--clay)`, used exactly once, on the moment impact began. `.tl-dot.mitigated` is `var(--olive)`, also used exactly once, on the moment mitigation took hold. The discipline is to keep both singular: mark four things as "impact" and the eye doesn't know where the story starts. On this page they bracket the degraded window 14:06 → 14:44 — the 38 minutes of actual customer pain.

### Why time goes in a pill

`tl-time` is a small mono pill with its own border because the time is a *unit of identity* for the event — readers scan the column to find "the alert" or "the mitigation". A bordered chip gives the eye a consistent target. The 6px radius is intentionally smaller than the 8px used for buttons; it reads as label, not tap-target.

### Writing the entries

Two rules. First, the moment that flips the incident state opens with a bold-tagged label: `<strong>Impact starts.</strong>` and `<strong>Mitigated.</strong>` so a skimmer can land on them without parsing prose. Second, every entry mentions a *thing* — `cfg-9a12`, `sync_5xx_rate > 2%`, the worker dashboard, a person's name. Vague entries ("we investigated for a while") are worse than no entry. If you don't remember the 14:18 signal, write `Investigation continued; no actionable signal yet` and move on.

Body text is `14px` and `var(--gray-700)` — slightly demoted from the main 15px slate body — which keeps the eye on the rail-and-time spine.

## Root cause and the diff panel

A short narrative paragraph explains the cause, then a dark code panel shows the diff that proves it.

```html
<section id="root-cause">
  <h2>Root cause</h2>
  <hr class="rule">
  <p>
    PR <code class="inline">#4888</code> made connection-pool limits
    configurable per worker tier. The default for the new
    <code class="inline">sync-worker</code> key was meant to inherit the
    global value (64) but was hard-coded to 8 during a local test and
    committed. The config linter only validates type, not magnitude, so the
    change passed CI.
  </p>
  <p>
    Because config rollouts and code deploys go through separate pipelines,
    the on-call's first instinct &mdash; rolling back the most recent
    application deploys &mdash; had no effect and cost roughly 13 minutes of
    diagnosis time.
  </p>

  <div class="code-panel">
    <span class="path">infra/config/workers.yaml</span>
    <div class="diff-line ctx">   pool:</div>
    <div class="diff-line ctx">     global_max_connections: 64</div>
    <div class="diff-line ctx">     tiers:</div>
    <div class="diff-line del">-      sync-worker: { max_connections: 64 }</div>
    <div class="diff-line add">+      sync-worker: { max_connections: 8 }   # debug value, do not ship</div>
    <div class="diff-line ctx">       webhook-worker: { max_connections: 32 }</div>
  </div>
</section>
```

```css
.code-panel {
  background: var(--slate);
  color: var(--gray-100);
  border-radius: var(--radius-panel);
  padding: 18px 20px;
  font-family: var(--mono);
  font-size: 13px;
  line-height: 1.7;
  overflow-x: auto;
  margin: 8px 0 4px;
}
.code-panel .path {
  color: var(--gray-500);
  font-size: 12px;
  margin-bottom: 10px;
  display: block;
}
.diff-line { white-space: pre; }
.diff-line.ctx { color: var(--gray-300); }
.diff-line.del { color: #E0897A; }
.diff-line.add { color: #A3B88A; }
```

This is the second of two slate panels on the page, and that's the right count — one for the TL;DR (answer), one for the evidence (diff). More dark blocks and the page starts to feel like a terminal. The `.path` element labels the file like a filename gutter so readers know *where* the diff lives.

The two diff colors are tinted versions of clay and olive: `#E0897A` for deletions, `#A3B88A` for additions. The pure tokens are too saturated to live inside a slate panel — they'd vibrate. The muted siblings sit on the dark background like a real terminal diff. `white-space: pre` on every line preserves the leading spaces that show YAML indentation.

Two narrative paragraphs precede the diff because *the diff itself isn't the root cause* — the cause is "a debug value got committed and the linter didn't catch it". The diff anchors the explanation. Lead with the *why*, follow with the *what*.

## The impact table

A small table, 460px max, with the impact metric on the left and the value on the right.

```html
<section id="impact">
  <h2>Impact</h2>
  <hr class="rule">
  <table class="impact">
    <tr>
      <th>Requests failed (502)</th>
      <td>~41,200</td>
    </tr>
    <tr>
      <th>Peak error rate</th>
      <td>21.4%</td>
    </tr>
    <tr>
      <th>Users affected</th>
      <td>~2,300 workspaces</td>
    </tr>
    <tr>
      <th>Data loss</th>
      <td>None &mdash; clients retried</td>
    </tr>
    <tr>
      <th>SLA breach</th>
      <td>No (within monthly budget)</td>
    </tr>
  </table>
</section>
```

```css
table.impact {
  width: 100%;
  max-width: 460px;
  border-collapse: separate;
  border-spacing: 0;
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
  overflow: hidden;
}
table.impact th,
table.impact td {
  text-align: left;
  padding: 12px 18px;
  font-size: 14px;
  border-bottom: 1px solid var(--gray-100);
}
table.impact tr:last-child th,
table.impact tr:last-child td {
  border-bottom: none;
}
table.impact th {
  font-weight: 400;
  color: var(--gray-500);
  width: 55%;
}
table.impact td {
  font-family: var(--mono);
  color: var(--slate);
}
```

The move is to make this look like a panel that happens to be a table, not a spreadsheet. `border-collapse: separate` plus `overflow: hidden` on a rounded container is what makes the corners actually round — `border-collapse: collapse` would let the inner cell borders poke through the radius. The header column is `var(--gray-500)` at weight 400 (demoted); the value column is mono and slate (promoted), so the eye reads down the right side first for "the numbers" and crosses left for context.

`width: 55%` on `th` gives the label column most of the width because labels are longer than values. Approximations use `~` (`~41,200`) rather than being rounded — preserve the fact that the count is estimated. "Data loss" and "SLA breach" answer questions executives will ask immediately; even if the answer is "no", they must appear in the table so the reader doesn't hunt.

## Action items

A list of follow-ups, each with a checkbox, an owner avatar, a description, and a due date.

```html
<section id="actions">
  <h2>Action items</h2>
  <hr class="rule">
  <div class="actions">

    <div class="ai-row done">
      <span class="ai-check"></span>
      <span class="ai-avatar" title="Devon Park">DP</span>
      <span class="ai-desc">Revert cfg-9a12 and restore pool limit to 64</span>
      <span class="ai-due">Apr 12</span>
    </div>

    <div class="ai-row">
      <span class="ai-check"></span>
      <span class="ai-avatar" title="Mira Okafor">MO</span>
      <span class="ai-desc">Add config-linter range check for <code class="inline">max_connections</code> (warn &lt; 32)</span>
      <span class="ai-due">Apr 18</span>
    </div>

    <div class="ai-row">
      <span class="ai-check"></span>
      <span class="ai-avatar" title="Sam Reyes">SR</span>
      <span class="ai-desc">Surface &ldquo;recent config rollouts&rdquo; alongside deploys in the on-call dashboard</span>
      <span class="ai-due">Apr 25</span>
    </div>

    <div class="ai-row">
      <span class="ai-check"></span>
      <span class="ai-avatar" title="Priya Anand">PA</span>
      <span class="ai-desc">Canary config changes to one worker AZ for 10 min before fleet-wide promote</span>
      <span class="ai-due">May 02</span>
    </div>

  </div>
</section>
```

```css
.actions {
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
  overflow: hidden;
}
.ai-row {
  display: grid;
  grid-template-columns: 36px 36px 1fr 96px;
  align-items: center;
  gap: 14px;
  padding: 14px 18px;
  border-bottom: 1px solid var(--gray-100);
}
.ai-row:last-child { border-bottom: none; }
.ai-check {
  width: 18px;
  height: 18px;
  border: 1.5px solid var(--gray-300);
  border-radius: 5px;
  background: var(--white);
  position: relative;
}
.ai-row.done .ai-check {
  background: var(--olive);
  border-color: var(--olive);
}
.ai-row.done .ai-check::after {
  content: "";
  position: absolute;
  left: 4px;
  top: 1px;
  width: 5px;
  height: 9px;
  border: solid var(--white);
  border-width: 0 2px 2px 0;
  transform: rotate(40deg);
}
.ai-row.done .ai-desc {
  color: var(--gray-500);
  text-decoration: line-through;
  text-decoration-color: var(--gray-300);
}
.ai-avatar {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: var(--oat);
  color: var(--gray-700);
  font-size: 11px;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  letter-spacing: 0.02em;
}
.ai-desc {
  font-size: 14px;
  color: var(--slate);
}
.ai-due {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  text-align: right;
}
```

### The pure-CSS checkmark

There's no SVG or glyph — the checkmark is an `::after` pseudo-element, a 5×9 rectangle with only right and bottom borders set, rotated 40 degrees. That's the classic two-stroke trick: `border-width: 0 2px 2px 0` plus `transform: rotate(40deg)`, sized and positioned so the inside corner of the L lands in the visual center. It looks identical to a hand-drawn check and survives any font-rendering quirks.

The done state changes three things: checkbox fills olive, description goes gray-500 with strikethrough, and the strikethrough line itself is gray-300 (one shade lighter than the text) via `text-decoration-color` so it whispers rather than slashes. The avatar and due date don't change — the row is still about a real person and a real date.

### The grid and owners

The row grid is `36px 36px 1fr 96px` with a 14px gap: fixed slots for checkbox and avatar, flexible slot for description, fixed right column for due date. The 96px due column fits `May 02` without wrapping; bump to 112px for ISO format. The 18px checkbox lives in a 36px slot for breathing room.

Avatars carry two-letter initials with the full name in `title` — full names would stretch the description column and ragged the left edge. Every action item has one owner; if multiple people are needed, add a second row rather than stacking avatars (accountability dilutes with each name). Due dates should be concrete (`Apr 18`) not relative (`next week`) because the post-mortem outlives the week it was written in.

## Fixed TOC

A right-side table of contents that only appears once the viewport has room for it.

```html
<nav class="toc">
  <div class="toc-title">On this page</div>
  <a href="#tldr">TL;DR</a>
  <a href="#timeline">Timeline</a>
  <a href="#root-cause">Root cause</a>
  <a href="#impact">Impact</a>
  <a href="#actions">Action items</a>
</nav>
```

```css
.toc {
  display: none;
}
@media (min-width: 1100px) {
  .toc {
    display: block;
    position: fixed;
    top: 72px;
    right: max(24px, calc(50vw - 410px - 200px));
    width: 170px;
    font-size: 13px;
  }
  .toc-title {
    font-family: var(--mono);
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: var(--gray-500);
    margin-bottom: 12px;
  }
  .toc a {
    display: block;
    color: var(--gray-500);
    text-decoration: none;
    padding: 5px 0 5px 12px;
    border-left: 1.5px solid var(--gray-300);
    line-height: 1.3;
  }
  .toc a:hover {
    color: var(--slate);
    border-left-color: var(--clay);
  }
}
```

The TOC is hidden below 1100px because there isn't horizontal room on smaller displays without intruding on the article. The `right: max(24px, calc(50vw - 410px - 200px))` is the clever bit: at wide viewports the TOC sits 200px to the right of the article's right edge (article half-width is `820 / 2 = 410px`); at narrower viewports the `max(24px, ...)` clamp pins it 24px from the viewport edge instead of sliding off-screen. This is the right way to position satellite UI relative to a centered article without JS.

The hover state changes both link color (`var(--slate)`) and left-border color (`var(--clay)`) — two affordances at once. The border-left pattern is the same one used in Stripe and GitHub docs to communicate "list of jump links, not stack of buttons". Section IDs match TOC hrefs exactly; combined with `scroll-behavior: smooth` and `scroll-margin-top: 24px`, the click experience is glide-to-heading, land 24px below the viewport top, no jump.

## Footer

A single mono line of provenance.

```html
<footer>
  Authored from on-call notes + alert history &middot; reviewed by Devon Park, Mira Okafor
</footer>
```

```css
footer {
  margin-top: 64px;
  padding-top: 20px;
  border-top: 1px solid var(--gray-300);
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
}
```

The footer states *where the content came from* and *who reviewed it*. This matters more than it looks. A post-mortem with no provenance is suspicious — readers want to know if timestamps came from the auto-generated alert log or someone's Slack scrollback, and who signed off.

## Interactions

Almost none, and that's the point. The only interactive behavior is `scroll-behavior: smooth` and the TOC's hover state — both CSS-only. There is no JavaScript. An incident report should be a static artifact you can save as HTML and email; anything that requires a runtime to render is a liability.

Two optional enhancements that don't break the calm:

```javascript
// Optional: toggle "done" on action items by clicking the checkbox
document.querySelectorAll('.ai-row').forEach(row => {
  row.querySelector('.ai-check').addEventListener('click', () => {
    row.classList.toggle('done');
  });
});

// Optional: copy the TL;DR to clipboard on click of the label
document.querySelector('.tldr-label')?.addEventListener('click', () => {
  const text = document.querySelector('.tldr p').innerText;
  navigator.clipboard.writeText(text);
});
```

Don't add expandable sections, filter UIs, or scroll-triggered timeline animations. The document's job is to be readable on first open.

## Common variations

- **Still-active incident** — swap `pill.resolved` (olive) for a `pill.investigating` styled `background: var(--gray-700); color: var(--white);`. Keep the TL;DR in present tense. Date-stamp the footer so readers know how stale the snapshot is.
- **SEV-1 / SEV-0** — swap `pill.sev` background to `var(--rust)`. The dark TL;DR panel stays slate; resist the urge to make it red.
- **Multi-author** — keep one Owner pill in the header but list contributors in the footer. The page should still feel like one voice.
- **Action items still pending** — leave every `.ai-row` un-`done`. The strikethrough state is for retrospective review; don't fake completion.
- **External audience** — drop the diff panel and the technical root-cause detail; keep TL;DR, a sanitized timeline, and impact table. Action items become "What we're changing" in plain language.

## What this pattern is *not* for

- **Live incident command** — use a Pattern 11 status snapshot or a Pattern 14 dashboard. A post-mortem is an after-action document; making it serve a live incident creates a page that's outdated five minutes after publish.
- **Engineering RFC or proposal** — use Pattern 4 (Document with Annotations). An RFC argues forward (what we should do); a post-mortem narrates backward (what happened). The tenses don't mix.
- **Generic change log** — use Pattern 13 (Release Notes) for shipped-feature summaries. The TL;DR-plus-severity framing is overkill for normal release communication.
