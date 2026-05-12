# Pattern 10 deep-dive: Clickable flow

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the two-column "bench" layout that pairs a live interaction with a co-located commentary panel, the native HTML5 drag-and-drop wiring with midpoint hit-testing, the clay drop-indicator line with its leading dot, the dragging-state rotate/opacity treatment, the 2×3 CSS-grid grip dots, the bullet-as-clay-square annotation list, and the oat "open questions" panel that turns a prototype into a conversation. Use it whenever the goal is "build something the user can actually grab" rather than "render the steps as static screenshots".

## The principle: throwaway HTML so we can *feel* it

Static comps are good for arguing about color and layout. They are useless for arguing about whether a gesture feels right. Drag-to-reorder, swipe-to-dismiss, hover-to-reveal — the only way to tell whether the interaction is correct is to *do* it. Markdown screenshots reduce that to imagination; a clickable HTML prototype lets the reviewer move a row, drop it, watch the indicator land, and form an opinion in two seconds.

The canonical example is a sidebar reorder: a six-item nav list, drag the rows by their grip dots, the drop indicator snaps to the nearest gap, the dragged ghost stays in place at 35% opacity with a 2° tilt. The body copy says the quiet part out loud — "Throwaway HTML so we can *feel* the reorder before porting it to React. Native `dragstart / dragover / drop`, ~40 lines of JS, no libraries." That framing is doing work: it tells the reviewer this isn't a deliverable, it's a probe, and pushing back is cheap. Every design decision is annotated to the right so the reviewer has *language* to push back with ("the snap-to-midpoint feels wrong"), and three open questions at the bottom name the things that weren't decided. The prototype isn't an end-state — it's the start of a conversation, and the page is laid out to make that conversation easy.

## Page shell

A short header, then a two-column "bench" with the live interaction on the left and the commentary on the right. The bench is the load-bearing layout decision: it puts the thing-you-can-touch and the explanation-of-what-you're-touching side by side, so the reviewer's eye moves naturally between feeling and reading.

```html
<body>
<div class="wrap">

  <header>
    <div class="eyebrow">Birchline / prototype / interaction</div>
    <h1>Sidebar drag-to-reorder</h1>
    <p class="sub">
      Throwaway HTML so we can <em>feel</em> the reorder before porting it to
      React. Native <code class="inline">dragstart / dragover / drop</code>,
      ~40 lines of JS, no libraries. Grab a row by the dots and move it.
    </p>
  </header>

  <div class="bench">
    <div>
      <nav class="sidebar"> ... live, draggable list ... </nav>
      <p class="footnote">Order persists in the DOM only — refresh to reset.</p>
    </div>
    <div>
      <section class="notes"> ... "What you're feeling" ... </section>
      <section class="questions"> ... "Open questions" ... </section>
    </div>
  </div>

</div>
</body>
```

```css
.wrap {
  max-width: 1040px;
  margin: 0 auto;
  padding: 48px 32px 64px;
}
header { margin-bottom: 28px; }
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
  max-width: 600px;
}
code.inline {
  font-family: var(--mono);
  font-size: 12px;
  background: var(--gray-50);
  border: 1.5px solid var(--gray-200);
  padding: 1px 5px;
  border-radius: 4px;
}
```

The page is narrower than usual (1040px max, vs. the 1240px in the design-directions pattern) because a prototype doesn't need breathing room — it needs focus. The header is also tighter (h1 at 30px, not 38px) so the eye lands on the prototype, not the title.

`.sub` is capped at 600px so the framing reads as one comfortable line of prose. The `<em>feel</em>` is deliberate — italics in the lede telegraph the philosophy without a sidebar.

`code.inline` matters more than it looks: when the lede says "Native `dragstart / dragover / drop`", that's a load-bearing claim — it tells the reviewer the prototype is using browser primitives, not some heavy library that would behave differently in React. The mono pill makes that claim scannable.

