# Pattern 2 deep-dive: Visual design directions

The catalog entry in `patterns-catalog.md` gives the structural summary. This file has every detail needed to actually build the artifact — the sticky toolbar with theme toggle, the scoped-token trick that makes one set of variant CSS work on both light and dark stages, four archetype variants (minimal, illustrated, playful, instructional), the SVG spot-illustration approach, the bob/shadow motion primitives, and the CSS-counter pattern for numbered onboarding steps.

## The principle: span the design space, don't smear it

When asked for "a few design directions" for a component, the temptation is to produce four versions of the same idea with slightly different colors or button shapes. Don't. The point of design exploration is to surface the design *space* — let the user react to fundamentally different stances on tone, density, motion, and reliance on words versus image. They learn more about what they actually want from choosing between four distinct philosophies than from four close variations of one.

The canonical example (a "no tasks yet" empty state) stakes out four archetypes:

| Archetype       | Stance                                    | Best when                                                       |
|-----------------|-------------------------------------------|-----------------------------------------------------------------|
| **Minimal**       | Pure typography, one quiet action       | The surrounding UI already carries enough personality           |
| **Illustrated**   | Small spot illustration anchors the eye | The object model needs explaining but copy would feel heavy     |
| **Playful**       | Subtle continuous motion                | First impressions matter; the brand allows whimsy               |
| **Instructional** | Numbered onboarding steps               | The user is new to the product, not just the view               |

For whatever component you're exploring, ask: what are the 3-5 distinct *philosophies* I could take here? Then render one example of each on the same stage so they're directly comparable.

## Page shell

Three parts: a sticky toolbar with the theme toggle, the page header with prompt-box, and an N-column grid of artboards.

```html
<body>
  <div class="toolbar">
    <div class="title">Project · context</div>
    <div class="field">
      <span>Background:</span>
      <div class="seg" id="bg-seg">
        <label><input type="radio" name="bg" value="light" checked><span>Light</span></label>
        <label><input type="radio" name="bg" value="dark"><span>Dark</span></label>
      </div>
    </div>
  </div>

  <div class="page">
    <header class="page-head">
      <div class="eyebrow">Exploration · [topic]</div>
      <h1>[Page title in serif]</h1>
      <div class="prompt-box">
        <span class="label">Prompt</span>
        [The prompt that generated this page]
      </div>
    </header>

    <section class="board">
      <article class="artboard">
        <span class="tag">A — [Archetype name]</span>
        <div class="stage">
          <div class="es-a">[variant content]</div>
        </div>
        <p class="rationale">[1-2 sentences on tone and best fit]</p>
      </article>
      <!-- ... artboards B, C, D -->
    </section>
  </div>

  <script>
    const stages = document.querySelectorAll('.stage');
    document.getElementById('bg-seg').addEventListener('change', e => {
      stages.forEach(s => s.classList.toggle('dark', e.target.value === 'dark'));
    });
  </script>
</body>
```

The body uses `padding-bottom: 96px` for breathing room beneath the last artboard.

## Toolbar and theme toggle (the seg control)

The toolbar sticks to the top so the toggle is always reachable. The toggle is a segmented control — two radio buttons styled as one capsule, pure CSS for the highlight, three lines of JS for the side effect.

```css
.toolbar {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--ivory);
  border-bottom: 1.5px solid var(--gray-300);
  padding: 14px 32px;
  display: flex;
  align-items: center;
  gap: 18px;
  font-size: 13px;
}
.toolbar .title {
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 0.04em;
  color: var(--gray-500);
  margin-right: auto;
}
.toolbar .field { display: flex; align-items: center; gap: 10px; }
.toolbar .field > span { color: var(--gray-700); font-weight: 500; }

.seg {
  display: inline-flex;
  border: 1.5px solid var(--gray-300);
  border-radius: 8px;
  overflow: hidden;
  background: var(--white);
}
.seg label {
  padding: 6px 14px;
  cursor: pointer;
  font-size: 13px;
  color: var(--gray-700);
  user-select: none;
}
.seg label + label { border-left: 1.5px solid var(--gray-300); }
.seg input { display: none; }
.seg label:has(input:checked) { background: var(--oat); }
.seg input:checked + span { color: var(--slate); font-weight: 600; }
```

`:has(input:checked)` is the trick — the label parent styles itself based on whether its child radio is selected, no JS required for the visual state.

## Page header

