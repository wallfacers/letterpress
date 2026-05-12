# Pattern 7 deep-dive: Living design system

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the single-column page shell with rule-divided sections, the three-group swatch grid (primary / neutral / semantic), the chip-with-conditional-border trick for very-light swatches, the six-row type scale specimen table with right-aligned mono metadata, the proportional-bar spacing ruler, paired radius and elevation card rows, and four core component stages (Button, Input, Checkbox, Badge) rendered as themselves with mono labels above each stage.

## The principle: render the tokens, don't just list them

A design system reference loses most of its value the moment it stops looking like the system it documents. A table of hex codes is a spreadsheet; a paragraph describing "comfortable padding" is fiction. The artifact you want is one that *renders* every token as itself — the swatch is a real colored square, the heading specimen is set in the heading style at the heading size, the spacing token is a bar whose width equals the value in pixels, the button is a real button you could `inspect → copy`. The page becomes a contract: if any of it looks wrong to a designer, the system is wrong, not the page.

The canonical example documents "Birchline" — primary/neutral/semantic colors, a six-step type scale, an eight-step spacing scale, four radii, three elevations, and four core components rendered in all their variants. Each section is preceded by a serif `h2` and a thin horizontal rule, kept to a 980px-wide single column. Section names sit under URL-hash anchors (`#color`, `#typography`, `#spacing`, `#shape`, `#components`) so the page doubles as a navigable reference. There is no theme toggle, no tabs, no JS at all — the page exists to be read end-to-end and linked to.

## Page shell

The body has generous top padding (56px) and even more bottom padding (96px) so the first and last sections breathe; horizontal padding is small (24px) because the inner `.page` container handles the 980px max-width. There are no toolbars and no nav — a designer scrolling this page just wants to see the tokens.

```html
<body>
  <div class="page">
    <header>
      <h1>Birchline design system</h1>
      <p class="sub">
        Generated from <code>src/styles/tokens.ts</code> and <code>src/components/</code>
        &mdash; use as a portable reference when prompting.
      </p>
    </header>

    <section id="color">      <h2>Color</h2>           <hr class="rule"> ...  </section>
    <section id="typography"> <h2>Typography</h2>      <hr class="rule"> ...  </section>
    <section id="spacing">    <h2>Spacing</h2>         <hr class="rule"> ...  </section>
    <section id="shape">      <h2>Radius &amp; Elevation</h2> <hr class="rule"> ... </section>
    <section id="components"> <h2>Core components</h2> <hr class="rule"> ...  </section>
  </div>
</body>
```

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

  --radius-panel: 12px;
  --radius-row: 8px;
  --border: 1.5px solid var(--gray-300);
}

* { box-sizing: border-box; }

body {
  margin: 0;
  padding: 56px 24px 96px;
  background: var(--ivory);
  color: var(--slate);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.55;
  -webkit-font-smoothing: antialiased;
}

.page {
  max-width: 980px;
  margin: 0 auto;
}
```

A few details worth pausing on. The page declares its own token aliases — `--radius-panel`, `--radius-row`, `--border` — built from the primitives. Doing the aliasing inside the page means the rest of the CSS reads like the component code would (`border-radius: var(--radius-panel)` rather than `12px`), and any token rename in the codebase becomes a single line to change here. The width is 980px because the type scale needs room for both a long specimen line and the right-aligned metadata column without crowding; spacing and component stages are happy at any width above 700px or so.

### Header

```css
header h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 40px;
  letter-spacing: -0.01em;
  margin: 0 0 6px;
}

header .sub {
  color: var(--gray-500);
  font-size: 14px;
  margin: 0 0 48px;
}
header .sub code {
  font-family: var(--mono);
  font-size: 13px;
  background: var(--gray-100);
  padding: 1px 5px;
  border-radius: 4px;
}
```

The h1 is set in the serif at weight 500 (never 600 or 700 — the system stops at 500 for headings, anything bolder reads as a different typeface) and tightened to `-0.01em` so the wider Georgia-style letterforms don't pull apart. The subtitle uses inline `<code>` to mark the source files the reference was generated from; the tiny `gray-100` pill behind those filenames anchors them as code references without shouting "this is a code block".

### Section rhythm

```css
section { margin-bottom: 64px; }

