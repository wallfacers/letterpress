---
name: letterpress
description: Produce self-contained HTML artifacts instead of markdown for communication tasks — code review, exploration, design review, prototyping, diagrams, slide decks, research explainers, status reports, and custom editing UIs. Use this skill whenever the user asks you to explain code, compare approaches, review changes, present designs, prototype interactions, draw diagrams, create presentations, explain concepts, write status reports, or build interactive tools. If your output would benefit from spatial layout, visual design, interactivity, or live rendering, produce an HTML file rather than a wall of markdown.
---

# The Unreasonable Effectiveness of HTML

HTML is a dramatically underutilized medium for agent output. Markdown flattens spatial information into linear walls of text. HTML restores the spatial dimension — letting readers scan rather than scroll, react rather than imagine, and interact rather than just read.

A self-contained `.html` file trades a document you'd skim for one you'd actually engage with.

## Core Philosophy

### Spatial over Linear

Diffs, call-graphs, design variants, and comparisons are inherently spatial. Markdown flattens them into sequential walls of text that force the reader to mentally reconstruct relationships. HTML renders them side-by-side, with boxes and arrows, margin notes, and visual hierarchy — making the shape of the information visible at a glance.

### React, Don't Imagine

Live-rendered artifacts let stakeholders point at concrete output instead of mentally constructing it from prose. A color palette rendered as swatches, an animation shown with sliders, a layout displayed in a browser — these convey in seconds what paragraphs of description never could.

### Self-Contained Artifacts

Every output is a single `.html` file. No build step. No dependencies. No `npm install`. No export pipeline. Open it directly in a browser. All CSS, JS, and markup live in one file.

### The Artifact Feeds Back Into the Agent

Every interactive editor must end with an export button — something that turns whatever the user did in the UI back into text they can paste into the agent or commit. The user stays in the loop; the loop gets tighter.

### Fidelity Matched to Purpose

A clickable flow needs enough fidelity to feel whether the interaction is right but doesn't need a full app. An animation sandbox isolates the transition. Match the fidelity level to the decision being made — no more, no less.

### Structure Aids Comprehension

Recurring documents (status reports, post-mortems) benefit disproportionately from added structure and color. A small chart and a colored timeline transform something people skim into something they actually read.

## Decision Guide: When to Produce HTML

Ask yourself: does this output involve any of the following?

| Signal | Markdown is weak because... | HTML is strong because... |
|---|---|---|
| **Comparison** (2+ things side by side) | Sequential text forces mental juggling | Columns, tabs, split panes |
| **Spatial relationships** (architecture, flow, dependencies) | Text can't draw boxes and arrows | Inline SVG, CSS grid, canvas |
| **Visual review** (colors, layout, typography, animation) | Can't render design tokens | Browser is the native medium |
| **Interactivity** (filtering, sorting, drag-drop, tuning) | Static text | JS enables direct manipulation |
| **Structure + navigation** (long documents with sections) | Linear scroll only | Collapsible sections, tabs, glossaries |
| **Recurring format** (same document type produced repeatedly) | No template enforcement | Structure baked into the HTML |
| **Precise input** (hard to describe in a text prompt) | Ambiguous natural language | Bespoke editor UI |

If any box is checked, produce an HTML file.

## Design System

Every artifact must use this design system. The visual language is warm, earthy, and print-inspired — serif headings, 1.5px borders, border-based separation with minimal shadows.

### Color Tokens

Always define these CSS custom properties at `:root`. The palette is warm and low-contrast — ivory backgrounds, clay accents, olive green for positive signals.

```css
:root {
  --ivory:    #FAF9F5;   /* page background */
  --slate:    #141413;   /* primary text, code block background */
  --clay:     #D97757;   /* primary accent — warm terracotta */
  --oat:      #E3DACC;   /* secondary surface, badges, hover */
  --olive:    #788C5D;   /* green — success, pros, positive */
  --gray-150: #F0EEE6;   /* subtle surface, prompt box, code block header */
  --gray-300: #D1CFC5;   /* borders — the default border color */
  --gray-500: #87867F;   /* secondary text, muted labels */
  --gray-700: #3D3D3A;   /* body text */
  --white:    #FFFFFF;   /* card backgrounds */
}
```

### Typography

Three font stacks, each with a clear role:

```css
--serif: ui-serif, Georgia, 'Times New Roman', serif;   /* headings only */
--sans:  system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;  /* body */
--mono:  ui-monospace, 'SF Mono', Menlo, Monaco, monospace;  /* code, labels, badges, paths */
```

**Rules:**
- h1: serif, weight 500, 32-38px, letter-spacing -0.01em, color slate
- h2: serif, weight 500, 22-27px
- Body: sans, 14-15px, color gray-700, line-height 1.55-1.65
- Eyebrow/caption: mono, 11-12px, uppercase, letter-spacing 0.08em, color gray-500
- Card titles: serif, weight 500, 19-21px, color slate
- **Never** use bold/700 weight for headings — weight 500 on serif is the signature

