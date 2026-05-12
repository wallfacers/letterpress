# Pattern 3 deep-dive: Implementation plan

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the four-cell summary strip that opens the document, the six sequentially-numbered sections with mono badges, the milestone timeline built from a three-column grid with a continuous dot-and-line spine, the SVG data-flow diagram with its two-color arrow language (solid gray for request paths, dashed clay for fan-out), the two-mock comparison sheet (component-in-context plus aggregated view), the dark-slate code panel with a small four-token syntax highlighter, the three-tier risk table, and the clay-bordered open-questions list.

## The principle: a plan is a handoff, not a pitch

An implementation plan is the document an engineer reads on Monday morning, on their phone, deciding whether to start the work today or push back on the scope. It is not a sales document. It is not a design exploration. It is the bridge between "we agreed to do this" and "code is being written" — and its job is to put every decision the implementer needs into one place so they don't have to chase a thread across Slack, Figma, and three Notion pages. The prompt that generated the canonical example says this directly: *"I'm going to pass this to the implementer as-is."*

That framing dictates the structure. The summary strip up top exists so the implementer knows the scale before reading anything else (two weeks, three packages, two tables, one flag — that's the whole shape). Numbered sections (01–06) let them scan by topic. Milestones come before the diagram because *when* is the first question; the diagram comes before code because *how it fits together* is the second question; code comes before risks because risks are framed against specific lines of code. Open questions come last because they are explicitly unresolved — surfacing them is the plan's job, not deciding them. Every choice in the layout is in service of "skim on a phone, then sit down and execute".

## Page shell

The page is a single 1120px-wide column on an ivory background, with generous top/bottom breathing room and a header block constrained narrower than the body so the prose stays readable.

```html
<body>
  <div class="page">
    <header class="page-head">
      <div class="eyebrow">Implementation plan · [project]</div>
      <h1>[Feature title]</h1>
      <div class="prompt-box">
        <span class="label">Prompt</span>
        [The prompt that generated this plan]
      </div>
    </header>

    <div class="summary">
      <div class="cell"><div class="k">Effort</div><div class="v accent">~2 weeks</div></div>
      <div class="cell"><div class="k">Surfaces touched</div><div class="v">3 packages</div></div>
      <div class="cell"><div class="k">New tables</div><div class="v">2</div></div>
      <div class="cell"><div class="k">Feature flag</div><div class="v">task_comments_v1</div></div>
    </div>

    <section>
      <div class="sec-head"><span class="num">01</span><h2>Milestones</h2></div>
      <p class="sec-intro">...</p>
      <!-- section body -->
    </section>

    <!-- sections 02–06 -->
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

.page { max-width: 1120px; margin: 0 auto; }
```

The `120px` bottom padding (twice the top) gives the open-questions section real space below it instead of crashing into the viewport edge — it tells the reader visually that the document has actually ended. Body color is `--gray-700` not `--slate`, so headings read as more emphatic than body copy without needing extra weight. There's no sticky toolbar — unlike Pattern 2's exploration, this is a linear read-through, and chrome at the top would just steal vertical space.

## Header block

```html
<header class="page-head">
  <div class="eyebrow">Implementation plan · Birchline web client</div>
  <h1>Comment threads on task cards</h1>
  <div class="prompt-box">
    <span class="label">Prompt</span>
    Create a thorough implementation plan for adding threaded comments to
    task cards. Include mockups, the data flow from client to persistence,
    the key code I'll need to write, and a risk table. Make it easy to
    skim on a phone — I'm going to pass this to the implementer as-is.
  </div>
</header>
```

```css
header.page-head { margin-bottom: 48px; max-width: 820px; }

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

The header caps at `820px` even though the page is `1120px` — headline and prompt are prose and want a comfortable measure (60-75 chars), while diagrams and tables below want the full width. Anchoring the header narrower than the body makes the document feel like a *report* opening with a setup, not a dashboard.

The prompt-box is a load-bearing convention across this pattern family: it makes the plan reproducible. The reader can see exactly what was asked for, which means they can re-prompt with adjustments instead of reverse-engineering the request.

## Summary strip — four cells of "what scale is this?"

The summary sits between the header and the first numbered section. It's deliberately small (cells are 18-20px padded, not the usual 24-28px) because it's meta-information, not content.

```html
<div class="summary">
  <div class="cell"><div class="k">Effort</div><div class="v accent">~2 weeks</div></div>
  <div class="cell"><div class="k">Surfaces touched</div><div class="v">3 packages</div></div>
  <div class="cell"><div class="k">New tables</div><div class="v">2</div></div>
  <div class="cell"><div class="k">Feature flag</div><div class="v">task_comments_v1</div></div>
</div>
```

```css
.summary {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  margin-bottom: 64px;
}
@media (max-width: 900px) { .summary { grid-template-columns: repeat(2, 1fr); } }
.summary .cell {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 18px 20px;
}
.summary .k {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  margin-bottom: 6px;
}
.summary .v {
  font-size: 17px;
  color: var(--slate);
  font-weight: 600;
}
.summary .v.accent { color: var(--clay); }
```

Four cells is the right count: any fewer and it doesn't feel like a summary, any more and the eye stops aggregating and starts reading. The 900px breakpoint flips to two columns so on a phone you get a 2×2 block — still scannable at a glance.

`.accent` is applied to exactly one cell (the effort estimate). Effort is the answer to the most-asked first question — *how big is this?* — and earns the only color in the strip. Don't apply `.accent` to multiple cells; the moment two things are highlighted, nothing is.

`.k` is mono uppercased; `.v` is sans slate 600. The same `mono-label / sans-value` pair appears throughout this pattern — timeline times, file labels, edge labels, severity chips — a small consistent grammar that lets the reader's eye recognize "metadata pointing at content" without having to think about it.

## Section chrome — the numbered badge convention

Every section opens with the same three-part header:

```html
<section>
  <div class="sec-head"><span class="num">01</span><h2>Milestones</h2></div>
  <p class="sec-intro">Ship in four slices, each independently reviewable...</p>
  <!-- section body -->
</section>
```

```css
section { margin-bottom: 64px; }

.sec-head {
  display: flex;
  align-items: baseline;
  gap: 14px;
  margin-bottom: 8px;
}
.sec-head .num {
  font-family: var(--mono);
  font-size: 12px;
  background: var(--oat);
  color: var(--slate);
  padding: 3px 9px;
  border-radius: 8px;
}
.sec-head h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 26px;
  color: var(--slate);
  letter-spacing: -0.01em;
}
.sec-intro {
  font-size: 14.5px;
  color: var(--gray-500);
  max-width: 720px;
  margin-bottom: 28px;
}
```

`align-items: baseline` (not center) puts the badge on the same baseline as the serif heading — it feels like a label *for* the heading rather than a button next to it. `64px` between sections is deliberately generous; without the air the reader's eye loses its place in dense content. The intro paragraph caps at `720px` for prose readability; the body of each section uses the full 1120px.

Use two-digit zero-padded numbers (`01`, `02`...) up through nine sections. The padding makes a four-section plan look intentional; one-digit numbers would look like an afterthought.

## Milestones — the timeline grid

This is the most layout-dense component on the page. It needs to render a vertical list of milestones, each with its date, a status dot, a connecting line between dots, and the milestone body — and the connecting line has to run from the bottom of one dot to the top of the next without gaps.

```html
<div class="milestones">
  <div class="milestone">
    <div class="when">Week&nbsp;1 · Mon–Tue</div>
    <div class="dot-col"><span class="dot done"></span><span class="line"></span></div>
    <div class="body">
      <h3>Schema &amp; API contract</h3>
      <p>New <code>comments</code> and <code>comment_reads</code> tables...</p>
      <div class="tags">
        <span class="tag">packages/db</span>
        <span class="tag">packages/api</span>
        <span class="tag">migration 0042</span>
      </div>
    </div>
  </div>
  <!-- additional milestones -->