h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 26px;
  margin: 0 0 8px;
  letter-spacing: -0.01em;
}
hr.rule {
  border: none;
  border-top: 1px solid var(--gray-300);
  margin: 0 0 28px;
}
```

Each section is preceded by the same opening: serif `h2`, then a 1px rule, then content. The rule is 1px not 1.5px — it's a divider, not a panel border, and a thinner line keeps it from competing with the heading. Sections are separated by 64px of empty space, which is more than feels strictly necessary but creates the "section-as-page" feeling that lets each token group breathe.

## Color — three swatch groups

Color is split into three labelled groups (Primary, Neutral, Semantic), not one big grid. Grouping matters because the *role* of a color is half the documentation — "this hex is semantic-success" is the useful fact, not the hex itself. Each group sits in a `.swatch-group` block with a tiny mono uppercase label above the grid.

```html
<section id="color">
  <h2>Color</h2>
  <hr class="rule">

  <div class="swatch-group">
    <div class="swatch-group-label">Primary</div>
    <div class="swatch-grid">
      <div class="swatch">
        <div class="chip no-border" style="background:#D97757"></div>
        <span class="hex">#D97757</span>
        <span class="token">--clay</span>
      </div>
      <!-- ...slate, ivory, oat -->
    </div>
  </div>

  <div class="swatch-group"> <div class="swatch-group-label">Neutral</div>   ... </div>
  <div class="swatch-group"> <div class="swatch-group-label">Semantic</div>  ... </div>
</section>
```

```css
.swatch-group {
  margin-bottom: 28px;
}
.swatch-group-label {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--gray-500);
  margin-bottom: 12px;
}
.swatch-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(96px, 1fr));
  gap: 20px 16px;
}
.swatch {}
.swatch .chip {
  width: 64px;
  height: 64px;
  border-radius: var(--radius-row);
  border: var(--border);
  margin-bottom: 8px;
}
.swatch .chip.no-border { border-color: transparent; }
.swatch .hex {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-700);
  display: block;
}
.swatch .token {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  display: block;
}
```

The grid uses `repeat(auto-fill, minmax(96px, 1fr))` so the swatches lay themselves out — at 980px wide you get roughly 9 columns, on a narrower window they reflow without breakpoints. Asymmetric gap (20px row, 16px column) gives a little extra vertical breathing room so the hex/token text doesn't crash into the chip below it.

### The conditional-border trick

```html
<div class="chip no-border" style="background:#D97757"></div>  <!-- clay, dark enough to read on ivory -->
<div class="chip"           style="background:#FAF9F5"></div>  <!-- ivory, needs a border to be visible -->
<div class="chip"           style="background:#FFFFFF"></div>  <!-- white, same -->
<div class="chip"           style="background:#F0EEE6"></div>  <!-- gray-100, same -->
```

The `.chip` rule applies a 1.5px gray-300 border by default; `.no-border` zeroes it out. The rule is: if the swatch color is light enough to be invisible against the ivory page background, keep the border. If it has enough contrast on its own (clay, slate, olive, the deeper grays), remove the border so the chip reads as a solid square of pure color rather than "a color inside a frame". Documenting this with two utility classes rather than per-swatch inline styles keeps the markup clean and makes the rule explicit.

Two text lines sit under each chip — the hex in `gray-700` (the value you'd actually paste somewhere) and the CSS variable name in `gray-500` (the role). The hex gets a slightly larger size (12px vs 11px) because it's the higher-information line; the role-name is supporting metadata.

## Typography — the scale as a specimen table

Six type levels rendered as themselves, stacked in a single rounded panel with hairline dividers between rows. The left side holds a specimen line at the actual size; the right side holds the metadata in mono — name on its own line, then `size / line-height / weight` as a one-liner.

```html
<section id="typography">
  <h2>Typography</h2>
  <hr class="rule">

  <div class="type-scale">
    <div class="type-row">
      <div class="type-specimen t-display">Plan the week ahead</div>
      <div class="type-meta">
        <span class="name">Display</span>
        48 / 1.1 / 500
      </div>
    </div>
    <div class="type-row">
      <div class="type-specimen t-h1">Plan the week ahead</div>
      <div class="type-meta">
        <span class="name">Heading 1</span>
        32 / 1.2 / 500
      </div>
    </div>
    <!-- t-h2, t-body, t-small, t-caption -->
  </div>
