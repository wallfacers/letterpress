# Pattern 4 deep-dive: Annotated pull request

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the PR-card header with author/branch/diff-stat row, the risk map of jump-link chips above the file list, the dark-on-slate diff block with three-column grid rows, the speech-bubble margin notes with a CSS triangle pointer pointing back at the diff, the blocking/nit severity vocabulary and how it colors the left border, the `<details>` element used for low-risk files that don't deserve diff scroll, the actionable checklist footer, and the eight-line scroll-highlight JS that ties the risk-map chips to the file cards.

## The principle: review is editorial, not a dump of every line

A PR review's job is not to mirror the diff — Git already does that. The job is to *prioritise attention*. A good reviewer tells the reader which two lines are the bug, which file is purely additive and can be skimmed, and what the author should do next. The source page does this with three moves: a risk map (which files to look at and in what order), expanded diffs *only* for the files that earned the attention, and a collapsible summary for the rest. Severity tags (`needs attention` / `worth a look` / `safe`) repeat the same three-level vocabulary on every file card, so a reader scanning vertically gets a consistent signal without parsing prose.

The visual rhetoric supports that editorial stance. Blocking comments wear a clay-orange border that's loud enough to spot from the page edge; nits wear a quiet gray border so the eye groups them as noise floor. Each bubble has a small triangle on its left side that physically points at the diff above, so even when a comment refers to "line 15" your eye doesn't have to hunt — the geometry does it. The footer turns blocking comments into a literal checkable list. Nothing here is decorative; every component answers a question the reader is already asking.

## Page shell

A single centered column, max-width 920px, with five top-level sections inside `.page`: the PR-card header, the prose "what this PR does" list, the risk map, the files section (mixing expanded `<article>` cards and collapsed `<details>` cards), and the next-steps footer.

```html
<body>
  <div class="page">
    <header class="pr-head"> ... </header>

    <section class="prose">
      <h2>What this PR does</h2>
      <ul>...</ul>
    </section>

    <section>
      <h2>Risk map</h2>
      <div class="risk-map">...chip jump-links...</div>
      <div class="legend">...</div>
    </section>

    <section>
      <h2>Files</h2>
      <article class="file-card" id="file-hook">...</article>
      <article class="file-card" id="file-tasklist">...</article>
      <article class="file-card" id="file-api">...</article>
      <details class="file-collapsed" id="file-toast">...</details>
      <details class="file-collapsed" id="file-types">...</details>
      <details class="file-collapsed" id="file-test">...</details>
    </section>

    <footer class="next-steps">
      <h2>Suggested next steps</h2>
      <ul class="checklist">...</ul>
    </footer>
  </div>
  <script>...</script>
</body>
```

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  background: var(--ivory);
  color: var(--gray-700);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.6;
  padding: 48px 24px 80px;
}

.page {
  max-width: 920px;
  margin: 0 auto;
}

section { margin-bottom: 40px; }

h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 21px;
  color: var(--slate);
  margin-bottom: 14px;
}
```

The 920px column is narrower than the 1240px used in Pattern 2's artboard grid because here the content is reading material — diffs, prose, comment bubbles. A wider column would force the eye to track horizontally on every diff line. The `html { scroll-behavior: smooth }` is the partner to the risk-map jump-links: clicking a chip glides to the file rather than snapping.

## PR-card header

The header is a single rounded card that bundles repo, title, author, branch, and diff stat into one block. The information hierarchy goes mono (repo path, factual) → serif (title, the human framing) → row of three meta widgets (avatar+name, branch pill, +/− counts). Each widget uses a different visual idiom so they don't blur together: the avatar is a circle, the branch is a mono pill with a directional arrow, the stat is plain mono with colored numerals.

```html
<header class="pr-head">
  <div class="repo-line">birchline/web · Pull Request #247</div>
  <h1>Add optimistic updates to task list mutations</h1>
  <div class="meta-row">
    <div class="author">
      <div class="avatar">MO</div>
      <div>
        <div class="author-name">Mira Okafor</div>
        <div class="author-sub">opened 2 days ago</div>
      </div>
    </div>
    <div class="branch">
      mo/optimistic-tasks <span class="arrow">→</span> main
    </div>
    <div class="stat">
      <span class="add">+142</span> / <span class="del">−38</span>
      <span class="files">6 files changed</span>
    </div>
  </div>
