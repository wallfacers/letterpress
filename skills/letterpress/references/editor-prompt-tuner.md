# Pattern 20 deep-dive: Prompt tuner

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the two-panel editor/preview split, the contenteditable highlighter that re-renders slot pills on every keystroke without losing the caret, the `{{double_brace}}` slot grammar plus the `KNOWN_SLOTS` allowlist that separates real fields from typos, the legend chip strip, the three sample tickets with per-plan colored pills, the live token counter, the copy-prompt button with its olive success state, and the plain-text paste/Enter handlers that keep the editor's DOM clean.

## The principle: tune by watching, not by spec'ing

Prompt engineering is empirical. You write a sentence, ask "does this hold up on the angry customer? the cheerful one? the new-user one?", rewrite, repeat. The natural rendering of this work is a split pane: the template on the left, a handful of representative inputs on the right, both moving together in real time. Anything slower than per-keystroke — a "Run preview" button, a debounce delay — breaks the loop, because the cost of a tweak should be lower than the cost of forming an opinion about whether the tweak helped.

The canonical example (Birchline's support reply prompt) puts three sample tickets next to a single template with `{{customer_name}}`, `{{plan_tier}}`, `{{ticket_subject}}`, `{{ticket_body}}`, and `{{tone}}` slots: a confused free-plan user, a frustrated team customer, a brisk studio billing request. The preview substitutes the values verbatim for each ticket but keeps the substitution *visible*, wrapping every filled value in a subtle inset box so you still read the template's shape through it. When tuning copy you need to see both the words and the structure at once.

## Page shell

Three parts: a small `header` with eyebrow + h1 + sub, a sticky toolbar with the copy/reset buttons, and a two-column grid with the editor on the left (slightly wider) and the preview on the right.

```html
<body>
<div class="wrap">

  <header>
    <div class="eyebrow">Birchline / editor / prompt-tuner</div>
    <h1>Support reply draft prompt</h1>
    <p class="sub">Edit the system prompt on the left and watch three real sample tickets re-render the filled template on the right, live as you type. When it reads well across all three moods, copy the template out.</p>
  </header>

  <div class="toolbar">
    <button id="copyBtn" class="btn-primary">Copy prompt</button>
    <button id="resetBtn" class="btn-ghost">Reset</button>
    <div class="spacer"></div>
    <div class="hint">slots use <strong>{{double_brace}}</strong> syntax</div>
  </div>

  <div class="cols">

    <!-- left -->
    <section class="panel">
      <div class="ed-toolbar">
        <span class="ed-label">Template</span>
        <div class="spacer"></div>
        <span id="counter" class="counter">0 chars · ~0 tokens</span>
      </div>
      <div id="editor" class="editor" contenteditable="true" spellcheck="false" autocapitalize="off" autocorrect="off"></div>
      <div class="legend">
        <div class="legend-label">Available slots</div>
        <div id="legendChips" class="legend-chips"></div>
      </div>
    </section>

    <!-- right -->
    <section class="panel preview-panel">
      <div class="preview-head">Live preview · 3 sample tickets</div>
      <div id="samples"></div>
    </section>

  </div>

  <footer>Highlighted slots fill from each sample's ticket fields. Anything underlined in dashed clay isn't a known field and will pass through unfilled.</footer>

</div>
```

The wrap is capped at 1180px so the prose on the left stays scannable and the previews on the right don't get diluted to thin strips. The sub copy explicitly names the loop the user is in ("watch three real sample tickets re-render … live as you type"); the artifact's job is to make the second half of that sentence visibly true.

```css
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
  max-width: 640px;
}
```

## The sticky toolbar

The toolbar holds the two actions that have to be reachable at any scroll depth: **Copy prompt** (the primary outcome) and **Reset** (escape hatch), with a right-aligned hint about the syntax. It sticks to the top so once you've scrolled the editor into view, the actions still float above.

Two button shapes, both pill-radius (`999px`), differentiated only by fill. The primary is slate-on-ivory; the ghost has no fill and a thin gray border. Both transition softly on hover and depress 1px on `:active` for tactile feedback.

```css
.toolbar {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  gap: 10px;
  background: var(--ivory);
  padding: 10px 0 14px;
  margin-bottom: 6px;
  border-bottom: 1px solid var(--gray-200);
}
.toolbar .spacer { flex: 1; }
.toolbar .hint {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  letter-spacing: 0.02em;
}
button {
  font-family: var(--mono);
  font-size: 12px;
  cursor: pointer;
  -webkit-appearance: none;
  appearance: none;
}
.btn-primary {
  background: var(--slate);
  color: var(--ivory);
  border: 1.5px solid var(--slate);
  border-radius: 999px;
  padding: 9px 16px;
  transition: background 140ms ease, transform 80ms ease;
}
.btn-primary:hover { background: var(--gray-800); }
.btn-primary:active { transform: translateY(1px); }
.btn-primary.copied { background: var(--olive); border-color: var(--olive); }
.btn-ghost {
  background: transparent;
  color: var(--gray-800);
  border: 1.5px solid var(--gray-200);
  border-radius: 999px;
  padding: 8px 15px;
  transition: border-color 140ms ease, color 140ms ease;
}
.btn-ghost:hover { border-color: var(--gray-500); color: var(--slate); }
```

`.copied` is the state worth noticing: after a successful copy the primary button flips to olive (the design system's "positive" token) and its label becomes `Copied ✓` for 1.2s. The change rides the same `background` transition as hover, so it lands as calm acknowledgement rather than a flash. Olive over a brighter green keeps it in register — confirmation without celebration.

## Two-column layout

The split is intentionally lopsided. The editor pane gets `1.1fr`, the preview gets `1fr`, because the editor needs room for soft-wrapping monospace lines without forced breaks, while the preview's three cards stack vertically anyway:

```css
.cols {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
  gap: 24px;
  align-items: start;
  margin-top: 18px;
}
@media (max-width: 880px) {
  .cols { grid-template-columns: 1fr; }
}

.panel {
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 12px;
  overflow: hidden;
}
```

`minmax(0, …)` on both columns is the load-bearing detail: it tells Grid that either column may shrink below its content's intrinsic width, which prevents long unbroken pasted strings on the right from blowing the layout wider than the wrap. `align-items: start` keeps the two panels top-aligned even when one outgrows the other (which the right one will, as each ticket re-renders to varying body lengths). At 880px the split collapses to a single column — below that breakpoint, side-by-side previews stop earning their keep.

## Left panel: the editor

The left panel has three horizontal stripes inside its rounded container: the toolbar (label + counter), the editor body, and the legend (slot chips). The container's `overflow: hidden` means the inner stripes round naturally to its 12px radius without per-stripe corner handling. The character/token counter on the right is a tiny mono pill with `font-variant-numeric: tabular-nums` so digits don't dance as the count climbs. The token estimate uses `Math.round(chars / 4.2)` — a rough rule-of-thumb (English averages roughly 4 chars per token in BPE tokenizers, padded a hair for whitespace); the `~` prefix keeps it honest.

```css
.ed-toolbar {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 11px 16px;
  border-bottom: 1.5px solid var(--gray-200);
  background: var(--gray-50);
}
.ed-label {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.1em;
  color: var(--gray-500);
  text-transform: uppercase;
}
.ed-toolbar .spacer { flex: 1; }
.counter {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-800);
  background: var(--white);
  border: 1.5px solid var(--gray-200);
  border-radius: 999px;
  padding: 3px 10px;
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}
```

### The contenteditable editor and slot pills

The editor is a `contenteditable` div, not a `<textarea>`, because we need to render inline `<span>` highlights for slot pills inside live text. CSS tunes the div to *behave* like a textarea: monospace, generous line-height, `white-space: pre-wrap` so explicit `\n` characters render as new lines without inserting `<br>`s, `word-break: break-word` so long unbroken URLs don't blow the column. `caret-color: var(--clay)` is a small high-payoff detail — a warm orange cursor over slate text makes the active position visible at a glance. The native focus outline is removed because the panel's own border carries focus context (and a default blue would clash with the palette). `spellcheck="false" autocapitalize="off" autocorrect="off"` on the element matter for prompt editing — you don't want the browser quietly correcting `{{customer_name}}`.

Two flavors of slot styling. `.slot` is the calm, oat-filled pill for known fields. `.slot.warn` signals "this looks like a slot but it isn't in `KNOWN_SLOTS`" with a clay tint and a dashed clay underline borrowed from spellcheckers — reads as "something's off" without the louder solid-red error treatment. `text-underline-offset: 3px` lifts the dashes off descenders so they stay readable in mono.

```css
.editor {
  font-family: var(--mono);
  font-size: 13px;
  line-height: 1.7;
  padding: 18px;
  min-height: 360px;
  white-space: pre-wrap;
  word-break: break-word;
  background: var(--white);
  color: var(--slate);
  outline: none;
  caret-color: var(--clay);
  tab-size: 2;
}
.editor:focus-visible { outline: none; }
.slot {
  background: var(--oat);
  color: var(--clay-d);
  border-radius: 4px;
  padding: 0 3px;
  font-weight: 600;
}
.slot.warn {
  background: rgba(217, 119, 87, 0.14);
  color: var(--clay-d);
  text-decoration: underline dashed var(--clay) 1.5px;
  text-underline-offset: 3px;
}
```

### The legend strip

Below the editor sits a strip of chips listing every known slot. This serves two purposes: as a reference (so you don't have to remember the field names) and as a vocabulary signal (so a slot you didn't see chipped here is *probably* a typo, even before you scroll up and see the dashed warning).

```css
.legend {
  border-top: 1.5px solid var(--gray-200);
  padding: 12px 16px 14px;
  background: var(--gray-50);
}
.legend-label {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--gray-500);
  margin-bottom: 8px;
}
.legend-chips { display: flex; flex-wrap: wrap; gap: 6px; }
.chip {
  font-family: var(--mono);
  font-size: 11px;
  background: var(--oat);
  color: var(--clay-d);
  border-radius: 4px;
  padding: 2px 7px;
  font-weight: 600;
}
```

The chips use the same oat/clay-d palette as the in-editor `.slot` pills, so the eye reads them as "the same kind of thing, just listed here for reference". Wrapping with `flex-wrap: wrap; gap: 6px` lets the strip relax onto two lines if the variable set grows, without overflowing the panel.

## Right panel: the previews

The preview panel renders one card per sample, stacked vertically with a 14px gap so scan order matches data order. Each card mirrors the editor panel's shape — rounded rectangle, 1.5px gray-200 border, gray-50 header strip — so the two columns rhyme visually. Inside each card sits a small header with the sample label, the customer name in serif (a deliberate tonal shift: serif reads as "this is a person, not a UI label"), and the plan badge on the right.

```css
.preview-panel { padding: 16px; display: flex; flex-direction: column; gap: 14px; }
.preview-head {
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--gray-500);
  padding: 0 2px 2px;
}
.sample {
  border: 1.5px solid var(--gray-200);
  border-radius: 10px;
  overflow: hidden;
}
.sample-head {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 9px 13px;
  border-bottom: 1.5px solid var(--gray-200);
  background: var(--gray-50);
}
.badge {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.08em;
  color: var(--gray-500);
}
.cust {
  font-family: var(--serif);
  font-size: 14px;
  font-weight: 500;
  letter-spacing: -0.005em;
}
.sample-head .spacer { flex: 1; }
```

The plan badge is a pill that flips fill by tier: Free is the neutral default (white background, gray border); Team is oat + clay text (a step up in warmth); Studio is olive + ivory (the highest-attention treatment, reserved for the most engaged tier). The `.free` variant is the unadorned base class — leaving it as implicit default keeps the three together as a *ladder* rather than three unrelated colors. When you adapt this pattern for a different domain (severity tiers, deploy environments), preserve the convention: lowest tier inherits the base, each step up adds palette intensity in the same direction.

```css
.plan {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  border-radius: 999px;
  padding: 2px 8px;
  border: 1.5px solid var(--gray-200);
  color: var(--gray-800);
  background: var(--white);
}
.plan.team   { background: var(--oat);   border-color: var(--oat);   color: var(--clay-d); }
.plan.studio { background: var(--olive); border-color: var(--olive); color: var(--ivory); }
```

The body of each sample uses the same monospace as the editor (so the reader compares like-for-like) with `white-space: pre-wrap` to preserve template newlines. Filled values get a subtle inset-shadow border + gray-50 fill — enough to read as "this came from data" without fighting the surrounding prose. `box-shadow: inset` instead of `border` matters because inline `border`s break across line wraps in browser-specific ways; an inset shadow renders one clean outline per line fragment.

`.missing` mirrors the editor's `.slot.warn` — same clay tint, same warning tone — so the lineage is: typo in editor (clay warn pill) → unsubstituted hole in preview (clay missing pill). Both eyes track the same color when something's wrong.

```css
.rendered {
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.6;
  color: var(--gray-800);
  white-space: pre-wrap;
  word-break: break-word;
  padding: 12px 13px 14px;
}
.filled {
  background: var(--gray-50);
  border-radius: 3px;
  padding: 0 2px;
  box-shadow: inset 0 0 0 1px var(--gray-200);
}
.missing {
  background: rgba(217, 119, 87, 0.12);
  color: var(--clay-d);
  border-radius: 3px;
  padding: 0 2px;
  font-weight: 600;
}
footer {
  margin-top: 36px;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--gray-500);
  letter-spacing: 0.02em;
}
```

## The data

Three samples and a default template, all in plain JS objects at the top of the script. The samples are deliberately diverse — a confused free-plan beginner, a frustrated paying-customer outage, a brisk billing housekeeping request — to exercise the prompt's tonal range. If the template reads well across all three, it'll probably read well across the real distribution too.

```javascript
var DEFAULT_TEMPLATE =
'You are a support agent for Birchline, a project workspace for small teams.\n' +
'\n' +
'A customer named {{customer_name}} on the {{plan_tier}} plan wrote in about:\n' +
'"{{ticket_subject}}"\n' +
'\n' +
'Their message:\n' +
'{{ticket_body}}\n' +
'\n' +
'Write a reply that is {{tone}}, no more than 120 words, and ends with a single concrete next step.\n' +
'Never promise a refund without escalating. Sign off as "The Birchline team."';

var SAMPLES = [
  {
    label: 'SAMPLE 1',
    planClass: 'free',
    data: {
      customer_name: 'Priya N.',
      plan_tier: 'Free',
      ticket_subject: 'Where did my board go?',
      ticket_body: 'Hi — I made a board yesterday called "Spring launch" with my coworker and today I can’t find it anywhere. I’m new to Birchline and I’m not sure if I deleted it by accident or if I’m just looking in the wrong place. Can you help?',
      tone: 'warm and patient'
    }
  },
  {
    label: 'SAMPLE 2',
    planClass: 'team',
    data: {
      customer_name: 'Marcus D.',
      plan_tier: 'Team',
      ticket_subject: 'Sync keeps dropping comments',
      ticket_body: 'This is the third time this week. I leave comments on cards from my laptop, switch to my phone on the train, and they’re gone. My team thinks I’m ignoring them. We pay for 14 seats and this is genuinely making us look bad to a client.',
      tone: 'direct and apologetic'
    }
  },
  {
    label: 'SAMPLE 3',
    planClass: 'studio',
    data: {
      customer_name: 'Lena K.',
      plan_tier: 'Studio',
      ticket_subject: 'Update billing entity on next invoice',
      ticket_body: 'Hey folks! We just spun up a new holding company (Korhonen Studio Oy) and finance would love the May invoice to use that name + our new VAT ID, FI28361049. No rush at all, just want it sorted before the cycle runs. Thanks a million.',
      tone: 'brisk and friendly'
    }
  }
];

var KNOWN_SLOTS = ['customer_name', 'plan_tier', 'ticket_subject', 'ticket_body', 'tone'];
var SLOT_RE = /\{\{\s*([a-zA-Z0-9_]+)\s*\}\}/g;
```

The slot regex is permissive on whitespace inside the braces (`\s*` on both sides of the name), so `{{ customer_name }}` works the same as `{{customer_name}}` — matches how people actually type when copy-pasting from documentation. The name capture only allows `[a-zA-Z0-9_]`, deliberately rejecting dots or hyphens; constraining the grammar early means the legend chips have a fixed, copyable shape.

## Highlighting: the regex-walk that builds slot pills

The editor doesn't store raw HTML; it stores plain text and re-derives the highlighted HTML on every change. The transform is a regex walk that interleaves escaped plain text with `<span class="slot">` wrappers. Two-bucket classification: known slot names get `slot`; everything else gets `slot warn`.

```javascript
function escapeHtml(s) {
  return s
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

function highlightHtml(text) {
  var html = '';
  var last = 0;
  SLOT_RE.lastIndex = 0;
  var m;
  while ((m = SLOT_RE.exec(text)) !== null) {
    html += escapeHtml(text.slice(last, m.index));
    var name = m[1];
    var cls = KNOWN_SLOTS.indexOf(name) !== -1 ? 'slot' : 'slot warn';
    html += '<span class="' + cls + '">' + escapeHtml(m[0]) + '</span>';
    last = m.index + m[0].length;
  }
  html += escapeHtml(text.slice(last));
  return html;
}
```

Two non-obvious points. First, `SLOT_RE.lastIndex = 0` at the top: the regex literal is module-scoped and `g`-flagged, so `lastIndex` persists between calls. Resetting explicitly guards against a previous early-exit leaving the regex pointing into the middle of the string. Second, every interpolation runs through `escapeHtml` unconditionally — even the matched slot text. The slot grammar makes injection impossible in practice (only `[a-zA-Z0-9_]` is captured), but escaping unconditionally is cheaper than reasoning about it.

The fill function for the preview is the same shape, but with two outcomes instead of two pill classes: substitute a `.filled` span with the data value if the slot name is in the sample's data, or a `.missing` span echoing the raw `{{slot}}` text if it isn't.

```javascript
function fillHtml(text, data) {
  var html = '';
  var last = 0;
  SLOT_RE.lastIndex = 0;
  var m;
  while ((m = SLOT_RE.exec(text)) !== null) {
    html += escapeHtml(text.slice(last, m.index));
    var name = m[1];
    if (Object.prototype.hasOwnProperty.call(data, name)) {
      html += '<span class="filled">' + escapeHtml(String(data[name])) + '</span>';
    } else {
      html += '<span class="missing">' + escapeHtml(m[0]) + '</span>';
    }
    last = m.index + m[0].length;
  }
  html += escapeHtml(text.slice(last));
  return html;
}
```

`Object.prototype.hasOwnProperty.call(data, name)` instead of `name in data` defends against data objects inheriting properties like `toString` from `Object.prototype` and being reported as filled with `"function toString() {...}"`. The cost is one line and the failure mode would be confusing.

## Reading the text out of contenteditable

The editor's source of truth is its rendered DOM, not a backing variable. Native `editor.textContent` works for the common case but trips on browser-injected line containers — Enter may produce a `<br>`, a `<div>`, or a `<div><br></div>` depending on browser. The hand-rolled walker normalizes all three to `\n`.

```javascript
function getPlainText() {
  var out = '';
  var walker = document.createTreeWalker(editor, NodeFilter.SHOW_TEXT | NodeFilter.SHOW_ELEMENT, null);
  var node;
  while ((node = walker.nextNode())) {
    if (node.nodeType === Node.TEXT_NODE) {
      out += node.nodeValue;
    } else if (node.nodeType === Node.ELEMENT_NODE) {
      var tag = node.tagName;
      if (tag === 'BR') out += '\n';
      // Some browsers wrap new lines in <div>; emit a newline before a div
      // that isn't the first child and doesn't already start after one.
      if (tag === 'DIV' && node !== editor.firstChild && out.length && out[out.length - 1] !== '\n') {
        out += '\n';
      }
    }
  }
  return out;
}
```

The "don't emit a leading newline for the first child div" check matters because most browsers wrap content in a top-level `<div>` once you start typing — without the guard, that prepends a phantom blank line. The "don't double-emit" check covers the case where a `<div>` *and* a leading `<br>` both fire.

## Caret save and restore

This is the trickiest piece. The editor wipes and rebuilds `innerHTML` on every keystroke to redraw the slot pills, and naive `innerHTML = ...` reassignment collapses the selection to the editor's start. The fix: before the redraw, measure the caret as a character offset into the *plain text*; after the redraw, walk text nodes counting characters until we hit that offset, place the caret there.

```javascript
function getCaretOffset() {
  var sel = window.getSelection();
  if (!sel || sel.rangeCount === 0) return null;
  var range = sel.getRangeAt(0);
  if (!editor.contains(range.startContainer)) return null;

  var pre = range.cloneRange();
  pre.selectNodeContents(editor);
  pre.setEnd(range.startContainer, range.startOffset);

  // Count characters by walking text nodes within the pre-range. We mirror
  // getPlainText's newline handling so offsets line up.
  var frag = pre.cloneContents();
  var off = 0;
  var walker = document.createTreeWalker(frag, NodeFilter.SHOW_TEXT | NodeFilter.SHOW_ELEMENT, null);
  var node, lastChar = '';
  var first = true;
  while ((node = walker.nextNode())) {
    if (node.nodeType === Node.TEXT_NODE) {
      off += node.nodeValue.length;
      if (node.nodeValue.length) lastChar = node.nodeValue[node.nodeValue.length - 1];
    } else {
      if (node.tagName === 'BR') { off += 1; lastChar = '\n'; }
      if (node.tagName === 'DIV' && !first && lastChar !== '\n') { off += 1; lastChar = '\n'; }
    }
    first = false;
  }
  return off;
}
```

The `pre.cloneContents()` trick is the elegant part: clone the fragment representing everything from the editor's start up to the caret, then walk *that fragment* using the same rules as `getPlainText`. Mirroring those rules exactly (same `<br>` handling, same `<div>` newline handling, same first-child exception) guarantees the offset lines up with the plain text we're about to feed back through `highlightHtml`.

Restoring is symmetric: walk text nodes from the rebuilt editor's start, decrement a remaining-offset counter, place the caret in the node where the counter would go negative.

```javascript
function setCaretOffset(offset) {
  if (offset == null) return;
  var sel = window.getSelection();
  if (!sel) return;

  var walker = document.createTreeWalker(editor, NodeFilter.SHOW_TEXT, null);
  var node;
  var remaining = offset;
  var lastNode = null;

  while ((node = walker.nextNode())) {
    lastNode = node;
    var len = node.nodeValue.length;
    if (remaining <= len) {
      var range = document.createRange();
      range.setStart(node, remaining);
      range.collapse(true);
      sel.removeAllRanges();
      sel.addRange(range);
      return;
    }
    remaining -= len;
  }

  // Past the end — place at end of last text node, or at end of editor.
  var range2 = document.createRange();
  if (lastNode) {
    range2.setStart(lastNode, lastNode.nodeValue.length);
  } else {
    range2.selectNodeContents(editor);
    range2.collapse(false);
  }
  range2.collapse(true);
  sel.removeAllRanges();
  sel.addRange(range2);
}
```

The fallback (place at end if `remaining` overshoots) matters because after deletion the new text may be shorter than the old offset; without it the caret would silently vanish. Restoring is gated on `document.activeElement === editor` upstream — we don't yank focus into the editor if the user is interacting with the toolbar.

## Master refresh and the requestAnimationFrame coalesce

Every visible change funnels through one `refresh` function. It reads plain text out, optionally snapshots the caret, regenerates the highlighted editor HTML and the three preview HTMLs, and updates the counter.

```javascript
function refresh(opts) {
  opts = opts || {};
  var text = opts.text != null ? opts.text : getPlainText();
  var caret = opts.preserveCaret ? getCaretOffset() : null;

  renderEditor(text, caret);
  updateCounter(text);
  sampleNodes.forEach(function (sn) {
    sn.body.innerHTML = fillHtml(text, sn.data);
  });
}

function renderEditor(text, caret) {
  editor.innerHTML = highlightHtml(text);
  if (caret != null && document.activeElement === editor) {
    setCaretOffset(caret);
  }
}

function updateCounter(text) {
  var chars = text.length;
  var tokens = Math.round(chars / 4.2);
  counterEl.textContent = chars + ' chars · ~' + tokens + ' tokens';
}
```

`input` events fire on every keystroke. Naively calling `refresh` from each would rebuild three sample DOMs plus the editor's own innerHTML at keystroke rate — fine for slow typing, janky under autorepeat or pasting a long string. The fix is to coalesce with `requestAnimationFrame`: if a refresh is already pending, cancel and reschedule. The browser ends up calling `refresh` at most once per frame, which keeps pace with human input.

```javascript
var raf = null;
editor.addEventListener('input', function () {
  if (raf) cancelAnimationFrame(raf);
  raf = requestAnimationFrame(function () {
    raf = null;
    refresh({ preserveCaret: true });
  });
});
```

`preserveCaret: true` is what makes typing feel smooth — without it, every keystroke would snap the caret back to the top.

## Paste and Enter — keeping the DOM clean

Two handlers exist for one purpose: never let the browser inject HTML into the editor. Paste intercepts the event, reads plain text from the clipboard, inserts a `TextNode`. Enter inserts an explicit `\n` instead of letting the browser decide between `<br>` and `<div>`.

```javascript
// Force plain-text paste so we never inherit foreign HTML.
editor.addEventListener('paste', function (e) {
  e.preventDefault();
  var txt = (e.clipboardData || window.clipboardData).getData('text/plain');
  var sel = window.getSelection();
  if (!sel || !sel.rangeCount) return;
  var range = sel.getRangeAt(0);
  range.deleteContents();
  range.insertNode(document.createTextNode(txt));
  range.collapse(false);
  sel.removeAllRanges();
  sel.addRange(range);
  refresh({ preserveCaret: true });
});

// Insert literal newline on Enter so we don't get nested <div>s.
editor.addEventListener('keydown', function (e) {
  if (e.key === 'Enter') {
    e.preventDefault();
    var sel = window.getSelection();
    if (!sel || !sel.rangeCount) return;
    var range = sel.getRangeAt(0);
    range.deleteContents();
    var nl = document.createTextNode('\n');
    range.insertNode(nl);
    range.setStartAfter(nl);
    range.collapse(true);
    sel.removeAllRanges();
    sel.addRange(range);
    refresh({ preserveCaret: true });
  }
});
```

Together these handlers establish a strong invariant: the editor's DOM is always either `TextNode`s (with embedded `\n` characters) or our own `<span class="slot">` wrappers. No foreign `<font>` tags from Word paste, no nested `<div>`s from Enter, no browser-specific quirks to debug later.

## Copy to clipboard with the olive flash

The copy handler tries the modern async clipboard API first; if unavailable or rejected (e.g., file:// origins without permission), it falls back to a hidden `textarea` + `execCommand('copy')`. Either way the success animation is the same: switch the button to "Copied ✓", flip its background to olive, revert after 1.2s.

```javascript
var copyTimer = null;
copyBtn.addEventListener('click', function () {
  var text = getPlainText();
  var done = function () {
    copyBtn.textContent = 'Copied ✓';
    copyBtn.classList.add('copied');
    if (copyTimer) clearTimeout(copyTimer);
    copyTimer = setTimeout(function () {
      copyBtn.textContent = 'Copy prompt';
      copyBtn.classList.remove('copied');
    }, 1200);
  };
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(done, function () {
      fallbackCopy(text); done();
    });
  } else {
    fallbackCopy(text); done();
  }
});

function fallbackCopy(text) {
  var ta = document.createElement('textarea');
  ta.value = text;
  ta.style.position = 'fixed';
  ta.style.left = '-9999px';
  document.body.appendChild(ta);
  ta.select();
  try { document.execCommand('copy'); } catch (e) { /* ignore */ }
  document.body.removeChild(ta);
}
```

Clearing `copyTimer` before rescheduling keeps rapid repeated clicks from leaving the button stuck mid-revert. The off-screen textarea uses `left: -9999px` rather than `display: none` because hidden textareas can't be selected — the canonical trick for fallback clipboard work.

The reset button is one line — feed the default template back through refresh and let the existing pipeline rebuild everything.

```javascript
resetBtn.addEventListener('click', function () {
  refresh({ text: DEFAULT_TEMPLATE });
});
```

## Building the sample cards and legend

Both build helpers run once at boot and produce static DOM that subsequent refreshes only mutate the body of.

```javascript
var sampleNodes = [];

function buildSamples() {
  samplesEl.innerHTML = '';
  sampleNodes = [];
  SAMPLES.forEach(function (s) {
    var card = document.createElement('div');
    card.className = 'sample';

    var head = document.createElement('div');
    head.className = 'sample-head';

    var badge = document.createElement('span');
    badge.className = 'badge';
    badge.textContent = s.label;

    var cust = document.createElement('span');
    cust.className = 'cust';
    cust.textContent = s.data.customer_name;

    var spacer = document.createElement('span');
    spacer.className = 'spacer';

    var plan = document.createElement('span');
    plan.className = 'plan ' + s.planClass;
    plan.textContent = s.data.plan_tier;

    head.appendChild(badge);
    head.appendChild(cust);
    head.appendChild(spacer);
    head.appendChild(plan);

    var body = document.createElement('div');
    body.className = 'rendered';

    card.appendChild(head);
    card.appendChild(body);
    samplesEl.appendChild(card);
    sampleNodes.push({ body: body, data: s.data });
  });
  samplesEl.style.display = 'flex';
  samplesEl.style.flexDirection = 'column';
  samplesEl.style.gap = '14px';
}

function buildLegend() {
  legendEl.innerHTML = '';
  KNOWN_SLOTS.forEach(function (name) {
    var c = document.createElement('span');
    c.className = 'chip';
    c.textContent = '{{' + name + '}}';
    legendEl.appendChild(c);
  });
}
```

Caching the body element in `sampleNodes` is what makes per-keystroke updates cheap: refresh only touches `sn.body.innerHTML`, not the card chrome around it. The plan badge, customer name, and sample label all stay fixed nodes that survive every refresh.

## Boot

Three calls; the whole script is wrapped in an IIFE (`(function () { "use strict"; ... })()`) so nothing leaks onto `window`.

```javascript
buildLegend();
buildSamples();
refresh({ text: DEFAULT_TEMPLATE });
```

## Common variations on this pattern

- **More or fewer samples** — three is the sweet spot for prompt tuning. For schema/format tuning (JSON output, regex extraction), one or two is plenty. For polyglot copy (locale strings) push to 4-6 and switch the right panel to a 2×N grid.
- **Different slot grammar** — swap `SLOT_RE` and `KNOWN_SLOTS` to adapt to `${var}` (shell), `:var` (SQL bind params), or `<<var>>`. Keep the two-bucket "known / warn" distinction; it's the whole reason the editor is forgiving of typos.
- **Read-only template, editable variables** — invert the pattern: render the template once, surface each slot as an input on the right, live-substitute as the user types into the inputs. The DOM-walking/caret-restore machinery disappears; you only need the regex.
- **Side-by-side diff** — replace the three samples with two columns ("before edits" / "after edits") filled from the same single sample. Highlights what changed in the rendered output as you edit the template.
- **Streaming model output** — replace each sample's static `data` with a `Promise<string>` that streams from an API call; the body span gains a `loading` class until it resolves. Debounce the per-keystroke `refresh` more aggressively (300-500ms) so you don't blow through API quota on every character.

## What this pattern is *not* for

- **Composing a single message to send right now** — use a plain chat textarea. This pattern earns its complexity when the template is a *system prompt being tuned*, used across many future inputs.
- **Form-builder UIs where the variables themselves are the artifact** — this pattern templates *text*, not *forms*. If the user is defining field types, validation rules, or layout, use Pattern 19 (Feature Flag Editor); the contenteditable highlighter is the wrong primitive.
- **Reviewing existing prompts in a library** — for a catalog of prompts you can read but not edit, use Pattern 14 (Feature Explainer) with each prompt as a collapsible section. The live-preview loop only earns its keep when the user is actually rewriting.