</section>
```

```css
.type-scale {
  border: var(--border);
  border-radius: var(--radius-panel);
  background: var(--white);
  overflow: hidden;
}
.type-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 24px;
  padding: 20px 24px;
  border-bottom: 1px solid var(--gray-100);
}
.type-row:last-child { border-bottom: none; }
.type-specimen {
  flex: 1;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: var(--slate);
}
.type-meta {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  text-align: right;
  flex-shrink: 0;
}
.type-meta .name {
  color: var(--gray-700);
  display: block;
  margin-bottom: 2px;
}

.t-display { font-family: var(--serif); font-size: 48px; line-height: 1.1;  font-weight: 500; letter-spacing: -0.02em; }
.t-h1      { font-family: var(--serif); font-size: 32px; line-height: 1.2;  font-weight: 500; letter-spacing: -0.01em; }
.t-h2      { font-family: var(--serif); font-size: 24px; line-height: 1.3;  font-weight: 500; }
.t-body    { font-family: var(--sans);  font-size: 16px; line-height: 1.55; font-weight: 430; }
.t-small   { font-family: var(--sans);  font-size: 14px; line-height: 1.5;  font-weight: 430; }
.t-caption { font-family: var(--sans);  font-size: 12px; line-height: 1.4;  font-weight: 500; color: var(--gray-500); }
```

Three details earn their keep.

**`align-items: baseline`** — the row aligns the bottom of the specimen text with the bottom of the metadata line. If you align center, the metadata floats in mid-air for the 48px display row; if you align top, it looks like the metadata is attached to a different specimen. Baseline grounds both columns to the line the eye naturally tracks.

**Specimen overflow** — `white-space: nowrap` + `overflow: hidden` + `text-overflow: ellipsis` on the specimen means a long sentence at 48px won't push the metadata off the right edge of the panel. Designers reading this page want to see the *style* of the text, not the full sentence; clipping with an ellipsis is fine.

**`font-weight: 430`** for body and small — not 400, not 500. The intermediate weight gives system-ui body text a slightly more substantial feel without crossing into "this is a subheading" territory. Note that this only works on variable fonts and system-ui implementations that support fractional weights; on platforms that round to the nearest hundred, 430 falls back to 400 gracefully.

**Tightening tracking on the big sizes** — `-0.02em` on display, `-0.01em` on h1, nothing on h2 and below. Larger serif type opens up visually as the size grows; negative tracking pulls the letters back into the optical relationship they have at smaller sizes. Body and small don't need it — adjusting tracking on body text damages readability.

The caption row demonstrates the caption *with* its color baked in — `--gray-500` on the `.t-caption` class itself overrides the row's `color: var(--slate)`. That's intentional: a caption that renders in slate would lie about how captions actually appear in product UI.

## Spacing — proportional clay bars

Eight spacing tokens shown as a horizontal row of clay bars whose *widths equal the values they represent*. The 4px token is a 4px-wide bar, the 64px token is a 64px-wide bar. The ratios are perceptible at a glance — you can see that `--sp-7` (48px) is roughly twice `--sp-5` (24px) without doing the arithmetic.

```html
<section id="spacing">
  <h2>Spacing</h2>
  <hr class="rule">

  <div class="spacing-ruler">
    <div class="space-token">
      <div class="space-bar" style="width:4px"></div>
      <div class="space-label">4<span>--sp-1</span></div>
    </div>
    <div class="space-token">
      <div class="space-bar" style="width:8px"></div>
      <div class="space-label">8<span>--sp-2</span></div>
    </div>
    <!-- 12, 16, 24, 32, 48, 64 -->
  </div>
