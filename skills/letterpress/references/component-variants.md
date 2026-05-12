# Pattern 8 deep-dive: Component variants

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the sticky control toolbar with three input types (range slider, segmented radio, custom checkbox), the live-controlled CSS custom properties that flow from the toolbar into every card, the six structural treatments of one component on a 3-column matrix, the inline `data-snippet` payload pattern, the hover-to-preview snippet panel that interpolates the toolbar's current values into JSX, and the `outline` hover affordance that respects layout without reflowing it.

## The principle: one component, many treatments — side-by-side on one sheet

The variant matrix exists to answer a single question: *what does this component look like in every reasonable configuration, on the same page, with shared controls?* This is the contact sheet a photographer pins on the wall — not to choose between fundamentally different designs (that's Pattern 2), but to study how one component flexes across the structural axes the design system actually exposes. The variants here all carry the same content (same avatar initials, same title, same two chips, same ghost button) so any visual difference is purely a function of the variant treatment.

The toolbar is the second half of the principle. A component sheet without live controls is a screenshot; a sheet *with* controls turns the page into a sandbox where the reviewer can ask "what if I shrink padding to 12px and turn off the shadow?" and see the answer instantly across all six variants. The controls map directly to design tokens — `--card-pad`, `--card-border`, `--card-shadow` — so the page also doubles as a demonstration of which props the component should expose. The implicit message: if the toolbar can twist this knob and every variant survives, the prop is well-designed.

## Page shell

The body is a single centered column. No sidebar, no theme toggle — just a header, a sticky toolbar that floats over the content as you scroll, a 3-column grid of variant cells, and a snippet panel pinned below.

```html
<body>
<div class="page">

  <header>
    <h1>Card variant matrix</h1>
    <p>Six structural treatments of the Birchline <code>&lt;Card /&gt;</code> component.
       Adjust density and emphasis with the controls, hover a variant to see its prop combo.</p>
  </header>

  <div class="toolbar">
    <!-- padding slider, border radio group, shadow checkbox -->
  </div>

  <div class="grid" id="grid">
    <!-- six .cell entries, each: variant-label + card + variant-note -->
  </div>

  <div class="snippet-panel">
    <div class="snippet-head">JSX — hover a variant above</div>
    <pre id="snippet">// hover a card to preview its props</pre>
  </div>

</div>
<script>/* toolbar bindings + hover snippet preview */</script>
</body>
```

The container limits width and pads generously at the bottom:

```css
.page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 28px 80px;
}
```

1100px is narrower than the 1240px used for design explorations — variants are smaller, more numerous, and benefit from being closer together so the eye can compare without scanning. 80px bottom padding leaves room for the snippet panel to breathe above the page fold.

## Root tokens, including the live-controlled ones

The full palette and font stack are declared in `:root`. The three values at the bottom of the block — `--card-pad`, `--card-border`, `--card-shadow` — are the live wires that the toolbar mutates at runtime:

```css
:root {
  --ivory: #FAF9F5;
  --slate: #141413;
  --clay: #D97757;
  --oat: #E3DACC;
  --olive: #788C5D;
  --gray-100: #F0EEE6;
  --gray-300: #D1CFC5;
  --gray-500: #87867F;
  --gray-700: #3D3D3A;
  --white: #FFFFFF;

  --serif: ui-serif, Georgia, serif;
  --sans: system-ui, -apple-system, sans-serif;
  --mono: ui-monospace, 'SF Mono', Menlo, monospace;

  /* live-controlled tokens */
  --card-pad: 20px;
  --card-border: 1.5px solid var(--gray-300);
  --card-shadow: 0 4px 14px rgba(20, 20, 19, 0.08);
}
```

The trick is that every variant's CSS reads from these three custom properties rather than hardcoding values. When the JS does `root.style.setProperty('--card-pad', pad.value + 'px')`, every card on the page reflows simultaneously because they all share the same source of truth. No `forEach` over `.card` elements, no inline-style overrides — the cascade does the propagation for free.

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}
```

## Header

A modest header — one serif h1, one descriptive paragraph that fits inside 640px so the line length stays comfortable:

```css
header {
  padding: 48px 0 20px;
}
header h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 36px;
  letter-spacing: -0.01em;
  margin: 0 0 6px;
}
header p {
  color: var(--gray-500);
  font-size: 14px;
  margin: 0;
  max-width: 640px;
}
```

The header copy contains an inline `<code>` element that overrides its own font with `style="font-family:var(--mono);font-size:13px"` — a deliberate inline style because this is the only place a code voice intrudes on prose. It would be wasteful to add a class rule for a single occurrence.

## Toolbar: sticky controls, three input archetypes

The toolbar is a flex-wrapped row that sticks beneath the top of the viewport as you scroll. It carries three controls — a range slider, a segmented radio group, and a checkbox — chosen specifically to demonstrate the three primitive input types a variant matrix typically needs (continuous value, exclusive choice, on/off).

```css
.toolbar {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 28px;
  padding: 16px 20px;
  margin: 24px 0 36px;
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
}
.control {
  display: flex;
  align-items: center;
  gap: 10px;
}
.control-label {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-700);
}
.control-value {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  min-width: 36px;
}
```

`flex-wrap: wrap` means the toolbar can break onto two lines on narrow viewports without breaking the layout. `min-width: 36px` on the value readout prevents the slider's text label from twitching the layout as the value goes from `12px` to `100px` — reserving space keeps neighbors still.

### The range slider

The native `input[type="range"]` is unstyled by default and looks like a different control on every browser. The reset:

```css
input[type="range"] {
  appearance: none;
  width: 140px;
  height: 4px;
  background: var(--gray-300);
  border-radius: 2px;
  outline: none;
}
input[type="range"]::-webkit-slider-thumb {
  appearance: none;
  width: 16px; height: 16px;
  background: var(--clay);
  border-radius: 50%;
  cursor: pointer;
}
input[type="range"]::-moz-range-thumb {
  width: 16px; height: 16px;
  background: var(--clay);
  border: none;
  border-radius: 50%;
  cursor: pointer;
}
```

Both `-webkit-` and `-moz-` thumb selectors are required — they can't be combined into a single rule because either browser will reject the entire selector if it doesn't recognise one of the pseudo-elements. The 4px track + 16px clay thumb is the Pattern 9 (Animation Sandbox) convention; reuse the same pair anywhere a slider appears for visual consistency across artifacts.

### The segmented radio group

The radio group uses the same `:has(input:checked)` trick from Pattern 2's seg control, but with three options instead of two and a lighter highlight (`var(--gray-100)` instead of `var(--oat)`):

```css
.radio-group {
  display: inline-flex;
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  overflow: hidden;
}
.radio-group label {
  padding: 6px 12px;
  font-size: 13px;
  cursor: pointer;
  user-select: none;
  color: var(--gray-700);
  border-right: 1px solid var(--gray-300);
}
.radio-group label:last-child { border-right: none; }
.radio-group input { display: none; }
.radio-group input:checked + span {
  color: var(--slate);
}
.radio-group label:has(input:checked) {
  background: var(--gray-100);
}
```

A 1px (not 1.5px) divider between labels matches the lighter feel of an inner separator — `1.5px` borders are for the *outside* of containers, `1px` for *inside* divisions. The combination is what gives the group its segmented look without feeling boxed-in.

### The custom checkbox

The native checkbox is replaced with an appearance-none square that draws its own checkmark using a CSS-only "rotated rectangle with two adjacent borders" trick:

```css
.check {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  cursor: pointer;
  user-select: none;
}
.check input {
  appearance: none;
  width: 16px; height: 16px;
  border: 1.5px solid var(--gray-300);
  border-radius: 4px;
  margin: 0;
  cursor: pointer;
  position: relative;
}
.check input:checked {
  background: var(--clay);
  border-color: var(--clay);
}
.check input:checked::after {
  content: "";
  position: absolute;
  left: 4px; top: 0;
  width: 4px; height: 9px;
  border: solid var(--white);
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}
```

The checkmark is a 4×9px box with only its right and bottom borders set, rotated 45° — the two visible edges become the two strokes of a check shape. Cheaper than an SVG, scales correctly with the parent, and inherits the clay color on the box itself. The 4px / 0 offset positions the check so it appears optically centered (a checkmark looks balanced when sitting slightly to the right and rising from the bottom-left).

## The grid

A three-column grid for desktop, collapsing to two then one at small breakpoints:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}
@media (max-width: 960px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 640px) {
  .grid { grid-template-columns: 1fr; }
}
```