### Borders & Radii

This is the most distinctive part of the design system:

- **Border width**: 1.5px — never 1px. This is critical to the aesthetic
- **Border color**: `var(--gray-300)` by default
- **Border radius scale**: 6px (tags), 8px (badges/chips), 10px (collapsible, TL;DR), 12px (cards, panels, prompt box), 14px (large cards), 999px (pills)
- **Accent border**: use `border-left: 3px solid var(--clay)` for callout boxes (TL;DR, recommendation, gotchas)

### Shadows

Cards have **no shadow by default** — separation comes from borders. Only on hover:

```css
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(20, 20, 19, 0.10);
  border-color: var(--slate);
}
```

### Spacing Scale

Page padding: 32-56px horizontal. Section gaps: 48-72px. Card padding: 18-24px. Grid gaps: 20-28px.

## Component Vocabulary

These are the recurring UI patterns. Use them consistently across all artifacts.

### Page Shell

```html
<body>
  <div class="page">
    <header class="page-head">
      <div class="eyebrow">Category · Context</div>
      <h1>Page title in serif</h1>
      <div class="prompt-box">
        <span class="label">Prompt</span>
        The prompt that generated this page
      </div>
    </header>
    <!-- content -->
  </div>
</body>
```

- `.eyebrow`: mono font, 12px, uppercase, letter-spacing 0.08em, gray-500
- `.prompt-box`: gray-150 bg, 1.5px gray-300 border, 12px radius. The `.label` inside is mono, 11px, uppercase

### Cards

```css
.card {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 24px;
}
/* hover: translateY(-3px) + shadow + border → slate */
```

Cards use border separation, not shadows. A grid of cards uses `display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 20px;`

### Code Blocks

```css
.code {
  background: var(--slate);
  border-radius: 12px;
  padding: 18px 20px;
  overflow-x: auto;
}
.code pre {
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.65;
  color: #E8E6DE;
  white-space: pre;
}
```

Syntax highlighting colors on dark background:
- keywords: `var(--clay)` — #D97757
- strings: `var(--olive)` — #788C5D
- comments: `var(--gray-500)` — #87867F
- function names: #C9B98A (warm gold)

### Number Badges

```css
.num {
  display: inline-block;
  font-family: var(--mono);
  font-size: 12px;
  background: var(--oat);
  color: var(--slate);
  padding: 2px 8px;
  border-radius: 8px;
}
```

### Collapsible Sections

Use native `<details>` elements — no custom JS needed:

```css
details {
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  background: var(--white);
  margin: 14px 0;
  overflow: hidden;
}
summary {
  list-style: none; cursor: pointer;
  padding: 14px 16px;
  font-family: var(--serif); font-size: 16px; color: var(--slate);
}
summary::-webkit-details-marker { display: none; }
summary::before {
  content: "▸"; color: var(--clay); font-size: 12px;
  transition: transform 120ms;
}
details[open] summary::before { transform: rotate(90deg); }
details .body { padding: 0 16px 16px; }
```

### Tabbed Content

```css
.tabs {
  border: 1.5px solid var(--gray-300);
  border-radius: 10px;
  background: var(--white);
  overflow: hidden;
}
.tabbar {
  display: flex;
  border-bottom: 1px solid var(--gray-300);
  background: var(--gray-150);
}
.tabbar button {
  font-family: var(--mono); font-size: 12px;
  padding: 10px 16px; border: none; background: none;
  color: var(--gray-500); cursor: pointer;
  border-right: 1px solid var(--gray-300);
}
.tabbar button.active {
  background: var(--white); color: var(--slate);
  border-bottom: 2px solid var(--clay); margin-bottom: -1px;
}
```

### TL;DR / Callout Box

```css
.tldr {
  border: 1.5px solid var(--gray-300);
  border-left: 3px solid var(--clay);
  border-radius: 10px;
  background: var(--white);
  padding: 16px 18px;
}
```

### Gotchas / Warning Panel

```css
.gotchas {
  border: 1.5px solid var(--clay);
  border-radius: 12px;
  background: rgba(217, 119, 87, 0.06);
  padding: 18px 20px;
}
```

### Tradeoffs Table

```css
.tradeoffs {
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  overflow: hidden;
  font-size: 13px;
}
.tradeoffs .row { display: grid; grid-template-columns: 1fr 1fr; }
.tradeoffs .row + .row { border-top: 1.5px solid var(--gray-300); }
.tradeoffs .cell { padding: 10px 14px; }
.tradeoffs .head { background: var(--gray-150); font-weight: 600; }
.tradeoffs .pro::before { content: '●'; color: var(--olive); margin-right: 8px; }
.tradeoffs .con::before { content: '●'; color: var(--clay); margin-right: 8px; }
```

### Chips / Tags