```css
.page { max-width: 1240px; margin: 0 auto; padding: 48px 32px 0; }
header.page-head { max-width: 720px; margin-bottom: 40px; }
h1 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 38px;
  line-height: 1.15;
  letter-spacing: -0.01em;
  color: var(--slate);
  margin-bottom: 18px;
}
```

Header constrained to 720px even though the artboards grid runs the full 1240px — keeps the prose readable while letting the artboards breathe.

## Artboard grid

```css
.board {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px;
}
@media (max-width: 960px) { .board { grid-template-columns: 1fr; } }

.artboard {
  background: var(--white);
  border: 1.5px solid var(--gray-300);
  border-radius: 12px;
  padding: 20px;
  position: relative;
}

.tag {
  position: absolute;
  top: 14px;
  left: 14px;
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 0.02em;
  background: var(--oat);
  color: var(--slate);
  padding: 4px 10px;
  border-radius: 8px;
  z-index: 2;
}

.rationale {
  margin-top: 16px;
  font-size: 13px;
  color: var(--gray-500);
  line-height: 1.5;
}
```

The `.tag` floats over the stage's top-left corner; the `.rationale` lives below the stage, still inside the artboard card.

## The stage and its scoped tokens

The stage is the area where the variant actually renders. It declares its own CSS variables (`--fg`, `--muted`, `--line`, `--panel`) that flip when `.dark` is applied — variant CSS references these scoped tokens instead of the global slate/gray-300/white tokens, so the same markup works on both surfaces without per-variant `.stage.dark` overrides.

```css
.stage {
  height: 280px;
  border-radius: 8px;
  border: 1.5px solid var(--gray-300);
  background: var(--ivory);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  overflow: hidden;
  transition: background 0.15s, border-color 0.15s;
}
.stage.dark {
  background: var(--slate);
  border-color: var(--slate);
}

/* Scoped tokens that flip with .dark — variants reference only these */
.stage      { --fg: var(--slate); --muted: var(--gray-500); --line: var(--gray-300); --panel: var(--white); }
.stage.dark { --fg: #F0EEE6;      --muted: #9C9A93;          --line: #3D3D3A;         --panel: #1F1E1B; }
```

This is the whole reason the same variant CSS works on both backgrounds. The few places where a variant legitimately needs a per-theme override (e.g., button background swapping clay→oat) are still possible with explicit `.stage.dark .es-x ...` selectors, but those are the exception.

## Direction A — Minimal

Pure typography, single quiet action. Headline + one line of supporting copy + a ghost button (transparent background, 1.5px border in the scoped line token).

```html
<div class="es-a">
  <h3>No tasks yet</h3>
  <p>When you create a task it will show up here.</p>
  <span class="btn">New task</span>
</div>
```

```css
.es-a { text-align: center; max-width: 300px; }
.es-a h3 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  color: var(--fg);
  margin-bottom: 6px;
}
.es-a p { font-size: 13px; color: var(--muted); margin-bottom: 18px; }
.es-a .btn {
  display: inline-block;
  font-size: 13px;
  color: var(--fg);
  border: 1.5px solid var(--line);
  border-radius: 8px;
  padding: 8px 16px;
  background: transparent;
}
```

The ghost button is the signature here — a solid CTA would shout. The button reads as "the action exists if you want it" rather than "click here please". This direction works best when the empty state is one screen of many and the surrounding UI already establishes brand and energy.

## Direction B — Illustrated

A small geometric spot illustration anchors the eye and explains the object model. Headline + body + solid clay button (swapped to oat on dark, for warmth without the bright-orange shouting).

```html
<div class="es-b">
  <svg width="120" height="90" viewBox="0 0 120 90" aria-hidden="true">
    <rect x="14" y="20" width="72" height="54" rx="8"
          fill="var(--panel)" stroke="var(--line)" stroke-width="1.5"/>
    <rect x="34" y="10" width="72" height="54" rx="8"
          fill="var(--oat)"/>
    <line x1="46" y1="26" x2="92" y2="26"
          stroke="var(--slate)" stroke-width="2" stroke-linecap="round"/>
    <line x1="46" y1="38" x2="80" y2="38"
          stroke="var(--slate)" stroke-width="2" stroke-linecap="round" opacity="0.5"/>
    <circle cx="98" cy="60" r="12" fill="var(--clay)"/>
    <path d="M98 55 v10 M93 60 h10"
          stroke="white" stroke-width="2" stroke-linecap="round"/>
  </svg>
  <h3>Start your first list</h3>
  <p>Group related work and watch progress roll up automatically.</p>
  <span class="btn">Create a task</span>
</div>
```

