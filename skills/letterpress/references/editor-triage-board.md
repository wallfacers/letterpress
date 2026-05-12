# Pattern 18 deep-dive: Ticket triage board

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the four-column kanban with colored top-borders, the seeded data model with id/tag/estimate/owner, the HTML Drag and Drop wiring (dragstart / dragover / dragleave / drop), the live count + estimate-points footer, the click-a-tag-to-filter affordance with the dimming + reset-pill UI, the sticky toolbar that reports running totals, and the "Copy as markdown" export with clipboard fallback and 1200ms flash confirmation.

## The principle: a triage board is a decision tool, not a database

A triage board exists to help someone make a cut. Twenty-four tickets are open, four columns are available (Now / Next / Later / Cut), and the question is which ticket goes where. Everything on the page either serves that decision or fights it. The columns are colored at the top (clay for *Now*, olive for *Next*, gray-500 for *Later*, gray-200 for *Cut*) so severity reads at a glance. Each column carries a live estimate-points footer so the user can feel the cycle filling up as they drag. The sticky toolbar shows running counts across all four columns at once. And the export is markdown — because the next step after triage is pasting into a planning doc, not querying an API.

The source page seeds the board with a plausible best-guess sort already in place, framed in the subhead: "Twenty-four open Linear tickets, pre-sorted into a best guess. Drag them across Now / Next / Later / Cut until the cut feels right, then copy the result back into the planning doc as markdown." That framing — pre-sorted, drag to adjust, copy out — is the entire ergonomic stance. The user is not creating data, they are *moving* data, and the affordances reflect that.

## Page shell

The layout is a single centered column with a header block, a sticky toolbar strip, and a four-column board. No sidebar, no left rail — every pixel goes to the board.

```html
<body>
  <div class="wrap">
    <header>
      <div class="eyebrow">Birchline / editor / triage</div>
      <h1>Cycle 14 triage</h1>
      <p class="sub">[one-paragraph framing]</p>
      <div class="hintline">drag tickets between columns · click a tag to filter</div>
    </header>

    <div class="toolbar">
      <div class="summary" id="summary"></div>
      <div class="spacer"></div>
      <button class="filter-active" id="filterBadge"></button>
      <button class="ghost" id="resetBtn">Reset</button>
      <button class="primary" id="copyBtn">Copy as markdown</button>
    </div>

    <div class="board" id="board"></div>
  </div>
  <script>/* ... */</script>
</body>
```

```css
:root {
  --ivory: #FAF9F5;
  --slate: #141413;
  --clay: #D97757;
  --clay-d: #B85C3E;
  --oat: #E3DACC;
  --olive: #788C5D;
  --gray-50: #F0EEE6;
  --gray-200: #D1CFC5;
  --gray-500: #87867F;
  --gray-800: #3D3D3A;
  --white: #ffffff;
  --serif: ui-serif, Georgia, "Times New Roman", serif;
  --sans: system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
}
* { box-sizing: border-box; }
html, body {
  margin: 0;
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  font-size: 14px;
  line-height: 1.5;
}
.wrap {
  max-width: 1180px;
  margin: 0 auto;
  padding: 48px 32px 64px;
}
```

The wrap caps at 1180px — narrower than the 1240px exploration pages — because four columns at 1180px give each ~270px of usable width, just enough for a two-line ticket title with breathing room without requiring a head turn to scan across. The palette adds `--clay-d` (darker clay) and `--gray-800` to the standard system; both are needed for legible tag pills against pale backgrounds.

## Header — the framing block

The header carries three jobs: identify the artifact (`eyebrow`), name the cycle (`h1`), and explain the controls (`sub` + `hintline`). The hintline uses a clay ›-glyph prefix to read as an inline hint.

```css
header { margin-bottom: 22px; }
.eyebrow {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
}
h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 30px;
  letter-spacing: -0.01em;
  margin: 6px 0 4px;
}
.sub {
  color: var(--gray-500);
  max-width: 620px;
  margin: 0;
}
.hintline {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  margin-top: 10px;
}
.hintline::before {
  content: "›";
  color: var(--clay);
  margin-right: 6px;
}
```

The `.sub` paragraph caps at 620px so prose stays readable while the toolbar and board run the full 1180px width. The 11px-mono hintline deliberately disappears once you understand the controls — scaffolding for first contact, not chrome.

