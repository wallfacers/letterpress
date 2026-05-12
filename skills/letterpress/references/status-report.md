# Pattern 16 deep-dive: Weekly status report

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the single-column 860px reading column, the auto-generated provenance pill in the header, the four-card summary band with one clay-bordered "warn" variant, the highlights list with square clay bullets, the shipped table with risk-dot indicators, the inline SVG bar chart with one accent bar marking the peak, the oat-tinted carryover panel, and the mono-typed footer that names its sources.

## The principle: a report is read once, then archived

A weekly status report has a strange shape compared to most artifacts: it's written for one read-through, on one morning, by people who already know the project. They don't want to navigate it; they want to scan it from top to bottom and be done. Every design decision on the page bends toward that single use: an 860px reading column instead of a dashboard grid, a left-to-right reading order that maps to the questions a reader is silently asking ("how was the week? what's notable? what shipped? what didn't?"), and zero interactivity beyond hovered table rows. The page is, deliberately, a document.

That stance shows up everywhere. The "auto-generated" pill in the header tells you up front that no human wrote this prose — read it accordingly. The summary band leads with the four numbers a manager would otherwise have to dig out of GitHub. The shipped table is a table, not a card grid, because tables scan faster when the rows are homogeneous. The carryover panel is on `var(--oat)` instead of `var(--white)` so it visually demotes itself — these items are leftovers, not wins, and they shouldn't compete with the shipped section for attention. The footer is in mono and names the data sources, like a paper trail at the bottom of a printout. Nothing on the page invites you to click around; everything invites you to keep reading down.

## Page shell

The page is a single 860px column on `var(--ivory)`, with generous vertical padding (56px top, 120px bottom) and a footer that visually separates the report from the next thing in the user's day.

```html
<body>
  <div class="page">

    <header>
      <div class="header-top">
        <h1>Engineering Status &mdash; Week 11</h1>
        <span class="auto-pill">auto-generated</span>
      </div>
      <div class="date-range">
        Mar 10 &ndash; Mar 16, 2025 &nbsp;&middot;&nbsp;
        <span class="repo">birchline/app @ main</span>
      </div>
    </header>

    <section><!-- Summary band: 4 stat-cards --></section>
    <section><!-- Highlights: h2 + rule + bulleted list --></section>
    <section><!-- Shipped: h2 + rule + table.shipped --></section>
    <section><!-- Velocity: h2 + rule + chart-panel with inline SVG --></section>
    <section><!-- Carryover: h2 + rule + oat-tinted panel --></section>

    <footer>
      Sources: git log main..HEAD &middot; CI dashboard &middot; deploy log
      &nbsp;&mdash;&nbsp; generated Mar 16 2025 18:02
    </footer>

  </div>
</body>
```

```css
* { box-sizing: border-box; }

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
  max-width: 860px;
  margin: 0 auto;
}

section {
  margin-bottom: 52px;
}
```

860px is the canonical "long-form reading" width — wide enough for a four-card summary band and a velocity chart to breathe, narrow enough that the highlights and carryover read as prose rather than as a dashboard. The 52px gap between sections is bigger than the gap inside any single section, so the eye gets a beat of rest between topics. Body line-height of 1.6 at 15px is loose enough that bulleted prose doesn't compress; tightening it would push the page toward feeling like a UI rather than a document.

Two custom tokens worth noting from the `:root` block: `--radius-panel: 12px` for full-width white cards (stat-card, table, chart-panel, carryover) and `--radius-row: 8px` for inner elements. These are aliased once so the report can be rethemed by editing two lines.

## Header: title, date range, and the auto-generated pill

```html
<header>
  <div class="header-top">
    <h1>Engineering Status &mdash; Week 11</h1>
    <span class="auto-pill">auto-generated</span>
  </div>
  <div class="date-range">
    Mar 10 &ndash; Mar 16, 2025 &nbsp;&middot;&nbsp;
    <span class="repo">birchline/app @ main</span>
  </div>
</header>
```

