# Pattern 19 deep-dive: Feature flag editor

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the seed-data shape that drives the form, the data-attribute-checkbox toggle (visual state lives in CSS, source-of-truth lives in `:checked`), the dependency-warning logic that lights up rows when a prerequisite is off, the changed-since-initial dot, the live `update()` pass that re-decorates every row on every change, the diff/full-JSON exporters, and the copy-flash micro-interaction.

## The principle: the form *is* the state

A feature-flag editor is a form, not an app. Don't reach for a state library, don't keep a parallel JavaScript object that mirrors what the checkboxes already know. The checkboxes themselves are the source of truth — read them on every interaction, recompute everything else (diff, warnings, group counts, banner) from that snapshot, write the results back to the DOM. One `update()` function runs on every `change` event, and a frozen `INITIAL` snapshot taken at boot lets you compute what changed.

The other principle is *show the consequences as they happen*. When you flip a flag whose prerequisite is off, the row immediately gets a clay left-border, a warm tinted background, the requires-chip recolors, and the banner at the top appears with a count. When the change matches one already pending, a small clay dot appears next to the flag key. Every signal lands on or near the thing the user just touched, and the global summary in the sidebar stays accurate without effort.

## Page shell

Two columns: a vertical form column on the left, a sticky export sidebar on the right. A full-width warning banner spans both columns above the content, hidden by default. The whole thing is capped at 1080px and centered.

```html
<body>
<div class="wrap">

  <header>
    <div class="eyebrow">Birchline / editor / feature-flags</div>
    <h1>flags.production.json</h1>
    <p class="sub">A form-based editor for the production feature-flag config.
      Toggle flags, fix dependency warnings as they surface, then copy out
      only the lines that changed.</p>
  </header>

  <div class="layout">
    <div class="banner" id="banner">
      <span class="glyph">&#9888;</span>
      <span id="bannerText">1 flag is enabled without its prerequisite</span>
    </div>

    <div class="form-col" id="formCol"><!-- groups injected --></div>

    <aside class="sidebar">
      <div>
        <div class="side-label">Pending changes</div>
        <div class="side-count" id="sideCount">0 changed</div>
      </div>
      <pre class="diff" id="diff"><span class="empty">// no changes yet</span></pre>
      <div class="btn-stack">
        <button class="btn primary" id="copyDiff" disabled>Copy diff</button>
        <button class="btn ghost" id="copyJson">Copy full JSON</button>
        <button class="btn ghost" id="reset">Reset</button>
      </div>
    </aside>
  </div>

</div>
</body>
```

The title is the filename — `flags.production.json` — set in serif at 30px. That single piece of typography frames the whole tool: this isn't a settings dashboard, it's an editor for one specific file, and the buttons speak the same vocabulary (Copy diff, Copy full JSON). The eyebrow above it acts as a monospace breadcrumb.

## Root tokens and base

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
  max-width: 1080px;
  margin: 0 auto;
  padding: 48px 32px 64px;
}
```

Two clay tones live in the palette: `--clay` (`#D97757`) for accents (dot, left-border), and `--clay-d` (`#B85C3E`) for text on tinted backgrounds (banner text, `warn-n` count) where the brighter clay would lose contrast. Never run clay text on a clay-tinted background unless you switch to the darker shade.

## Header

```css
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
```

30px serif is smaller than Pattern 2's 38px — this is a working editor, not a landing page. The subtitle is capped at 600px so a long description doesn't run the full 1080 and force the eye to track too far.

## Two-column layout

```css
.layout {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 24px;
  align-items: start;
}
@media (max-width: 880px) {
  .layout { grid-template-columns: 1fr; }
  .sidebar { position: static !important; }
}
```

`align-items: start` is critical: it stops the sticky sidebar from being stretched to the form column's height, which would break `position: sticky` since the sidebar would have no slack to scroll within. At 880px the grid collapses, and `position: static !important` overrides the sticky positioning so the export panel doesn't sit awkwardly mid-page on a phone.

The fixed 320px sidebar is the right shape for a diff block: wide enough that lines like `+ "onboarding.workspace_templates": true` don't wrap, narrow enough not to dominate.

## Warning banner