</div>
```

```css
.milestones { display: flex; flex-direction: column; gap: 0; }
.milestone {
  display: grid;
  grid-template-columns: 120px 28px 1fr;
  gap: 0 18px;
  position: relative;
}
.milestone .when {
  text-align: right;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  padding-top: 4px;
}
.milestone .dot-col {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.milestone .dot {
  width: 14px; height: 14px;
  border-radius: 50%;
  background: var(--white);
  border: 3px solid var(--clay);
  margin-top: 4px;
  flex-shrink: 0;
}
.milestone .dot.done { background: var(--olive); border-color: var(--olive); }
.milestone .line {
  width: 2px;
  flex: 1;
  background: var(--gray-300);
  margin: 4px 0;
}
.milestone:last-child .line { display: none; }
.milestone .body { padding-bottom: 36px; }
.milestone .body h3 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  color: var(--slate);
  margin-bottom: 4px;
}
.milestone .body p { font-size: 14px; color: var(--gray-500); margin-bottom: 10px; max-width: 620px; }
.milestone .tags { display: flex; gap: 8px; flex-wrap: wrap; }
.milestone .tag {
  font-family: var(--mono);
  font-size: 11.5px;
  background: var(--gray-150);
  border: 1px solid var(--gray-300);
  border-radius: 6px;
  padding: 3px 8px;
  color: var(--gray-700);
}
```

A few things here are doing more work than they look like they are.

**Three-column grid (`120px 28px 1fr`).** The middle column is a fixed-width track containing both the dot and the line beneath it. Because `.dot-col` is its own flex column, `.line { flex: 1 }` stretches to fill whatever vertical space the body takes — the line always connects exactly from this dot to the next, regardless of body length. No JavaScript, no absolute positioning; the line's length is an emergent property of the body's intrinsic height.

**`.milestones { gap: 0 }`** combined with **`.milestone .body { padding-bottom: 36px }`** is the vertical-rhythm trick. Padding stays *inside* the grid cell so the line passes through it. If you used `gap: 36px` on the parent, the line would stop at the bottom of each cell and there'd be a 36px break between dots.

**`.line { margin: 4px 0 }`** gives 4px of breathing room at the top and bottom of each segment so the line doesn't touch the dot — without this, line and dot read as one continuous shape and the dot loses its identity as a moment in time.

**`.milestone:last-child .line { display: none }`** hides the trailing line automatically; if the list grows or shrinks, the rule keeps doing the right thing.

**Two dot states.** Open dot (white fill, 3px clay border) means "in progress or upcoming"; filled olive dot (`.done`) means "shipped". Three-pixel borders on a 14px circle make the ring read clearly without becoming a doughnut. Don't introduce a third state — once you have "todo, in-progress, done", the implementer wants Jira, not a plan.

**Tags are mono pills referencing real paths** — `packages/db`, `apps/web`, `migration 0042`. Use them to name what surfaces the work touches, not as semantic labels (`Backend`, `High priority`) — those belong elsewhere. The thin `1px` border (versus the usual `1.5px`) keeps the tags from competing with the heavier section chrome.

## Data flow diagram — the two-color arrow language

The diagram lives in a bordered white panel and renders an SVG that shows the lifecycle of a comment from composer to persistence to fan-out. The most important convention here is the *two distinct arrow styles*: solid gray for the request/response path, dashed clay for the realtime fan-out. The reader's eye is meant to trace the solid path first, then come back and see what dashed lines branch off from it.

```html
<div class="diagram">
  <svg viewBox="0 0 860 340" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5"
              markerWidth="7" markerHeight="7" orient="auto-start-reverse">
        <path d="M0,0 L10,5 L0,10 z" fill="#87867F"/>
      </marker>
      <marker id="arrowClay" viewBox="0 0 10 10" refX="9" refY="5"
              markerWidth="7" markerHeight="7" orient="auto-start-reverse">
        <path d="M0,0 L10,5 L0,10 z" fill="#D97757"/>
      </marker>
    </defs>

    <!-- boxes -->
    <g font-size="12" fill="#141413">
      <rect x="20"  y="20"  width="180" height="54" rx="10"
            fill="#FFFFFF" stroke="#D1CFC5" stroke-width="1.5"/>
      <text x="110" y="43" text-anchor="middle" font-weight="600">&lt;CommentComposer&gt;</text>
      <text x="110" y="60" text-anchor="middle" fill="#87867F" font-size="10.5">apps/web</text>

      <rect x="20"  y="150" width="180" height="54" rx="10"
            fill="#FFFFFF" stroke="#D1CFC5" stroke-width="1.5"/>
      <text x="110" y="173" text-anchor="middle" font-weight="600">React Query cache</text>
      <text x="110" y="190" text-anchor="middle" fill="#87867F" font-size="10.5">optimistic insert</text>

      <rect x="340" y="150" width="180" height="54" rx="10"
            fill="#FFFFFF" stroke="#D1CFC5" stroke-width="1.5"/>
      <text x="430" y="173" text-anchor="middle" font-weight="600">comments.create</text>
      <text x="430" y="190" text-anchor="middle" fill="#87867F" font-size="10.5">tRPC · packages/api</text>

      <rect x="340" y="266" width="180" height="54" rx="10" fill="#141413" stroke="#141413"/>
      <text x="430" y="289" text-anchor="middle" font-weight="600" fill="#FAF9F5">comments table</text>
      <text x="430" y="306" text-anchor="middle" fill="#C9B98A" font-size="10.5">postgres · packages/db</text>

      <rect x="660" y="150" width="180" height="54" rx="10"
            fill="#FFFFFF" stroke="#D1CFC5" stroke-width="1.5"/>
      <text x="750" y="173" text-anchor="middle" font-weight="600">realtime channel</text>
      <text x="750" y="190" text-anchor="middle" fill="#87867F" font-size="10.5">task:{id}:comments</text>

      <rect x="660" y="20"  width="180" height="54" rx="10"
            fill="#FFFFFF" stroke="#D1CFC5" stroke-width="1.5"/>
      <text x="750" y="43" text-anchor="middle" font-weight="600">Other viewers</text>
      <text x="750" y="60" text-anchor="middle" fill="#87867F" font-size="10.5">subscribed cards</text>

      <rect x="660" y="266" width="180" height="54" rx="10"
            fill="#FFFFFF" stroke="#D1CFC5" stroke-width="1.5"/>
      <text x="750" y="289" text-anchor="middle" font-weight="600">notify worker</text>
      <text x="750" y="306" text-anchor="middle" fill="#87867F" font-size="10.5">@mentions → queue</text>
    </g>

    <!-- arrows -->
    <g stroke="#87867F" stroke-width="1.5" fill="none">
      <path d="M110 74 L110 150" marker-end="url(#arrow)"/>
      <path d="M200 177 L340 177" marker-end="url(#arrow)"/>
      <path d="M430 204 L430 266" marker-end="url(#arrow)"/>
      <path d="M520 293 L660 293" marker-end="url(#arrow)"/>
    </g>
    <g stroke="#D97757" stroke-width="1.5" fill="none" stroke-dasharray="5 4">
      <path d="M520 177 L660 177" marker-end="url(#arrowClay)"/>
      <path d="M750 150 L750 74" marker-end="url(#arrowClay)"/>
      <path d="M660 162 C 540 120, 280 120, 205 162" marker-end="url(#arrowClay)"/>
    </g>

    <!-- edge labels -->
    <g font-size="10.5" fill="#87867F">
      <text x="118" y="118">submit (id=temp)</text>
      <text x="240" y="170">mutate</text>
      <text x="438" y="240">INSERT + read cursor</text>
      <text x="548" y="286">enqueue</text>
      <text x="548" y="172" fill="#D97757">broadcast row</text>
      <text x="758" y="118" fill="#D97757">live append</text>
      <text x="360" y="112" fill="#D97757">reconcile temp id → real id</text>
    </g>
  </svg>
  <p class="caption">Solid = request/response path. Dashed clay = realtime fan-out. The composer never waits on the dashed path.</p>