```css
.es-b { text-align: center; max-width: 320px; }
.es-b svg { display: block; margin: 0 auto 18px; }
.es-b h3 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  color: var(--fg);
  margin-bottom: 6px;
}
.es-b p { font-size: 13px; color: var(--muted); margin-bottom: 16px; }
.es-b .btn {
  display: inline-block;
  font-size: 13px;
  font-weight: 500;
  color: var(--white);
  background: var(--clay);
  border-radius: 8px;
  padding: 8px 16px;
}
.stage.dark .es-b .btn {
  color: var(--slate);
  background: var(--oat);
}
```

### SVG spot-illustration conventions

The illustration is small (120×90 viewBox), geometric, and references stage tokens (`var(--panel)`, `var(--line)`, `var(--oat)`, `var(--clay)`) directly inside the SVG `fill`/`stroke` attributes — so it adapts to the dark variant without any overrides. It tells the object-model story: two overlapping rounded rectangles suggest "a list of lists", the two horizontal lines hint at items inside, the clay circle with a plus is the affordance — together they communicate "create a list that holds tasks" without any words.

Rules of thumb for spot illustrations:
- Keep the viewBox compact (80-150px range) so it reads as decoration, not focal art
- Use 3-5 shapes max — more becomes noise at this size
- Reference stage tokens (`var(--panel)`, `var(--line)`, `var(--oat)`, `var(--clay)`) inside the SVG so the illustration breathes with the background
- Use `aria-hidden="true"` — the illustration is decorative; the headline carries the meaning
- The one affordance element (a plus, a checkmark, an arrow) should land in `var(--clay)` to act as a focal anchor

## Direction C — Playful

A gently bobbing stack of three overlapping cards with a soft shadow ellipse beneath. No button — whimsy speaks louder when the call-to-action lives outside the empty state itself.

```html
<div class="es-c">
  <div class="float">
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
  </div>
  <div class="shadow"></div>
  <h3>Nothing on your plate</h3>
  <p>Enjoy the quiet, or add something to get moving.</p>
</div>
```

```css
.es-c { text-align: center; max-width: 300px; }
.es-c .float {
  width: 56px;
  height: 56px;
  margin: 0 auto 20px;
  position: relative;
  animation: bob 3.2s ease-in-out infinite;
}
.es-c .float .card {
  position: absolute;
  inset: 0;
  border-radius: 10px;
  background: var(--panel);
  border: 1.5px solid var(--line);
}
.es-c .float .card:nth-child(1) { transform: rotate(-8deg) translate(-6px, 4px); opacity: 0.5; }
.es-c .float .card:nth-child(2) { transform: rotate( 6deg) translate( 6px, 2px); opacity: 0.75; }
.es-c .float .card:nth-child(3) { background: var(--oat); border-color: var(--oat); }
.stage.dark .es-c .float .card:nth-child(3) {
  background: var(--clay);
  border-color: var(--clay);
}
.es-c .shadow {
  width: 44px;
  height: 8px;
  margin: -8px auto 22px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.12);
  filter: blur(2px);
  animation: shadow 3.2s ease-in-out infinite;
}
.stage.dark .es-c .shadow { background: rgba(0, 0, 0, 0.5); }
.es-c h3 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 19px;
  color: var(--fg);
  margin-bottom: 6px;
}
.es-c p { font-size: 13px; color: var(--muted); }

@keyframes bob {
  0%, 100% { transform: translateY(0); }
  50%      { transform: translateY(-10px); }
}
@keyframes shadow {
  0%, 100% { transform: scaleX(1);   opacity: 0.9; }
  50%      { transform: scaleX(0.8); opacity: 0.5; }
}
```

### Why this motion works

- **3.2 second loop, ease-in-out** — slow enough that the brain stops tracking after a glance; fast enough to register as alive
- **10px Y-travel** — large enough to be visible, small enough not to distract during long sessions
- **Inverse shadow** — when the stack rises, the shadow shrinks and fades; that small detail sells the perspective and grounds the motion
- **Continuous, untriggered loop** — anything tied to hover/focus would only animate during interaction, defeating the "alive when empty" purpose
- **Three stacked cards, two of them tilted and translucent** — suggests a small pile of objects waiting to be made real; the top card uses `var(--oat)` (or `var(--clay)` on dark) to give the eye a warm focal point