```css
.banner {
  grid-column: 1 / -1;
  display: none;
  align-items: baseline;
  gap: 8px;
  padding: 10px 14px;
  border: 1.5px solid #E8C2AE;
  background: #F8E9E0;
  color: var(--clay-d);
  border-radius: 10px;
  font-size: 13px;
}
.banner.show { display: flex; }
.banner .glyph { font-size: 13px; line-height: 1; transform: translateY(1px); }
```

`grid-column: 1 / -1` makes the banner span both grid columns even though it's the first child of the layout — it acts as a header band above the form and sidebar. Hidden via `display: none` so it doesn't reserve space when empty; `.show` flips it on.

The warn glyph (`&#9888;`, ⚠) is nudged 1px down with `transform: translateY(1px)` because the warning character has a heavier visual weight at its top — `align-items: baseline` alone doesn't quite line it up with surrounding lowercase text. Symbol glyphs and prose almost never align out of the box; keep the nudge.

Banner tinting is deliberately stronger than row tinting — `#F8E9E0` background with `#E8C2AE` border vs. the row's `#FBF3EE` background with a clay left-stripe. The banner is the only thing in its strip and demands attention; row warnings live alongside many other rows and must be visible without shouting.

## Group panels

```css
.form-col { display: flex; flex-direction: column; gap: 16px; }
.group {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  overflow: hidden;
}
.group-head {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
  padding: 12px 18px 11px;
  border-bottom: 1.5px solid var(--gray-50);
  display: flex;
  justify-content: space-between;
  gap: 12px;
}
.group-head .name { color: var(--gray-800); }
.group-head .meta { letter-spacing: 0.04em; }
```

Each group is one white card; `overflow: hidden` clips the inner flag rows so their bottom borders don't bleed out of the rounded corner. The group head is monospace uppercase, with the area name (`ONBOARDING`) on the left and the live count (`4 flags, 2 on`) on the right. The two letter-spacings differ deliberately: 0.08em on the label reads as a section heading; 0.04em on the meta reads as a counter.

`.meta` text is filled in by `update()` — derived values never go into the markup, on principle.

## Flag rows

The row is the heart of the artifact. Three pieces: the toggle, the info column (key, optional rollout badge, description, optional requires-chip), and a small state machine on the row itself driven by classes — `.changed` shows the dot, `.warn` lights up the left-border and tints the background.

```css
.flag {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 14px 18px;
  border-bottom: 1px solid var(--gray-50);
  border-left: 3px solid transparent;
  transition: border-left-color 140ms ease, background 140ms ease;
}
.flag:last-child { border-bottom: none; }
.flag.warn {
  border-left-color: var(--clay);
  background: #FBF3EE;
}

.flag-info { flex: 1; min-width: 0; }
.flag-key {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--gray-800);
  display: flex;
  align-items: center;
  gap: 7px;
  flex-wrap: wrap;
}
```

`align-items: flex-start` keeps the toggle at the top when a description wraps to two lines. `min-width: 0` on the info column lets flexbox shrink it below its intrinsic min-content width so a very long unbroken key can't squeeze the toggle.

The 3px transparent left-border is always there, just invisible — when `.warn` is applied, only the *color* changes, so the row text doesn't shift right by 3px when a warning appears. Same idea for the dot: `display: none` toggled to `inline-block`, with the gap on `.flag-key` constant either way.

```css
.dot {
  display: none;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--clay);
  flex: none;
}
.flag.changed .dot { display: inline-block; }
.rollout {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.03em;
  color: var(--gray-500);
  background: var(--gray-50);
  border: 1px solid var(--gray-200);
  border-radius: 999px;
  padding: 1px 7px 2px;
}
.flag-desc {
  color: var(--gray-500);
  font-size: 12.5px;
  margin-top: 2px;
}
```

A few small details to preserve:

- The dot is clay, not olive — "changed" is unsettled-pending, not positive-success. Olive is reserved for the toggle's on state and the diff's `+` lines; clay covers anything in the unsettled middle.
- `padding: 1px 7px 2px` on the rollout badge (and `2px 9px 3px` on the requires-chip) is asymmetric because monospace digits sit slightly above the visual midline.
- The description sits at 12.5px — half a pixel smaller than the body, a full pixel smaller than the flag key, so the eye reads key first.

### The requires-chip