```css
header {
  margin-bottom: 40px;
}
.header-top {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 8px;
}
h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 38px;
  letter-spacing: -0.01em;
  margin: 0;
}
.auto-pill {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  background: var(--gray-100);
  border: var(--border);
  border-radius: 999px;
  padding: 5px 11px;
  white-space: nowrap;
}
.date-range {
  color: var(--gray-500);
  font-size: 14px;
}
.date-range .repo {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--gray-700);
}
```

A few decisions worth naming. The `align-items: baseline` on `.header-top` is the right alignment when mixing a 38px serif H1 with an 11px mono pill — top or center alignment leaves the pill floating awkwardly above or below the cap-height. `flex-wrap: wrap` is the small concession to mobile: at narrow widths the pill drops to its own line rather than overflowing.

The `auto-pill` is small, low-contrast, and pill-shaped (`border-radius: 999px`) so it reads as a label rather than as a CTA. The choice to put it in mono matters — the rest of the header is serif and sans — because mono is the page's signal for "this is metadata, not narrative." The repo line (`birchline/app @ main`) uses the same trick: mono, slightly darker than the date around it, so a reader who cares about provenance can find it instantly and a reader who doesn't can let it blur past.

## Section headers: h2 plus a thin rule

Each content section opens with the same two elements: a serif H2 and a 1px gray-300 rule beneath it. Together they cost about 28px of vertical space and do the same job a real document would do with whitespace plus a header style.

```css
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
```

```html
<section>
  <h2>Highlights</h2>
  <hr class="rule">
  <!-- section content -->
</section>
```

The `hr` is a thinner border (1px, gray-300) than the page's typical 1.5px panel borders — it's punctuation, not structure. Note the asymmetric margins: 6px below the H2, 22px below the rule. That makes the H2 + rule visually act as a unit, separated from the content beneath. If you reverse those values the rule looks orphaned.

## Summary band: four stat cards, one warning variant

The first section after the header is a row of four large-numeral cards. This is the "executive summary" — anyone who only reads the top 200 pixels still walks away with the four numbers that matter.

```html
<section>
  <div class="summary-band">
    <div class="stat-card">
      <div class="stat-num">14</div>
      <div class="stat-label">PRs merged</div>
      <div class="stat-delta up">+3 vs wk10</div>
    </div>
    <div class="stat-card">
      <div class="stat-num">6</div>
      <div class="stat-label">Deploys</div>
      <div class="stat-delta flat">&plusmn;0</div>
    </div>
    <div class="stat-card warn">
      <div class="stat-num">1</div>
      <div class="stat-label">Incidents</div>
      <div class="stat-delta flat">SEV-2 &middot; 47m</div>
    </div>
    <div class="stat-card">
      <div class="stat-num">3</div>
      <div class="stat-label">Flaky tests fixed</div>
      <div class="stat-delta up">suite now 99.1%</div>
    </div>
  </div>
</section>
```

```css
.summary-band {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}
@media (max-width: 720px) {
  .summary-band { grid-template-columns: repeat(2, 1fr); }
}
.stat-card {
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
  padding: 20px 22px 18px;
}
.stat-card.warn {
  border-left: 4px solid var(--clay);
  padding-left: 19px;
}
.stat-num {
  font-family: var(--serif);
  font-size: 44px;
  font-weight: 500;
  line-height: 1;
  color: var(--slate);
  margin-bottom: 8px;
}
.stat-label {
  font-family: var(--sans);
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--gray-500);
}
.stat-delta {
  font-family: var(--mono);
  font-size: 11px;
  margin-top: 6px;
}
.stat-delta.up { color: var(--olive); }
.stat-delta.flat { color: var(--gray-500); }
```

Two details to call out. First, the `.stat-card.warn` variant: it adds a 4px clay left border *and subtracts 1px from `padding-left`* so the total box width stays identical to the un-warned cards. Without that compensation the warned card's content would shift 4px right and break the grid's optical alignment. Always pair a left-border accent with a compensating padding adjustment.