## The bench — two-column "live + commentary" layout

```css
.bench {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: 28px;
  align-items: start;
}
```

This is the layout primitive worth memorizing for any interaction prototype. A fixed-width left column (just wide enough to hold the live UI) and a fluid right column for commentary. `align-items: start` so the two columns top-align — without it, the right column would vertically center against whichever side is taller, which makes the relationship between an annotation bullet and the thing it describes harder to track.

The 300px width is sized to the prototype (the sidebar mock inside is 260px wide, plus its own padding). For a different prototype — a modal, a card, a settings pane — you'd retune that first column to match. The 28px gap is the standard letterpress card-grid gap; keep it.

There's no media query in the source — this prototype is desktop-first because the interaction itself is desktop-first (HTML5 drag and drop doesn't work on touch). For interactions that *do* translate to mobile, add `@media (max-width: 760px) { .bench { grid-template-columns: 1fr; } }`.

## The sidebar mock

A white card with a mono caption ("VIEWS"), then a list of items. Each item is a flex row with a grip handle, a label, and a right-aligned count.

```css
.sidebar {
  width: 260px;
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  padding: 14px 10px;
}
.sidebar-title {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--gray-500);
  padding: 4px 10px 10px;
}
.list {
  position: relative;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

`position: relative` on `.list` is non-obvious but essential: the drop-indicator line is `position: absolute` and uses the list as its containing block. Without `relative` here, the indicator would position itself against the viewport.

```html
<nav class="sidebar">
  <div class="sidebar-title">Views</div>
  <ul class="list" id="list">
    <li class="item" draggable="true">
      <span class="grip"><i></i><i></i><i></i><i></i><i></i><i></i></span>
      <span class="label">Inbox</span>
      <span class="count">14</span>
    </li>
    <!-- five more items: Today/3, Upcoming/21, Projects/8, Archive, Trash -->
    <div class="indicator" id="indicator"></div>
  </ul>