</div>
```

```css
.diagram {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 28px;
  overflow-x: auto;
}
.diagram svg { display: block; min-width: 760px; }
.diagram text { font-family: var(--mono); }
.caption { font-size: 13px; color: var(--gray-500); margin-top: 12px; }
```

A few details are doing more work than they look like they are.

**The 860×340 viewBox** is roughly 2.5:1 — the right shape for a left-to-right flow with vertical branches. A square viewBox forces too many turns; a very wide one wastes vertical space.

**Two arrowhead markers, defined once in `<defs>`.** `#arrow` uses gray (`#87867F`); `#arrowClay` uses clay (`#D97757`). Both share `M0,0 L10,5 L0,10 z` and `orient="auto-start-reverse"`, so a single marker rotates to match any path direction including curves. `refX="9"` anchors the marker at the tip so it lands exactly at the line's endpoint. Define these once at the top of every flow diagram; never inline the triangles per-arrow.

**Boxes use `rx="10"`** to match the 10-12px range used by surrounding cards. Consistent radii across SVG and HTML make the diagram and page feel like one drawing system.

**One inverted box: the postgres table.** Filled `#141413` with `#FAF9F5` text, with the secondary line in `#C9B98A` — the same warm tan as `.code .fn` in the code panel below. The single inversion picks out the durable persistence layer; the color match ties the diagram to the SQL section that follows.