Three columns at 1100px-wide container means each cell is roughly 340px — enough to render a real component without it feeling cramped, narrow enough that six variants fit on one screen above the fold on most laptops. The two-column intermediate breakpoint (instead of jumping straight to 1) preserves the matrix feel until the screen genuinely can't accommodate it.

```css
.cell {}
.variant-label {
  display: inline-flex;
  align-items: center;
  height: 22px;
  padding: 0 9px;
  font-family: var(--mono);
  font-size: 11px;
  font-weight: 500;
  color: var(--gray-700);
  background: var(--gray-100);
  border-radius: 999px;
  margin-bottom: 10px;
}
.variant-note {
  font-size: 12px;
  color: var(--gray-500);
  margin-top: 10px;
}
```

Each cell wears its variant label as a pill above the card (`A · Flat`, `B · Outlined`, etc., using the `·` middle-dot separator) and its note below. The note is one short clause — *best for: dense lists on tinted backgrounds* — written as a usage hint, not a marketing line. The job of these notes is to tell a designer *when to reach for this variant*, which is a different vocabulary from Pattern 2's rationale paragraphs (those describe a philosophy; these prescribe a context).

The empty `.cell {}` rule sits in the source even though it has no declarations — a placeholder kept around so future styles attach to a known selector without having to re-find the place in the file.

