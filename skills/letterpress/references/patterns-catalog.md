# HTML Patterns Catalog

Twenty patterns for agent-produced HTML artifacts. Each entry covers what the pattern is, when to use it, the key structural elements, and the implementation approach.

**All CSS snippets assume the design system from SKILL.md is already in place** — the `:root` color tokens, typography stacks, and base styles. Patterns below only show pattern-specific additions.

---

## 1. Exploration & Planning

### Pattern 1: Code Approaches Comparison

**When to use:** The user is uncertain about which technical approach to take. They need to compare multiple solutions side by side.

> **Full implementation guide:** `references/exploration-code-approaches.md` covers the three-column approach grid, numbered approach cards, slate-background code panels with syntax highlighting, dot-coded pros/cons tables, the mono fact-chips row, and the clay-bordered Recommendation aside. Read it when actually building this artifact.

**Key elements:**
- Three-column grid (CSS Grid, `grid-template-columns: repeat(3, minmax(0, 1fr))`)
- Each column = one approach card with number badge, title, one-liner, code block, tradeoffs table, chips footer
- Tradeoffs as a two-column table (pros/cons) with colored dot indicators
- Recommendation section at the bottom: `border-left: 4px solid var(--clay)`

**Structure:**
```
.eyebrow → h1 → .prompt-box (the prompt that generated this)
.approaches grid:
  .approach card:
    .approach-head: .num badge + h2 + p
    .code: pre with syntax highlighting
    .tradeoffs: .row × N (.pro | .con)
    .chips: .chip × N (Bundle impact, Testability, Reuse, SSR safe)
.reco: h2 + p (recommendation callout)
```

**Key CSS:**
```css
.approaches {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 28px;
  margin-bottom: 56px;
}
@media (max-width: 1100px) { .approaches { grid-template-columns: 1fr; } }

.approach {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.approach-head h2 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 21px;
  color: var(--slate);
  margin-bottom: 6px;
}
.approach-head p { font-size: 14px; color: var(--gray-500); }

.reco {
  border-left: 4px solid var(--clay);
  background: var(--white);
  border-radius: 0 12px 12px 0;
  padding: 24px 28px;
}
.reco h2 { font-family: var(--serif); font-weight: 500; font-size: 22px; color: var(--slate); }
```

### Pattern 2: Visual Design Directions

**When to use:** The user wants to explore layout, color palette, or visual style options before committing.

> **Full implementation guide:** `references/exploration-visual-designs.md` covers four canonical archetypes (Minimal / Illustrated / Playful / Instructional), the SVG spot-illustration approach, the bob/shadow motion primitives, the CSS-counter pattern for numbered steps, and the seg-control theme toggle. Read it when actually building this artifact.

**The principle — span the design space, don't smear it:**
The point is to show fundamentally different *philosophies*, not four versions of the same idea with tweaked colors. The canonical four archetypes for a component:

| Archetype       | Stance                                    | Best when                                                       |
|-----------------|-------------------------------------------|-----------------------------------------------------------------|
| Minimal         | Pure typography, one quiet action         | Surrounding UI already carries the personality                  |
| Illustrated     | Small spot illustration anchors the eye   | Object model needs explaining but copy would be heavy           |
| Playful         | Subtle continuous motion                  | First impressions matter; brand allows whimsy                   |
| Instructional   | Numbered onboarding steps                 | User is new to the product, not just the view                   |

**Key elements:**
- Sticky toolbar at top with seg-control theme toggle (`:has(input:checked)` for highlight)
- 2×2 artboard grid — each artboard is a white card containing a rendered "stage"
- Stage (280px tall) renders the actual component variant live, on ivory or slate background
- Scoped CSS variables on `.stage` (`--fg`, `--muted`, `--line`, `--panel`) flip when `.dark` is applied — variant CSS references these, not the global tokens, so the same markup works on both surfaces
- Tag badge in top-left of each artboard (mono font, oat background)
- Rationale paragraph below each stage — two clauses: *what the direction is* + *when it works*