</header>
```

```css
header.pr-head {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 28px 32px;
  background: #fff;
  margin-bottom: 36px;
}

.repo-line {
  font-family: var(--mono);
  font-size: 12.5px;
  color: var(--gray-500);
  letter-spacing: 0.01em;
  margin-bottom: 10px;
}

h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 30px;
  line-height: 1.25;
  color: var(--slate);
  margin-bottom: 18px;
}

.meta-row {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.author { display: flex; align-items: center; gap: 10px; }

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: var(--oat);
  color: var(--slate);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 13px;
  letter-spacing: 0.02em;
  border: 1.5px solid var(--gray-300);
}

.author-name { font-weight: 500; color: var(--slate); }
.author-sub { font-size: 12px; color: var(--gray-500); }

.branch {
  font-family: var(--mono);
  font-size: 12.5px;
  color: var(--gray-700);
  background: var(--gray-150);
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  padding: 6px 10px;
}
.branch .arrow { color: var(--gray-500); margin: 0 6px; }

.stat {
  font-family: var(--mono);
  font-size: 13px;
}
.stat .add { color: var(--olive); font-weight: 600; }
.stat .del { color: var(--rust); font-weight: 600; }
.stat .files { color: var(--gray-500); margin-left: 10px; }
```

The avatar is initials on oat — no fake photos, no stock cartoons. Oat reads warm without being decorative, and the 1.5px border on the avatar matches the border treatment of every other card on the page, so the avatar belongs to the same visual family. `flex-wrap: wrap` on `.meta-row` lets the three meta widgets stack on narrow viewports without any media-query intervention.

The diff stat uses `olive` for additions and `rust` for deletions rather than the more familiar bright green/red. The rationale is the same one that underpins the whole letterpress palette: saturated red and green imply alarm and approval respectively. Here you want quietly *informative* color — the reader knows + is added and − is removed without the page screaming about it. Save the bright-clay treatment for genuine attention markers.

## Prose summary

A single-line "what this PR does" list. Plain prose with a custom bullet (small gray-500 square) — no chrome.

```html
<section class="prose">
  <h2>What this PR does</h2>
  <ul>
    <li>Replaces the await-then-refetch pattern in <code>TaskList</code> with optimistic cache writes...</li>
    <li>Introduces a small <code>useOptimisticTasks</code> hook...</li>
    <li>Extends the API client to accept an idempotency key per mutation...</li>
  </ul>
</section>
```

```css
.prose ul {
  list-style: none;
  padding: 0;
}
.prose li {
  position: relative;
  padding-left: 22px;
  margin-bottom: 10px;
}
.prose li::before {
  content: "";
  position: absolute;
  left: 4px;
  top: 9px;
  width: 6px;
  height: 6px;
  background: var(--gray-500);
  border-radius: 2px;
}
```

A 6×6 square pseudo-element bullet, slightly rounded (`border-radius: 2px`), sitting in gray-500. The square is firmer than a dot — it reads as a typographer's marker rather than a default browser bullet — and slipping in 2px of corner radius is enough to keep it from feeling brutalist. This same bullet style reappears in the `.gotchas` panel of Pattern 6 (Module Map) and the checklist of Pattern 17 (Incident Timeline), so it's part of the system's vocabulary, not a one-off.

## Risk map — the editorial move

The risk map is the most distinctive piece of this pattern. It's a flat row of chips, each one a jump-link to a file card below, each one colored by severity. Reading it left to right tells you *the* story of the PR: one file needs real attention, two are worth a look, three are safe to skim. This belongs above the file list because it lets the reader decide where to spend time before scrolling.

```html
<section>
  <h2>Risk map</h2>
  <div class="risk-map">
    <a class="chip attention" href="#file-hook"><span class="dot"></span>useOptimisticTasks.ts</a>
    <a class="chip medium" href="#file-tasklist"><span class="dot"></span>TaskList.tsx</a>
    <a class="chip medium" href="#file-api"><span class="dot"></span>api/tasks.ts</a>
    <a class="chip safe" href="#file-toast"><span class="dot"></span>Toast.tsx</a>
    <a class="chip safe" href="#file-types"><span class="dot"></span>types/task.ts</a>
    <a class="chip safe" href="#file-test"><span class="dot"></span>TaskList.test.tsx</a>
  </div>
  <div class="legend">
    <span><span class="dot" style="background:var(--olive)"></span> safe</span>
    <span><span class="dot" style="background:#B89B6E"></span> worth a look</span>
    <span><span class="dot" style="background:var(--clay)"></span> needs attention</span>
  </div>