</nav>
```

The `draggable="true"` attribute is what opts each row into the native drag-and-drop machinery. Without it, the row would not fire `dragstart`. Notice the `<div class="indicator">` lives *inside* `<ul>` as a non-`<li>` sibling — that's fine because the JS filters siblings by `.item` class when computing drop position. Keeping the indicator inside the list means it inherits the list's coordinate space automatically.

The empty `<span class="count"></span>` on Archive and Trash is intentional — those rows have no badge but the same flex structure as the others, so they line up identically. An empty span beats conditional logic when the structure is this small.

### The item row and its three states (rest / hover / dragging)

```css
.item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 10px;
  margin: 2px 0;
  border-radius: 8px;
  background: var(--white);
  cursor: grab;
  user-select: none;
  transition: background 120ms linear, transform 120ms ease-out, opacity 120ms linear;
}
.item:hover { background: var(--gray-50); }
.item:hover .grip i { background: var(--gray-800); }
.item.dragging {
  opacity: 0.35;
  transform: rotate(2deg);
  background: var(--gray-50);
  cursor: grabbing;
}
.item .label { font-size: 14px; color: var(--slate); }
.item .count {
  margin-left: auto;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
}
```

A few small but load-bearing choices:

- **`cursor: grab` at rest, `cursor: grabbing` while dragging.** The cursor is the cheapest, most legible signal that "this is draggable". Browsers render these as the open-hand and closed-fist hand glyphs.
- **`user-select: none`.** Without this, dragging would highlight text and steal the gesture from the drag-and-drop machinery. Always pair `draggable` with `user-select: none` on the same element.
- **`transition` on `background`, `transform`, and `opacity` at 120ms.** Short enough that hover feedback is instant; long enough that the row doesn't snap-flash when state changes. Linear for color/opacity (those are perceptually fine linear), `ease-out` for transform so the tilt settles rather than springs.
- **The dragging state combines three signals.** Opacity drop (0.35), 2° rotate, and a switch to oat-tinted background. Any one alone would be weaker. Together they read unmistakably as "this row is lifted from the page". The 2° is small — the principle is "tilted enough to be visible, small enough not to look broken".

### The grip — a pure-CSS 2×3 dot grid

```css
.grip {
  flex: none;
  width: 10px;
  height: 16px;
  display: grid;
  grid-template-columns: repeat(2, 3px);
  grid-template-rows: repeat(3, 3px);
  gap: 3px;
  align-content: center;
}
.grip i {
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: var(--gray-200);
  transition: background 120ms linear;
}
```

Six `<i>` elements inside a CSS grid. No SVG, no icon font, no PNG. The grid is 2 columns × 3 rows of 3px cells with 3px gaps; each `<i>` is a 3px circle (`border-radius: 50%`). At rest the dots are the same color as the row's border (`--gray-200`), almost invisible. On row hover, `.item:hover .grip i { background: var(--gray-800); }` darkens them to teach the user "this is the handle". The handle never leaves an inert state — it just gets clearer when the row is hot.

`flex: none` keeps the grip from being squeezed when the label is long. `align-content: center` centers the 3-row stack vertically inside the 16px-tall grip container.

This is the kind of detail that gets done badly in 95% of prototypes. The standard mistake is to drop in a hamburger icon at 16px, which reads as "menu" rather than "drag". The dot grid is the agreed icon-language for "drag handle" — six dots in a 2×3 pattern, or three pairs stacked vertically. Use it.

### The drop indicator — clay line with a leading dot

```css
.indicator {
  position: absolute;
  left: 6px;
  right: 6px;
  height: 2px;
  background: var(--clay);
  border-radius: 2px;
  pointer-events: none;
  display: none;
}
.indicator::before {
  content: "";
  position: absolute;
  left: -5px;
  top: -3px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--clay);
}
.indicator.on { display: block; }
```

This is the visual heart of the interaction — the line that tells you where the row will land if you let go. Several details to notice:

- **`pointer-events: none`** so the indicator doesn't eat the `dragover` events it sits on top of. Without this, you'd hover over the indicator instead of the row beneath it, and the JS that uses `clientY` to pick a drop target would misbehave at indicator boundaries.
- **`left: 6px; right: 6px`** instead of `width: 100%`, so the indicator insets from the list's inner padding and lines up visually with the row's rounded interior.
- **`height: 2px` + `border-radius: 2px`** so the line is a tiny capsule. A perfectly square 2px line would look like an artifact; a slightly rounded one looks intentional.
- **The leading dot (`::before`).** An 8×8 clay circle offset `-5px` left and `-3px` top, so it sits just past the line's left edge and centers vertically on the 2px line. This dot does a surprising amount of work — it gives the line a "head", which makes the indicator read as a "pointer that lands here" rather than a generic divider.
- **`display: none` until `.on`.** No opacity-fade-in; the indicator is binary, present or not. Snappy beats smooth here because the indicator's job is to be unambiguous.

The `--clay` color matters: clay is the artifact's accent, and using it for the indicator brands the interaction as part of the design language. Don't reach for a generic blue. The whole letterpress aesthetic depends on accent reservation — clay only appears for actions and active states.

## The annotation panel — "What you're feeling"

The right column is where the prototype turns into a conversation. The first card explains the design decisions baked into the prototype; the second card names the open questions.

```css
.notes {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  padding: 22px 24px;
}
.notes h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 18px;
  margin: 0 0 6px;
}
.notes .lede {
  color: var(--gray-500);
  font-size: 13px;
  margin: 0 0 16px;
}
.notes ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
.notes li {
  position: relative;
  padding: 10px 0 10px 22px;
  border-top: 1.5px solid var(--gray-50);
  font-size: 13px;
  color: var(--gray-800);
}
.notes li:first-child { border-top: none; }
.notes li::before {
  content: "";
  position: absolute;
  left: 4px;
  top: 16px;
  width: 7px;
  height: 7px;
  border-radius: 2px;
  background: var(--clay);
}
.notes li b { color: var(--slate); font-weight: 600; }
```

```html
<section class="notes">
  <h2>What you're feeling</h2>
  <p class="lede">Design decisions baked into this prototype, so you can push back on them.</p>
  <ul>
    <li>
      <b>Drop indicator snaps to the nearest gap</b>, not the raw cursor Y.
      It only moves when you cross a row's midpoint — feels more decisive,
      less jittery.
    </li>
    <li>
      <b>Dragged row stays in place at 35% opacity</b> with a 2&deg; tilt.
      Keeping the ghost in the list preserves your sense of where you
      started; the tilt reads as "lifted."
    </li>
    <li>
      <b>Grip dots are the affordance, but the whole row is draggable.</b>
      Dots darken on hover to teach the gesture without forcing a
      tiny hit target.
    </li>
    <li>
      <b>No auto-scroll, no drop animation.</b> Left out on purpose so the
      core feel is easy to judge — say the word and we add them next.
    </li>
  </ul>