**Structure:**
```
.toolbar (sticky): title + theme toggle (.seg control)
.page-head: .eyebrow + h1 + .prompt-box
.board (2-column grid):
  .artboard:
    .tag ("A — Minimal")
    .stage (light or dark):
      actual rendered component variant
    .rationale (when this works best)
```

**Key CSS:**
```css
.toolbar {
  position: sticky; top: 0; z-index: 10;
  background: var(--ivory);
  border-bottom: 1.5px solid var(--gray-300);
  padding: 14px 32px;
  display: flex; align-items: center; gap: 18px;
  font-size: 13px;
}

.board { display: grid; grid-template-columns: 1fr 1fr; gap: 32px; }
@media (max-width: 960px) { .board { grid-template-columns: 1fr; } }

.artboard {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 20px;
  position: relative;
}

.stage {
  height: 280px;
  border-radius: 8px;
  border: 1.5px solid var(--gray-300);
  background: var(--ivory);
  display: flex; align-items: center; justify-content: center;
  padding: 24px;
  overflow: hidden;
  transition: background 0.15s, border-color 0.15s;
}
.stage.dark { background: var(--slate); border-color: var(--slate); }

.tag {
  position: absolute; top: 14px; left: 14px;
  font-family: var(--mono); font-size: 11px;
  background: var(--oat); color: var(--slate);
  padding: 4px 10px; border-radius: 8px; z-index: 2;
}

.rationale {
  margin-top: 16px;
  font-size: 13px; color: var(--gray-500); line-height: 1.5;
}
```

**Scoped stage tokens — the reason one set of variant CSS works on both themes:**
```css
.stage        { --fg: var(--slate); --muted: var(--gray-500); --line: var(--gray-300); --panel: var(--white); }
.stage.dark   { --fg: #F0EEE6;      --muted: #9C9A93;         --line: #3D3D3A;         --panel: #1F1E1B;     }
```

**Seg-control theme toggle:**
```css
.seg {
  display: inline-flex;
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  overflow: hidden;
  background: var(--white);
}
.seg label {
  padding: 6px 14px; cursor: pointer;
  font-size: 13px; color: var(--gray-700); user-select: none;
}
.seg label + label { border-left: 1.5px solid var(--gray-300); }
.seg input { display: none; }
.seg label:has(input:checked) { background: var(--oat); }
.seg input:checked + span { color: var(--slate); font-weight: 600; }
```

```javascript
const stages = document.querySelectorAll('.stage');
document.getElementById('bg-seg').addEventListener('change', e => {
  stages.forEach(s => s.classList.toggle('dark', e.target.value === 'dark'));
});
```

### Pattern 3: Implementation Plan

**When to use:** The user has chosen a direction and needs a handoff-ready plan for implementation.

> **Full implementation guide:** `references/implementation-plan.md` covers the four-cell summary strip, numbered milestone timeline with continuous dot-and-line spine, SVG data-flow diagram with gray-solid + dashed-clay arrow conventions, paired component mockups, dark code panel with syntax highlighting, tinted risk table, and clay-bordered open-question cards. Read it when actually building this artifact.

**Key elements:**
- Summary strip: 4 metric cards in a row (estimates, risk, etc.)
- Section headers with number badge + h2 + intro paragraph
- Milestone timeline: grid with when | dot+line | content columns
- Data-flow diagram: SVG with box/hot styling
- Risk table: standard HTML table with clay accent on high-risk rows
- Inline code blocks for risky code sections

**Structure:**
```
.page-head: .eyebrow + h1 + .prompt-box
.summary strip: 4 × .cell (k label + v value)
section × N:
  .sec-head: .num badge + h2
  .sec-intro: p
  .milestones:
    .milestone: .when | .dot | .body
section: data-flow diagram (SVG)
section: risk table
```