**Solid arrows = synchronous; dashed clay = asynchronous.** Four gray arrows trace the request path; three dashed clay arrows trace the realtime fan-out, including a Bézier loop back to the originating client's cache so the temp id can be reconciled. The curve is the cleanest way to express "this loops back" without crossing other arrows.

**The Bézier `M660 162 C 540 120, 280 120, 205 162`.** Control points at y=120 lift the curve above the central row of boxes (which sit at y=150-204), so it arcs *over* the cache box. Symmetric control y-values produce a symmetric arc that reads as intentional rather than wobbly.

**Edge labels** live to the right of vertical arrows and above horizontal arrows, never on top. Clay labels accompany clay arrows; gray labels accompany gray arrows. Mono font keeps them feeling like code-flavored annotations.

**Caption convention.** One sentence in `--gray-500` explaining the legend and one piece of intent ("the composer never waits on the dashed path"). The intent clause is the load-bearing part — it tells the implementer what the diagram *requires* of their code, not just what it shows.

**Horizontal-scroll fallback.** `.diagram { overflow-x: auto }` with `svg { min-width: 760px }` means the diagram scrolls inside its panel on narrow screens rather than compressing. Don't try to make SVGs of this density reflow — text gets unreadable, arrows tangle. Scroll is honest.

## Mockups — the two-pane comparison sheet