```css
.req-chip {
  display: inline-flex;
  align-items: baseline;
  gap: 5px;
  margin-top: 7px;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  background: var(--gray-50);
  border: 1px solid var(--gray-200);
  border-radius: 999px;
  padding: 2px 9px 3px;
}
.req-chip .warn-glyph { display: none; }
.flag.warn .req-chip {
  color: var(--clay-d);
  background: #F8E1D5;
  border-color: #E8C2AE;
}
.flag.warn .req-chip .warn-glyph { display: inline; }
```

In its calm state the requires-chip is a quiet neutral pill — "requires onboarding.checklist_v2". When the row goes into warning, three things change at once: chip recolors to `--clay-d`, background fills with `#F8E1D5`, and the hidden `&#9888;` warn-glyph inside the chip becomes `display: inline`. The glyph is always present in markup; the row class controls rendering. Pure CSS state, no DOM work in the warning path.

## The toggle switch

The toggle is a `<label>` wrapping a real `<input type="checkbox">` whose visual is entirely a styled track sibling. The input itself is invisible but covers the whole 38×22 area for click and keyboard input.

```css
.toggle {
  position: relative;
  flex: none;
  width: 38px;
  height: 22px;
  margin-top: 1px;
}
.toggle input {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  margin: 0;
  opacity: 0;
  cursor: pointer;
}
.toggle .track {
  position: absolute;
  inset: 0;
  background: var(--gray-200);
  border-radius: 999px;
  transition: background 160ms ease;
  pointer-events: none;
}
.toggle .track::after {
  content: "";
  position: absolute;
  top: 3px;
  left: 3px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--white);
  box-shadow: 0 1px 2px rgba(20,20,19,0.18);
  transition: transform 160ms ease;
}
.toggle input:checked + .track { background: var(--olive); }
.toggle input:checked + .track::after { transform: translateX(16px); }
.toggle input:focus-visible + .track {
  outline: 2px solid var(--slate);
  outline-offset: 2px;
}
```

A few decisions to preserve:

- **Real checkbox, not a div with a click handler** — keyboard Space/Enter for free, screen readers announce checkbox role, and form state reads cleanly via `querySelectorAll('input[type=checkbox]')`. `aria-label` on the input names the flag.
- **`opacity: 0` not `display: none`** — a hidden input is unreachable by Tab. Layering it over the visual track makes clicks anywhere on the toggle hit the input, and focus styles apply via `:focus-visible + .track`.
- **Thumb is a `::after` on the track, not its own element** — one fewer node, and `translateX(16px)` works cleanly: 38px track, 16px thumb, 3px left inset, so the thumb travels from `left: 3px` to `left: 19px`. 6px gaps on either side balance visually.
- **`pointer-events: none` on the track** — clicks pass through to the input. Without this the track swallows events and the toggle only flips when you happen to click clear of it.
- **160ms ease, not the usual 200-300ms** — toggles want to feel snappy because users flip several in a row. The value also matches the row's 140ms warning transition closely enough that everything lands at once.
- **Olive on, gray off** — the on color matches the diff's `+` lines: green-ish things have been changed-to-on.

## Sidebar — counts, diff, buttons

```css
.sidebar {
  position: sticky;
  top: 24px;
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  padding: 18px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.side-label {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-500);
}
.side-count {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  letter-spacing: -0.01em;
}
.side-count .warn-n { color: var(--clay-d); }
.side-count .sep { color: var(--gray-200); margin: 0 4px; }
```

The count line treats the numbers as headline copy (serif, 19px) with a clay warn-n span when warnings exist and a faint `&middot;` separator between "3 changed" and "1 warning". The separator in `var(--gray-200)` stays subordinate so the eye lands on the numbers first.

```css
.diff {
  margin: 0;
  font-family: var(--mono);
  font-size: 12px;
  line-height: 1.7;
  background: var(--gray-50);
  border: 1px solid var(--gray-200);
  border-radius: 8px;
  padding: 12px 14px;
  overflow-x: auto;
  max-height: 320px;
  overflow-y: auto;
  white-space: pre;
}
.diff .minus { color: var(--gray-500); }
.diff .plus { color: var(--olive); }
.diff .empty { color: var(--gray-500); }
```

The diff is a `<pre>` with `white-space: pre` (no wrapping) and both axes scrollable: `overflow-x: auto` for long lines, `overflow-y: auto` capped at 320px so a 20-flag diff doesn't push the buttons off-screen.