**Key CSS:**
```css
.summary {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  margin-bottom: 64px;
}
.summary .cell {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 18px 20px;
}
.summary .k {
  font-family: var(--mono);
  font-size: 11px; text-transform: uppercase;
  letter-spacing: 0.06em; color: var(--gray-500);
  margin-bottom: 6px;
}
.summary .v { font-size: 17px; color: var(--slate); font-weight: 600; }

.sec-head {
  display: flex; align-items: baseline; gap: 14px;
  margin-bottom: 8px;
}
.sec-head h2 {
  font-family: var(--serif); font-weight: 500;
  font-size: 26px; color: var(--slate);
}

/* Timeline */
.milestone {
  display: grid;
  grid-template-columns: 120px 28px 1fr;
  gap: 0 18px;
  position: relative;
}
.milestone .dot {
  width: 12px; height: 12px;
  border-radius: 50%;
  background: var(--white);
  border: 2px solid var(--clay);
  margin-top: 4px;
}
```

---

## 2. Code Review & Understanding

### Pattern 4: Annotated Pull Request

**When to use:** Reviewing a PR — the agent reads the diff and produces an annotated review.

> **Full implementation guide:** `references/code-review-pr.md` covers the risk-map of jump-link chips, full diff cards (slate background, three-column row grid, speech-bubble margin notes with rotated-border CSS triangles), collapsed safe files via `<details>`, and the checkbox footer that turns blocking comments into a to-do list. Read it when actually building this artifact.

**Key elements:**
- Diff rendered with syntax highlighting (slate background)
- Margin notes positioned beside relevant diff lines
- Severity tags: critical (clay/rust), warning (amber), nit (gray-500), praise (olive)
- Jump links at the top to each finding
- Overall assessment in a TL;DR box

**Structure:**
```
.eyebrow: "Code Review · repo/name #NNN"
h1: PR title
.tldr: overall assessment
Finding nav: linked list
.diff-container (main + aside layout):
  main: diff lines with .diff-add / .diff-remove
  aside (sticky): margin notes with severity indicators
```

**Key CSS:**
```css
.diff-container { display: grid; grid-template-columns: 1fr 280px; gap: 24px; }
.diff-line {
  font-family: var(--mono); font-size: 12.5px;
  padding: 2px 12px; line-height: 1.7;
}
.diff-add { background: rgba(120, 140, 93, 0.10); }
.diff-remove { background: rgba(217, 119, 87, 0.08); }
.note {
  background: var(--white); border: 1.5px solid var(--gray-300);
  border-left: 3px solid var(--gray-500);
  border-radius: 0 8px 8px 0;
  padding: 10px 14px; margin-bottom: 8px; font-size: 13px;
}
.note.critical { border-left-color: #B04A3F; }
.note.warning  { border-left-color: var(--clay); }
.note.praise   { border-left-color: var(--olive); }
```

### Pattern 5: PR Writeup for Reviewers

**When to use:** The author wants to help reviewers understand their PR quickly.

> **Full implementation guide:** `references/pr-writeup.md` covers the TL;DR, before/after panels, ordered collapsible file tour with syntax-highlighted inline diffs, numbered focus pointers, done/undone test checklist, connected rollout-step strip, and the sticky TOC — all zero-JS. Read it when actually building this artifact.

**Key elements:**
- Motivation in a TL;DR box
- Before/After side-by-side comparison
- File-by-file tour table: path | why changed | review priority badge | line count
- "Focus review here" callout highlighting 2-3 key files

**Structure:**
```
.eyebrow: "PR Writeup · repo#NNN"
h1: PR title
.tldr: motivation
Before/After: two-column grid
File tour: table
  each row: .path | .why | priority badge | +N/-M
Focus callout: gotchas-style panel
```

### Pattern 6: Module Map

**When to use:** Understanding an unfamiliar package — showing the shape of the code visually.

> **Full implementation guide:** `references/code-understanding.md` covers the U-shaped SVG flow diagram with a single "hot" trust-boundary node, the numbered callstack walkthrough with collapsible source snippets, and the sticky aside with a key-files list plus a clay-bordered gotchas panel. Read it when actually building this artifact.

**Key elements:**
- Main + sidebar layout (sticky sidebar)
- SVG flow diagram: `.box` for normal modules, `.box.hot` for the hot path
- Walkthrough steps: numbered badge circle + content, hot step highlighted
- Collapsible code snippets in each step
- Sidebar: key files list + gotchas panel