Two mocks side by side: A is the component in context (a thread inside an open task card), B is the component's aggregated representation elsewhere (a sidebar digest of unread comments). The pair answers two distinct review questions in one section: "what does the thing itself look like?" and "where does it show up in the rest of the product?"

```html
<div class="mocks">
  <div class="mock">
    <div class="mock-label">A · Thread inside an open task card</div>
    <div class="mock-body">
      <div class="card-mock">
        <div class="cm-title">Ship onboarding empty-state rewrite</div>
        <div class="cm-meta">BIR-1142 · Assigned to Priya · Due Fri</div>
        <div class="cm-divider"></div>
        <div class="thread">
          <div class="comment">
            <div class="avatar">JM</div>
            <div class="bubble">
              <div class="author">Jonah M. <span class="time">2h ago</span></div>
              <div class="text">Should the illustration swap when…</div>
              <div class="reply-link">Reply</div>
            </div>
          </div>
          <div class="comment nested">
            <div class="avatar alt">PS</div>
            <div class="bubble">
              <div class="author">Priya S. <span class="time">40m ago</span></div>
              <div class="text">Good catch — I'll gate it on <code>projects.count &gt; 0</code>…</div>
            </div>
          </div>
          <div class="composer">
            <div class="field">Add a comment…</div>
            <div class="send">Post</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="mock">
    <div class="mock-label">B · Sidebar unread digest</div>
    <div class="mock-body">
      <div class="digest">
        <div class="row unread">
          <div class="mini-av">JM</div>
          <div class="txt"><strong>Jonah</strong> commented <span class="on">on BIR-1142</span> — "Should the illustration swap when…"</div>
        </div>
        <!-- additional rows -->
      </div>
    </div>
  </div>
</div>
```

```css
.mocks {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 28px;
}
@media (max-width: 900px) { .mocks { grid-template-columns: 1fr; } }
.mock {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  overflow: hidden;
}
.mock .mock-label {
  padding: 12px 18px;
  border-bottom: 1.5px solid var(--gray-300);
  font-family: var(--mono);
  font-size: 11.5px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  background: var(--gray-150);
}
.mock .mock-body { padding: 22px; }
```

The mock-label is a top strip — `gray-150` background, mono uppercase text, separated from the body by a 1.5px border. Calling it `A · [name]` and `B · [name]` (rather than `1`/`2`) preserves the numbered-section badges' authority; letters mean "alternative views of one thing" while numbers mean "sequential steps".

`overflow: hidden` on `.mock` is what makes the gray-150 label strip's corners clip to the parent's `border-radius: 12px`. Without it the strip would have square top corners.

### Mock A — the task card with its thread