```css
.chip {
  font-family: var(--mono);
  font-size: 11.5px;
  background: var(--gray-150);
  border: 1.5px solid var(--gray-300);
  color: var(--gray-700);
  padding: 5px 10px;
  border-radius: 8px;
}
```

### Pills (Navigation)

```css
.pill {
  font-size: 12.5px;
  padding: 7px 14px;
  border: 1.5px solid var(--gray-300);
  border-radius: 999px;
  background: var(--white);
  color: var(--gray-700);
  text-decoration: none;
}
.pill:hover { border-color: var(--slate); color: var(--slate); }
```

### Timeline

```css
.milestone {
  display: grid;
  grid-template-columns: 120px 28px 1fr;
  gap: 0 18px;
}
.milestone .dot {
  width: 12px; height: 12px;
  border-radius: 50%;
  background: var(--clay);
  border: 2px solid var(--clay);
  margin-top: 4px;
}
.milestone .line {
  width: 2px;
  background: var(--gray-300);
  margin: 0 auto;
  grid-column: 2;
  grid-row: 2;
}
```

## The Twenty Patterns

All twenty patterns, their use cases, and implementation details are documented in `references/patterns-catalog.md`. Here is the quick-reference:

### Exploration & Planning
1. **Code approaches comparison** — Side-by-side solutions with trade-offs called out inline. Deep-dive: `references/exploration-code-approaches.md`
2. **Visual design directions** — Archetypal variants (minimal / illustrated / playful / instructional) rendered live on a light+dark toggleable stage, each with a rationale. Deep-dive: `references/exploration-visual-designs.md`
3. **Implementation plan** — Timeline, data-flow diagram, inline mockups, risk table. Deep-dive: `references/implementation-plan.md`

### Code Review & Understanding
4. **Annotated pull request** — Diff with margin notes, severity tags, jump links. Deep-dive: `references/code-review-pr.md`
5. **PR writeup for reviewers** — Motivation, before/after, file-by-file tour with the *why*. Deep-dive: `references/pr-writeup.md`
6. **Module map** — Boxes and arrows, hot path highlighted, entry points listed. Deep-dive: `references/code-understanding.md`

### Design
7. **Living design system** — Tokens as copyable swatches (colors, type scale, spacing). Deep-dive: `references/design-system.md`
8. **Component variants** — Every size/state/intent on a single contact sheet. Deep-dive: `references/component-variants.md`

### Prototyping
9. **Animation sandbox** — Transition in isolation with sliders for duration/easing. Deep-dive: `references/prototype-animation.md`
10. **Clickable flow** — Screens linked together at fidelity needed to feel the interaction. Deep-dive: `references/prototype-interaction.md`

### Illustrations & Diagrams
11. **SVG figure sheet** — Diagrams drawn inline, tweakable, copyable individually. Deep-dive: `references/svg-illustrations.md`
12. **Annotated flowchart** — Clickable steps revealing details, timings, failure paths. Deep-dive: `references/flowchart-diagram.md`

### Decks
13. **Arrow-key slide deck** — `<section>` tags + ~20 lines of JS, navigable in meetings. Deep-dive: `references/slide-deck.md`

### Research & Learning
14. **Feature explainer** — TL;DR box, collapsible steps, tabbed code snippets, FAQ. Deep-dive: `references/research-feature-explainer.md`
15. **Concept explainer** — Live interactive demo, comparison table, hover-linked glossary. Deep-dive: `references/research-concept-explainer.md`

### Reports
16. **Weekly status** — Shipped/slipped, small chart, formatted for quick scanning. Deep-dive: `references/status-report.md`
17. **Incident timeline** — Minute-by-minute timeline, log excerpts, follow-up checklist. Deep-dive: `references/incident-report.md`

### Custom Editors
18. **Ticket triage board** — Drag tickets across columns, export ordering as markdown. Deep-dive: `references/editor-triage-board.md`
19. **Feature flag editor** — Toggles grouped by area, dependency warnings, copy-diff button. Deep-dive: `references/editor-feature-flags.md`
20. **Prompt tuner** — Editable template with variable slots, live re-rendering sample inputs. Deep-dive: `references/editor-prompt-tuner.md`

## When NOT to Use HTML

- **Simple factual answers** — a one-sentence answer doesn't need an HTML file
- **Code generation tasks** — when the user wants source files, not explanation
- **The user explicitly asks for markdown** — respect the request
- **The output is consumed by another tool** — pipelines expect text, not HTML
- **Trivial content** — if the content fits in 3 paragraphs, markdown is fine

## Workflow

1. Identify which pattern(s) match the user's request
2. Read `references/patterns-catalog.md` for the implementation summary of that pattern
3. If the catalog entry points to a deep-dive file (e.g. `references/exploration-visual-designs.md`), read that too — it has the full archetype catalog, motion primitives, and edge cases
4. Produce a single self-contained `.html` file using the design system above
5. Save it to the project's `tmp/` directory (or a path the user specifies)
6. Tell the user to open it in their browser