**Structure:**
```
.page (main + aside grid):
  header (full width): .repo-line + h1 + .summary
  main:
    h2 + .diagram-panel (SVG flow diagram)
    h2 + .step × N (walkthrough)
  aside (sticky):
    .panel: h3 + .key-files list
    .gotchas: h3 + ul
```

**Key CSS:**
```css
.page {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 40px;
}

/* SVG diagram */
.flow .box { fill: #fff; stroke: var(--gray-300); stroke-width: 1.5; }
.flow .box.hot { fill: rgba(217,119,87,0.10); stroke: var(--clay); }
.flow .arrow { stroke: var(--gray-500); stroke-width: 1.5; fill: none; }

/* Walkthrough steps */
.step {
  display: grid;
  grid-template-columns: 44px 1fr;
  gap: 18px;
  padding: 20px 0;
  border-bottom: 1.5px solid var(--gray-150);
}
.badge {
  width: 34px; height: 34px;
  border-radius: 50%;
  background: var(--oat);
  border: 1.5px solid var(--gray-300);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--mono); font-weight: 600;
  color: var(--slate); font-size: 14px;
}
.step.hot .badge {
  background: rgba(217,119,87,0.14);
  border-color: var(--clay);
  color: var(--clay);
}

/* Sidebar */
aside { position: sticky; top: 24px; align-self: start; }
.panel {
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  background: var(--white);
  padding: 18px 20px;
  margin-bottom: 20px;
}
.panel h3 {
  font-family: var(--sans); font-size: 11px; font-weight: 600;
  text-transform: uppercase; letter-spacing: 0.08em;
  color: var(--gray-500); margin-bottom: 12px;
}
.gotchas {
  border: 1.5px solid var(--clay);
  border-radius: 12px;
  background: rgba(217, 119, 87, 0.06);
  padding: 18px 20px;
}
.gotchas h3 { color: var(--clay); }
.gotchas li { padding-left: 16px; position: relative; font-size: 13px; margin-bottom: 8px; }
.gotchas li::before {
  content: ""; position: absolute; left: 0; top: 8px;
  width: 5px; height: 5px;
  background: var(--clay); border-radius: 2px;
}
```

---

## 3. Design

### Pattern 7: Living Design System

**When to use:** Reviewing or documenting design tokens from a codebase.

> **Full implementation guide:** `references/design-system.md` covers grouped color swatches (Primary / Neutral / Semantic), the six-row type-scale specimen, the eight-step proportional spacing ruler, paired radius and elevation card rows, and four core components (Button, Input, Checkbox, Badge) each rendered as themselves with mono code-tag labels. Read it when actually building this artifact.

**Key elements:**
- Color swatches grid: each with name, hex value, and rendered swatch
- Type scale: each level rendered as itself
- Spacing scale: horizontal bars proportional to value
- Click-to-copy on every value

**CSS pattern:**
```css
.swatch-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 16px; }
.swatch {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  overflow: hidden;
}
.swatch .color {
  height: 80px;
  border-bottom: 1.5px solid var(--gray-300);
}
.swatch .info {
  padding: 10px 14px;
  font-family: var(--mono); font-size: 12px;
}
.swatch .info .name { color: var(--slate); font-weight: 600; display: block; }
.swatch .info .hex { color: var(--gray-500); cursor: pointer; }
```

### Pattern 8: Component Variants

**When to use:** Reviewing all states of a single component on one sheet.

> **Full implementation guide:** `references/component-variants.md` covers the 3-column matrix of six structural variants of a single Card (flat / outlined / elevated / accent-stripe / inset / horizontal), the sticky toolbar whose range/radio/checkbox controls live-mutate `:root` CSS custom properties, and the hover-triggered snippet panel that interpolates toolbar values into JSX preview text. Read it when actually building this artifact.

**Key elements:**
- Contact sheet layout: grouped rows by variant dimension
- Each variant cell: rendered instance + mono label below
- Edge cases section: long text, empty state, error state, loading skeleton

---

## 4. Prototyping