## Card base — what every variant inherits

Before the six treatments diverge, they share a base. Padding flows from the live token, radius is fixed at 12px, and the transition catches the three live-controlled properties so the cards animate smoothly when the toolbar changes:

```css
.card {
  border-radius: 12px;
  padding: var(--card-pad);
  transition: padding 0.15s ease, box-shadow 0.15s ease, border 0.15s ease;
  cursor: pointer;
}
.card:hover { outline: 2px solid var(--clay); outline-offset: 2px; }
```

The hover state uses `outline` rather than `border` for an important reason: `outline` doesn't participate in box-model sizing, so adding a 2px hover ring doesn't shift neighboring elements. `outline-offset: 2px` floats the ring 2px outside the card so it doesn't clip rounded corners or fight the existing border. 0.15s transitions are short enough to feel instantaneous on intentional changes but long enough to soften the visual when the toolbar is scrubbed quickly.

### The card head: avatar + titles

```css
.card-head {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}
.avatar {
  width: 36px; height: 36px;
  border-radius: 50%;
  background: var(--oat);
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  font-weight: 600;
  color: var(--gray-700);
}
.card-titles { min-width: 0; }
.card-title {
  font-family: var(--serif);
  font-size: 17px;
  font-weight: 500;
  margin: 0 0 2px;
  line-height: 1.3;
}
.card-sub {
  font-size: 13px;
  color: var(--gray-500);
  margin: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

`flex-shrink: 0` on the avatar guarantees the circle never gets squashed into an ellipse — the title column gives up space first. `min-width: 0` on `.card-titles` is the small but vital trick that lets `text-overflow: ellipsis` actually work inside a flex child; without it, the title column's intrinsic min-content width prevents the subtitle from ever truncating. Together they encode the layout invariant: *the avatar is sacred, the subtitle is expendable.*

### Chips and the ghost button

```css
.chips {
  display: flex;
  gap: 6px;
  margin-bottom: 14px;
}
.chip {
  display: inline-flex;
  align-items: center;
  height: 20px;
  padding: 0 8px;
  font-size: 11px;
  font-weight: 500;
  border-radius: 999px;
  background: var(--gray-100);
  color: var(--gray-700);
}
.chip.olive { background: rgba(120,140,93,0.16); color: var(--olive); }
.ghost-btn {
  display: inline-flex;
  align-items: center;
  height: 30px;
  padding: 0 12px;
  font-size: 13px;
  font-weight: 500;
  color: var(--gray-700);
  background: transparent;
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  cursor: pointer;
}
.ghost-btn:hover { background: var(--gray-100); }
```

The chips use `border-radius: 999px` (the lazy-pill trick — any value larger than half the height becomes a pill). The olive variant gets a 16% alpha background — light enough to read as a quiet tint, saturated enough to register as a semantic accent. The ghost button echoes Pattern 2 conventions: transparent fill, 1.5px border in the gray-300 token, gray-100 wash on hover.

## The six variant treatments

Each variant is implemented as a CSS class layered onto `.card`. They diverge only in *how the card asserts itself against its background* — fill, border, shadow, stripe, tone, or layout. Content stays identical.

### A — Flat

```css
.v-flat {
  background: var(--white);
  border: none;
  box-shadow: none;
}
```

White fill, no border, no shadow. The most quiet treatment. The note reads *best for: dense lists on tinted backgrounds* — flat cards only make sense when the surrounding surface is darker or warmer than the card itself, otherwise they vanish.

### B — Outlined

```css
.v-outlined {
  background: var(--white);
  border: var(--card-border);
  box-shadow: none;
}
```

This is the default treatment in most design systems. The 1.5px gray-300 border separates the card from the page without claiming visual weight. *Best for: default content cards on ivory.*

### C — Elevated

```css
.v-elevated {
  background: var(--white);
  border: none;
  box-shadow: var(--card-shadow);
}
```

No border, only the soft drop shadow at 8% opacity. *Best for: draggable items, popovers.* The shadow gives the card the suggestion of being detachable — useful semantically when the card represents something that can be picked up and moved.

### D — Accent stripe

```css
.v-stripe {
  background: var(--white);
  border: var(--card-border);
  box-shadow: none;
  position: relative;
  overflow: hidden;
}
.v-stripe::before {
  content: "";
  position: absolute;
  left: 0; right: 0; top: 0;
  height: 4px;
  background: var(--clay);
}
```

An outlined card with a 4px clay bar across the top edge. `overflow: hidden` on the card ensures the stripe's straight edges get clipped to match the card's 12px border-radius — without that, the stripe would poke out of the corners. *Best for: pinned or priority items.* This is the variant a reviewer reaches for when the underlying content has elevated importance and should signal it in the chrome.

### E — Inset / filled

```css
.v-inset {
  background: var(--oat);
  border: none;
  box-shadow: none;
}
.v-inset .chip { background: rgba(255,255,255,0.6); }
.v-inset .ghost-btn { border-color: rgba(20,20,19,0.15); }
.v-inset .avatar { background: var(--white); }
```

The card itself is filled with oat, so it reads as *recessed* relative to a surrounding white container. The child elements (chip, button border, avatar) need contrast tweaks because oat is much darker than the white they were tuned for — the chip's grey-100 background would disappear into oat, so it swaps to a 60%-alpha white, and the avatar inverts to a white circle. *Best for: nested cards inside white panels.* This is the rare variant where the surrounding context dictates the variant's existence.

### F — Horizontal / compact

```css
.v-horizontal {
  background: var(--white);
  border: var(--card-border);
  box-shadow: none;
  display: flex;
  align-items: center;
  gap: 14px;
}
.v-horizontal .card-head { margin: 0; flex: 1; min-width: 0; }
.v-horizontal .chips { margin: 0; }
.v-horizontal .card-sub { display: none; }
.v-horizontal .ghost-btn { flex-shrink: 0; }
```

This variant is the most aggressive of the six because it changes layout, not just paint. The card becomes a flex row, the subtitle is removed entirely (subtitles read badly in a single-line layout), and `flex: 1` on the header lets it absorb extra width while the button stays its natural size. *Best for: compact row lists, sidebars.* The pattern of including a layout variant alongside paint variants is what saves the matrix from being one-dimensional — without F, the page would feel like six versions of the same shape.

## The inline `data-snippet` payload

Each card carries the JSX it represents inside a `data-snippet` HTML attribute, with `PAD` and `BORDER` placeholders that the JS replaces with the toolbar's live values on hover:

```html
<div class="card v-outlined"
     data-snippet='<Card variant="outlined" padding={PAD} border="BORDER">
  <Card.Header avatar title="Weekly planning" subtitle="12 tasks &middot; due Friday" />
  <Card.Meta tags={["Q2", "Roadmap"]} />
  <Button variant="ghost">Open</Button>