Second, the typography hierarchy inside the card is deliberate and worth memorising as a primitive: a 44px serif number, a 12px uppercase tracked sans label, and an 11px mono delta. Three faces, three sizes, three roles — magnitude, name, change. The number is in `--serif` (not the page's default sans) because at 44px the serif's character does the heavy lifting; in sans it would just read as "big text" rather than "headline number." The delta in mono signals "this came out of a calculation" — `+3 vs wk10`, `±0`, `SEV-2 · 47m` all have a tabular, computed flavor that the mono treatment reinforces.

The mobile breakpoint at 720px collapses to 2×2 rather than stacking 4×1 — at four-deep a vertical stack feels like a list, not a band; 2×2 preserves the "summary" gestalt.

## Highlights: prose bullets with square clay markers

After the numbers comes the narrative — three short paragraphs in list form, each leading with a bold clause that doubles as a headline.

```html
<section>
  <h2>Highlights</h2>
  <hr class="rule">
  <ul class="highlights">
    <li>
      <strong>Bulk task editing shipped to 100%.</strong> The multi-select
      toolbar landed behind a flag on Monday and ramped to all workspaces by
      Thursday with no error-rate regression.
    </li>
    <li>
      <strong>Sync API p95 down 38%.</strong> Replacing per-task auth checks
      with a scoped batch lookup cut the hot path from 410ms to 255ms on the
      staging load test.
    </li>
    <li>
      <strong>One SEV-2 on Wednesday</strong> &mdash; a config rollout pushed
      a bad connection-pool limit to the sync workers. Mitigated in 47 minutes;
      full postmortem linked below.
    </li>
  </ul>
</section>
```

```css
.highlights {
  list-style: none;
  margin: 0;
  padding: 0;
}
.highlights li {
  position: relative;
  padding: 0 0 14px 26px;
  font-size: 15px;
  color: var(--gray-700);
}
.highlights li::before {
  content: "";
  position: absolute;
  left: 6px;
  top: 8px;
  width: 7px;
  height: 7px;
  border-radius: 2px;
  background: var(--clay);
}
.highlights li strong {
  color: var(--slate);
  font-weight: 600;
}
```

The bullet is a 7×7 clay square with a 2px corner radius — not a circle, not a dash. Squares feel architectural and a little newspaper-y, which suits the document register; circles would feel webby. The `border-radius: 2px` softens the corners just enough that the bullets don't read as harsh at body-text size; at 7px a perfect square corner looks like a bug.

The lead-with-bold pattern (`<strong>` clause + period + supporting prose) is the load-bearing rhythm of this section. A reader skimming sees three bold phrases — "Bulk task editing shipped to 100%", "Sync API p95 down 38%", "One SEV-2 on Wednesday" — and gets the week. The supporting sentence is for the reader who slows down on the line that matters to them. Don't write highlights as single sentences; write them as bold-lead paragraphs.

The bold uses `var(--slate)` against the lighter `var(--gray-700)` body, doubling the typographic weight signal with a color contrast signal. The 14px padding-bottom on each `<li>` (rather than `gap: 14px` on the `<ul>`) is deliberate — it bakes the rhythm into the items themselves so they survive being reordered or filtered.

## Shipped table: PRs as rows with risk dots

Shipped work is presented as a table because tables scan faster than card grids when the rows have the same shape. The columns — PR number, title, author, risk — are exactly what a reviewer would ask, in the order they'd ask them.

```html
<section>
  <h2>Shipped</h2>
  <hr class="rule">
  <table class="shipped">
    <thead>
      <tr>
        <th style="width: 90px;">PR</th>
        <th>Title</th>
        <th style="width: 140px;">Author</th>
        <th style="width: 100px;">Risk</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><a class="pr-link" href="#">#4871</a></td>
        <td>Bulk edit toolbar: selection model + keyboard shortcuts</td>
        <td class="author">Mira Okafor</td>
        <td><span class="risk"><span class="risk-dot med"></span>Med</span></td>
      </tr>
      <!-- ...more rows... -->
      <tr>
        <td><a class="pr-link" href="#">#4879</a></td>
        <td>Migrate reminder scheduler to idempotent job keys</td>
        <td class="author">Priya Anand</td>
        <td><span class="risk"><span class="risk-dot high"></span>High</span></td>
      </tr>
    </tbody>
  </table>
</section>
```

```css
table.shipped {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
  overflow: hidden;
}
table.shipped thead th {
  text-align: left;
  font-family: var(--sans);
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--gray-500);
  background: var(--gray-100);
  padding: 12px 16px;
  border-bottom: 1px solid var(--gray-300);
}
table.shipped tbody td {
  padding: 13px 16px;
  border-bottom: 1px solid var(--gray-100);
  font-size: 14px;
  vertical-align: middle;
}
table.shipped tbody tr:last-child td {
  border-bottom: none;
}
table.shipped tbody tr:hover {
  background: var(--ivory);
}
.pr-link {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--clay);
  text-decoration: none;
  border-bottom: 1px dotted transparent;
}
.pr-link:hover {
  border-bottom-color: var(--clay);
}
.author {
  color: var(--gray-700);
  font-size: 13px;
}
.risk {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 12px;
  color: var(--gray-500);
}
.risk-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  flex-shrink: 0;
}
.risk-dot.low { background: var(--olive); }
.risk-dot.med { background: var(--clay); }
.risk-dot.high { background: var(--rust); }
```

The trick that makes a table feel like part of the document rather than a foreign object is the combination of `border-collapse: separate` + `border-spacing: 0` + `overflow: hidden` on the table itself. That lets the outer 12px border-radius actually clip the corner cells, so the table reads as a single rounded panel instead of a rectangular grid bolted into a rounded frame. With `border-collapse: collapse` the corner cells would punch through the radius.

The header row uses `var(--gray-100)` as background — slightly darker than `var(--ivory)` body, lighter than `var(--gray-300)` borders — so it feels like a tab on a folder rather than a heavy banner. The column labels are 11px uppercase tracked, which is the page's universal "this is a label" treatment (matched in `.stat-label`, `.carry-tag`, and the footer).

Three width signals worth noting. PR column is fixed at 90px (mono `#4871` is short and predictable). Author column at 140px (room for a two-word name without truncation). Risk at 100px (a 9px dot + a three-letter word). The title column takes the rest. Fixed widths on the bookend columns let the title column flex with the viewport without ever stealing space from the columns that need to be readable.

The risk-dot triad — olive / clay / rust for low / med / high — uses the page's full warning gradient. Olive is the only color on the page that means "good"; clay is the page's primary accent and also its warning color; rust is reserved for "this is bad," used here for High risk and nowhere else. Pairing the dot with the word ("Med", "High") rather than relying on color alone is the accessibility move — colorblind readers still get the signal.

`pr-link` deserves a closer look. The dotted underline trick — `border-bottom: 1px dotted transparent` that becomes `border-bottom-color: var(--clay)` on hover — gives you a hoverable underline without the layout shift that comes from toggling `border-bottom-width`. The transparent border occupies the space at rest; only its color animates on hover.

Row-hover sets `background: var(--ivory)` — the same ivory as the page background. That makes the hovered row visually "lift" from the white table back to the document body, suggesting "this row is the one you're considering." Cheap, effective, no JS.

## Velocity chart: an inline SVG bar chart with one accent bar

The chart is hand-laid SVG, not a library — under 50 lines of markup, and every coordinate is explicit. That's the right call for a static weekly report: no runtime dependency, the SVG reads cleanly in source diff, and the values are auditable.

```html
<section>
  <h2>Velocity</h2>
  <hr class="rule">
  <div class="chart-panel">
    <svg viewBox="0 0 640 180" role="img" aria-label="PRs merged per day">
      <!-- gridlines -->
      <line x1="48" y1="20"  x2="620" y2="20"  stroke="#F0EEE6" stroke-width="1"/>
      <line x1="48" y1="60"  x2="620" y2="60"  stroke="#F0EEE6" stroke-width="1"/>
      <line x1="48" y1="100" x2="620" y2="100" stroke="#F0EEE6" stroke-width="1"/>
      <line x1="48" y1="140" x2="620" y2="140" stroke="#D1CFC5" stroke-width="1.5"/>

      <!-- y-axis labels -->
      <text x="40" y="144" text-anchor="end" font-family="system-ui" font-size="11" fill="#87867F">0</text>
      <text x="40" y="104" text-anchor="end" font-family="system-ui" font-size="11" fill="#87867F">1</text>
      <text x="40" y="64"  text-anchor="end" font-family="system-ui" font-size="11" fill="#87867F">2</text>
      <text x="40" y="24"  text-anchor="end" font-family="system-ui" font-size="11" fill="#87867F">3</text>

      <!-- bars: 7 days, values 2,3,1,4,2,1,1 (sum 14)
           baseline y=140, unit=40px, bar width=56, gap=24, start x=64 -->
      <!-- Mon: 2 -->
      <rect x="64"  y="60"  width="56" height="80"  rx="6" fill="#E3DACC"/>
      <!-- Tue: 3 -->
      <rect x="144" y="20"  width="56" height="120" rx="6" fill="#E3DACC"/>
      <!-- Wed: 1 -->
      <rect x="224" y="100" width="56" height="40"  rx="6" fill="#E3DACC"/>
      <!-- Thu: 4 (peak) -->
      <rect x="304" y="0"   width="56" height="140" rx="6" fill="#D97757"/>
      <!-- Fri: 2 -->
      <rect x="384" y="60"  width="56" height="80"  rx="6" fill="#E3DACC"/>
      <!-- Sat: 1 -->
      <rect x="464" y="100" width="56" height="40"  rx="6" fill="#E3DACC"/>
      <!-- Sun: 1 -->
      <rect x="544" y="100" width="56" height="40"  rx="6" fill="#E3DACC"/>

      <!-- value labels -->
      <text x="92"  y="54"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">2</text>
      <text x="172" y="14"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">3</text>
      <text x="252" y="94"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">1</text>
      <text x="332" y="14"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#3D3D3A" font-weight="600">4</text>
      <text x="412" y="54"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">2</text>
      <text x="492" y="94"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">1</text>
      <text x="572" y="94"  text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">1</text>

      <!-- x-axis labels -->
      <text x="92"  y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Mon</text>
      <text x="172" y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Tue</text>
      <text x="252" y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Wed</text>
      <text x="332" y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Thu</text>
      <text x="412" y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Fri</text>
      <text x="492" y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Sat</text>
      <text x="572" y="158" text-anchor="middle" font-family="system-ui" font-size="11" fill="#87867F">Sun</text>
    </svg>
    <div class="chart-caption">
      PRs merged per day. Thursday spike is the bulk-edit feature train (4 PRs landed together).
    </div>
  </div>
</section>
```

```css
.chart-panel {
  background: var(--white);
  border: var(--border);
  border-radius: var(--radius-panel);
  padding: 24px 28px 18px;
}
.chart-panel svg {
  display: block;
  width: 100%;
  height: auto;
}
.chart-caption {
  font-size: 12px;
  color: var(--gray-500);
  margin-top: 12px;
}
```

The whole chart fits in a 640×180 viewBox. The geometry is laid out from explicit constants, called out in the inline comment: `baseline y=140, unit=40px, bar width=56, gap=24, start x=64`. With that grid in mind every coordinate becomes legible — Tuesday's bar (value 3) is `y=20, height=120` because 140 − 3×40 = 20, and 3 × 40 = 120. The gridlines sit at exactly the unit boundaries (y=20, 60, 100, 140), so a reader can verify any bar's value by eye against the gridlines.

The choice to draw four gridlines for values 0, 1, 2, 3 — but not for 4, which the Thursday bar reaches — is deliberate. The peak bar pokes above the topmost gridline, which dramatises it. If the gridline ran above the peak, the peak would feel contained; without it, the peak feels like it's breaking through. The baseline (y=140) uses `stroke="#D1CFC5"` (the page's `--gray-300`) at 1.5px to distinguish it from the lighter `#F0EEE6` (`--gray-100`) interior gridlines at 1px. The axis is structure; the gridlines are reference.