### Pattern 9: Animation Sandbox

**When to use:** Tuning an animation/transition before wiring it into real code.

> **Full implementation guide:** `references/prototype-animation.md` covers the click-to-complete task row with a five-beat micro-celebration (circle flash + checkmark draw + strikethrough sweep + confetti burst + row collapse), the side panel that rewrites a single `--ease` CSS variable across every transition, the annotated keyframe timeline, and the dark copy-paste CSS snippet for engineering handoff. Read it when actually building this artifact.

**Key elements:**
- The animated element in a stage area
- Sliders for parameters (duration, easing, distance)
- Generated CSS output box that updates live
- Preset buttons for common easing curves

**Key CSS for sliders:**
```css
input[type="range"] {
  width: 100%;
  accent-color: var(--clay);
}
.param {
  display: flex; align-items: center; gap: 12px;
  margin-bottom: 10px;
}
.param label {
  font-family: var(--mono); font-size: 12px;
  color: var(--gray-500); min-width: 80px;
}
.param .val {
  font-family: var(--mono); font-size: 12px;
  color: var(--slate); min-width: 48px; text-align: right;
}
```

### Pattern 10: Clickable Flow

**When to use:** Prototyping a multi-step user interaction.

> **Full implementation guide:** `references/prototype-interaction.md` covers a drag-to-reorder sidebar prototype using native HTML5 drag-and-drop with midpoint hit-testing, the clay indicator line with leading dot, the 2×3 grip-dot affordance, the oat questions panel — plus a "Common variations" section that maps the multi-screen step-dots/Back-Next-Confirm wizard case onto the same skeleton. Read it when actually building this artifact.

**Key elements:**
- Multiple screens (show/hide via JS)
- Step indicator dots at top
- Navigation buttons (Back/Next/Confirm)
- Each screen is a `.stage` with the UI mockup

```javascript
let step = 0;
const screens = document.querySelectorAll('.screen');
function show(n) {
  screens.forEach((s, i) => s.style.display = i === n ? 'flex' : 'none');
  document.querySelectorAll('.step-dot').forEach((d, i) => d.classList.toggle('active', i === n));
  step = n;
}
```

---

## 5. Illustrations & Diagrams

### Pattern 11: SVG Figure Sheet

**When to use:** Multiple diagrams needed for documentation or blog posts.

> **Full implementation guide:** `references/svg-illustrations.md` covers three self-contained 720×320 SVG diagrams (FIFO job queue, exponential-backoff retry timeline, fan-out/fan-in flow), plus the documented palette and stroke-width conventions every figure follows so a sheet of diagrams stays visually consistent. Read it when actually building this artifact.

**Key elements:**
- Grid of figure cards, each containing inline SVG
- Consistent SVG styling: stroke var(--gray-500), fill var(--gray-300), 1.5px stroke-width
- Each figure has a caption below
- Hover to highlight individual figures

**SVG color conventions:**
```css
svg .st { stroke: var(--gray-500); fill: none; stroke-width: 2.5; }
svg .fl { fill: var(--gray-300); }
svg .cl { fill: var(--clay); }
svg .ol { fill: var(--olive); }
svg .oa { fill: var(--oat); stroke: var(--gray-500); stroke-width: 2.5; }
svg .sl { fill: var(--slate); }
```

### Pattern 12: Annotated Flowchart

**When to use:** Explaining a process like a deploy pipeline or data processing flow.

> **Full implementation guide:** `references/flowchart-diagram.md` covers a click-driven SVG deploy-pipeline flowchart where each step (process box, terminal pill, diamond gate, success/failure tinted node) updates a sticky side panel with its title, technology/duration meta, prose description, and code snippet. Read it when actually building this artifact.

**Key elements:**
- SVG flowchart with clickable step boxes
- Detail panel that updates on click (shows: what runs, timing, failure paths)
- Color coding: success path green, failure clay, optional gray