</section>
```

```css
.risk-map {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.chip {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  border-radius: 8px;
  border: 1.5px solid var(--gray-300);
  font-family: var(--mono);
  font-size: 12.5px;
  color: var(--slate);
  text-decoration: none;
  background: #fff;
  transition: transform 0.12s ease;
}
.chip:hover { transform: translateY(-1px); }

.chip .dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  flex-shrink: 0;
}
.chip.safe { background: rgba(120,140,93,0.10); border-color: rgba(120,140,93,0.45); }
.chip.safe .dot { background: var(--olive); }
.chip.medium { background: var(--oat); }
.chip.medium .dot { background: #B89B6E; }
.chip.attention { background: rgba(217,119,87,0.12); border-color: rgba(217,119,87,0.55); }
.chip.attention .dot { background: var(--clay); }

.legend {
  margin-top: 12px;
  font-size: 12px;
  color: var(--gray-500);
  display: flex;
  gap: 18px;
}
.legend span { display: inline-flex; align-items: center; gap: 6px; }
.legend .dot { width: 8px; height: 8px; border-radius: 50%; }
```

A few decisions worth slowing down on. The chips use *both* a colored dot and a tinted background — the redundancy is on purpose. Background tint carries the signal at a glance; the dot keeps the chip readable for users who can't reliably distinguish the tints (low-contrast monitors, color-vision differences, printed grayscale). The tints themselves are translucent rgba over white rather than flat hex, so `rgba(217,119,87,0.12)` blends with whatever surface it lands on — important if you ever drop a chip into a darker card.

The `medium` severity uses `#B89B6E` for the dot — a custom warm-tan that isn't in the global token list. Olive would have looked like a softer green-go signal, clay would have shouted as bright as the `attention` chip. The tan threads the needle: it's the color of caution-tape after a long summer, distinct from both "safe" and "needs attention". When you copy this pattern, keep this color verbatim rather than substituting an existing token — the three-level scale stops working if `medium` is too close to either neighbor.

The hover state is a single-pixel lift (`translateY(-1px)`) with a 120ms transition. That's barely perceptible, and that's the point: chips are functional jump-links, not buttons; the lift acknowledges the cursor without inviting click-bait energy.

The legend below the chips repeats the three dots with their plain-English labels. You could argue it's redundant when the chips themselves carry colored dots — but the legend is what makes the chips legible on first encounter. Without it, a reader has to scroll to a file card, read its risk-tag, and back-correlate. The legend pays for itself in one read.

## File card — the diff + comments unit

Each `attention` and `medium` file gets a full card with three stacked parts: a head row (path + risk tag + delta), a diff block on slate, and a comments strip on gray-150. The two-tone interior (dark diff, light comments) signals "this is the code, this is the talk" without needing a divider label.

```html
<article class="file-card" id="file-hook">
  <div class="file-head">
    <div>
      <div class="file-path">src/hooks/useOptimisticTasks.ts</div>
    </div>
    <div style="display:flex;align-items:center;gap:12px">
      <span class="risk-tag attention">needs attention</span>
      <span class="file-delta"><span class="add">+58</span> <span class="del">−0</span></span>
    </div>
  </div>
  <div class="diff">
    <div class="diff-row hunk">...</div>
    <div class="diff-row add">...</div>
    <!-- etc. -->
  </div>
  <div class="comments">
    <div class="bubble blocking">...</div>
    <div class="bubble nit">...</div>
  </div>
</article>
```

```css
.file-card {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: #fff;
  margin-bottom: 24px;
  overflow: hidden;
  scroll-margin-top: 20px;
}

.file-head {
  padding: 16px 20px;
  border-bottom: 1.5px solid var(--gray-150);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.file-path {
  font-family: var(--mono);
  font-size: 13.5px;
  color: var(--slate);
}
.file-delta {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--gray-500);
}
.file-delta .add { color: var(--olive); }
.file-delta .del { color: var(--rust); }

.risk-tag {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 3px 8px;
  border-radius: 6px;
  font-weight: 600;
}
.risk-tag.safe { background: rgba(120,140,93,0.15); color: var(--olive); }
.risk-tag.medium { background: var(--oat); color: #7A6A4F; }
.risk-tag.attention { background: rgba(217,119,87,0.15); color: var(--clay); }
```

`overflow: hidden` on `.file-card` is what makes the diff block's dark background tuck cleanly inside the 12px corner radius — without it, the slate would square off at the corners and break the card silhouette. `scroll-margin-top: 20px` is what gives the smooth-scroll a small breath above the card when arriving from a risk-map chip; without it the card top is flush with the viewport top and feels cramped.

The `risk-tag` colors are *separately calibrated* from the chip colors — the tag text needs to read against a small tinted pill, so `medium` uses `#7A6A4F` (a darker tan) as its foreground against the lighter `var(--oat)` background, whereas the chip uses the same tan as a dot. Always test contrast separately for foreground-on-tint and dot-on-tint; they're different problems.

## The diff block

The diff is dark — slate background, ivory text — and that choice does most of the work. It mirrors the conventions of IDEs and terminals so a developer reads it on autopilot, and it gives the surrounding light-card UI a clear "code zone" border. Inside, each row is a three-column CSS Grid: line number (48px, right-aligned), mark column (18px, centered `+`/`−`/space), and the code itself.

```css
.diff {
  background: var(--slate);
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.7;
  overflow-x: auto;
}
.diff-row {
  display: grid;
  grid-template-columns: 48px 18px 1fr;
  align-items: baseline;
  padding: 0 14px 0 0;
  white-space: pre;
}
.diff-row .ln {
  text-align: right;
  padding-right: 14px;
  color: var(--gray-500);
  user-select: none;
}
.diff-row .mark {
  text-align: center;
  color: var(--gray-500);
}
.diff-row .code { color: #E8E6DC; }
.diff-row.ctx .code { color: #B8B6AC; }
.diff-row.add { background: rgba(120,140,93,0.15); }
.diff-row.add .mark { color: var(--olive); }
.diff-row.del { background: rgba(176,74,63,0.15); }
.diff-row.del .mark { color: var(--rust); }
.diff-row.hunk {
  background: rgba(255,255,255,0.04);
  color: var(--gray-500);
}
.diff-row.hunk .code { color: var(--gray-500); }
```

A few details worth pulling out. `user-select: none` on the line-number column means a copy-paste of the diff grabs only the code, not "1 2 3 4 5..." prefixed onto every line — a small thing that makes the artifact useful as a code-reading surface rather than just a screenshot of one. `white-space: pre` preserves any leading whitespace in the code (essential for indentation), and `line-height: 1.7` is loose enough that adjacent add/del rows visually breathe but tight enough that a 20-line diff still fits in one screen.

Context lines (`.ctx`) use `#B8B6AC` — a dimmer cream than the regular `#E8E6DC` code color. That contrast difference is what lets the reader's eye stop scanning the unchanged surrounding lines and land on the added/deleted ones. It's the same idea as a Git diff terminal where context is gray and changes are colored.

The add and delete row backgrounds use `rgba(...,0.15)` — translucent over the slate. A solid green or red would have visually torn the rows out of the diff; a 15% wash keeps them part of the same surface while still being unmistakably distinct. Note also the asymmetry in delete intensity: `rgba(176,74,63,0.15)` versus the add's `rgba(120,140,93,0.15)`. Both are at 15% alpha for parity, but `rust` (`#B04A3F`) is a more saturated hue than `olive`, so the deleted lines read slightly more urgently — which matches how reviewers' brains weight removals.

The hunk header (`@@ -0,0 +1,58 @@`) gets its own row variant with a near-invisible white wash (`rgba(255,255,255,0.04)`) and gray-500 text. It announces a section without dominating, the same role section dividers play in long-form essays.

Each diff row's HTML is three spans:

```html
<div class="diff-row add">
  <span class="ln">11</span>
  <span class="mark">+</span>
  <span class="code">    onMutate: async (patch) =&gt; {</span>
</div>
```

For deletes and adds the `ln` is just the source-side or target-side number; for context rows it's the kept number; for hunk rows it's blank. The mark column carries `+`, `−`, or a single space. Note that all `<` and `>` in the code spans must be HTML-escaped (`&lt;`/`&gt;`) so React generics and JSX render correctly inside the `.code` span. If you build this artifact via templating, run code through an HTML-escape pass before injecting it.

## Review comment bubbles

Comments live below the diff in a gray-150 strip. Each bubble is a white card with a 4px left border that carries the severity color, a small CSS triangle on its left side that points back at the diff, and an inline label + body.

```html
<div class="comments">
  <div class="bubble blocking">
    <div class="anchor">line 11</div>
    <p>
      <span class="label">Blocking</span>
      <code>onMutate</code> doesn't call <code>qc.cancelQueries(key)</code> first.
      If a background refetch lands between the optimistic write and the server response,
      it will clobber the optimistic state and the UI will flicker back to the old value.
    </p>
  </div>
  <div class="bubble nit">
    <div class="anchor">line 18</div>
    <p>
      <span class="label">Nit</span>
      Rollback restores the list but never surfaces the error.
      Consider wiring the existing <code>pushToast</code> here so users know
      the toggle didn't stick.
    </p>
  </div>
</div>
```

```css
.comments {
  padding: 18px 20px 20px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  background: var(--gray-150);
}

.bubble {
  position: relative;
  background: #fff;
  border: 1.5px solid var(--gray-300);
  border-left-width: 4px;
  border-radius: 8px;
  padding: 12px 14px 12px 16px;
  max-width: 680px;
}
.bubble.blocking { border-left-color: var(--clay); }
.bubble.nit { border-left-color: var(--gray-300); }

.bubble::before {
  content: "";
  position: absolute;
  left: -9px;
  top: 16px;
  width: 12px;
  height: 12px;
  background: #fff;
  border-left: 1.5px solid var(--gray-300);
  border-bottom: 1.5px solid var(--gray-300);
  transform: rotate(45deg);
}
.bubble.blocking::before { border-left-color: var(--clay); border-bottom-color: var(--clay); }

.bubble .anchor {
  font-family: var(--mono);
  font-size: 11.5px;
  color: var(--gray-500);
  margin-bottom: 4px;
}
.bubble .label {
  display: inline-block;
  font-size: 10.5px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 700;
  margin-right: 8px;
}
.bubble.blocking .label { color: var(--clay); }
.bubble.nit .label { color: var(--gray-500); }
.bubble p { font-size: 13.5px; color: var(--gray-700); }
.bubble code {
  font-family: var(--mono);
  font-size: 12.5px;
  background: var(--gray-150);
  padding: 1px 5px;
  border-radius: 4px;
}
```

The triangle is the cleverest bit. Rather than an SVG arrow or an icon font, it's a 12×12 white pseudo-element rotated 45° and positioned at `left: -9px`. Only its left and bottom borders are drawn — when rotated, those two edges face up-left and down-left, becoming the two visible sides of the triangle. The right and top borders disappear behind the bubble. For the blocking variant, the triangle's borders flip to clay to match the bubble's 4px left edge, so the pointer remains visually continuous with the severity strip.

This is a great trick to keep in your toolkit. It costs zero markup and zero images, scales infinitely, and inherits color from CSS custom properties. The only constraint is that the bubble background must be solid (not translucent), so the triangle's hidden borders don't peek through.

A few other choices in the bubble:

- **`max-width: 680px`** caps the comment width even when the bubble has room to grow. Comments are short paragraphs; a long line breaks reading rhythm. The cap is independent of the file-card width, so on a wide viewport the comment sits left-aligned with whitespace to its right, which feels more like a margin note than a footer.
- **The label as a tiny uppercase tag** (`font-size: 10.5px; text-transform: uppercase; letter-spacing: 0.08em`) reads as metadata, not as part of the prose. Without the uppercase and tracking it would compete with the paragraph; with them, the eye categorizes "Blocking" or "Nit" before the comment body starts.
- **Inline `<code>` chips** inside the comment use the same gray-150 background as `.branch` and the prose-section inline code, giving every monospace token on the page the same family resemblance. The chip's `border-radius: 4px` is tighter than the bubble's 8px — small chips look better with smaller corner rounding.
- **The anchor text** ("line 11") is on its own line above the body in mono gray-500. This is the second locator for the comment — the triangle says "look at the diff above", the anchor says "specifically line 11". Together they're redundant on purpose, since a user might land on the comment from a deep link or a search and the triangle context alone wouldn't tell them which line.

The severity vocabulary is deliberately limited to two: `blocking` (clay) and `nit` (gray-300, the same as the default border so it visually says "this is at the noise floor"). The source page doesn't introduce a "warning" or "suggestion" middle tier — and that's a feature. Reviewers fill any number of severity tiers you give them; two tiers force the reviewer to decide whether the issue actually blocks merge. If you do want a third tier (`warning`, perhaps), use `var(--clay)` for blocking, an amber like `#C98D2E` for warning, and gray-300 for nit — and keep the count to three or fewer.

## Collapsed files — the `<details>` element

Safe files don't earn diff space. They get a one-line `<details>` summary that expands to a short prose body explaining what changed. This is the rendered equivalent of "LGTM, nothing surprising here".

```html
<details class="file-collapsed" id="file-toast">
  <summary>
    <span class="file-path">src/components/Toast.tsx</span>
    <span style="display:flex;align-items:center;gap:12px">
      <span class="risk-tag safe">safe</span>
      <span class="file-delta"><span class="add">+14</span> <span class="del">−2</span></span>
    </span>
  </summary>
  <div class="body">
    Adds a <code>variant="warning"</code> style and exports <code>pushToast</code>.
    Purely additive, no behaviour change for existing call sites.
  </div>
</details>
```

```css
details.file-collapsed {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: #fff;
  margin-bottom: 14px;
  scroll-margin-top: 20px;
}
details.file-collapsed summary {
  list-style: none;
  cursor: pointer;
  padding: 14px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
details.file-collapsed summary::-webkit-details-marker { display: none; }
details.file-collapsed summary::after {
  content: "+";
  font-family: var(--mono);
  color: var(--gray-500);
  font-size: 16px;
}
details.file-collapsed[open] summary::after { content: "−"; }
details.file-collapsed .body {
  padding: 0 20px 16px;
  font-size: 13.5px;
  color: var(--gray-700);
}
```

The native disclosure triangle is hidden two ways for cross-browser coverage: `list-style: none` covers most engines, and `::-webkit-details-marker { display: none }` catches older Safari. In its place, a `::after` pseudo-element draws `+` when closed and `−` when open. Using `details[open]` for the state-switch means no JS — the browser's built-in toggling drives the whole thing, including keyboard accessibility (Enter and Space toggle by default on a focused `<summary>`).

The collapsed `margin-bottom: 14px` is intentionally less than the expanded card's 24px — collapsed cards are visually lighter, so they want tighter rhythm. Stacking three of them creates a compact list that doesn't visually outweigh the three expanded files above.

`scroll-margin-top: 20px` here matches the expanded card so jump-link arrivals feel consistent regardless of which kind of card you land on.

## Suggested next steps — the actionable footer

The footer turns blocking comments into a literal checkable list. The reader can tick items off as they fix them.

```html
<footer class="next-steps">
  <h2>Suggested next steps</h2>
  <ul class="checklist">
    <li>
      <input type="checkbox" id="step1">
      <label for="step1">
        Add <code>await qc.cancelQueries(key)</code> at the top of <code>onMutate</code>
        in <code>useOptimisticTasks.ts</code>.
      </label>
    </li>
    <li>
      <input type="checkbox" id="step2">
      <label for="step2">
        Move idempotency-key generation into the mutation context so retries reuse the same key.
      </label>
    </li>
    <li>
      <input type="checkbox" id="step3">
      <label for="step3">
        Either consume <code>isPending</code> in <code>TaskRow</code> or remove it
        from the destructure to keep lint clean.
      </label>
    </li>
  </ul>
</footer>
```

```css
footer.next-steps {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: #fff;
  padding: 24px 28px;
}
.checklist { list-style: none; padding: 0; }
.checklist li {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 8px 0;
}
.checklist input[type="checkbox"] {
  width: 17px;
  height: 17px;
  margin-top: 2px;
  accent-color: var(--olive);
  cursor: pointer;
}
.checklist label { cursor: pointer; flex: 1; }
.checklist code {
  font-family: var(--mono);
  font-size: 12.5px;
  background: var(--gray-150);
  padding: 1px 5px;
  border-radius: 4px;
}
```

`accent-color: var(--olive)` is the modern one-line way to recolor the native checkbox without rebuilding it from scratch. The native checkbox keeps its built-in focus ring, keyboard support, and platform feel; only the fill is overridden. Olive is right for a "done" state because the artifact's vocabulary already uses olive for *additions* and *safe* — checked items belong in that family.

`<input>` and `<label for>` pairing means clicking the label toggles the checkbox — both `cursor: pointer` rules underline that behaviour. `margin-top: 2px` on the checkbox aligns its visual center with the first line of the label text, since checkboxes have visual weight slightly below their bounding-box center.

The list-item style mirrors the prose-section bullets in structural intent (a small marker, indented body) but uses a real interactive control rather than a decorative dot — because here the items *are* the actions, not just summary points.

## Scroll-highlight interaction

When you click a chip in the risk map, the file card scrolls smoothly into view (via `html { scroll-behavior: smooth }`) and gets a brief clay-tinted glow.

```html
<script>
  // Briefly highlight a file card when reached via the risk-map anchors.
  document.querySelectorAll('.risk-map a').forEach(function (a) {
    a.addEventListener('click', function () {
      var target = document.querySelector(a.getAttribute('href'));
      if (!target) return;
      target.style.transition = 'box-shadow 180ms ease';
      target.style.boxShadow = '0 0 0 3px rgba(217,119,87,0.35)';
      setTimeout(function () { target.style.boxShadow = 'none'; }, 1400);
    });
  });
</script>
```

The flow: 180ms ease for the box-shadow fade-in (fast enough to feel responsive, slow enough to register as a glow rather than a snap), then 1.4 seconds of held shadow, then the inline `box-shadow: none` reset which the same 180ms transition smoothly fades out. Total perceived duration is roughly 1.6 seconds — about how long a reader needs to find the card with their eyes and confirm they landed on the right one.

A 3px shadow with 35% clay opacity is the right intensity: visible against the ivory page background, but not so loud it competes with the file's own clay risk-tag. If you increase the intensity, the highlight starts to feel like a permanent UI state rather than a transient acknowledgement.

The `if (!target) return` guard is the only error handling — but it's important. Without it, a broken anchor would crash the handler on the first click and silently disable all subsequent chip clicks (since the error halts the rest of the iteration). One guard protects every other chip.

This pattern of "inline-style transition + reset via setTimeout" is a useful primitive for any "found it!" feedback — successful clipboard copy, jump-to-section, command-palette landing. The alternative (CSS class toggling) is cleaner if you have a build pipeline, but inline style is zero-config and survives copy-paste into other artifacts.

## Common variations

- **More than three severity tiers** — add a `warning` tier between `blocking` and `nit` using `#C98D2E` (amber) for the border-left and label color. Don't go above four; reviewers stop differentiating and default to the lowest tier.
- **GitHub-style review comments** — if you want threaded conversations, give each `.bubble` a `replies` container below the `<p>`, indent 24px, and render reply bubbles without the triangle (since they point at the parent comment, not the diff).
- **Inline annotations instead of a comments strip** — for long files, replace the bottom-of-card comments block with comment bubbles inserted *between* the diff rows they reference. Use `grid-column: 1 / -1` to break out of the diff row grid. Costs more layout work but ties comment to line tighter.
- **A side-by-side diff** — for files with many rename/move pairs, change `.diff-row` to a four-column grid (`old-ln | old-code | new-ln | new-code`) and color the columns by add/del rather than the row.
- **Compact mode** for many small files — drop the `.comments` block, keep the diff visible, and put one `.bubble` floating to the right of the card on viewports above 1100px. The risk-map and the diff still carry the editorial structure.

## What this pattern is *not* for

- **Showing a green-light PR with no findings** — use Pattern 5 (PR Writeup for Reviewers) instead. The file-by-file tour table and "focus review here" callout are designed for *guiding* a reviewer to the right files, not flagging issues.
- **Reviewing architecture or module shape** — use Pattern 6 (Module Map) when the question is "how does this package fit together?" rather than "is this diff correct?". The flow diagram and walkthrough steps there handle structural understanding, which a diff cannot.
- **Live, interactive review of an evolving branch** — this pattern is a static snapshot. For an editing surface where the reviewer types and stores comments, you'd build something closer to Pattern 20 (Prompt Tuner) — split-pane, with persistent state.