## Sticky toolbar — running totals and global actions

The toolbar sticks to the top so the running totals, Reset, and "Copy as markdown" are always one click away as the user scrolls. It also hosts the dynamic filter-active pill that appears only when a tag filter is engaged.

```css
.toolbar {
  position: sticky;
  top: 0;
  z-index: 5;
  background: var(--ivory);
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 0 12px;
  margin-bottom: 14px;
  border-bottom: 1.5px solid var(--gray-200);
}
.summary {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-800);
  letter-spacing: 0.01em;
}
.summary b { color: var(--slate); font-weight: 600; }
.summary .dot { color: var(--gray-200); margin: 0 4px; }
.spacer { flex: 1; }
```

The `.spacer` pushes the buttons to the right edge while the summary stays anchored left. The `background: var(--ivory)` is essential — without it, the sticky toolbar would let column heads bleed through as the user scrolls. `z-index: 5` sits above the column heads (`z-index: 1`) and below any future modal layer.

### The filter-active pill

Hidden by default, revealed when a tag filter is applied. The pill is itself the dismiss control — clicking it clears the filter — and uses muted-clay to signal "filtered state active".

```css
.filter-active {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--clay-d);
  background: #F5E6DE;
  border: 1.5px solid #E8C9BA;
  border-radius: 999px;
  padding: 4px 10px;
  cursor: pointer;
  display: none;
}
.filter-active.on { display: inline-block; }
.filter-active:hover { border-color: var(--clay); }
```

The pill is hidden with `display: none` and shown with the `.on` modifier — no opacity tricks. It either describes a real filter state or it does not exist.

### Primary and ghost buttons

The primary "Copy as markdown" button flips to olive on copy success, holds the confirmation for 1.2 seconds, then snaps back.

```css
button.primary {
  background: var(--slate);
  color: var(--ivory);
  border: 1.5px solid var(--slate);
  border-radius: 999px;
  font-family: var(--mono);
  font-size: 12px;
  padding: 9px 16px;
  cursor: pointer;
  letter-spacing: 0.01em;
}
button.primary:hover { background: var(--gray-800); }
button.primary.copied { background: var(--olive); border-color: var(--olive); }
button.ghost {
  background: transparent;
  color: var(--gray-800);
  border: 1.5px solid var(--gray-200);
  border-radius: 999px;
  font-family: var(--mono);
  font-size: 12px;
  padding: 9px 16px;
  cursor: pointer;
}
button.ghost:hover { border-color: var(--gray-500); }
```

Both buttons use the pill shape (`border-radius: 999px`) and mono at 12px — they read as utilities, not feature CTAs. The slate primary against the ivory toolbar is the strongest contrast on the page, which is correct: the export is the final, irreversible-feeling step.

## The board — four columns with colored top-borders

The board is a four-column equal-width CSS grid with a 16px gutter. Each column is a flex column with three regions stacked vertically: a sticky head with the column title and live count, a body that holds the tickets, and a footer that shows the column's estimate-points total.

```css
.board {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  align-items: start;
}
.col {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  min-height: 200px;
}
.col[data-col="now"]   { border-top: 3px solid var(--clay); }
.col[data-col="next"]  { border-top: 3px solid var(--olive); }
.col[data-col="later"] { border-top: 3px solid var(--gray-500); }
.col[data-col="cut"]   { border-top: 3px solid var(--gray-200); }
.col.dragover {
  outline: 2px dashed var(--clay);
  outline-offset: -6px;
  background: #FBF6F2;
}
```

The 3px top border colored by column is the only place severity color appears on the chrome itself — clay for *Now* (urgent), olive for *Next* (chosen, healthy), gray-500 for *Later* (deferred but real), gray-200 for *Cut* (nearly the background color). The asymmetry — clay on the left edge, gray-on-gray on the right — gives the four-column row a temperature gradient the eye reads as "hot → cool → cold". `align-items: start` lets each column grow vertically to fit its own contents rather than matching the tallest. The `.dragover` state overlays a 2px dashed clay outline pulled 6px inward (`outline-offset: -6px`) plus a faint warm fill. The negative offset puts the dash *inside* the column's existing border without competing with it; outline (rather than border) means the dash does not push layout.

### Column head — sticky title with a live count