</section>
```

```css
.spacing-ruler {
  display: flex;
  align-items: flex-end;
  gap: 28px;
  padding: 28px 24px;
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
  overflow-x: auto;
}
.space-token {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}
.space-bar {
  background: var(--clay);
  border-radius: 3px;
  height: 14px;
}
.space-label {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-700);
  text-align: center;
}
.space-label span {
  display: block;
  color: var(--gray-500);
}
```

The width is inlined as a `style` attribute because *the width is the data*. Trying to express this with utility classes (`.w-4`, `.w-8`, …) would be more code for no gain; trying to express it as CSS variables would be one more layer between the value and what you see. Inline width keeps the markup obviously truthful.

**`align-items: flex-end`** stacks the bars on a shared baseline — varying heights would suggest the bars encode two dimensions, but they only encode one. Equal height (14px) plus equal alignment communicates "one variable, eight values" cleanly. The 28px gap between tokens is *more than* the smallest tokens (4, 8, 12), which would be misleading if the gap also visually encoded space — but the gap is a layout artifact, not a data point, and the row of bars reads as a discrete series rather than a continuous measure.

**`overflow-x: auto`** — at narrow viewport widths the 64px bar plus its label can push the ruler past the panel edge, so allowing horizontal scroll inside the panel keeps the layout from breaking. Combined with `flex-shrink: 0` on each token, this means the bars never get compressed in a way that would falsify the proportions.

The label uses two text levels: the pixel value (`gray-700`, the answer to "how much") and the token name (`gray-500`, the answer to "by what name"). The hierarchy matches the swatch labels — value first, role second.

## Radius and elevation — paired token rows

Two parallel rows of cards: the first row demonstrates four radii by rendering rectangles at those radii; the second row demonstrates three shadow elevations by rendering rectangles with those shadows. Each card is labelled with the token name and a short numeric description in the bottom-left corner.

```html
<section id="shape">
  <h2>Radius &amp; Elevation</h2>
  <hr class="rule">

  <div class="token-row">
    <div class="radius-card" style="border-radius:4px">
      <div class="lbl">4px<span>--r-xs</span></div>
    </div>
    <div class="radius-card" style="border-radius:8px">
      <div class="lbl">8px<span>--r-sm</span></div>
    </div>
    <div class="radius-card" style="border-radius:12px">
      <div class="lbl">12px<span>--r-md</span></div>
    </div>
    <div class="radius-card" style="border-radius:20px">
      <div class="lbl">20px<span>--r-lg</span></div>
    </div>
  </div>

  <div class="token-row">
    <div class="shadow-card" style="box-shadow:0 1px 2px rgba(20,20,19,0.06)">
      <div class="lbl">--shadow-sm<span>0 1px 2px / 6%</span></div>
    </div>
    <div class="shadow-card" style="box-shadow:0 4px 10px rgba(20,20,19,0.08)">
      <div class="lbl">--shadow-md<span>0 4px 10px / 8%</span></div>
    </div>
    <div class="shadow-card" style="box-shadow:0 12px 28px rgba(20,20,19,0.12)">
      <div class="lbl">--shadow-lg<span>0 12px 28px / 12%</span></div>
    </div>
  </div>
</section>
```

```css
.token-row {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-bottom: 28px;
}
.radius-card {
  width: 120px;
  height: 88px;
  background: var(--oat);
  border: var(--border);
  display: flex;
  align-items: flex-end;
  padding: 10px 12px;
}
.radius-card .lbl {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-700);
}
.radius-card .lbl span { color: var(--gray-500); display: block; }