```css
.card-mock {
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  padding: 16px;
  background: var(--ivory);
}
.card-mock .cm-title { font-weight: 600; font-size: 15px; color: var(--slate); margin-bottom: 4px; }
.card-mock .cm-meta { font-size: 12px; color: var(--gray-500); margin-bottom: 14px; }
.card-mock .cm-divider { border-top: 1px dashed var(--gray-300); margin: 14px 0; }
.thread { display: flex; flex-direction: column; gap: 12px; }
.comment { display: flex; gap: 10px; }
.comment .avatar {
  width: 26px; height: 26px; border-radius: 50%;
  background: var(--oat);
  flex-shrink: 0;
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 600; color: var(--slate);
}
.comment .avatar.alt { background: var(--olive); color: var(--white); }
.comment .bubble { flex: 1; }
.comment .author { font-size: 12px; font-weight: 600; color: var(--slate); }
.comment .author .time { font-weight: 400; color: var(--gray-500); margin-left: 6px; }
.comment .text { font-size: 13px; color: var(--gray-700); margin-top: 2px; }
.comment .reply-link { font-size: 11.5px; color: var(--clay); margin-top: 4px; cursor: default; }
.comment.nested { margin-left: 36px; }
.composer {
  display: flex; gap: 10px; align-items: center;
  margin-top: 6px;
}
.composer .field {
  flex: 1;
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  padding: 8px 12px;
  font-size: 13px;
  color: var(--gray-500);
  background: var(--white);
}
.composer .send {
  background: var(--clay);
  color: var(--white);
  border-radius: 8px;
  padding: 8px 14px;
  font-size: 13px;
  font-weight: 600;
}
```

The card mock is on `--ivory` (not `--white`) so it reads as nested inside the white `.mock` panel. The dashed divider separates the card's metadata header from the thread below it.

Avatars use initials, not images, with two color variants: `--oat` for the original author, `--olive` for the replier. The 36px left indent on `.comment.nested` is the entire visual proof that the design supports threading — one level only, matching the prose claim in the milestones section. Don't go past two avatar colors; the implementer is reviewing the structure, not the cast.

The composer is the only clay element — the Post button is the primary action of this surface, and there should be exactly one per mock. The `<code>` inline tag in Priya's reply (`projects.count > 0`) signals "this is a real engineering conversation" — use real-sounding copy in mocks, never lorem ipsum.

### Mock B — the sidebar digest

```css
.digest { display: flex; flex-direction: column; gap: 10px; }
.digest .row {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 10px 12px;
  background: var(--ivory);
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
}
.digest .row.unread { border-left: 3px solid var(--clay); }
.digest .mini-av {
  width: 22px; height: 22px; border-radius: 50%;
  background: var(--oat);
  flex-shrink: 0;
  font-size: 10px; font-weight: 600; color: var(--slate);
  display: flex; align-items: center; justify-content: center;
}
.digest .txt { font-size: 12.5px; color: var(--gray-700); line-height: 1.45; }
.digest .txt strong { color: var(--slate); }
.digest .txt .on { color: var(--gray-500); }
```

The digest row has a 3px clay left border when unread — the same accent-on-left treatment used on the open-questions cards below. Once a reader sees clay on the left, they learn "this needs attention".

Text uses three color weights: `--slate` for the actor's name, `--gray-700` for verb and content, `--gray-500` for the contextual aside (`on BIR-1142`). That tri-color hierarchy keeps a one-line digest readable without icons. Mini-avatars are 22px versus the thread's 26px — a quiet shrinkage signaling "compact representation of the same person". Don't introduce a third avatar size; the reader will start reading meaning into the variation.

## Key code — the dark-slate code panel

Two code blocks side by side: the SQL migration that creates the new tables, and the React Query hook that handles the optimistic mutation. These are the two things the implementer is most likely to get wrong, so they get the page's attention.

```html
<div class="code-grid">
  <div class="code-block">
    <div class="file-label">packages/db/migrations/0042_comments.sql</div>
    <div class="code"><pre><span class="kw">create table</span> <span class="fn">comments</span> (
  id          uuid <span class="kw">primary key default</span> gen_random_uuid(),
  task_id     uuid <span class="kw">not null references</span> tasks(id),
  parent_id   uuid <span class="kw">references</span> comments(id),   <span class="cm">-- one level only,</span>
                                                <span class="cm">-- enforced in API</span>
  author_id   uuid <span class="kw">not null references</span> users(id),
  body        text <span class="kw">not null</span>,
  created_at  timestamptz <span class="kw">not null default</span> now(),
  deleted_at  timestamptz                       <span class="cm">-- soft delete</span>
);
<!-- ... -->
</pre></div>
  </div>
  <div class="code-block">
    <div class="file-label">apps/web/hooks/useAddComment.ts</div>
    <div class="code"><pre><!-- TypeScript --></pre></div>
  </div>
</div>
```