</Card>'>
  ...
</div>
```

Storing the snippet as an attribute (rather than a hidden `<template>` or a JS object map) keeps the data co-located with the visual it describes — open the source, and the JSX sits next to the rendered HTML. The attribute string includes literal newlines, which the browser preserves as part of the attribute value. The downside is that quote-escaping inside attributes is awkward, so the snippets use single-quoted attribute delimiters and unescaped double quotes inside, plus `&middot;` for the middle-dot character (HTML-entity-encoded because the attribute is parsed as HTML, not as raw text).

`PAD` and `BORDER` are the only two placeholders because they're the only toolbar values whose effect is visible in the JSX. The shadow checkbox doesn't appear in the snippet because the elevated variant's snippet hardcodes `shadow="md"` and the others omit shadow entirely — the on/off state is captured in *which variant you hover*, not as a per-card prop.

## The variant body — the same HTML repeated six times

The inner markup is identical for all six variants. This is deliberate: by holding content constant, the only thing the variant can communicate is its visual treatment. From the Flat cell:

```html
<div class="card-head">
  <div class="avatar">WP</div>
  <div class="card-titles">
    <p class="card-title">Weekly planning</p>
    <p class="card-sub">12 tasks &middot; due Friday</p>
  </div>
</div>
<div class="chips">
  <span class="chip">Q2</span>
  <span class="chip olive">Roadmap</span>