.shadow-card {
  width: 160px;
  height: 96px;
  background: var(--white);
  border-radius: var(--radius-panel);
  display: flex;
  align-items: flex-end;
  padding: 12px 14px;
}
.shadow-card .lbl {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-700);
}
.shadow-card .lbl span { color: var(--gray-500); display: block; }
```

A few choices that look small but matter.

**Radius cards use oat, shadow cards use white.** The radius cards need a fill color saturated enough that the corner curve is unambiguous — oat against ivory gives a clean silhouette. The shadow cards need a flat white surface so the shadow is the only thing that varies between the three, since the shadow itself is what's being demonstrated.

**Radius card has a border, shadow card doesn't.** A border on the shadow card would compete with the soft falloff of the elevation; eliminating it lets the shadow read as the entire boundary. The radius card needs the border because the corner is the data, and you want a hard line to see the curve clearly.

**Inline `style="border-radius:..."` and `style="box-shadow:..."`** — same reason as the spacing widths. The value is the data; inlining keeps the markup truthful and avoids a proliferation of one-off classes.

**Label in the bottom-left corner** — `align-items: flex-end` on the flex container plus default `justify-content: flex-start` plants the `.lbl` in the bottom-left without absolute positioning. This is the same pattern the radius and shadow cards share, which is why they read as a pair even though their dimensions differ.

The label text repeats the swatch / spacing convention: the higher-information line first (`4px` or `--shadow-sm`), the support line below in `gray-500` (`--r-xs` or `0 1px 2px / 6%`). Notice that for shadows the order flips — the token name is on top, the raw value below — because the raw value (three numbers and a percent) is harder to scan than the name. Always lead with the easier-to-read line.

## Core components — stages with mono labels

The last section renders one stage per component, with a mono "tag-name" label above each stage. The stage is a white-filled panel that holds the component instances side by side; the label hovers above it like a code annotation.

```html
<section id="components">
  <h2>Core components</h2>
  <hr class="rule">

  <div class="component">
    <div class="component-name">&lt;Button /&gt;</div>
    <div class="component-stage">
      <button class="btn btn-primary">Create task</button>
      <button class="btn btn-secondary">Cancel</button>
      <button class="btn btn-ghost">Skip</button>
      <button class="btn btn-danger">Delete</button>
    </div>
  </div>

  <div class="component">
    <div class="component-name">&lt;Input /&gt;</div>
    <div class="component-stage">
      <input class="input" type="text" placeholder="Search tasks&hellip;">
      <input class="input" type="text" value="Weekly planning">
    </div>
  </div>

  <div class="component">
    <div class="component-name">&lt;Checkbox /&gt;</div>
    <div class="component-stage">
      <label class="checkbox">
        <input type="checkbox">
        Notify assignees
      </label>
      <label class="checkbox">
        <input type="checkbox" checked>
        Archive on complete
      </label>
    </div>
  </div>

  <div class="component">
    <div class="component-name">&lt;Badge /&gt;</div>
    <div class="component-stage">
      <span class="badge badge-neutral">Draft</span>
      <span class="badge badge-accent">In review</span>
      <span class="badge badge-success">Done</span>
      <span class="badge badge-warning">Overdue</span>
    </div>
  </div>
</section>
```

```css
.component {
  margin-bottom: 32px;
}
.component-name {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
  margin-bottom: 12px;
}
.component-stage {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 16px;
  padding: 24px;
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
}
```

The label is written like JSX — `<Button />` with the angle brackets entity-escaped — so the page acknowledges what these things are *in code*. It's a tiny rhetorical move that signals "these are the actual production components, not approximations".

The stage uses `flex-wrap: wrap` and `align-items: center` so the instances flow to a new line on narrow screens and stay vertically aligned even when they have different heights (a 36px button next to a 22px badge, for instance). The 16px gap is generous enough that variants don't feel crowded, tight enough that you read the row as one collection of states.

### Button — four variants, one base

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 36px;
  padding: 0 16px;
  font-family: var(--sans);
  font-size: 14px;
  font-weight: 500;
  border-radius: var(--radius-row);
  border: 1.5px solid transparent;
  cursor: pointer;
  transition: background 0.12s ease, border-color 0.12s ease;
}
.btn-primary   { background: var(--clay); color: var(--white); }
.btn-primary:hover { background: #C7684C; }
.btn-secondary { background: var(--white); color: var(--slate); border-color: var(--gray-300); }
.btn-secondary:hover { background: var(--gray-100); }
.btn-ghost     { background: transparent; color: var(--gray-700); }
.btn-ghost:hover { background: var(--gray-100); }
.btn-danger    { background: #B04A4A; color: var(--white); }
.btn-danger:hover { background: #9A3F3F; }
```