**Click interaction:**
```javascript
document.querySelectorAll('.flow-step').forEach(step => {
  step.addEventListener('click', () => {
    document.querySelectorAll('.flow-step').forEach(s => s.classList.remove('selected'));
    step.classList.add('selected');
    document.getElementById('detail-panel').innerHTML =
      document.getElementById('detail-' + step.dataset.key).innerHTML;
  });
});
```

---

## 6. Decks

### Pattern 13: Arrow-Key Slide Deck

**When to use:** Creating a presentation from notes, Slack threads, or design docs.

> **Full implementation guide:** `references/slide-deck.md` covers a six-slide deck (title, shipped, in-progress with progress bars, metrics with sparkline, inverted decision card, next-week pipeline), navigated by arrow keys plus Space, using CSS `scroll-snap` as the transition engine and an `IntersectionObserver` to keep the slide counter in sync with any form of navigation. Read it when actually building this artifact.

**Key elements:**
- Each slide is a `<section>` tag, full viewport
- Left/Right arrow keys navigate
- Slide counter in corner
- Large serif headings, minimal content per slide

**Full slide CSS:**
```css
body { margin: 0; overflow: hidden; background: var(--ivory); }
.slide {
  display: none;
  width: 100vw; height: 100vh;
  padding: 64px;
  place-content: center;
}
.slide.active { display: grid; }
.slide h1 { font-family: var(--serif); font-weight: 500; font-size: 48px; color: var(--slate); }
.slide h2 { font-family: var(--serif); font-weight: 500; font-size: 32px; color: var(--slate); }
.slide p, .slide li { font-size: 22px; color: var(--gray-700); max-width: 720px; }
#counter {
  position: fixed; bottom: 24px; right: 32px;
  font-family: var(--mono); font-size: 13px; color: var(--gray-500); z-index: 10;
}
```

**JS (~20 lines):**
```javascript
let idx = 0;
const slides = document.querySelectorAll('.slide');
const counter = document.getElementById('counter');
function show(i) {
  slides.forEach((s, j) => s.classList.toggle('active', j === i));
  counter.textContent = `${i + 1} / ${slides.length}`;
}
document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight' && idx < slides.length - 1) show(++idx);
  if (e.key === 'ArrowLeft' && idx > 0) show(--idx);
});
show(0);
```

---

## 7. Research & Learning

### Pattern 14: Feature Explainer

**When to use:** Explaining how a feature works in a codebase.

> **Full implementation guide:** `references/research-feature-explainer.md` covers the sticky sidebar TOC + main content shell, the clay-accented TL;DR, four `<details>` collapsible request-path steps with mono `file:line` tags, the three-tab code panel with hand-rolled clay-highlight syntax tokens, the oat callout, the gotchas list, and the `<dl>` FAQ. Read it when actually building this artifact.

**Key elements:**
- Left sidebar nav (sticky, mono font) + main content layout
- TL;DR box at top with clay left border
- Collapsible `<details>` sections for each step
- Tabbed code snippets (tabbar with mono buttons, active tab has clay bottom border)
- Callout boxes for important caveats

**Tabs JS:**
```javascript
document.querySelectorAll('.tabbar button').forEach(btn => {
  btn.addEventListener('click', () => {
    const parent = btn.closest('.tabs');
    parent.querySelectorAll('button').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    parent.querySelectorAll('pre').forEach(p => p.classList.remove('active'));
    parent.querySelector('#' + btn.dataset.tab).classList.add('active');
  });
});
```

### Pattern 15: Concept Explainer

**When to use:** Teaching an abstract concept with a live interactive demo.

> **Full implementation guide:** `references/research-concept-explainer.md` covers an interactive consistent-hashing demo (SVG ring + sliders for nodes/keys + add/remove/reset buttons), the quantitative "% keys moved" readout that proves the lead paragraph's claim live, the bad/good comparison table versus `hash mod N`, and the sticky sidebar glossary where dotted-underlined terms highlight their definition on hover. Read it when actually building this artifact.

**Key elements:**
- Live interactive demo as the centerpiece (SVG or canvas)
- Comparison table with clay/olive indicators
- Hover-linked glossary: dotted underline on terms, hover tooltip with definition
- Step-by-step walkthrough referencing the demo