Minus lines are gray, plus lines olive — *not* red-and-green, because clay is already carrying warning and pending semantics elsewhere on the page. Gray for removed values reads as "old value fading out" without sounding like a problem.

```css
.btn {
  display: block;
  width: 100%;
  border: none;
  border-radius: 999px;
  font-family: var(--mono);
  font-size: 12px;
  padding: 9px 16px;
  cursor: pointer;
  text-align: center;
  transition: background 140ms ease, color 140ms ease, border-color 140ms ease;
}
.btn.primary {
  background: var(--slate);
  color: var(--ivory);
}
.btn.primary:hover:not(:disabled) { background: var(--gray-800); }
.btn.primary:disabled {
  background: var(--gray-200);
  color: var(--gray-500);
  cursor: not-allowed;
}
.btn.primary.copied { background: var(--olive); }
.btn.ghost {
  background: transparent;
  color: var(--gray-800);
  border: 1.5px solid var(--gray-200);
}
.btn.ghost:hover { border-color: var(--gray-500); }
.btn.ghost.copied { border-color: var(--olive); color: var(--olive); }
.btn-stack { display: flex; flex-direction: column; gap: 8px; }
```

Pill buttons (999px radius) feel right at this scale — the form is already dense with rectangles (group cards, rows, chips, diff block), so buttons differentiate by shape. Primary is slate-on-ivory, flipping to olive on `.copied`; ghosts swap their gray border to olive when copied. The `:disabled` state on Copy diff is essential — when nothing has changed nothing is copyable, and the gray background plus `cursor: not-allowed` tells the user before they click.

## The seed data

```javascript
const GROUPS = [
  {
    id: "onboarding",
    label: "Onboarding",
    flags: [
      { key: "onboarding.checklist_v2",
        desc: "New three-step setup checklist replacing the modal tour.",
        on: true },
      { key: "onboarding.invite_nudge",
        desc: "Nudge owners to invite teammates after creating their first project.",
        on: true },
      { key: "onboarding.workspace_templates",
        desc: "Offer prebuilt workspace templates during signup.",
        on: false, requires: "onboarding.checklist_v2" },
      { key: "onboarding.skip_email_verify",
        desc: "Let SSO-domain users in before email verification completes.",
        on: false }
    ]
  },
  {
    id: "sync",
    label: "Sync engine",
    flags: [
      { key: "sync.delta_compression",
        desc: "Send field-level deltas instead of full document snapshots.",
        on: true },
      { key: "sync.offline_queue_v2",
        desc: "Persist offline edits to IndexedDB and replay on reconnect.",
        on: false, requires: "sync.delta_compression" },
      { key: "sync.presence_cursors",
        desc: "Show live collaborator cursors in board and doc views.",
        on: true },
      { key: "sync.conflict_banner",
        desc: "Surface a merge banner instead of silently last-write-wins.",
        on: false, requires: "sync.offline_queue_v2" },
      { key: "sync.binary_ws_frames",
        desc: "Switch the realtime channel to binary WebSocket frames.",
        on: false, rollout: 10 }
    ]
  },
  {
    id: "billing",
    label: "Billing",
    flags: [
      { key: "billing.usage_meter",
        desc: "Show per-seat usage meter on the workspace billing page.",
        on: false },
      { key: "billing.annual_discount_banner",
        desc: "Promote the annual-plan discount in the upgrade flow.",
        on: true },
      { key: "billing.proration_preview",
        desc: "Preview the prorated charge before confirming a plan change.",
        on: false, requires: "billing.usage_meter" },
      { key: "billing.dunning_emails_v3",
        desc: "Use the rewritten dunning sequence with a 14-day grace window.",
        on: true, rollout: 25 }
    ]
  },
  {
    id: "internal",
    label: "Internal",
    flags: [
      { key: "internal.shadow_traffic",
        desc: "Mirror 1% of API traffic to the staging cluster for diffing.",
        on: false },
      { key: "internal.query_tracing",
        desc: "Attach OpenTelemetry spans to every Postgres query.",
        on: true },
      { key: "internal.kill_switch_ui",
        desc: "Expose the emergency kill-switch panel in the admin console.",
        on: true, requires: "internal.query_tracing" }
    ]
  }
];
```

Four groups, sixteen flags. Each flag has `key`, `desc`, `on` — that's the minimum. Optional `requires` (prerequisite key) and `rollout` (percent badge). Descriptions read like one-line release notes, specific enough to remind you what the flag does without opening the codebase. When adapting this artifact, spend your writing effort here.