Every variant inherits the same base — height, padding, font, radius, transition — and only the colors flip. The 1.5px transparent border on the base lets the secondary variant add a visible border without changing the button's metrics; primary/ghost/danger keep the transparent border so all four buttons land at exactly the same height. Hover-state colors are explicit hex values rather than computed (`color-mix`, `filter: brightness`) — a design system should ship the *exact* hover color a designer signed off on, not a transformation that might drift between browsers.

The 0.12s transition is brisk on purpose. A button is a control, not a decoration; longer transitions feel sluggish on rapid clicks.

### Input — focus ring done right

```css
.input {
  height: 38px;
  padding: 0 12px;
  font-family: var(--sans);
  font-size: 14px;
  color: var(--slate);
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-row);
  width: 260px;
  outline: none;
  transition: border-color 0.12s ease, box-shadow 0.12s ease;
}
.input::placeholder { color: var(--gray-500); }
.input:focus {
  border-color: var(--clay);
  box-shadow: 0 0 0 3px rgba(217, 119, 87, 0.15);
}
```

The focus state combines a border-color swap (gray-300 → clay) with a 3px outer ring rendered as a `box-shadow` of clay at 15% opacity. Both happen together because either alone is too quiet — a color-only swap is hard to see from across a screen, a glow alone looks like a typo. `outline: none` removes the browser's default focus ring; the box-shadow halo replaces it (and keyboard accessibility is preserved because the halo only appears on the `:focus` state, which still catches `Tab` navigation).

The input is 2px taller than the button (38 vs 36). That's not a mistake — input fields read as "containers for text" and need a touch more vertical room than buttons to feel comfortable; the extra space comes from the line-height of the text inside, which the button doesn't have to contend with.

### Checkbox — appearance: none done in full

```css
.checkbox {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  cursor: pointer;
  user-select: none;
}
.checkbox input {
  appearance: none;
  width: 18px;
  height: 18px;
  border: var(--border);
  border-radius: 5px;
  background: var(--white);
  margin: 0;
  cursor: pointer;
  position: relative;
  transition: background 0.12s ease, border-color 0.12s ease;
}
.checkbox input:checked {
  background: var(--clay);
  border-color: var(--clay);
}
.checkbox input:checked::after {
  content: "";
  position: absolute;
  left: 5px; top: 1px;
  width: 5px; height: 10px;
  border: solid var(--white);
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}
```

The native checkbox is hidden with `appearance: none`, then re-built with a 1.5px border and 5px radius. The checkmark is drawn purely in CSS — a 5px × 10px rectangle with only its right and bottom borders set, rotated 45° so it reads as a tick. No SVG, no font icon, no image; the entire mark is one pseudo-element. The geometry is delicate: `left: 5px` and `top: 1px` position the corner of the un-rotated rectangle, then the rotation pivots it into the correct optical position. Adjusting any of these numbers by even 1px breaks the centering.

The label wrapping (`<label class="checkbox">` containing both input and text) makes the entire row clickable — the browser routes any click on the label to the input. `user-select: none` stops the text from highlighting when a user double-clicks to toggle, which is a small but constant friction point on the default checkbox.

### Badge — pill shapes with tinted backgrounds