</div>
<button class="ghost-btn">Open</button>
```

Two chips (one neutral, one olive) demonstrate both the default and the semantic chip in every cell. A button is included to show how interactive elements sit inside each variant — a common failure mode is to design beautiful cards that look broken the moment you put a real CTA inside them.

## The snippet panel

Below the grid sits a single panel that displays the hovered card's JSX. Two parts: a head with mono caption, and a `<pre>` body with the actual code on the slate background:

```css
.snippet-panel {
  margin-top: 40px;
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  overflow: hidden;
}
.snippet-head {
  padding: 10px 16px;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  background: var(--gray-100);
  border-bottom: 1px solid var(--gray-300);
}
pre#snippet {
  margin: 0;
  padding: 20px;
  background: var(--slate);
  color: var(--ivory);
  font-family: var(--mono);
  font-size: 13px;
  line-height: 1.6;
  overflow-x: auto;
  min-height: 120px;
}
```

`overflow: hidden` on the parent panel lets the `<pre>`'s slate background extend cleanly to the rounded corner without spilling. `min-height: 120px` reserves vertical space so the panel doesn't collapse when the placeholder text is short and then jump when the longer JSX arrives — preventing layout shift between hover states. The slate / ivory inversion (light text on dark) signals "this is code output" without needing a syntax-highlighting library; the prefers-monospace-over-color aesthetic suits a designer-facing review tool.

```html
<div class="snippet-panel">
  <div class="snippet-head">JSX — hover a variant above</div>
  <pre id="snippet">// hover a card to preview its props</pre>