</section>
```

Two craft decisions inside the annotation list:

**Square clay bullets, not round ones.** `border-radius: 2px` on a 7×7 box gives a soft square. Round bullets read as decorative; soft squares read as design-system tokens — they feel like a checkbox or a tag, which signals "this is a deliberate design decision being called out". The bullet is offset 4px from the left and aligned 16px from the top so it lands on the cap-height of the bold label, not the middle of the line.

**Light separators between bullets.** Each `<li>` has a `border-top: 1.5px solid var(--gray-50)` — the lightest possible border, almost invisible on the ivory page. It's just enough to keep adjacent decisions from running together visually, without imposing the heaviness of a divider. `:first-child { border-top: none; }` removes the top border on the first item so the list doesn't have a redundant rule under the lede.

The voice of each bullet is worth studying. Every item starts with a bold claim ("Drop indicator snaps to the nearest gap"), then a comma, then the *why* in plain prose ("feels more decisive, less jittery"). Not "we decided X because Y" — just X, comma, why. Compact, opinionated, easy to scan. That's the voice to imitate.

The lede ("Design decisions baked into this prototype, so you can push back on them") explicitly invites disagreement. This is the second time the page has signaled "this is provisional" — first in the header sub, now in the lede. Repeating that framing relaxes the reviewer.

## The open questions — oat panel with olive numerals

```css
.questions {
  margin-top: 28px;
  background: var(--oat);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  padding: 20px 24px;
}
.questions h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 17px;
  margin: 0 0 12px;
}
.questions ol {
  margin: 0;
  padding-left: 20px;
}
.questions li {
  font-size: 13px;
  color: var(--gray-800);
  padding: 4px 0;
}
.questions li::marker {
  font-family: var(--mono);
  color: var(--olive);
  font-weight: 600;
}
```

```html
<section class="questions">
  <h2>Open questions</h2>
  <ol>
    <li>Should <b>Trash</b> (and maybe <b>Archive</b>) be pinned to the bottom and excluded from reordering?</li>
    <li>Do we want rows to <b>slide</b> to their new slot on drop, or is the instant snap acceptable?</li>
    <li>Keyboard path: is <code class="inline">Alt + Arrow</code> to move the focused row enough for the first ship?</li>
  </ol>