```css
.badge {
  display: inline-flex;
  align-items: center;
  height: 22px;
  padding: 0 9px;
  font-size: 12px;
  font-weight: 500;
  border-radius: 999px;
}
.badge-neutral { background: var(--gray-100); color: var(--gray-700); }
.badge-accent  { background: rgba(217, 119, 87, 0.14); color: var(--clay); }
.badge-success { background: rgba(120, 140, 93, 0.16); color: var(--olive); }
.badge-warning { background: rgba(199, 142, 63, 0.16); color: #A06A2A; }
```

`border-radius: 999px` is the idiomatic "make it a full pill regardless of height" trick — any value larger than half the element's height collapses to a perfect rounded-end shape. Each variant pairs a tinted background (14-16% alpha of the role color) with the role color itself for text, which guarantees the contrast is correct without explicit calculation. The warning text drops to `#A06A2A` rather than the `--warning` swatch's `#C78E3F` — the swatch hex is too light to be legible on the tinted background, so the text uses a darker companion. Documenting both values in the swatch grid (the warning swatch) and the badge (the text color) without conflict is one of the small honesties this kind of page enables — you can see exactly when a "color" splits into a swatch role and a usable text shade.

The neutral badge is the only variant whose background isn't a tint of its own color — it uses `--gray-100` directly because there is no "neutral role color" to tint, and pure white would disappear into the white component stage.

## Interactions / Animations / JS

There is none. The entire page is static HTML and CSS. That's the right call for a token reference — every transition belongs to the components themselves (`.btn`, `.input`, `.checkbox` hover/focus animations) and gets demonstrated by hovering over them in the rendered stage. Adding page-level JS (scroll-to-section, copy-to-clipboard, a theme toggle) would buy a marginal feature while introducing a category of failure (a JS error breaks parts of the page). When the goal is "look like the design system, end-to-end, with zero dependencies", less is more.

If a future need pushes you toward interactivity, the highest-value adds are: a sticky in-page nav linking to each `<section id>`, and a click-to-copy handler on the `.hex` and `.token` spans. Both can be done in under 20 lines of vanilla JS and don't require the page to become a single-page app.

## Common variations

- **Dark-mode pair** — add a second `<body>`-level container styled with the dark equivalents of every token, or implement a theme toggle that swaps the `:root` block. The token rendering pattern survives unchanged; only the values flip.
- **Live token table at the top** — preface the page with a single big code block listing every CSS variable. Useful when the reference is also expected to be pasted into a codebase or PR description; redundant when designers are the only audience.
- **Per-token usage examples** — under each swatch, add a one-line snippet showing the most common use of that color (e.g., `Used for primary CTAs and active states`). Trades scannability for context; appropriate when the design system is new and the audience needs the role explained.
- **Component variants matrix** — for any component with state combinations (default × hover × focus × disabled × loading), expand from one stage to a small grid of states. This is essentially Pattern 8 (Component Variants) embedded in this pattern's frame.
- **Generated-from footer** — at the bottom, list the source-of-truth files (e.g., `src/styles/tokens.ts`, `tailwind.config.js`) with the commit SHA the page was generated from. Makes the artifact provably current.

## What this pattern is *not* for

- **Comparing competing visual directions** — use Pattern 2 (Visual Design Directions) when the question is "which look should we pick", not "what does our current system look like". Pattern 7 documents one system; Pattern 2 stakes out multiple.
- **Exhaustive component documentation** — use Pattern 8 (Component Variants) when the goal is to render every state of a single component (default/hover/focus/disabled/loading × size × variant). Pattern 7 shows one representative stage per component; if a button has 32 states the reference should fork into a dedicated Pattern 8 page.
- **A storybook or playground** — if users need to manipulate props live, you've outgrown a static reference. Use a real Storybook, or build a Pattern 9 (Animation Sandbox) / Pattern 20 (Prompt Tuner) style editor with sliders and controls.
- **Onboarding new designers to the design philosophy** — Pattern 7 is a reference, not a tutorial. Pair it with a Pattern 14 (Feature Explainer) or Pattern 13 (Slide Deck) when you need to teach *why* the system is the way it is, not just *what* it contains.