The accent bar is the load-bearing storytelling move. Six of seven bars are `fill="#E3DACC"` (`--oat`); Thursday alone is `fill="#D97757"` (`--clay`). The accent says "this one matters" without needing a label, callout, or annotation arrow. The chart caption then provides the *why* in a single sentence: "Thursday spike is the bulk-edit feature train (4 PRs landed together)." Together the colour and the caption do what a paragraph would otherwise have to do — pick out the anomaly and explain it.

The value labels above each bar are a soft `#87867F` (`--gray-500`) except the Thursday "4," which is `#3D3D3A` (`--gray-700`) and `font-weight="600"`. Same trick: make the anomaly's number heavier. This is the chart's only typographic emphasis.

Bar width is 56px with a 24px gap (80px stride), `rx="6"` for the same rounded-square feel as the highlight bullets — geometric but not pixel-sharp. Note that all bars run flush to the baseline (the rectangles' bottom edge is always y=140) and grow upward; the value alone controls `y` and `height`.

The chart is wrapped in a `.chart-panel` (white card, 12px radius, 1.5px border) that sets it visually as a peer to the stat-cards and the shipped table. `padding: 24px 28px 18px` — slightly less bottom padding than top — visually balances the chart's text baseline and the caption beneath. `chart-panel svg { display: block; width: 100%; height: auto; }` lets the SVG scale to the column width while preserving aspect ratio via the viewBox.

If you adapt this chart primitive: keep the 0-3 stride of 40px (`unit=40px`), but reset everything if your max value exceeds the gridline ceiling. The peak-pokes-above-the-top trick only works when one bar is the outlier; in a chart where every bar is high, draw an extra gridline.

## Carryover: an oat panel with carry-tags

The closing content section names what didn't ship. The visual choice — oat background instead of white — is the point. White cards (stat-cards, table, chart) are *wins*; the oat panel is *not-yet*. A reader feels the difference before they read a word.

```html
<section>
  <h2>Carryover</h2>
  <hr class="rule">
  <div class="carryover">
    <div class="carry-item">
      <span class="carry-tag">In review</span>
      <div class="carry-body">
        Workspace export to CSV &mdash; waiting on pagination review.
        <span class="who">&middot; Sam Reyes</span>
      </div>
    </div>
    <div class="carry-item">
      <span class="carry-tag">Blocked</span>
      <div class="carry-body">
        SSO group mapping &mdash; blocked on staging IdP credentials from IT.
        <span class="who">&middot; Priya Anand</span>
      </div>
    </div>
    <div class="carry-item">
      <span class="carry-tag">Slipped</span>
      <div class="carry-body">
        Mobile push reliability dashboard &mdash; deprioritized for incident follow-up.
        <span class="who">&middot; Devon Park</span>
      </div>
    </div>
  </div>
</section>
```

```css
.carryover {
  background: var(--oat);
  border-radius: var(--radius-panel);
  padding: 20px 22px;
}
.carry-item {
  display: flex;
  align-items: baseline;
  gap: 14px;
  padding: 8px 0;
}
.carry-item + .carry-item {
  border-top: 1px solid rgba(20, 20, 19, 0.08);
}
.carry-tag {
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--gray-700);
  background: var(--ivory);
  border-radius: 4px;
  padding: 3px 7px;
  flex-shrink: 0;
}
.carry-body {
  font-size: 14px;
  color: var(--gray-700);
}
.carry-body .who {
  color: var(--gray-500);
  font-size: 12px;
}
```

A few details. The carryover panel has no border — the oat fill itself is the boundary, and the contrast against the ivory page is enough to define the edge. Adding a 1.5px border here would over-frame it; the softness is the message.

The internal item separator is `rgba(20, 20, 19, 0.08)` — a low-alpha slate, not `var(--gray-300)`. The reason is that gray-300 was designed to read against `var(--ivory)` and `var(--white)`; against oat it loses contrast and disappears. The translucent slate carries through any background colour, which makes the rule-between-items pattern portable.

The `carry-tag` is a tinted pill: mono, uppercase, oat-on-ivory inversion — the tag itself uses the ivory page background as its fill, against the oat panel. This is the cheapest possible badge: no border, just a colour swap from the surrounding fill. `flex-shrink: 0` keeps the tag from compressing when the body text is long. The tag values ("In review", "Blocked", "Slipped") are the canonical three states for a status-report carryover; resist adding more — three is the most readers can hold while skimming.

The `.who` attribution is a `<span>` inside the body text, comma-separated by the middot. It deliberately doesn't get its own column or row — assignment matters less than status here. Compare this to the shipped table, where Author has a dedicated column: in shipped work the assignment is a fact worth indexing; in carryover work it's a footnote.

## Footer: a paper trail

```html
<footer>
  Sources: git log main..HEAD &middot; CI dashboard &middot; deploy log
  &nbsp;&mdash;&nbsp; generated Mar 16 2025 18:02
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

The footer is a deliberate echo of the `auto-pill` in the header: mono, gray-500, small. The page brackets itself with provenance — "this was generated, here's where the data came from, here's when." For a recurring auto-generated report this matters: a reader who sees a number that looks wrong can audit the source. The 64px top margin (vs. the 52px between sections) gives the footer extra air, signalling "we're done."

## Interactions

There is no JavaScript on this page. The only interactive primitives are CSS:

```css
table.shipped tbody tr:hover { background: var(--ivory); }

.pr-link {
  border-bottom: 1px dotted transparent;
}
.pr-link:hover {
  border-bottom-color: var(--clay);
}
```

Both hover affordances are about *reading*, not *acting*. The row hover helps the eye track across long table rows; the link hover confirms the PR number is clickable. Neither changes layout, neither requires JS, neither has any visible focus or active state. A status report is closer to a memo than to an app — the absence of interaction is correct.

If the report ever needs interactivity, the lightweight additions worth considering (in roughly increasing weight): a "copy as markdown" button in the header for sharing into Slack; a `details/summary` collapse on long row sets in the shipped table; a print stylesheet that strips background fills and uses page-break-inside rules. Anything heavier — filtering, sorting, drill-down panels — turns the report into a dashboard and breaks the read-once-and-archive contract.

## Common variations on this pattern

- **Monthly or quarterly rollup** — keep the same shell but enlarge each section. The shipped table becomes grouped by week (a `<tbody>` per week with a sub-header row). The velocity chart switches from 7 daily bars to ~12 weekly bars on a wider viewBox. The four-card summary band still works at the top but with different metrics (releases, MTTR, customer-reported bugs, deploy frequency).
- **Multiple teams in one report** — repeat the (Highlights → Shipped → Velocity → Carryover) block per team, each prefixed with a team name H2 in serif and a smaller h3 for the section subheadings. Don't replicate the summary band per team; keep one org-wide band at the top.
- **Personal weekly review** — drop the velocity chart and the auto-pill (a person is writing this). Replace "Shipped" (PRs) with "Done" (tasks) and add a "Learning" section in place of "Highlights" if the audience is the author themselves rather than a manager.
- **Customer-facing release notes** — keep the highlights and shipped sections, drop carryover and velocity entirely, and add screenshots inside the highlight list items. Risk dots become unnecessary; the audience doesn't care about technical risk.
- **Different accent palette** — the clay/olive/rust risk triad is specific to a positive-default brand. For a more neutral brand, swap to gray-500/clay/rust (so the default state is unsaturated rather than positive). The accent bar in the velocity chart should always be the brand's primary clay-equivalent — that's the one consistent rule.

## What this pattern is *not* for

- **Live dashboards** — use a real dashboard tool. This pattern is a frozen weekly artifact, not a real-time view. If a number on the page is stale by Wednesday afternoon, you're using the wrong pattern.
- **Incident post-mortems** — use Pattern 17 (Incident Timeline / Post-Mortem). A SEV-2 mention in the highlights of this pattern links *out* to a full post-mortem; it doesn't try to be one inline.
- **Multi-quarter strategy reviews** — the 860px reading column and section-per-topic structure breaks down once content runs past about four screens. For long-form strategic writing, use Pattern 14 (Feature Explainer) with a sticky sidebar nav.
- **Triaging upcoming work** — use Pattern 18 (Ticket Triage Board) for sorting items into priority columns. Carryover here is a *report* of what didn't ship, not a *workspace* for deciding what ships next.