`INITIAL` is captured right after data load, before render, so it's the on-disk baseline the diff is computed against:

```javascript
const FLAGS = {};
const INITIAL = {};
GROUPS.forEach(g => g.flags.forEach(f => {
  FLAGS[f.key] = f;
  INITIAL[f.key] = f.on;
}));
```

`FLAGS` is a flat keyed lookup for the full flag record; `INITIAL` is the frozen on-disk boolean — just what `state[key] !== INITIAL[key]` needs.

## Building the form

```javascript
const formCol   = document.getElementById("formCol");
const banner    = document.getElementById("banner");
const bannerTxt = document.getElementById("bannerText");
const sideCount = document.getElementById("sideCount");
const diffEl    = document.getElementById("diff");
const copyDiffBtn = document.getElementById("copyDiff");
const copyJsonBtn = document.getElementById("copyJson");
const resetBtn    = document.getElementById("reset");

function esc(s) {
  return String(s).replace(/[&<>"]/g, c =>
    ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[c]));
}

function buildForm() {
  formCol.innerHTML = "";
  for (const g of GROUPS) {
    const panel = document.createElement("section");
    panel.className = "group";
    panel.dataset.group = g.id;

    const head = document.createElement("div");
    head.className = "group-head";
    head.innerHTML =
      '<span class="name">' + esc(g.label) + '</span>' +
      '<span class="meta" data-meta></span>';
    panel.appendChild(head);

    for (const f of g.flags) {
      const row = document.createElement("div");
      row.className = "flag";
      row.dataset.key = f.key;

      const rolloutBadge = (typeof f.rollout === "number")
        ? '<span class="rollout">' + f.rollout + '%</span>'
        : "";

      const reqChip = f.requires
        ? '<div class="req-chip"><span class="warn-glyph">&#9888;</span>' +
          '<span>requires ' + esc(f.requires) + '</span></div>'
        : "";

      row.innerHTML =
        '<label class="toggle">' +
          '<input type="checkbox" data-key="' + esc(f.key) + '"' +
            (f.on ? " checked" : "") +
            ' aria-label="' + esc(f.key) + '">' +
          '<span class="track"></span>' +
        '</label>' +
        '<div class="flag-info">' +
          '<div class="flag-key"><span class="dot"></span>' +
            '<span>' + esc(f.key) + '</span>' + rolloutBadge +
          '</div>' +
          '<div class="flag-desc">' + esc(f.desc) + '</div>' +
          reqChip +
        '</div>';

      panel.appendChild(row);
    }
    formCol.appendChild(panel);
  }
}
```

Build runs once. After that the DOM is stable — `update()` only toggles classes and edits text. Static structure, dynamic classes. Rebuilding inputs on every change would lose focus and feel terrible.

`esc()` escapes the four HTML-sensitive characters before any string lands in `innerHTML`. The flag data is static here, but the helper means a live data source (e.g., a pasted JSON blob) is already safe.

The warn-glyph lives inside the req-chip markup permanently, hidden by `.req-chip .warn-glyph { display: none }` and flipped to `display: inline` when the row gets `.warn`. The build pass doesn't need to know about warnings at all.

## State, diff, JSON

```javascript
function currentState() {
  const state = {};
  formCol.querySelectorAll("input[type=checkbox]").forEach(cb => {
    state[cb.dataset.key] = cb.checked;
  });
  return state;
}

function computeDiff(state) {
  const lines = [];
  for (const g of GROUPS) {
    for (const f of g.flags) {
      if (state[f.key] !== INITIAL[f.key]) {
        lines.push({ key: f.key, from: INITIAL[f.key], to: state[f.key] });
      }
    }
  }
  return lines;
}

function diffText(lines) {
  return lines.map(l =>
    '- "' + l.key + '": ' + l.from + '\n' +
    '+ "' + l.key + '": ' + l.to
  ).join("\n");
}

function fullJson(state) {
  // grouped, ordered, pretty-printed — what you'd actually paste into the file
  let out = "{\n";
  GROUPS.forEach((g, gi) => {
    g.flags.forEach((f, fi) => {
      const last = gi === GROUPS.length - 1 && fi === g.flags.length - 1;
      out += '  "' + f.key + '": ' + state[f.key] + (last ? "" : ",") + "\n";
    });
  });
  out += "}";
  return out;
}
```