```css
.code-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; }
@media (max-width: 980px) { .code-grid { grid-template-columns: 1fr; } }
.code-block { display: flex; flex-direction: column; gap: 10px; }
.code-block .file-label {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
}
.code {
  background: var(--slate);
  border-radius: 12px;
  padding: 18px 20px;
  overflow-x: auto;
  flex: 1;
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
```

The code panel is the only dark surface in the entire document — a deliberate choice to draw the eye where the implementer needs to slow down. The four-token highlighter (`kw` clay, `str` olive, `cm` gray-500, `fn` warm-tan `#C9B98A`) is the minimum that still feels like real code without a full Prism setup. A tiny palette reads as intentional; a 10-token palette reads as a missing theme.

Base text is `#E8E6DE` — slightly warmer than pure white. On slate this reads as "ink on a chalkboard", soft enough for a paragraph without fatigue.

`.code-block` is a flex column with `flex: 1` on `.code`, which keeps both code blocks the same height in their grid row even if one has more lines. `.file-label` lives *outside* the dark surface as a gray-500 mono caption — the address sits above, the content sits inside.

The grid breakpoint is `980px` (not `900px` like the rest of the page) because code is dense and wants more horizontal room before stacking. `white-space: pre` plus `overflow-x: auto` preserves exact indentation; wrapped code in a plan is dangerous — the implementer might paste it and find broken indentation or wrapped string literals.

## Risk table — three tiers, clay severity for the top tier

```html
<div class="risks">
  <div class="row">
    <div class="cell head">Risk</div>
    <div class="cell head">Sev</div>
    <div class="cell head">Mitigation</div>
  </div>
  <div class="row">
    <div class="cell">Realtime duplicate: socket append races with the HTTP response...</div>
    <div class="cell"><span class="sev high">HIGH</span></div>
    <div class="cell">Dedupe on server-assigned <code>id</code> in the cache updater...</div>
  </div>
  <!-- two more rows -->
</div>
```

```css
.risks {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  overflow: hidden;
  background: var(--white);
}
.risks .row {
  display: grid;
  grid-template-columns: 1.6fr 90px 1.6fr;
  gap: 0;
}
@media (max-width: 780px) { .risks .row { grid-template-columns: 1fr; } }
.risks .row + .row { border-top: 1.5px solid var(--gray-300); }
.risks .cell { padding: 14px 18px; font-size: 13.5px; }
.risks .cell + .cell { border-left: 1.5px solid var(--gray-300); }
@media (max-width: 780px) { .risks .cell + .cell { border-left: none; border-top: 1px dashed var(--gray-300); } }
.risks .head { background: var(--gray-150); font-weight: 600; color: var(--slate); font-size: 12px; text-transform: uppercase; letter-spacing: 0.04em; }
.sev {
  display: inline-block;
  font-family: var(--mono);
  font-size: 11px;
  padding: 2px 8px;
  border-radius: 6px;
  font-weight: 600;
}
.sev.high { background: #F3D9CC; color: #8A3B1E; }
.sev.med  { background: var(--oat); color: var(--slate); }
.sev.low  { background: #E4E9DC; color: #4B5C39; }
```

This is a CSS-grid table, not a `<table>` element. Grid gives finer control over column widths and breakpoint behavior — at 780px the row collapses to a single column and cell separators switch from `border-left` to `border-top` dashed cleanly. Native tables fight you on every one of those moves.

`grid-template-columns: 1.6fr 90px 1.6fr` gives risk and mitigation equal weight while severity stays narrow because it only holds a chip. `.row + .row` and `.cell + .cell` use sibling selectors to draw dividers, so the table grows or shrinks without rule edits.

The three severity colors are tinted-background pairs pulling from the three semantic accent colors:

- **High** — `#F3D9CC` background (pale clay) with `#8A3B1E` text (deep rust).
- **Med** — `--oat` background with `--slate` text.
- **Low** — `#E4E9DC` background (pale olive) with `#4B5C39` text (deep olive).

Each tint and its text are tuned to the same lightness ratio, so all three chips have equal visual weight — what changes is *hue*, not intensity. That parity is what lets the table feel calm even with three HIGH rows.

Copy convention: risk cells lead with a noun phrase + colon + failure mode ("Realtime duplicate: socket append races..."); mitigation cells start with a verb. That parallel grammar makes the table scannable — the eye locks onto the noun in one column and the verb in the other.

## Open questions — clay-bordered cards

