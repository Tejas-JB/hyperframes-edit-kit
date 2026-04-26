# Tejas · Video Editing Overhaul — Design Spec

**Date:** 2026-04-21
**Author:** Tejas (via brainstorming session)
**Status:** design approved, pending implementation plan

A complete aesthetic + tooling overhaul of the Hyperframes workspace, tuned to Tejas's personal-content voice. Replaces the existing chrome/Infinite-Payments motion philosophy and AIS brand example with a **warm-monochrome, shadcn-modern** system optimized for two content modes: talking-head shorts and technical explainer shorts.

---

## 1 · Goals

Tejas posts two kinds of short-form vertical (9:16) content:

1. **Talking-head shorts** — he's on camera explaining an idea. Overlays sit *on* the main clip: captions, occasional stat badges, screenshots, keyword emphasis. Face is the hero.
2. **Technical explainer shorts** — he's discussing something he built. Face shrinks into a corner PIP while an architecture / code / data visualization fills the frame. Motion graphics do the heavy lifting.

The system must:

- Feel **monochromatic and warm** — ivory on charcoal, no saturated color, no chrome gradients, no shader flourishes.
- Feel **modern and shadcn-native** — Geist typography, thin borders, subtle backdrop-blur, rounded-lg corners, muted zinc grays, dot-grid canvas.
- Make **captions crisp** — phrase chunks of 3–5 words in a Geist card; exactly one chunk visible at a time; no overlap between chunks; active word goes dim-zinc → pure paper.
- Stay **Hyperframes-native** — obey the render contract (`window.__timelines`, `data-*` attributes, deterministic GSAP timelines, no `Math.random()`, no direct `<video>` transforms).

## 2 · Scope

### What gets replaced

- `MOTION_PHILOSOPHY.md` (root) — rewritten for the new aesthetic. Old version archived as `MOTION_PHILOSOPHY.infinite-example.md` (pattern matches `DESIGN.ais-example.md`).
- `DESIGN.ais-example.md` — kept as-is (a worked brand example). New `DESIGN.md` added at root for Tejas's personal brand.
- `assets/brand-tokens.css` — extended with a new `--tejas-*` token ramp alongside the existing `--ais-*` tokens. Both coexist; the old set stays for AIS projects.
- `.claude/skills/` — two new skills added: `tejas-captions` and `tejas-overlays`. Existing `/short-form-video` skill gets a short amendment pointing at the new primitives when the author is Tejas's personal content.
- `video-projects/brain-energy/` — rebuilt as the first reference implementation in the new aesthetic (captions + overlays + face grading). Storyboard timings preserved; only visual treatment changes.

### What stays untouched

- All other video projects under `video-projects/` (aisoc-*, may-shorts-*, clickup-demo, etc.) remain in their original styling as reference implementations.
- The 11 Render Contract rules in `CLAUDE.md`.
- The Hyperframes CLI and framework.

## 3 · Visual System

### 3.1 Color tokens (warm-monochrome)

Defined in `assets/brand-tokens.css` under `:root` using a `--tejas-*` prefix so they coexist with AIS tokens.

| Token | Hex | Role |
|---|---|---|
| `--tejas-ink` | `#0f0f0e` | Charcoal — primary background |
| `--tejas-canvas` | `#0a0a09` | Deepest black, for full-bleed surfaces |
| `--tejas-surface` | `#18181b` | Card fill, secondary surfaces |
| `--tejas-border` | `#27272a` | Card/divider borders (zinc-800 equivalent) |
| `--tejas-border-strong` | `#3f3f46` | Emphasis borders (zinc-700) |
| `--tejas-muted` | `#71717a` | Unspoken caption words, secondary text (zinc-500) |
| `--tejas-dim` | `#a1a1aa` | Caption line at rest, meta copy (zinc-400) |
| `--tejas-soft` | `#d4d4d8` | Hover/active helper (zinc-300) |
| `--tejas-paper` | `#fafaf6` | Warm off-white — primary text, spoken captions, hero accents |
| `--tejas-paper-glow` | `rgba(250,250,246,0.08)` | Soft glow, dot pattern |