**Hover glossary:**
```css
.glossary-term {
  border-bottom: 1px dotted var(--clay);
  cursor: help;
  position: relative;
}
.glossary-term:hover::after {
  content: attr(data-def);
  position: absolute; bottom: 100%; left: 0;
  background: var(--slate); color: var(--ivory);
  padding: 8px 12px; border-radius: 8px;
  font-size: 12px; max-width: 280px; z-index: 10;
  white-space: normal;
}
```

---

## 8. Reports

### Pattern 16: Weekly Status Report

**When to use:** Producing a recurring status update.

> **Full implementation guide:** `references/status-report.md` covers the auto-generated provenance pill header, four-card summary band with a clay-bordered warn variant, bold-led prose highlights, shipped PRs table with risk-dot indicators, inline SVG bar chart with one clay accent bar marking the week's peak, an oat-tinted carryover panel, and a mono source-trail footer. Read it when actually building this artifact.

**Key elements:**
- Summary strip: 4 metric cards (shipped, slipped, coverage, etc.)
- Shipped section: card grid, each card has olive left border accent
- Slipped section: cards with clay left border accent + new ETA
- Small bar chart using CSS/SVG
- Blockers callout using gotchas panel style

**Metric card variant:**
```css
.metric-card {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 18px 20px;
  text-align: center;
}
.metric-value { font-size: 28px; font-weight: 600; color: var(--slate); }
.metric-label {
  font-family: var(--mono); font-size: 11px;
  text-transform: uppercase; letter-spacing: 0.06em;
  color: var(--gray-500); margin-top: 4px;
}
```

### Pattern 17: Incident Timeline / Post-Mortem

**When to use:** Documenting an incident and its resolution.

> **Full implementation guide:** `references/incident-report.md` covers the metadata pill header, dark TL;DR panel, dot-and-rail incident timeline with three dot states (neutral / impact-start in clay / mitigated in olive), root-cause narrative paired with an inline dark diff panel, rounded impact table, checkbox-driven action-items list with strikethrough done-states, and the 1100px-breakpoint fixed right-side TOC. Read it when actually building this artifact.

**Key elements:**
- Impact summary box (top)
- Vertical timeline: time | category badge | event description
- Category badges: detection (blue-tinted), escalation (clay-tinted), mitigation (olive-tinted)
- Log excerpts in code blocks at relevant timeline points
- Root cause narrative section
- Follow-up checklist with checkboxes

**Timeline CSS:**
```css
.timeline-entry {
  display: grid;
  grid-template-columns: 80px 100px 1fr;
  gap: 16px;
  padding: 12px 0;
  border-bottom: 1.5px solid var(--gray-150);
  align-items: baseline;
}
.timeline-time { font-family: var(--mono); font-size: 13px; font-weight: 600; color: var(--gray-500); }
.timeline-badge {
  display: inline-block; padding: 2px 10px; border-radius: 8px;
  font-family: var(--mono); font-size: 11px; font-weight: 600;
  text-transform: uppercase; letter-spacing: 0.04em;
}
.badge-detection  { background: rgba(74, 144, 217, 0.10); color: #4a7ab5; }
.badge-escalation { background: rgba(217, 119, 87, 0.10); color: var(--clay); }
.badge-mitigation { background: rgba(120, 140, 93, 0.10); color: var(--olive); }
```

---

## 9. Custom Editors

### Pattern 18: Ticket Triage Board

**When to use:** Sorting items (tickets, ideas) into priority columns.

> **Full implementation guide:** `references/editor-triage-board.md` covers the four-column Now/Next/Later/Cut kanban with draggable ticket cards, click-a-tag filtering with dimming, live count + estimate-points totals per column, and the "Copy as markdown" export that flips the slate button to olive for 1.2 seconds on success. Read it when actually building this artifact.

**Key elements:**
- Columns: Now / Next / Later / Cut
- Items are draggable between columns (HTML Drag and Drop API)
- Column header shows count badge
- "Copy as markdown" export button at bottom