```html
<div class="open-q">
  <div class="q">
    <div class="qt">Do we allow editing, or only delete-and-repost?</div>
    <div class="qd">Editing needs an <code>edited_at</code> column and an "edited" affordance...</div>
    <div class="owner">Decide with · design, before slice 2</div>
  </div>
  <!-- additional questions -->
</div>
```

```css
.open-q { display: flex; flex-direction: column; gap: 14px; max-width: 820px; }
.q {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-left: 4px solid var(--clay);
  border-radius: 10px;
  padding: 16px 20px;
}
.q .qt { font-weight: 600; font-size: 15px; color: var(--slate); margin-bottom: 4px; }
.q .qd { font-size: 13.5px; color: var(--gray-500); }
.q .owner {
  font-family: var(--mono);
  font-size: 11.5px;
  color: var(--gray-500);
  margin-top: 8px;
}
```

The 4px clay left border marks the section as *unresolved*, echoing the unread-digest-row treatment. Clay-on-the-left always means "needs attention" in this document, and by now the reader has learned that grammar.

Each question has three parts: `.qt` (the question itself, phrased as a real question, slate bold), `.qd` (context, options considered, and a leaning — "Leaning toward delete-only for v1"), and `.owner` (mono small text giving decision owner and deadline — "Decide with · design, before slice 2").

The owner line is the load-bearing part. An open question without an owner is a complaint; an open question with an owner and a deadline is a commitment to resolve. `max-width: 820px` matches the page header — these are prose blocks, not full-bleed content.

## Inline code style

Inline `<code>` is used liberally throughout — in milestone descriptions, mock copy, risks, open questions. The page never declares an explicit style; it falls back to the user agent's `<code>` rendering. That's fine: the mono font already exists nearby in tags, file labels, and the diagram, so inline code inherits the same general vibe without per-instance styling.

If your `<code>` tags read too quietly, add `code { font-family: var(--mono); font-size: 0.92em; padding: 1px 5px; background: var(--gray-150); border-radius: 4px; }`. The canonical example doesn't, because the surrounding mono context carries enough.

## Interactions / animations / JS

There are none. This page is static HTML and CSS — no JavaScript, no transitions, no hover effects beyond browser defaults. That's a deliberate stance: an implementation plan is a document, not a tool. The reader's interaction is *reading*. Adding hover-revealed details or collapse sections forces the reader to discover content; the plan should hand everything over up front.

The only affordance for interactivity is horizontal scrolling inside the diagram panel via `overflow-x: auto` when the SVG exceeds the viewport — that's accessibility for narrow screens, not enhancement. If you find yourself wanting to add a "show more" toggle or a tab-switcher, take the impulse as a signal that the section is too long. Cut, or split into two sections.

## Common variations

- **Short plan** (single afternoon's work). Drop the diagram and key-code sections; keep summary + milestones + risks. The numbered-section convention scales down cleanly.
- **Architecture-heavy plan**. Replace the two-mock comparison with two diagrams (before/after architecture). Reuse the `.mock` shell so the section reads consistently.
- **Multi-team plan**. Add a fifth summary cell for owning teams, or an "Ownership" column in the milestone tags. Don't bloat the strip past five cells; split into two strips with a heading between them if you need more dimensions.
- **Phases instead of weeks**. Replace `Week 1 · Mon–Tue` with `Phase 1` or `Sprint 12` in `.when`. The mono treatment keeps it feeling like a timestamp regardless of unit. Don't mix units in one timeline — pick one rhythm.
- **No realtime path**. Drop the dashed clay arrows and the legend's matching clause. The two-color arrow language generalizes: solid for synchronous, dashed for any out-of-band path (job, webhook, cron, queue). Keep the discipline even when the specific meaning changes.

## What this pattern is *not* for

- **Comparing technical approaches before picking one** — use Pattern 1 (Code Approaches Comparison). The plan assumes the direction is already chosen; if there's a real fork in the road, the three-column comparison sheet comes first.
- **Status updates on an in-flight project** — use Pattern 16 (Weekly Status Report). Plans are pre-execution; status reports are during-and-after. If you're updating done-dots more than once, you've outgrown this format.
- **Post-mortems or incident reviews** — use Pattern 17 (Incident Timeline / Post-Mortem). The timeline shape looks similar but the grammar is different: incidents are time-stamped events through detection-mitigation, not future milestones with owners and deadlines.
- **Design exploration before a direction is chosen** — use Pattern 2 (Visual Design Directions). The mockup pane here confirms an agreed design, it doesn't survey options.