</section>
```

Three details that lift this from a generic FAQ to a designed panel:

**Oat background, not white.** The white `.notes` card holds *settled* decisions; the oat `.questions` card holds *unsettled* ones. The color shift signals "different category of content" without needing a louder header or border treatment. Oat is warmer than gray-50, so it reads as a productive question rather than a warning — exactly the right valence for "here are things I'd like your input on".

**Olive `::marker` color.** `li::marker` styles the auto-generated `1.` `2.` `3.` numerals from the `<ol>`. Setting them mono + olive + 600 turns the numerals into typographic accents: they pop just enough to be navigable ("Question 2"), and olive (the positive/affirmative color in the letterpress palette) reads as "these are good things to discuss" rather than "these are blockers". The `::marker` pseudo is well-supported in modern browsers; it only accepts a small set of properties (font, color, content) but those are enough here.

**`padding-left: 20px` on the `<ol>`** to give the marker room to sit outside the text block, with the numerals visibly indented from the panel's left edge. Without it, the numerals would hug the panel border and lose the "list" reading.

**Bold inside questions, not in front of them.** Compare with the `.notes` bullets, where the bold leads every line. In the questions, the bold lands on *the noun being asked about* — "Trash", "slide". That mirrors how you'd ask the question in conversation; the emphasis falls on the variable, not the framing.

## The footnote

```css
.footnote {
  margin-top: 18px;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
}
```

```html
<p class="footnote">Order persists in the DOM only — refresh to reset.</p>
```

A single line of mono caption under the sidebar tells the reviewer the state model: nothing is saved, the order resets on reload. Small, but it preempts the "did this break?" reaction when the reviewer revisits the page later and finds their reorder gone. For a higher-fidelity prototype you might persist to `localStorage`; for this one, transient DOM-only state is the right answer because the prototype's job is gesture exploration, not state management.

## The JS — native HTML5 drag and drop, ~40 lines

The whole interaction is browser primitives. No library, no React, no custom drag math beyond a single midpoint comparison. Four event handlers and a cleanup function.

```javascript
var list = document.getElementById('list');
var indicator = document.getElementById('indicator');
var dragging = null;
var dropBefore = null; // node to insert before, or null = append

list.addEventListener('dragstart', function (e) {
  var item = e.target.closest('.item');
  if (!item) return;
  dragging = item;
  item.classList.add('dragging');
  e.dataTransfer.effectAllowed = 'move';
  e.dataTransfer.setData('text/plain', '');
});

list.addEventListener('dragover', function (e) {
  if (!dragging) return;
  e.preventDefault();
  var siblings = Array.prototype.filter.call(
    list.children,
    function (el) { return el.classList && el.classList.contains('item'); }
  );
  dropBefore = null;
  for (var i = 0; i < siblings.length; i++) {
    var r = siblings[i].getBoundingClientRect();
    if (e.clientY < r.top + r.height / 2) { dropBefore = siblings[i]; break; }
  }
  var listRect = list.getBoundingClientRect();
  var edge = dropBefore
    ? dropBefore.getBoundingClientRect().top
    : siblings[siblings.length - 1].getBoundingClientRect().bottom;
  indicator.style.top = (edge - listRect.top - 1) + 'px';
  indicator.classList.add('on');
});

list.addEventListener('drop', function (e) {
  e.preventDefault();
  if (!dragging) return;
  if (dropBefore) list.insertBefore(dragging, dropBefore);
  else list.insertBefore(dragging, indicator);
  cleanup();
});

list.addEventListener('dragleave', function (e) {
  if (!list.contains(e.relatedTarget)) indicator.classList.remove('on');
});
document.addEventListener('dragend', cleanup);