**Drag and drop:**
```javascript
let dragItem = null;
document.querySelectorAll('.ticket').forEach(item => {
  item.setAttribute('draggable', true);
  item.addEventListener('dragstart', () => { dragItem = item; item.classList.add('dragging'); });
  item.addEventListener('dragend', () => { item.classList.remove('dragging'); });
});
document.querySelectorAll('.column').forEach(col => {
  col.addEventListener('dragover', e => { e.preventDefault(); });
  col.addEventListener('drop', () => { if (dragItem) col.appendChild(dragItem); });
});
```

**Column styling:**
```css
.board { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
.column {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 16px;
  min-height: 400px;
}
.column h2 {
  font-family: var(--serif); font-weight: 500; font-size: 18px;
  color: var(--slate); margin-bottom: 12px;
  display: flex; align-items: center; gap: 8px;
}
.column h2 .count {
  font-family: var(--mono); font-size: 11px;
  background: var(--gray-150); color: var(--gray-500);
  padding: 2px 8px; border-radius: 999px;
}
.ticket {
  background: var(--ivory);
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  padding: 12px 14px;
  margin-bottom: 8px;
  cursor: grab;
}
.ticket.dragging { opacity: 0.4; }
```

### Pattern 19: Feature Flag Editor

**When to use:** Managing configuration toggles with dependencies.

> **Full implementation guide:** `references/editor-feature-flags.md` covers the checkbox-as-source-of-truth model where a single `update()` pass on every change recomputes per-row decorations (changed-dot, dependency-warning left-border and tint), group-level on-counts, a sticky-sidebar diff against an `INITIAL` snapshot, a banner counting prerequisite violations, and Copy-diff / Copy-full-JSON / Reset actions with a 1200ms olive copy-flash confirmation. Read it when actually building this artifact.

**Key elements:**
- Toggle switches: CSS-only slider, `.on` class for active state
- Flags grouped by area with section headers
- Dependency warnings when toggling a prerequisite off
- "Copy diff" button: only copies changed flags from initial state

**Toggle CSS:**
```css
.toggle {
  width: 44px; height: 24px;
  border-radius: 12px;
  background: var(--gray-300);
  cursor: pointer;
  transition: background 0.2s;
  position: relative;
  flex-shrink: 0;
}
.toggle.on { background: var(--olive); }
.toggle::after {
  content: ''; position: absolute;
  width: 20px; height: 20px;
  border-radius: 50%;
  background: var(--white);
  top: 2px; left: 2px;
  transition: left 0.2s;
  box-shadow: 0 1px 3px rgba(0,0,0,0.12);
}
.toggle.on::after { left: 22px; }
```

### Pattern 20: Prompt Tuner

**When to use:** Crafting a prompt template with variables and previewing outputs.

> **Full implementation guide:** `references/editor-prompt-tuner.md` covers a contenteditable template on the left that re-renders three sample tickets on the right per keystroke, `{{slot}}` pills (oat for known, dashed clay for typos), a tabular char/token counter, an olive copy-success flash, and a regex-walk + caret-offset-tracking pipeline that keeps the cursor stable through every `innerHTML` rebuild. Read it when actually building this artifact.

**Key elements:**
- Left panel: editable template textarea, variable slots highlighted
- Right panel: 3 sample outputs rendered live as you type
- Variable slots: `{{var}}` styled as pills in the template, filled values in green
- Split-pane layout

**Key CSS:**
```css
.tuner { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
.template-pane, .output-pane {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 20px;
}
.template-pane textarea {
  width: 100%; min-height: 300px;
  font-family: var(--mono); font-size: 13px;
  border: 1.5px solid var(--gray-300);
  border-radius: 8px; padding: 14px;
  background: var(--ivory); color: var(--slate);
  line-height: 1.6; resize: vertical;
}
.sample-output {
  background: var(--gray-150);
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  padding: 16px;
  margin-bottom: 16px;
  font-size: 14px; line-height: 1.6;
}
.filled-var {
  background: rgba(120, 140, 93, 0.15);
  color: var(--olive);
  padding: 1px 6px; border-radius: 4px;
  font-weight: 600;
}
```