**Discipline:** no hue anywhere. Every "accent" moment uses brightness/weight/scale to carry meaning. The only gradient allowed is a soft radial `paper-glow → transparent` for spotlighting.

### 3.2 Typography

| Family | Weights | Role |
|---|---|---|
| **Geist Sans** | 400, 500, 600, 700, 800, 900 | Captions, body text, titles, everything prose-y |
| **Geist Mono** | 500, 700 | Code blocks, stat badges, numeric values, terminal chips, hashed labels |

Loaded from jsDelivr (`https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-sans/Geist.css` and `/geist-mono/GeistMono.css`). Fallback: Inter, system-ui.

**Conventions:**

- Headline scale uses `clamp()` — no fixed pixel values at root. Display weight = 800+.
- `letter-spacing: -0.02em` on anything over 24px (Geist's default leans loose).
- Tabular numbers: `font-variant-numeric: tabular-nums` on every stat element.

### 3.3 The canvas — dot-grid

Every non-face scene uses the shadcn-style dot-grid canvas:

```css
.tejas-canvas {
  position: relative;
  background: var(--tejas-canvas);
  background-image: radial-gradient(circle, var(--tejas-paper-glow) 0.8px, transparent 0.8px);
  background-size: 22px 22px;
  background-position: 0 0;
}
.tejas-canvas::before {
  /* Soft radial spotlight from top-center */
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 80% 40% at 50% 20%, rgba(250,250,246,0.05), transparent 60%);
  pointer-events: none;
}
.tejas-canvas::after {
  /* Dot-grid fade at edges so it doesn't feel tiled */
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at center, transparent 30%, var(--tejas-canvas) 90%);
  mix-blend-mode: multiply;
  pointer-events: none;
}
```

Plus an always-on grain overlay (the existing `grain-overlay.html` component) at ~1.5% opacity for film texture.

### 3.4 Motion vocabulary

| Move | Ease | Duration | Use |
|---|---|---|---|
| Caption chunk enter | `power2.out` | 0.18s | wrap fades in `y: 8 → 0` |
| Caption chunk exit | `power2.in` | 0.22s | wrap fades + `y: 0 → -6` before next chunk enters |
| Per-word arrival (within chunk) | `expo.out` | 0.22s | color `muted → paper` + `scale 1 → 1.04 → 1` |
| Card/overlay enter | `back.out(1.3)` | 0.32s | `y: 14 → 0`, `opacity: 0 → 1` |
| Card/overlay exit | `power2.in` | 0.22s | `y: 0 → -8`, `opacity: 1 → 0` |
| Face mode swap (face ↔ PIP) | `back.out(1.2)` | 0.42s | simultaneous scale + translate; same spring on both elements |
| Hero/pull-quote reveal | `expo.out` | 0.55s | `opacity + scale 0.95 → 1`, optional 0.2s mask-sweep |
| Ken Burns on face | `none` | full clip | 1.00 → 1.03 |

**No hard cuts. No shader blocks. No whip-streaks. No chromatic splits.** The motion system is spring-led and restrained — it should feel like a well-designed web app moving, not a motion-graphics reel.

## 4 · Caption system (`tejas-captions` skill)

### 4.1 Display model — phrase chunks (3–5 words)

Transcripts come word-timed from `hyperframes transcribe`. The builder groups words into chunks respecting:

- **Target chunk size 3–5 words**, hard max 5. Shorter is fine when punctuation or a pause forces it.
- **Chunk breaks on punctuation** (`,`, `.`, `?`, `!`, `;`) — a punctuated word always ends its chunk.
- **Chunk breaks on pauses ≥ 300ms** between consecutive word end/start timestamps.
- **One chunk visible at a time** — the outgoing chunk's exit animation completes *before* the incoming chunk's enter begins. No overlap, no stacking.

### 4.2 Visual (locked from brainstorm)

- Container: a Geist card, full-width minus 48px side padding, anchored `bottom: 240px` on the 1920-tall frame.
  - `background: rgba(10,10,9,0.78)`
  - `backdrop-filter: blur(14px) saturate(1.1)`
  - `border: 1px solid rgba(250,250,246,0.08)`
  - `border-radius: 12px`
  - `padding: 12px 22px`
  - `box-shadow: 0 8px 32px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.06)`
- Text: `font: 700 54px/1.15 "Geist", sans-serif; letter-spacing: -0.015em;`
- Each word: starts at `color: var(--tejas-muted)`. On its `start` timestamp, tween to `color: var(--tejas-paper)` + `scale: 1.04` in 0.22s `expo.out`. On its `end`, tween back to `scale: 1` in 0.14s `power2.out`; color stays paper until the chunk exits.

### 4.3 Timing

For each chunk with first-word-start `t0` and last-word-end `t1`:

- Wrap fade-in at `t0 - 0.14s` (`power2.out`, `y: 8 → 0`, `opacity: 0 → 1`, duration 0.18s).
- Per-word active tweens fire at each word's `start` / `end`.
- Wrap fade-out at `t1 + 0.12s` (`power2.in`, `y: 0 → -6`, `opacity: 1 → 0`, duration 0.22s).
- Visibility hidden at `t1 + 0.34s` to reset state for next chunk.
- The next chunk's fade-in waits until the previous chunk's visibility-hide — always non-overlapping.

### 4.4 Skill outputs

The `tejas-captions` skill will:

1. Read a `transcribe` JSON output (word-level timestamps).
2. Group words into chunks using the rules in §4.1.
3. Emit a `captions.html` sub-composition at the target path, ready to wire into the parent as `data-composition-src`.
4. Support a `shift()` function (same pattern as `may-shorts-19`) when audio has been edited.

## 5 · Two content modes

### 5.1 Mode 1 — Talking-head (default)

Face fills the frame (`FULLSCREEN` mode from the existing skill). Same face-grading pipeline as today: `contrast(1.08) saturate(1.08) brightness(0.97)` + 1.00 → 1.03 Ken Burns over the clip's duration. Captions sit in their bottom card; overlays are *additive* (stat badges, keyword emphasis, image/screenshot reveals, pull-quotes) layered on top of the face. Mirrors the existing `brain-energy` approach.

### 5.2 Mode 2 — Technical PIP (default for technical beats)

On a technical beat (usually triggered by the script calling out an architecture, a code block, a diagram):

- Face scales down into a rounded rectangle PIP at `bottom: 16%, right: 6%, width: 22%, border: 1.5px paper, border-radius: 10px`.
- The main canvas becomes the dot-grid with the technical primitive (architecture, code, progress bars, browser mockup) filling `top: 14%, left/right: 10%, height: 60%`.
- Captions continue in their card at the bottom, now fully over canvas instead of face.
- Transition between Mode 1 ↔ Mode 2 uses **elastic scale swap** (§3.4): both face and PIP-canvas spring in/out simultaneously with `back.out(1.2)` in 0.42s.

### 5.3 Mode author API

Inside a composition, the author sets the mode per scene via a data attribute on the scene wrapper:

```html
<div data-tejas-mode="talking-head" data-start="0" data-duration="5.0">…</div>
<div data-tejas-mode="technical-pip" data-start="5.0" data-duration="8.5">
  <div class="tejas-pip-canvas"><!-- architecture / code / etc. --></div>
</div>
```

The root timeline reads these and drives the face-mode tweens; authors don't hand-animate the face wrapper for mode swaps.

## 6 · Overlay pattern library (`tejas-overlays` skill)

Eight primitives. Each ships as a self-contained HTML + GSAP snippet that can be dropped into `overlay.html` or a scene composition. All use `--tejas-*` tokens.

### 6.1 Keyword emphasis (inline)

Scales a single word inside the caption chunk by 1.10 (vs normal active 1.04) and brightens to pure `--tejas-paper`. Underline = a separate `<span class="cap-kw-underline">` sibling appended inside the word's `<span>`, absolutely positioned beneath the glyph baseline; its `transform: scaleX(0→1)` tweens in 0.18s `expo.out` with `transform-origin: left center`. Usage: mark the target word in the transcript data as `kw: true`. Reserved for the one payoff word per chunk.

### 6.2 Stat / figure reveal — bespoke per beat, NOT a template

**There is no default stat primitive.** Every stat beat in every video deserves a bespoke reveal tailored to what the figure means and how it lands in the script. A "generic stat badge in the top-right corner" is explicitly ruled out — it makes every video feel the same and wastes the highest-information moments.

The skill ships with a **gallery of reveal *shapes*** as reference patterns, not components to drop in wholesale. When authoring a scene with a stat, pick (or remix, or invent) a shape that fits this specific figure. Examples from the shape space — use as inspiration, not as an API:

- **Editorial pullout** — huge (~120px) Geist 800 number with a thin hairline rule + micro letterspaced label. Magazine feel. Good for hero figures that need to sit and land.
- **Iconic metaphor** — monochrome line-drawn SVG (lightbulb for watts, chip for compute, brain for cognition) + figure stacked below. SVG path draws in. Good when the stat has a physical metaphor.
- **Side-by-side comparison** — two stat cards with a `×N` or `vs` between them; hero value flips to paper-on-ink. Good for magnitude/ratio beats (e.g. "20W vs 20kW").
- **Annotated pullout** — thin line draws from the spoken word in the caption up to the figure floating elsewhere in the frame. Architectural/design-review feel. Good when you want the stat visually tethered to its mention.
- **Radial gauge / ring** — thin ring fills to the value, figure centered. Good for percentages, rates, fill-values.
- **Odometer count-up** — digits in discrete cells count from 0 → target. Control-panel feel. Good for big integers that benefit from "watching the number arrive."
- **Inline text takeover** — the caption chunk itself temporarily scales the stat word to 3-4× and holds while the line continues below. No separate element at all.
- **Full-frame stat moment** — captions fade, face softens, the figure fills the frame for 1.2-1.8s before returning. Sibling of the pull-quote (§6.8).

**Author guidance when picking or inventing a shape:** (a) What does the figure MEAN in context — magnitude, ratio, milestone, small detail? Match the shape. (b) Does the stat have a metaphor? Use the icon shape. Does it compare to another stat? Use comparison. Is it a percentage of something? Use the ring. Is it the hero number of the whole video? Full-frame it. (c) If no shape feels right, invent one — the aesthetic system (warm mono, Geist, dot-grid, thin borders, spring motion) gives you the vocabulary; arrangement is up to the beat.

**What the skill provides:** the shape gallery above as HTML snippets in a reference doc; the token system and motion eases for consistency; a one-line "what's this stat's role?" prompt the author answers before designing the reveal. It does NOT provide a pick-one-from-a-dropdown API.

### 6.3 Screenshot / image reveal

Rounded shadcn Card containing an `<img>`. `border-radius: 16px; border: 1px solid var(--tejas-border); box-shadow: 0 20px 60px rgba(0,0,0,0.7), 0 2px 0 rgba(250,250,246,0.06) inset`. Anchored at `top: 18%, left/right: 80px` by default. Enter: `back.out(1.2)`, 0.48s, `scale: 0.9 → 1`, `opacity: 0 → 1`. Exit: `power2.in`, 0.28s, `scale: 1 → 0.96`.

### 6.4 Code / terminal block

Lives in the PIP-canvas right panel (Mode 2). Frame: `background: rgba(15,15,14,0.78); border: 1px solid var(--tejas-border); border-radius: 10px; padding: 16px; font: 500 28px/1.6 "Geist Mono", monospace`. Line numbers: `color: var(--tejas-muted); margin-right: 14px`. Keyword highlight: `color: var(--tejas-paper); font-weight: 700`. Comments: `color: var(--tejas-muted); font-style: italic`. Strings: `color: var(--tejas-dim)`. Lines reveal sequentially via `stagger: 0.08` on `opacity + y`.

### 6.5 Architecture diagram (nodes)

Nodes: `border: 1px solid var(--tejas-border-strong); background: rgba(250,250,246,0.04); border-radius: 8px; padding: 10px 14px; font: 500 22px "Geist Mono"; color: var(--tejas-paper)`. Connectors: SVG paths, `stroke: var(--tejas-muted); stroke-width: 1.5; fill: none`, with `stroke-dasharray + stroke-dashoffset` tweened 1 → 0 for draw-on. Node entrance staggered `0.12s` with `back.out(1.3)`. Terminal "output" node flips to `background: var(--tejas-paper); color: var(--tejas-ink)` on its active beat.

### 6.6 Progress bar + metric row

Row: `display: flex; gap: 14px; align-items: center`. Label chip (Geist Mono, 22px, padded, muted). Bar: `height: 10px; border-radius: 5px; background: var(--tejas-border); overflow: hidden`. Fill: tweens `width: 0% → N%` in 0.7s `power2.out`. Value chip on right (Geist Mono, 22px, paper when >= hero threshold else dim). Rows reveal with `stagger: 0.14`.

### 6.7 Browser / app window chrome

A shadcn-styled wrapper (three zinc-500 traffic-light dots, a muted URL bar, optional title) around a screenshot or live image. Frame: `background: var(--tejas-surface); border: 1px solid var(--tejas-border); border-radius: 12px 12px 8px 8px; box-shadow: 0 20px 60px rgba(0,0,0,0.7)`. Chrome strip: 34px tall, `border-bottom: 1px solid var(--tejas-border)`. Use for showing actual products/tools Tejas built.

### 6.8 Pull-quote / full-bleed text

Captions hide for the duration. A single phrase fills the frame in Geist 800, size `clamp(72px, 10vw, 140px)`, `color: var(--tejas-paper)`, text-shadow `0 2px 12px rgba(0,0,0,0.7)`. Optional two-line stack. Enter: `expo.out`, 0.55s, `opacity + scale 0.95 → 1`, plus `clip-path: inset(0 100% 0 0) → inset(0 0 0 0)` mask-reveal. Hold 1.5–2s. Exit: crossfade with the returning captions.

## 7 · Files changed / added

### New files

- `MOTION_PHILOSOPHY.md` (replaces old one) — the new aesthetic bible, mirroring the structure of the existing doc but encoding §3–6 of this spec.
- `DESIGN.md` — Tejas's personal brand spec (tokens, typography, motion, "what NOT to do"), mirroring `DESIGN.ais-example.md`.
- `.claude/skills/tejas-captions/SKILL.md` — caption-builder skill.
- `.claude/skills/tejas-overlays/SKILL.md` — overlay primitives reference + copy-paste recipes.
- `docs/superpowers/specs/2026-04-21-video-editing-overhaul-design.md` — this file.

### Modified files

- `MOTION_PHILOSOPHY.infinite-example.md` — the CURRENT `MOTION_PHILOSOPHY.md` renamed (preserved as worked example).
- `assets/brand-tokens.css` — add `--tejas-*` ramp. Keep `--ais-*` and the existing font vars.
- `CLAUDE.md` — update the "Skills" and "Workspace Layout" sections to reference the new skills and the renamed motion philosophy.
- `.claude/skills/short-form-video/SKILL.md` — add a short "If the author is Tejas personal content" callout pointing at the new caption/overlay skills.
- `video-projects/brain-energy/` — rebuilt:
  - `compositions/captions.html` — rewritten per §4.
  - `compositions/overlay.html` — rewritten using new primitives. Same 8-event storyboard; styles and palette change only.
  - `assets/brand-tokens.css` (project-local copy) — refreshed.
  - Face-grading filter reduced slightly (`contrast(1.06)` for the warmer palette).

### Archived / unchanged

- `DESIGN.ais-example.md` — stays (worked example).
- All other `video-projects/*` — stay as legacy reference implementations.

## 8 · Rollout

1. **Write new foundation** (tokens, skills, docs) — no visual verification needed beyond lint.
2. **Rebuild `brain-energy`** as the reference implementation. Verification gates from CLAUDE.md apply: lint → Studio preview → draft render → frame verification → final render. This is the ground truth for whether the system works.
3. **After sign-off on brain-energy**, future videos default to the new aesthetic unless authored under an explicit non-Tejas brand (AIS, client work).

## 9 · Out of scope

- Outro CTA cards — Tejas delivers CTA in voiceover; no end-card template.
- BGM selection — stays manual per project.
- New transition catalog beyond elastic scale swap — if a project needs more, author inline rather than library-level.
- Porting other projects (may-shorts-*, aisoc-*, clickup-demo) to the new system — they keep their existing aesthetics as legacy examples.