```css
.col-head {
  position: sticky;
  top: 0;
  z-index: 1;
  background: var(--white);
  display: flex;
  align-items: baseline;
  gap: 8px;
  padding: 14px 14px 10px;
  border-bottom: 1.5px solid var(--gray-50);
}
.col-head h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 17px;
  margin: 0;
  letter-spacing: -0.01em;
}
.col-head .count {
  margin-left: auto;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  background: var(--gray-50);
  border: 1.5px solid var(--gray-200);
  border-radius: 999px;
  padding: 1px 8px;
  min-width: 26px;
  text-align: center;
}
```

The count pill's `min-width: 26px` keeps it the same width whether it shows "3" or "12" — single- and double-digit counts don't make the layout twitch as tickets move between columns. The column head is itself sticky so within a tall column the title and count remain visible as you scroll the column body. Combined with the page-level sticky toolbar, this gives two stacked sticky layers; the toolbar's `z-index: 5` ensures it wins over the column heads' `z-index: 1` at the top of the viewport.

### Column body and footer

```css
.col-body {
  padding: 10px 10px 6px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
  min-height: 60px;
}
.col-foot {
  border-top: 1.5px solid var(--gray-50);
  padding: 8px 14px 12px;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  display: flex;
  justify-content: space-between;
}
.col-foot b { color: var(--gray-800); font-weight: 600; }
```