`currentState()` reads the DOM. It's called from `update()` and from each clipboard handler — never cached. Cheap enough that there's no reason to memoize and clear simpler to reason about.

`computeDiff()` walks the groups in order (so the diff text appears in the same order as the form) and emits a record only when the current checkbox disagrees with `INITIAL`. The records carry both the from and to values, so `diffText()` can render proper unified-style minus-plus pairs.

`fullJson()` produces the whole config in the same key order as the groups, comma-terminated except the last line. The comment in the source — *"what you'd actually paste into the file"* — is the entire point: this is shaped to drop into a real `flags.production.json`, not to be machine-parsed. `JSON.stringify(state, null, 2)` would sort keys alphabetically and lose the group ordering, which is why the function is hand-rolled.

## The update pass — the whole live loop

This is the function that runs on every checkbox change. It reads state, recomputes per-row decorations and per-group counts, rebuilds the diff block, updates the sidebar count line, and shows or hides the banner. One pass; no event delegation tangle.

```javascript
function update() {
  const state = currentState();
  let warnCount = 0;

  // per-row decorations
  for (const g of GROUPS) {
    let onCount = 0;
    for (const f of g.flags) {
      const row = formCol.querySelector('.flag[data-key="' + CSS.escape(f.key) + '"]');
      const on = state[f.key];
      if (on) onCount++;

      const changed = on !== INITIAL[f.key];
      row.classList.toggle("changed", changed);

      let warn = false;
      if (f.requires && on && !state[f.requires]) warn = true;
      row.classList.toggle("warn", warn);
      if (warn) warnCount++;
    }
    const meta = formCol.querySelector(
      '.group[data-group="' + g.id + '"] [data-meta]');
    meta.textContent = g.flags.length + " flags, " + onCount + " on";
  }

  // diff + sidebar
  const lines = computeDiff(state);
  if (lines.length === 0) {
    diffEl.innerHTML = '<span class="empty">// no changes yet</span>';
    copyDiffBtn.disabled = true;
  } else {
    diffEl.innerHTML = lines.map(l =>
      '<span class="minus">- "' + esc(l.key) + '": ' + l.from + '</span>\n' +
      '<span class="plus">+ "' + esc(l.key) + '": ' + l.to + '</span>'
    ).join("\n");
    copyDiffBtn.disabled = false;
  }

  sideCount.innerHTML =
    lines.length + " changed" +
    '<span class="sep">&middot;</span>' +
    '<span class="' + (warnCount ? "warn-n" : "") + '">' +
      warnCount + " warning" + (warnCount === 1 ? "" : "s") +
    "</span>";

  // banner
  if (warnCount > 0) {
    bannerTxt.textContent =
      warnCount === 1
        ? "1 flag is enabled without its prerequisite"
        : warnCount + " flags are enabled without their prerequisites";
    banner.classList.add("show");
  } else {
    banner.classList.remove("show");
  }
}
```

Several details to respect when adapting:

- **`CSS.escape(f.key)`** — flag keys contain dots (`onboarding.checklist_v2`), which are valid CSS class selectors. Without `CSS.escape`, the selector `.flag[data-key="onboarding.checklist_v2"]` would still match because the dot is inside quoted attribute syntax — but if you ever feed in a key with a quote, slash, or unusual character, `CSS.escape` saves you. Cheap insurance.
- **Dependency check direction** — `if (f.requires && on && !state[f.requires])`. A flag is in warning only when it itself is on *and* its prerequisite is off. Turning off a flag never warns; turning on a prerequisite never warns. The warning is always "you have a dependent on without its parent", never the reverse, because that's the only state that produces a broken runtime.
- **Per-group counts updated in-place** — `meta.textContent = g.flags.length + " flags, " + onCount + " on"`. Single text-node rewrite, no innerHTML, no flicker.
- **Singular vs plural** — `warnCount === 1 ? "warning" : "warnings"` and similarly for the banner. Worth doing right; the eye catches "1 warnings" instantly and trust drops.
- **`copyDiffBtn.disabled` is set in two branches** — the empty branch disables, the non-empty enables. Forgetting one would leave the button stuck after a reset, since `update()` is also called from the reset handler.

## Clipboard and the copy-flash

