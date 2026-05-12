# Letterpress

A Claude Code skill that produces self-contained HTML artifacts instead of markdown. Turns walls of text into spatial, interactive documents your stakeholders actually engage with.

## What It Does

When Claude would normally dump a long markdown document, Letterpress produces a single `.html` file — no build step, no dependencies, just open it in a browser. The output uses a warm, print-inspired design system with serif headings, 1.5px borders, and a cohesive clay/olive/ivory palette.

**20 built-in patterns** cover the most common agent communication tasks:

| Category | Patterns |
|----------|----------|
| Exploration & Planning | Code comparison, visual design directions, implementation plans |
| Code Review | Annotated PRs, PR writeups, module maps |
| Design | Living design systems, component variants |
| Prototyping | Animation sandboxes, clickable flows |
| Diagrams | SVG figure sheets, annotated flowcharts |
| Presentations | Arrow-key slide decks |
| Research | Feature explainers, concept explainers |
| Reports | Weekly status, incident timelines |
| Custom Editors | Ticket triage boards, feature flag editors, prompt tuners |

## Design System

Every artifact uses a consistent visual language:

- **Colors**: ivory background, slate text, clay (terracotta) accents, olive for positive signals
- **Typography**: serif headings at weight 500, system-ui body, monospace for code and labels
- **Borders**: 1.5px width (never 1px), border-based separation with minimal shadows
- **Components**: cards, code blocks, collapsible sections, tabs, timelines, chips, pills, callout boxes

The full design system specification lives in `SKILL.md`. `references/patterns-catalog.md` is the 20-pattern index with short summaries; each pattern also has a per-pattern deep-dive in `references/<pattern-name>.md` capturing every CSS rule, HTML scaffold, JS handler, and design rationale needed to actually build that artifact.

## Installation

### Via Claude Code Plugin Marketplace

```bash
/plugin marketplace add wallfacers/letterpress
/plugin install letterpress@letterpress
```

### Manual Installation

Clone or copy the `skills/letterpress/` folder into your local skills directory:

```bash
# Personal (available across all projects)
cp -r skills/letterpress ~/.claude/skills/letterpress

# Project-level (shared with team via git)
cp -r skills/letterpress .claude/skills/letterpress
```

## Usage

Once installed, the skill activates automatically when Claude detects an opportunity to produce HTML instead of markdown. You can also invoke it explicitly:

```
/letterpress Create a project overview for my codebase
/letterpress Compare these two API approaches side by side
/letterpress Make a weekly status report
```

### When HTML is Better Than Markdown

- **Comparing things** side-by-side (columns, split panes)
- **Showing spatial relationships** (architecture diagrams, flow charts)
- **Visual review** (color palettes, layouts, typography)
- **Interactivity** (filtering, sorting, drag-drop)
- **Long structured documents** (collapsible sections, tabs, navigation)
- **Recurring report formats** (template-enforced structure)

### When to Stick With Markdown

- Simple one-sentence answers
- Code generation (user wants source files)
- User explicitly asks for markdown
- Output feeds into another tool that expects text
- Content fits in 2-3 paragraphs

## Philosophy

**Spatial over Linear.** Architecture diagrams, comparisons, and design variants are spatial. Markdown flattens them into linear text that forces readers to mentally reconstruct relationships. HTML restores the spatial dimension.

**Self-Contained.** Every output is a single `.html` file. No build step, no `npm install`, no export pipeline. Open it directly in a browser.

**The Artifact Feeds Back.** Interactive editors end with export buttons — turning user actions back into text they can paste into the agent or commit.

## Project Structure

```
letterpress/
├── .claude-plugin/
│   └── marketplace.json                  # Plugin marketplace config
├── skills/
│   └── letterpress/
│       ├── SKILL.md                      # Skill instructions + design system
│       └── references/
│           ├── patterns-catalog.md       # 20-pattern index — short summaries + pointers
│           │
│           # — Per-pattern deep-dives (one per pattern, ~450-800 lines each) —
│           ├── exploration-code-approaches.md     # P1  · three-column approach grid
│           ├── exploration-visual-designs.md      # P2  · archetypal variant exploration
│           ├── implementation-plan.md             # P3  · handoff plan with timeline + risks
│           ├── code-review-pr.md                  # P4  · annotated PR diff with margin notes
│           ├── pr-writeup.md                      # P5  · zero-JS PR writeup for reviewers
│           ├── code-understanding.md              # P6  · module map with hot-path SVG
│           ├── design-system.md                   # P7  · living token reference
│           ├── component-variants.md              # P8  · live-tunable variant matrix
│           ├── prototype-animation.md             # P9  · animation sandbox with sliders
│           ├── prototype-interaction.md           # P10 · drag-to-reorder prototype
│           ├── svg-illustrations.md               # P11 · figure-sheet SVG conventions
│           ├── flowchart-diagram.md               # P12 · click-driven SVG flowchart
│           ├── slide-deck.md                      # P13 · scroll-snap slide deck
│           ├── research-feature-explainer.md      # P14 · feature explainer with tabs
│           ├── research-concept-explainer.md      # P15 · interactive concept demo
│           ├── status-report.md                   # P16 · weekly status with bar chart
│           ├── incident-report.md                 # P17 · post-mortem timeline
│           ├── editor-triage-board.md             # P18 · draggable kanban + markdown export
│           ├── editor-feature-flags.md            # P19 · flag editor with diff export
│           └── editor-prompt-tuner.md             # P20 · live prompt tuner with slot pills
├── README.md                             # This file
└── LICENSE                               # Apache 2.0
```

## Acknowledgements

The 20 patterns and their canonical implementations are derived from Thariq Shihipar's [HTML Effectiveness series](https://thariqs.github.io/html-effectiveness/) — a set of reference pages exploring what HTML artifacts can do that markdown can't. Each per-pattern deep-dive captures every CSS rule, HTML scaffold, JS handler, and design decision from the corresponding source page so the skill can reproduce the same quality of output.

## License

Apache License 2.0 — see [LICENSE](LICENSE) for details.