If you adapt this primitive to a different component: keep the duration in the 2.5-4s range, the travel under 12px, and the easing curve symmetric. Bouncy or asymmetric easing pulls attention; symmetric ease-in-out blends into the background.

## Direction D — Instructional

Treats the empty state as onboarding. Higher density, but every line is actionable. Best when the user is new to the product, not just the view.

```html
<div class="es-d">
  <h3>Set up this project</h3>
  <ol>
    <li>
      Create your first task
      <span>Give it a name and an owner.</span>
    </li>
    <li>
      Add a due date
      <span>Birchline will surface it on the timeline.</span>
    </li>
    <li>
      Invite a teammate
      <span>Shared projects stay in sync automatically.</span>
    </li>
  </ol>
</div>
```

```css
.es-d { width: 100%; max-width: 360px; }
.es-d h3 {
  font-family: var(--serif);
  font-weight: 500;
  font-size: 18px;
  color: var(--fg);
  margin-bottom: 14px;
}
.es-d ol {
  list-style: none;
  counter-reset: step;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.es-d li {
  counter-increment: step;
  display: flex;
  align-items: flex-start;
  gap: 12px;
  background: var(--panel);
  border: 1.5px solid var(--line);
  border-radius: 8px;
  padding: 10px 14px;
  font-size: 13px;
  color: var(--fg);
}
.es-d li::before {
  content: counter(step);
  font-family: var(--mono);
  font-size: 11px;
  flex: 0 0 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--oat);
  color: var(--slate);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-top: 1px;
}
.es-d li span {
  color: var(--muted);
  display: block;
  font-size: 12px;
  margin-top: 2px;
}
```

### The CSS counter pattern

`counter-reset: step` on the `ol` initialises the counter; `counter-increment: step` on each `li` advances it; `content: counter(step)` on `::before` renders the number. The numbered circles survive any `<ol>` reordering and require no manual `<span>1</span>` markup.

The 20×20 circle uses `flex: 0 0 20px` so it never shrinks even when the text wraps. The main step text is the first text node of the `li`; the secondary description lives in a `<span>` with `display: block` so it falls onto its own line — preserving a two-tier hierarchy (primary instruction + supporting detail) inside a compact card.

## Rationale text

Every artboard ends with one or two sentences below the stage — written like a designer's note, not a marketing pitch. The job is to give the user the language to react ("I want the calm one"), not to sell each direction.

Good rationale lines, lifted from the canonical example:

- **Minimal:** "Pure typography, single quiet action. Reads as calm and confident; assumes the surrounding UI already carries enough personality."
- **Illustrated:** "A small geometric spot illustration anchors the eye and explains the object model (lists contain tasks) without a wall of copy."
- **Playful:** "A gently bobbing stack adds life to an otherwise static screen. Motion is subtle enough to loop indefinitely without drawing complaints."
- **Instructional:** "Treats the empty state as onboarding. Higher density, but every line is actionable — best when the user is new to the product, not just the view."

Each rationale is two clauses: *what the direction is*, in concrete terms, plus *when it works*, the context that makes it the right answer. Avoid the word "elegant". Avoid praise. Just describe.

## Common variations on this pattern

- **More than four directions** — scale the grid to 3 columns once you cross six; below six, keep the 2-column rhythm so each stage stays generous (280px tall, room for the variant to breathe).
- **Different stage size** — 280px height suits empty states. Use 480-600px for full page layouts, 200px for small inline components. Always 8px radius, 1.5px border, scoped tokens.
- **Additional axes of variation** — add more seg-control fields to the toolbar (e.g., `Density: comfortable / compact`, `Locale: en / ja`). The `.dark`-class pattern extends to any modifier — declare scoped tokens for each combination.
- **No theme toggle** — if a single theme suffices, remove the toolbar entirely. The artboard grid stands alone, the page header carries the framing.
- **Different content types** — the four-archetype framing generalises beyond empty states. For card layouts: dense / spacious / illustrated / data-rich. For nav: hidden / sidebar / topbar / palette. The trick is always to span the design space rather than smear it.

## What this pattern is *not* for

- **Tuning a single direction's parameters** — use Pattern 9 (Animation Sandbox) for motion, or build a custom slider UI for sizes and colors. This pattern is about comparing philosophies, not fine-tuning one.
- **Comparing radically different implementations** — use Pattern 1 (Code Approaches Comparison) when the differences are technical (algorithms, libraries, file structure) rather than visual.
- **A design system catalog** — use Pattern 7 (Living Design System) for tokens, Pattern 8 (Component Variants) for all states of a single component.