</div>
```

## The JS: bind controls, propagate to root vars, swap snippet on hover

The whole script lives inside one IIFE. There are no external dependencies, no framework, no state object — just direct mutations of `documentElement.style` and `textContent`:

```javascript
(function () {
  var root = document.documentElement;
  var pad = document.getElementById('ctl-pad');
  var padOut = document.getElementById('pad-out');
  var shadow = document.getElementById('ctl-shadow');
  var snippet = document.getElementById('snippet');
  var currentBorder = 'hairline';

  var borderMap = {
    none: 'none',
    hairline: '1px solid var(--gray-300)',
    solid: '1.5px solid var(--gray-300)'
  };

  function applyPad() {
    root.style.setProperty('--card-pad', pad.value + 'px');
    padOut.textContent = pad.value + 'px';
  }
  function applyBorder(v) {
    currentBorder = v;
    root.style.setProperty('--card-border', borderMap[v]);
  }
  function applyShadow() {
    root.style.setProperty('--card-shadow',
      shadow.checked ? '0 4px 14px rgba(20,20,19,0.08)' : 'none');
  }

  pad.addEventListener('input', applyPad);
  shadow.addEventListener('change', applyShadow);
  document.querySelectorAll('input[name="border"]').forEach(function (r) {
    r.addEventListener('change', function () { applyBorder(r.value); });
  });

  document.querySelectorAll('.card').forEach(function (card) {
    card.addEventListener('mouseenter', function () {
      var raw = card.getAttribute('data-snippet') || '';
      snippet.textContent = raw
        .replace(/PAD/g, pad.value)
        .replace(/BORDER/g, currentBorder);
    });
  });

  applyPad(); applyBorder('hairline'); applyShadow();
})();
```

A few details worth highlighting:

- **Pad uses `input`, shadow uses `change`** — the slider needs continuous updates as it scrubs (so the cards animate smoothly), the checkbox doesn't fire `input`. Picking the right event per input type avoids a janky lag on the slider and a missed click on the checkbox.
- **`setProperty` on `documentElement.style`** — setting CSS variables on `:root` reaches every descendant. There's no need to enumerate cards; the cascade handles it. This is what makes the page feel instant: one DOM write, six visual updates.
- **`mouseenter` over `mouseover`** — `mouseover` fires for every child element traversal, so it would re-write the snippet panel 20 times as the mouse crosses the avatar, titles, chips, and button inside one card. `mouseenter` fires once per card boundary, which is exactly the granularity we want.
- **`borderMap` lookup, not a switch** — the three border values map cleanly to three CSS strings; an object lookup is a sentence shorter than a switch and makes adding a fourth option a one-line change.
- **`currentBorder` is kept in a closure variable** rather than read from the DOM at hover time — slightly faster, but more importantly it makes the snippet interpolation a pure transform of in-memory state rather than a double DOM read.
- **The bottom line is the boot sequence** — `applyPad(); applyBorder('hairline'); applyShadow();` runs the three apply functions once at load so the page state matches the controls' default values. Without it, the CSS variables would hold their `:root` defaults while the JS thinks the toolbar values are authoritative — a tiny desync, but exactly the sort of thing that bites once you change a default.

## Hover affordance and the snippet flow

Two complementary affordances are bound to hover:

1. The `outline: 2px solid var(--clay)` on `.card:hover` — visible feedback that "this card is the source of the snippet you're reading."
2. The `mouseenter` handler that writes the card's interpolated JSX into the snippet panel.

Together they create a tight loop: glance at a card, see the orange ring, drop your eyes to the snippet panel, read the JSX, look back. The 0.15s ease transitions on the card mean the ring fades in smoothly without strobing if you sweep across the grid quickly.

## Common variations on this pattern

- **More toolbar controls** — add a `Density` toggle, a `Color tone` segmented radio, or a `Width` slider. Each new control should map to one CSS variable in `:root`. If a control needs to change non-variable behavior (say, hide a child element), bind it to a class on the `.grid` container and write variant CSS against `.grid.compact .card-sub { display: none; }`.
- **More variants** — six fits the 3×2 (or 2×3) matrix neatly. With eight, switch to a 4×2 grid by widening the page to 1280px and dropping `repeat(3, 1fr)` to `repeat(4, 1fr)`. Above ten, the contact-sheet metaphor breaks down — split into multiple sheets grouped by axis.
- **Per-variant prop overrides** — the `data-snippet` template has only `PAD` and `BORDER` placeholders here, but extend the JS `replace` chain to handle any toolbar prop that needs to flow into the snippet: `.replace(/SHADOW/g, shadow.checked ? '"md"' : '"none"')`.
- **Edge-case rows beneath the matrix** — append a second grid below the main one for "edge cases": long text overflow, empty content, error state, loading skeleton. Same `.card` structure, varied content. Pattern 8's catalog entry mentions this; the source page above leaves it out for brevity.
- **A diff/copy button** — the snippet panel can host a small `Copy` button in the head; on click, write `snippet.textContent` to the clipboard. Useful when the page is the source of truth a designer is handing to engineering.

## What this pattern is *not* for

- **Choosing between fundamentally different designs** — use Pattern 2 (Visual Design Directions). That pattern compares philosophies; this one compares treatments within an already-chosen philosophy.
- **Documenting tokens themselves** — use Pattern 7 (Living Design System). Pattern 7 shows the color/type/spacing primitives; Pattern 8 shows what a *component* looks like when those primitives are combined in different ways.
- **Tuning a single animation** — use Pattern 9 (Animation Sandbox). The toolbar/slider pattern is similar, but Animation Sandbox focuses one slider per parameter on a single moving element, while this pattern keeps the inputs minimal and points them at static-rendered variants.