function cleanup() {
  if (dragging) dragging.classList.remove('dragging');
  dragging = null;
  dropBefore = null;
  indicator.classList.remove('on');
}
```

Five things to understand in this code:

**1. `dragstart` requires `dataTransfer.setData`.** Firefox in particular will silently refuse to initiate a drag if no data has been set. The empty `'text/plain'` payload satisfies the API without polluting the clipboard.

**2. `dragover` must call `e.preventDefault()`.** The default action of `dragover` is to *reject* the drop. Calling `preventDefault()` is what tells the browser "yes, this is a valid drop target". This is the single most common drag-and-drop bug — forget this and the drop event never fires.

**3. Midpoint hit-testing.** The loop computes each item's bounding rect and asks "is the cursor above this row's midpoint?". The first row that answers yes becomes `dropBefore` — the row the dragged item will be inserted before. If no row matches, `dropBefore` stays `null` and the item appends to the end. This is what the `.notes` bullet means by "snaps to the nearest gap, not the raw cursor Y" — the indicator only jumps when you cross a midpoint, not continuously with the cursor, which feels decisive instead of jittery.

**4. Indicator positioning.** Once `dropBefore` is known, the indicator's Y position is computed as either the top of `dropBefore` (insert before this row) or the bottom of the last row (append to end), minus the list's top to convert to list-relative coordinates, minus 1 to visually center the 2px line on the gap. The `-1` is a small visual nudge — without it the line sits one pixel below the gap and looks slightly off.

**5. Cleanup runs from multiple paths.** The drag can end three ways: a successful drop (`drop` event), a release outside the list (`dragend` on document), or the cursor leaving the list (`dragleave`). All three converge on `cleanup()` to remove the `.dragging` class, clear the references, and hide the indicator. The `dragleave` handler has a `relatedTarget` check so internal moves between rows don't fire it — only when the cursor leaves the entire list does the indicator hide.

The use of `var` and `function` instead of `let`/`const`/arrow functions is faithful to the source page; it reads as "throwaway prototype" stylistically. For production code you'd modernize. For a "feel-the-interaction" probe, the ES5-flavored code reads as appropriately disposable.

## Common variations

- **Swipe-to-dismiss instead of drag-to-reorder.** Same bench layout, same notes panel, same open questions. Swap the JS for `pointerdown` + `pointermove` tracking on a single row, with a clay "delete zone" revealing on the right. Annotation bullets shift to talk about threshold distance, snap-back, undo affordance.
- **Hover-to-reveal menus.** The interaction is hover instead of drag, but the page structure is identical. The live UI shows a card with a hover-revealed action row; the annotations call out delay-to-show, delay-to-hide, the relationship to focus state, keyboard fallback.
- **Multi-step wizard (the catalog's original framing).** When the prototype really is a sequence of screens — checkout, onboarding, settings flow — replace the single sidebar with a step indicator (dots at top) and a stage that swaps `display: flex` / `display: none` on each `.screen`. The `.notes` panel becomes "what changes at each step" with one bullet per step. The open questions panel stays the same.
- **Higher fidelity for a single decision.** When one of the open questions becomes the focus, spin off a dedicated artifact that answers just that. "Should rows slide on drop?" is a Pattern 9 (Animation Sandbox). "Should Trash be pinned?" is a Pattern 2 (Visual Design Directions) with three configurations on stages. The prototype-interaction artifact is the *first* in the chain, not the last.
- **Touch parity.** Native HTML5 drag-and-drop does not work on touchscreens. For a prototype that needs to feel right on mobile, replace the drag handlers with `pointerdown` + `pointermove` + `pointerup` and compute the drop slot manually. Worth the extra ~30 lines when the real product is mobile-first; not worth it when the prototype is for a desktop reviewer.

## What this pattern is *not* for

- **Rendering screenshots of a flow.** If you don't actually need to *do* the interaction to evaluate it — if static screens with arrows between them would suffice — use Pattern 12 (Annotated Flowchart) instead. Reach for clickable prototype only when the gesture is the question.
- **Tuning the parameters of one animation.** Once the gesture is settled and only the timing/easing of the drop-snap is in question, use Pattern 9 (Animation Sandbox) — sliders for duration, easing presets, live CSS output. The interaction prototype is too coarse-grained for that work.
- **Production-shaped code.** This is throwaway HTML, named as such in the lede. Don't engineer it for reuse, don't add state management, don't ship the JS to React unchanged. The output of this pattern is design intent ("this is the feel we want"), not implementation ("here is the module to import").