`min-height: 60px` on the body matters: an empty column still presents a comfortable drop target. Without it, drag-to-cut would feel like dropping into a sliver. The footer renders "estimate <b>N pts</b>" — the one piece of information you need mid-drag ("am I overcommitting *Now*?"). Its top border uses `gray-50` (lighter than the column's gray-200 outer border) so it reads as a subdivision rather than a separator.

## The ticket card

A ticket is a small card with three rows: a top row of metadata (id, tag, estimate), the title, and a bottom row with the owner avatar. The whole card is `draggable`.

```css
.ticket {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 8px;
  padding: 10px 11px 9px;
  cursor: grab;
  user-select: none;
  transition: border-color 120ms ease, box-shadow 120ms ease, opacity 120ms ease;
}
.ticket:hover { border-color: var(--gray-500); box-shadow: 0 1px 3px rgba(20,20,19,0.06); }
.ticket:active { cursor: grabbing; }
.ticket.dragging { opacity: .4; }
.ticket.dim { opacity: .25; }
```

`cursor: grab` (and `grabbing` on `:active`) is the single most important affordance — it tells the user "this thing moves" before they try. `user-select: none` keeps text selection from triggering during a drag attempt; without it, the browser's native text-selection drag fights the HTML5 drag-and-drop. The 120ms easing on `border-color`, `box-shadow`, and `opacity` is fast enough to feel responsive but slow enough that the hover transition is visible. Two opacity states share the same property: `.dragging` at 0.4 (the dragged card stays legible at its origin position so the user can see where it came from) and `.dim` at 0.25 (deeper, because the user is intentionally narrowing focus when filtering).

### Top row — id, tag, estimate

```css
.ticket-top {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 5px;
}
.tid {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  letter-spacing: 0.01em;
}
.tag {
  font-family: var(--mono);
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-radius: 999px;
  padding: 1px 7px 2px;
  border: 1px solid transparent;
  cursor: pointer;
}
.tag:hover { filter: brightness(0.96); }
.tag-bug   { background: #F5E2D8; color: var(--clay-d); border-color: #E8C9BA; }
.tag-feat  { background: #E8EDE0; color: #5C6F44; border-color: #CFDAC0; }
.tag-chore { background: var(--gray-50); color: var(--gray-800); border-color: var(--gray-200); }
.tag-debt  { background: var(--gray-50); color: var(--gray-800); border-color: var(--gray-200); }
.est {
  margin-left: auto;
  font-family: var(--mono);
  font-size: 10px;
  color: var(--gray-500);
  border: 1.5px solid var(--gray-200);
  border-radius: 4px;
  width: 18px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

The tag pills are real buttons (`<button type="button">`) because clicking one filters the board. Each uses a triplet — light background, darker text in the same hue family, slightly darker border — so the pill reads as ink on tinted paper rather than a flat chip. Bugs land in muted clay/rust, features in muted olive; chore and debt share neutral gray because they are background population in a triage context — you scan for bugs and features first. The `.est` square is a tiny 18×18px box rendering S / M / L. A square (not a pill) is correct here: the estimate is a categorical value, not a label, and squares read as data cells while pills read as taxonomy.

### Title and owner

```css
.ttitle {
  font-size: 13px;
  line-height: 1.35;
  color: var(--slate);
  margin-bottom: 7px;
}
.ticket-bot {
  display: flex;
  align-items: center;
  gap: 6px;
}
.owner {
  font-family: var(--mono);
  font-size: 10px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--oat);
  color: var(--gray-800);
  display: flex;
  align-items: center;
  justify-content: center;
  letter-spacing: 0.02em;
}
.owner.o2 { background: #DCE4D2; }
.owner.o3 { background: #ECD9CE; }
.owner.o4 { background: var(--gray-50); }
```

The title sits at 13px with 1.35 line-height — dense but readable on two lines, which most ticket titles take. The owner avatar is a 20px monogram disk in one of four warm pastels (oat, muted-olive, muted-clay, gray-50) keyed off the `OWNER_CLASS` map. Initials in a colored circle are enough for "who owns this".

```css
@media (max-width: 920px) {
  .board { grid-template-columns: repeat(2, 1fr); }
}
```

Below 920px the board collapses to a 2×2 grid. No further breakpoint — below 2×2 the kanban metaphor stops working as a single-screen overview and the right answer is a different artifact entirely.

## The data model

The board's state lives in three arrays plus two scalars. Keep them at module scope so every handler can mutate them.

```javascript
var COLUMNS = [
  { key: 'now',   label: 'Now',   rationale: 'Blocking the v2.4 release or actively losing user data.' },
  { key: 'next',  label: 'Next',  rationale: 'High-leverage and well-scoped — start the moment Now clears.' },
  { key: 'later', label: 'Later', rationale: 'Real, but can ride to a future cycle without anyone noticing.' },
  { key: 'cut',   label: 'Cut',   rationale: 'Not this quarter — close, dedupe, or push back to the requester.' }
];

var EST_PTS = { S: 1, M: 2, L: 3 };

var INITIAL = [
  { id: 'BIR-241', title: 'Fix sync conflict toast firing twice on reconnect', tag: 'bug',   est: 'M', owner: 'AK', col: 'now' },
  // ... 23 more
];

var OWNER_CLASS = { AK: 'o1', JM: 'o2', RS: 'o3', TN: 'o4', EL: 'o1' };

var tickets = [];          // live state
var activeFilter = null;   // tag string or null
var dragId = null;
```

Each column has a `rationale` string that appears only in the markdown export — written for the *reader* of the planning doc who was not present for the triage. "Blocking the v2.4 release or actively losing user data" is a definition-of-Now that survives outside the meeting. The `EST_PTS` map turns the categorical S/M/L into 1/2/3 for the live points totals.

The seed data is the heart of plausibility: 24 tickets, 5 in *Now*, 7 in *Next*, 8 in *Later*, 4 in *Cut*, a realistic mix of bugs / features / chores / debt, and consistent BIR-NNN ids. When seeding a triage artifact, ~5-8 per column across 4 columns is the sweet spot — enough to feel like real work, few enough that the user can move all of them without fatigue.

## Building the DOM

The build is direct DOM construction — no template engine, no string concatenation for cards. Columns are built once at init; ticket cards are re-rendered from scratch on every state change.

```javascript
var board = document.getElementById('board');
var colBodies = {};
var colCounts = {};
var colFoots = {};

COLUMNS.forEach(function (c) {
  var col = document.createElement('section');
  col.className = 'col';
  col.dataset.col = c.key;

  var head = document.createElement('div');
  head.className = 'col-head';
  var h2 = document.createElement('h2');
  h2.textContent = c.label;
  var count = document.createElement('span');
  count.className = 'count';
  head.appendChild(h2);
  head.appendChild(count);

  var body = document.createElement('div');
  body.className = 'col-body';

  var foot = document.createElement('div');
  foot.className = 'col-foot';

  col.appendChild(head);
  col.appendChild(body);
  col.appendChild(foot);
  board.appendChild(col);

  colBodies[c.key] = body;
  colCounts[c.key] = count;
  colFoots[c.key] = foot;

  // drop targets — attached once, persist across re-renders
  col.addEventListener('dragover', function (e) {
    e.preventDefault();
    e.dataTransfer.dropEffect = 'move';
    col.classList.add('dragover');
  });
  col.addEventListener('dragleave', function (e) {
    if (!col.contains(e.relatedTarget)) col.classList.remove('dragover');
  });
  col.addEventListener('drop', function (e) {
    e.preventDefault();
    col.classList.remove('dragover');
    if (!dragId) return;
    var t = tickets.find(function (x) { return x.id === dragId; });
    if (t && t.col !== c.key) { t.col = c.key; render(); }
  });
});
```

Column shells (and their drop handlers) are built once at boot; re-rendering only rebuilds the *cards* inside each column body. The lookup maps store direct references so `render()` never has to query the DOM. The drop handler is the only place where state actually changes during a drag — `dragover` and `dragleave` only toggle the visual class. A drag that ends outside any column simply does nothing.

The `dragleave` guard `if (!col.contains(e.relatedTarget))` is the subtle part. Without it, moving the pointer over a child element of the column (a ticket inside the column) would fire `dragleave` on the column itself and strip the `.dragover` class even though the pointer is still inside. The check confirms the pointer is genuinely leaving the column's subtree before stripping the highlight.

## Rendering a ticket card

```javascript
function makeCard(t) {
  var card = document.createElement('article');
  card.className = 'ticket';
  card.draggable = true;
  card.dataset.id = t.id;
  if (activeFilter && t.tag !== activeFilter) card.classList.add('dim');

  var top = document.createElement('div');
  top.className = 'ticket-top';
  var tid = document.createElement('span');
  tid.className = 'tid';
  tid.textContent = t.id;
  var tag = document.createElement('button');
  tag.type = 'button';
  tag.className = 'tag tag-' + t.tag;
  tag.textContent = t.tag;
  tag.addEventListener('click', function (e) {
    e.stopPropagation();
    activeFilter = (activeFilter === t.tag) ? null : t.tag;
    render();
  });
  var est = document.createElement('span');
  est.className = 'est';
  est.textContent = t.est;
  top.appendChild(tid);
  top.appendChild(tag);
  top.appendChild(est);

  var title = document.createElement('div');
  title.className = 'ttitle';
  title.textContent = t.title;

  var bot = document.createElement('div');
  bot.className = 'ticket-bot';
  var owner = document.createElement('span');
  owner.className = 'owner ' + (OWNER_CLASS[t.owner] || 'o1');
  owner.textContent = t.owner;
  bot.appendChild(owner);

  card.appendChild(top);
  card.appendChild(title);
  card.appendChild(bot);

  card.addEventListener('dragstart', function (e) {
    dragId = t.id;
    card.classList.add('dragging');
    e.dataTransfer.effectAllowed = 'move';
    e.dataTransfer.setData('text/plain', t.id);
  });
  card.addEventListener('dragend', function () {
    dragId = null;
    card.classList.remove('dragging');
    document.querySelectorAll('.col.dragover').forEach(function (el) {
      el.classList.remove('dragover');
    });
  });

  return card;
}
```

A few load-bearing details. The tag is a real `<button>`, not a `<span>` — so it gets keyboard focus, an `:active` state, and accessible click semantics for free. `e.stopPropagation()` inside its handler prevents the tag click from accidentally initiating a drag on the parent card. The tag click toggles the filter (`activeFilter === t.tag ? null : t.tag`) — one control, two states. `e.dataTransfer.effectAllowed = 'move'` plus `dropEffect = 'move'` on the column handler makes the OS cursor render the "move" glyph rather than the default "copy" glyph during the drag. The `setData('text/plain', t.id)` is required by Firefox to begin a drag at all, even though we read the dragged id from the module-scope `dragId` variable. The `dragend` handler is the safety net — it fires whether the drop succeeded or the user released over no target, strips the `.dragging` class, clears `dragId`, and sweeps any orphan `.dragover` highlights off the columns. Without that sweep, a fast drag-and-release outside any column could leave a column visually highlighted.

## The render loop — counts, points, summary, filter pill

`render()` is called on every state change. It rebuilds all four column bodies, recomputes counts and points, repaints the top summary, and updates the filter pill.

```javascript
function render() {
  COLUMNS.forEach(function (c) { colBodies[c.key].innerHTML = ''; });
  var counts = {};
  var pts = {};
  COLUMNS.forEach(function (c) { counts[c.key] = 0; pts[c.key] = 0; });

  tickets.forEach(function (t) {
    colBodies[t.col].appendChild(makeCard(t));
    counts[t.col] += 1;
    pts[t.col] += EST_PTS[t.est] || 0;
  });

  COLUMNS.forEach(function (c) {
    colCounts[c.key].textContent = counts[c.key];
    colFoots[c.key].innerHTML = 'estimate <b>' + pts[c.key] + ' pt' + (pts[c.key] === 1 ? '' : 's') + '</b>';
  });

  var summary = document.getElementById('summary');
  summary.innerHTML = COLUMNS.map(function (c) {
    return '<b>' + counts[c.key] + '</b>&nbsp;' + c.key;
  }).join('<span class="dot">·</span>');

  var badge = document.getElementById('filterBadge');
  if (activeFilter) {
    badge.textContent = 'filter: ' + activeFilter + ' ×';
    badge.classList.add('on');
  } else {
    badge.classList.remove('on');
  }
}

document.getElementById('filterBadge').addEventListener('click', function () {
  activeFilter = null;
  render();
});
```

A full re-render after every mutation is the right call here. Twenty-four cards rebuild in under a millisecond, and the alternative — surgical DOM patching — would mean tracking every count, every points total, every dim state across the page. The state is small; the renderer is dumb; the code is short. The pt/pts pluralization (`pts[c.key] === 1 ? '' : 's'`) is the kind of detail that sells the artifact as careful work. The summary string `<b>5</b> now · <b>7</b> next · ...` reads as English even though it is structurally a count-keyed table.

## Tag-filter mode

Clicking a tag pill on any ticket sets `activeFilter` to that tag and re-renders. In the render path, any card whose tag does not match gets the `.dim` class (opacity 0.25). The filter pill in the toolbar appears with the active tag name and an × glyph; clicking the pill — or clicking the same tag again — clears the filter.

The filter does *not* hide non-matching tickets, it only dims them. During triage you still need to see surrounding context — "the bug I just clicked is in *Later*, but is there a *Now* of the same area?" — and hidden cards would lie about the column counts. Dimming preserves the spatial map while spotlighting the matching set.

## The markdown export

The export rebuilds the board state as a markdown document and writes it to the clipboard. The slate primary button flips to olive for 1200ms with a "Copied ✓" label.

```javascript
function buildMarkdown() {
  var lines = [];
  lines.push('# Birchline — Cycle 14 triage');
  lines.push('');
  COLUMNS.forEach(function (c) {
    var rows = tickets.filter(function (t) { return t.col === c.key; });
    var pts = rows.reduce(function (s, t) { return s + (EST_PTS[t.est] || 0); }, 0);
    lines.push('## ' + c.label + ' (' + rows.length + ' · ' + pts + ' pts)');
    lines.push('');
    lines.push('_' + c.rationale + '_');
    lines.push('');
    rows.forEach(function (t) {
      lines.push('- **' + t.id + '** ' + t.title + ' — ' + t.tag + ', ' + t.est + ', ' + t.owner);
    });
    lines.push('');
  });
  return lines.join('\n');
}

var copyBtn = document.getElementById('copyBtn');
var copyTimer = null;
copyBtn.addEventListener('click', function () {
  var md = buildMarkdown();
  function flash() {
    copyBtn.textContent = 'Copied ✓';
    copyBtn.classList.add('copied');
    clearTimeout(copyTimer);
    copyTimer = setTimeout(function () {
      copyBtn.textContent = 'Copy as markdown';
      copyBtn.classList.remove('copied');
    }, 1200);
  }
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(md).then(flash, flash);
  } else {
    var ta = document.createElement('textarea');
    ta.value = md;
    document.body.appendChild(ta);
    ta.select();
    try { document.execCommand('copy'); } catch (e) {}
    document.body.removeChild(ta);
    flash();
  }
});
```

The shape of the markdown matters. Each column becomes an `##` heading with the count and points in parentheses; the rationale follows on its own line in italics (`_..._`); then a bulleted list. The per-ticket bullet — `- **ID** title — tag, est, owner` — is intentionally minimal so the planning-doc reader sees the title first, with metadata as a trailing footnote after the em-dash. This format survives paste into Notion, GitHub issues, and Linear comments without reformatting. Two clipboard paths handle modern and legacy browsers. The Clipboard API path is the happy path — `navigator.clipboard.writeText` returns a promise, and `flash` is used as both `.then` and `.catch` because the visual confirmation should fire either way. The legacy fallback creates an off-DOM textarea, selects its contents, calls `document.execCommand('copy')`, and removes it; `try/catch` swallows the boolean failure case. The 1200ms hold is calibrated: long enough that the user reads "Copied ✓" without staring, short enough that the button is back to its default state by the time they move their hand off the trackpad. `clearTimeout(copyTimer)` before scheduling the new timer prevents rapid-fire clicks from stacking timers.

## Reset and init

```javascript
document.getElementById('resetBtn').addEventListener('click', function () {
  tickets = INITIAL.map(function (t) { return Object.assign({}, t); });
  activeFilter = null;
  render();
});

// ---------- init ----------
tickets = INITIAL.map(function (t) { return Object.assign({}, t); });
render();
```

`Reset` and `init` share a line: shallow-clone every ticket from `INITIAL` into `tickets`. The clone is critical — without `Object.assign({}, t)`, dragging would mutate `t.col` on the seed object itself, and Reset would have nothing to revert to. Reset also clears the active filter, because the mental model is "Reset returns the board to boot state in every way".

## Drag, drop, and the choreography of feedback

The full motion language across one drag-and-drop: `mousedown` flips the cursor to `grabbing` via CSS `:active`; `dragstart` drops the card's opacity to 0.4 and sets `dragId`; `dragover` paints the column with the dashed clay outline (and `e.preventDefault()` is required here, or the drop event never fires); `dragleave` strips it (guarded by the `contains(relatedTarget)` check); `drop` mutates state and triggers a full re-render so the card "teleports" to its new home; `dragend` cleans up any stray classes.

The 120ms easing on `opacity` and `border-color` makes each transition *visible*: the card fades as you start dragging, the column lights up as you cross into it. Without those transitions the feedback would feel staccato. There is no animated reposition on drop — the card simply appears in its new column, which is fine for triage because the user knows where they dropped. Animating the transit would be unnecessary work for an interaction that already feels direct.

## Common variations

- **Different column sets** — *Now / Next / Later / Cut* is one canonical taxonomy; *Mit / Workaround / Won't Fix* for an incident review, *P0 / P1 / P2 / P3* for prioritization, *Today / This Week / This Month / Someday* for personal task triage. Recolor the top borders to match: hot to cold left-to-right, with the discard pile rendered in near-background gray.
- **Extra ticket metadata** — add a `due` field rendered as a small date pill in the bottom row, or an `area` field as a second tag pill. Keep the card under three text rows; once it overflows, the kanban metaphor stops working at four columns wide.
- **Multi-select drag** — for boards with 50+ tickets, add Cmd/Ctrl-click to multi-select and drag the whole selection together. Requires switching from the single `dragId` scalar to a `dragIds: []` array and adjusting the drop handler to iterate.
- **Persisted state** — for a real internal tool, replace the `INITIAL` constant with a `localStorage.getItem('triage-state')` load on init and a `localStorage.setItem(...)` call inside the drop and reset handlers. The export remains markdown for paste; persistence is for resuming a half-finished sort.
- **Different export formats** — swap `buildMarkdown` for `buildJSON`, `buildCSV`, or a Linear-API-shaped `buildLinearMutations`. The pattern of "rebuild the document from state, copy to clipboard, flash the button" generalizes cleanly.

## What this pattern is *not* for

- **General task management** — this is a one-shot triage tool, not a task tracker. There is no "create a ticket", no "edit a title", no "assign a new owner". For active task management, point to Pattern 19 (Feature Flag Editor) for toggle-driven config or build a real editor with form inputs per field.
- **Long sortable lists in a single column** — if all 24 items belong in a single ordered list and the user needs to drag them up and down within that list, use a sortable-list pattern with vertical-only drag. The four-column kanban is overkill and the inter-column drag plumbing is wasted.
- **Comparing alternatives** — if the columns represent *options* the user is evaluating rather than *buckets* they are sorting into, use Pattern 1 (Code Approaches Comparison) or Pattern 2 (Visual Design Directions). The triage board assumes every item lands in exactly one column; comparison patterns assume each option is rendered in full alongside the others.