```javascript
function flash(btn, label) {
  const orig = btn.textContent;
  btn.textContent = label;
  btn.classList.add("copied");
  btn.disabled = true;
  setTimeout(() => {
    btn.textContent = orig;
    btn.classList.remove("copied");
    btn.disabled = false;
    update(); // restore disabled state on copyDiff if needed
  }, 1200);
}

function writeClipboard(text) {
  if (navigator.clipboard && navigator.clipboard.writeText) {
    return navigator.clipboard.writeText(text);
  }
  // fallback for file:// contexts without clipboard permission
  const ta = document.createElement("textarea");
  ta.value = text;
  ta.style.position = "fixed";
  ta.style.left = "-9999px";
  document.body.appendChild(ta);
  ta.select();
  try { document.execCommand("copy"); } catch (e) { /* ignore */ }
  document.body.removeChild(ta);
  return Promise.resolve();
}

copyDiffBtn.addEventListener("click", () => {
  const lines = computeDiff(currentState());
  if (!lines.length) return;
  writeClipboard(diffText(lines)).then(() => flash(copyDiffBtn, "Copied ✓"));
});

copyJsonBtn.addEventListener("click", () => {
  writeClipboard(fullJson(currentState())).then(() => flash(copyJsonBtn, "Copied ✓"));
});

resetBtn.addEventListener("click", () => {
  formCol.querySelectorAll("input[type=checkbox]").forEach(cb => {
    cb.checked = INITIAL[cb.dataset.key];
  });
  update();
});

formCol.addEventListener("change", e => {
  if (e.target.matches("input[type=checkbox]")) update();
});
```

The flash is the affordance that confirms a copy without a toast or modal. 1200ms is the right duration: long enough that the eye has time to register "Copied ✓" but short enough that a user pasting and coming back finds the button ready to copy again. The trailing `update()` call inside the timeout matters specifically for Copy diff — between flash start and flash end, the user might have hit Reset, in which case the button should snap back to its disabled state rather than remain enabled.

The clipboard write has a fallback path for `file://` contexts where `navigator.clipboard` may not be available. The artifact is meant to work when opened straight off disk, so the off-screen textarea trick is worth keeping even though most modern contexts will hit the async path.

The form-level change handler uses `e.target.matches("input[type=checkbox]")` rather than per-checkbox listeners — one delegated listener, survives any future re-builds of the form, and avoids attaching handlers to every node.

```javascript
buildForm();
update();
```

Boot is two lines. Build the form once with the seed data, run the update pass once to set initial group counts and the "no changes yet" diff placeholder. Everything thereafter is driven by user input.

## Common variations on this pattern

- **More flag attributes** — add a `description` link to a doc, an `owner` mono-tag, a `lastChanged` timestamp. Slot them into the `.flag-info` column above or below the description; keep the toggle on the left, keep the row height comfortable when description wraps.
- **Conditional groups** — if your config is multi-environment, add an "Env: staging / production" seg-control (see Pattern 2) to the header, and gate `GROUPS` content by env. `INITIAL` becomes per-env.
- **Search and filter** — for configs over ~30 flags, a search box above the form-col that hides non-matching rows via `display: none`. Keep group cards expanded but empty-state them with "(no matches)" when filtered out entirely.
- **History panel** — replace the diff block with a tabbed sidebar that toggles between "Diff" and "History" (last N changes from a backend). The button stack stays the same shape.
- **Server-backed save** — swap "Copy diff" for "Save" that POSTs the diff and disables until the response, then re-snapshots `INITIAL` to the new state. The flash micro-interaction extends naturally to "Saving…" → "Saved ✓".

## What this pattern is *not* for

- **Free-form configuration** — use Pattern 20 (Prompt Tuner) when the fields are textareas with variable interpolation, not booleans. Toggles only make sense for binary state.
- **Workflow-style decisions across many items** — use Pattern 18 (Ticket Triage Board) when items need to be sorted into columns rather than flipped between two states. Drag-and-drop expresses ordering and grouping; toggles don't.
- **Read-only audit views** — if there's no edit affordance, drop the toggles and the sidebar entirely and use Pattern 7 (Living Design System) or Pattern 8 (Component Variants) as templates for laying out the values.
- **Tuning continuous parameters** — durations, distances, easing curves want sliders, not toggles. Use Pattern 9 (Animation Sandbox).
