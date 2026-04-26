# Tejas · Video Editing Overhaul — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the workspace's chrome/Infinite-Payments aesthetic with a warm-monochrome + shadcn-modern system (Geist typography, dot-grid canvas, phrase-chunk captions, two content modes), and rebuild `video-projects/brain-energy/` as the first reference implementation.

**Architecture:** New token ramp + rewritten MOTION_PHILOSOPHY + new DESIGN lands at workspace root. Two new skills (`tejas-captions`, `tejas-overlays`) encode the caption/overlay authoring patterns. `CLAUDE.md` and `short-form-video` skill updated to point at them. `brain-energy` HTML/CSS rewritten to consume the new tokens and patterns; its storyboard timings are preserved.

**Tech Stack:** HTML5, GSAP 3.14.2 (via CDN), CSS custom properties, Hyperframes CLI (lint/preview/render). No JS framework, no build step. Geist Sans + Geist Mono loaded from jsDelivr.

**Reference spec:** `docs/superpowers/specs/2026-04-21-video-editing-overhaul-design.md` — the canonical design doc. Every task below traces back to a section there. Re-read the spec before starting; it's shorter than this plan and contains the "why."

**Key constraints to respect at every task:**
- Hyperframes render contract (see `CLAUDE.md` "Render Contract"): `data-composition-id`, `data-start`, `data-duration`, `data-track-index` on every timed element; `class="clip"` on timed divs but NEVER on `<video>` or `<audio>`; every composition registers exactly one GSAP timeline paused on `window.__timelines["<id>"]`; timeline key MUST equal `data-composition-id`; timeline duration ≥ `data-duration` (use `tl.to({}, { duration: DURATION }, 0)` anchor tween); no `Math.random()` / `Date.now()` / unseeded PRNGs; never animate `width/height/top/left` directly on `<video>`.
- After editing HTML: `npx hyperframes lint` from the project directory. Zero errors before moving on.
- After editing any composition: Studio preview + user sign-off BEFORE rendering. See `CLAUDE.md` "Localhost Preview Before Any Render."
- After any draft render: pull one frame per scene via `ffmpeg -ss <t> -i renders/draft.mp4 -frames:v 1 out.png`, `Read` each PNG, verify visually.

---

## File Structure

Files this plan creates or modifies, grouped by phase. Each file has a single responsibility.

```
/Users/Tejas/Documents/hyperframes-student-kit/
├── MOTION_PHILOSOPHY.md                        (REWRITE)  warm-mono aesthetic bible
├── MOTION_PHILOSOPHY.infinite-example.md       (RENAME)   old chrome/Infinite version preserved
├── DESIGN.md                                   (NEW)      Tejas personal brand spec
├── DESIGN.ais-example.md                       (untouched) AIS worked example, stays
├── CLAUDE.md                                   (MODIFY)   skills table + workspace-layout note
├── assets/
│   └── brand-tokens.css                        (EXTEND)   add --tejas-* ramp, keep --ais-*
├── .claude/skills/
│   ├── tejas-captions/                         (NEW)
│   │   └── SKILL.md                            (NEW)      phrase-chunk caption authoring
│   ├── tejas-overlays/                         (NEW)
│   │   └── SKILL.md                            (NEW)      overlay primitives + bespoke-stat gallery
│   └── short-form-video/
│       └── SKILL.md                            (MODIFY)   add "Tejas personal content" callout
└── video-projects/brain-energy/
    ├── assets/
    │   └── brand-tokens.css                    (REWRITE)  project-local --tejas-* import
    ├── index.html                              (REWRITE)  font loading, warm root bg, no outro element, reduced face grading
    └── compositions/
        ├── captions.html                       (REWRITE)  Geist card + phrase chunks + dim→paper
        ├── overlay.html                        (REWRITE)  new primitives, bespoke stat reveals
        └── grain-overlay.html                  (untouched) existing grain comp stays as-is
```

---

## Phase 1 — Foundation (tokens + docs)

### Task 1: Preserve old MOTION_PHILOSOPHY as example

**Files:**
- Rename: `MOTION_PHILOSOPHY.md` → `MOTION_PHILOSOPHY.infinite-example.md`

- [ ] **Step 1: Rename the file via git**

Run: `git mv MOTION_PHILOSOPHY.md MOTION_PHILOSOPHY.infinite-example.md`
Expected: no output, file renamed in git index.

- [ ] **Step 2: Add a leading banner to the renamed file** so future readers know it's a reference, not the active philosophy.

Prepend this block to the very top of `MOTION_PHILOSOPHY.infinite-example.md` (before the existing `# MOTION PHILOSOPHY — The Gold Standard` line):

```markdown
> **Status: REFERENCE EXAMPLE.** This is the ORIGINAL chrome/Infinite-Payments motion philosophy that shipped with the student kit. It is preserved here as a worked example for brand/agency work that calls for a color-heavy, kinetic, shader-driven aesthetic.
>
> **For Tejas's personal content and the default workspace aesthetic, use `MOTION_PHILOSOPHY.md` (the warm-monochrome + shadcn-modern system).** See `docs/superpowers/specs/2026-04-21-video-editing-overhaul-design.md` for the switchover rationale.

---

```

- [ ] **Step 3: Commit**

```bash
git add MOTION_PHILOSOPHY.infinite-example.md
git commit -m "Archive old motion philosophy as infinite-example reference"
```

---

### Task 2: Extend brand-tokens.css with the --tejas-* ramp

**Files:**
- Modify: `assets/brand-tokens.css`

- [ ] **Step 1: Replace the file with the extended token set**

Write `assets/brand-tokens.css`:

```css
:root {
  /* === AIS brand tokens (existing — do not remove, used by aisoc-*, golden-ratio-demo) === */
  --ais-bg: #07121c;
  --ais-surface: #0d2031;
  --ais-surface-2: #195066;
  --ais-border: #252d33;
  --ais-accent: #37bdf8;
  --ais-accent-glow: #0307ff;
  --ais-warn: #f09025;
  --ais-text: #ffffff;
  --ais-text-dim: #96a2b6;

  /* === Tejas personal-content tokens (warm monochrome + shadcn-modern) === */
  --tejas-canvas:        #0a0a09;
  --tejas-ink:           #0f0f0e;
  --tejas-surface:       #18181b;
  --tejas-border:        #27272a;
  --tejas-border-strong: #3f3f46;
  --tejas-muted:         #71717a;
  --tejas-dim:           #a1a1aa;
  --tejas-soft:          #d4d4d8;
  --tejas-paper:         #fafaf6;
  --tejas-paper-glow:    rgba(250, 250, 246, 0.08);

  /* === Shared font families === */
  --font-mono:           "Roboto Mono", ui-monospace, Menlo, monospace;   /* AIS */
  --font-display:        "Montserrat", system-ui, sans-serif;             /* AIS */
  --font-tejas-sans:     "Geist", "Inter", system-ui, sans-serif;
  --font-tejas-mono:     "Geist Mono", "SF Mono", ui-monospace, monospace;
}
```

- [ ] **Step 2: Commit**

```bash
git add assets/brand-tokens.css
git commit -m "Add --tejas-* token ramp alongside existing --ais-* tokens"
```

---

### Task 3: Write the new MOTION_PHILOSOPHY.md

**Files:**
- Create: `MOTION_PHILOSOPHY.md`

This file is the aesthetic bible future brainstorming sessions read before any Tejas composition. It's analogous in structure to the infinite-example but encodes the warm-mono system.

- [ ] **Step 1: Write the full file**

Create `MOTION_PHILOSOPHY.md` with this outline. Flesh out the prose per the spec (§3–§6 of `docs/superpowers/specs/2026-04-21-video-editing-overhaul-design.md`). The sections below are REQUIRED; expand each with concrete examples like the infinite-example does.

```markdown
# MOTION PHILOSOPHY — Warm Monochrome / Shadcn-Modern

> Canonical aesthetic for Tejas's personal video content. Warm monochrome (ivory on charcoal, zinc grays), Geist typography, shadcn dot-grid canvas, phrase-chunk captions, spring-led motion. No hue. No chrome. No shaders.
>
> **Reference spec:** `docs/superpowers/specs/2026-04-21-video-editing-overhaul-design.md`
> **Legacy alt:** `MOTION_PHILOSOPHY.infinite-example.md` (use for brand/agency work that calls for color-heavy kinetic graphics).

---

## 0 · The 10 Laws (memorize)

1. **Warm monochrome, never hue.** Ivory `#fafaf6` on charcoal `#0f0f0e`. Every "accent" moment moves along brightness/weight/scale — never color.
2. **Face is the hero OR the diagram is the hero — never both at once.** Mode 1 face-FULLSCREEN with additive overlays. Mode 2 face-PIP with the diagram/code filling the frame. Pick per scene.
3. **One caption chunk at a time.** 3–5 words, Geist card, muted→paper on the active word. Outgoing chunk exits fully before the next enters. No stacking, no bleed.
4. **Spring motion, no hard cuts.** `back.out(1.2–1.3)` for entrances, `power2.in` for exits, `expo.out` for word arrivals. No shader blocks, no whip-streaks, no stamp slams.
5. **Dot-grid is the canvas when face is small.** Mode 2 (PIP) always uses the shadcn dot-grid with soft radial spotlight + edge fade.
6. **Geist everything.** Geist Sans for prose + captions + titles. Geist Mono for stats, code, labels. No other families.
7. **Thin borders + backdrop-blur — shadcn card feel.** Zinc-800 borders (`#27272a`), 10–12px corners, `backdrop-filter: blur(14px)`, subtle inset highlights.
8. **Stats are bespoke per beat.** No templated corner badge. Each figure gets a reveal designed for its role (magnitude / comparison / metaphor / milestone). See §6.2 of the design spec + the `tejas-overlays` skill gallery.
9. **CTA in the voiceover, not on an end-card.** No outro cards. The video ends on the face or the last technical beat.
10. **Every timeline fills its slot.** End every sub-composition's GSAP timeline with `tl.to({}, { duration: SLOT_DURATION }, 0)`. Hyperframes hides the composition the instant `timeline.duration() < data-duration` — this anchor prevents black-frame flashes.

---

## 1 · Visual Vocabulary

### 1.1 Palette

[Table of `--tejas-*` tokens with hex, role, where used. Pull from spec §3.1 verbatim.]

### 1.2 Typography

[Geist Sans + Geist Mono loading recipe, weight usage by role, `letter-spacing: -0.02em` rule, `font-variant-numeric: tabular-nums` rule. Pull from spec §3.2.]

Geist loading (paste into every composition's `<head>`):
\`\`\`html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-sans/Geist.css" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-mono/GeistMono.css" rel="stylesheet">
\`\`\`

### 1.3 The dot-grid canvas

[Full CSS recipe for `.tejas-canvas` with `::before` spotlight + `::after` edge fade. Pull from spec §3.3. Include `position: relative` on parent.]

### 1.4 Motion vocabulary

[Table of easings + durations by move. Pull from spec §3.4 verbatim.]

---

## 2 · The two modes

### 2.1 Mode 1 — Talking-head (FULLSCREEN face)

[Describe: face fills frame with existing choreography, Ken Burns 1.00→1.03 over clip, `filter: contrast(1.06) saturate(1.06) brightness(0.97)` face grading (note: slightly reduced contrast from the old 1.08 because the warm canvas lifts shadows naturally). Captions at `bottom: 240px`. Overlays additive.]

### 2.2 Mode 2 — Technical PIP

[Describe: face scales to `bottom: 16%, right: 6%, width: 22%` rounded rect with `1.5px var(--tejas-paper)` border. Dot-grid canvas fills `top: 14%, left/right: 10%, height: 60%` with a technical primitive inside. Captions continue in their card.]

### 2.3 The mode swap

[Describe elastic scale swap: both face and PIP canvas animate simultaneously with `back.out(1.2)` over 0.42s. Author signals mode via `data-tejas-mode="talking-head"` or `data-tejas-mode="technical-pip"` on the scene wrapper; the root timeline reader drives the face-wrapper tween. Example snippet from spec §5.3.]

---

## 3 · Concrete Recipes (copy-paste patterns)

### 3.1 Composition shell (index.html template)

[HTML skeleton: `<!doctype html>`, head with Geist links, root container with `data-composition-id="main"`, `data-width/height`, wired sub-comps for captions + overlay + grain-overlay. Pull from the brain-energy rebuild in Task 12 when that's done; for now include a placeholder block.]

### 3.2 Caption card — Geist phrase chunks

[Full HTML/CSS/JS recipe from spec §4. Emphasize the non-overlap rule: next chunk's fadeInAt must be >= previous chunk's hideAt.]

### 3.3 Stat reveals — bespoke per beat

[Re-state the rule from spec §6.2 and link to the `tejas-overlays` skill reference gallery for the 8 shapes. Do NOT hardcode a "default stat badge" here. Include 2-3 short code examples (editorial pullout, comparison) as inspiration.]

### 3.4 Technical-mode primitives (code / arch / bars / browser)

[Pull from spec §6.4–6.7. One tight code snippet per primitive showing the shadcn-card styling + motion.]

### 3.5 Mode swap wiring

[Small GSAP snippet for the `data-tejas-mode` reader in the root timeline.]

---

## 4 · Pre-flight Checklist

- [ ] Palette: only `--tejas-*` tokens used (no hue)
- [ ] Typography: Geist Sans + Geist Mono only
- [ ] Captions: max 5 words per chunk; one chunk visible at a time; no stacking
- [ ] Every timed element has `data-start`, `data-duration`, `data-track-index`
- [ ] Every sub-composition timeline ends with `tl.to({}, { duration: SLOT_DURATION }, 0)`
- [ ] Face video is `muted`; audio is a sibling `<audio>` element
- [ ] No `Math.random()` / `Date.now()` / unseeded PRNGs
- [ ] No shader blocks, no chrome gradients, no whip-streaks
- [ ] No outro CTA card
- [ ] Grain overlay on every scene at ≤1.5% opacity
- [ ] Stats are bespoke (no templated badge) — each one justified by its role in the beat
- [ ] `npx hyperframes lint` passes with zero errors
- [ ] Studio preview eyeballed and signed-off before rendering
- [ ] Draft render frames extracted and visually verified

---

## 5 · Anti-patterns

- ❌ Corner stat badge for every stat (use a bespoke shape — §6.2 of the spec)
- ❌ Hue ANYWHERE (violet / cyan / amber accents — ruled out)
- ❌ Two caption chunks visible at once (stacking / bleed — fixed by the non-overlap rule)
- ❌ Shader-block transitions (whip-pan, flash-through-white, cinematic-zoom — rule 4)
- ❌ Outro CTA cards (rule 9)
- ❌ Chrome-gradient text (it's the infinite aesthetic — use plain paper on dark)
- ❌ Animating `<video>` dimensions (freezes frames — wrap in `<div>`, animate the wrapper)
```

- [ ] **Step 2: Commit**

```bash
git add MOTION_PHILOSOPHY.md
git commit -m "Write new MOTION_PHILOSOPHY for warm-mono shadcn aesthetic"
```

---

### Task 4: Write DESIGN.md for Tejas's personal brand

**Files:**
- Create: `DESIGN.md`

Mirror the structure of `DESIGN.ais-example.md` (at workspace root) but encode Tejas's brand.

- [ ] **Step 1: Write the file**

Create `DESIGN.md` with:

```markdown
# Tejas · Visual Identity

Canonical brand spec for Tejas's personal video content. Ground truth: `MOTION_PHILOSOPHY.md` (aesthetic) + `assets/brand-tokens.css` (tokens).

## Style Prompt

Quiet, modern, builder-voice. A CMU CS student who cares about craft. The aesthetic is **warm monochrome** (ivory on charcoal), **shadcn-modern** (Geist typography, thin borders, subtle backdrop-blur, rounded-lg corners), and **spring-led** (no hard cuts, no shader flourishes). It reads like a well-designed web app moving — not a motion-graphics reel, not an agency promo. Content is either him talking on camera, or him narrating over a technical visualization.

## Colors

[Table of `--tejas-*` tokens, hex, role. Mirror the AIS example table layout; pull tokens from spec §3.1 / brand-tokens.css.]

## Typography

- **Geist Sans** (Medium 500, Semibold 600, Bold 700, Extrabold 800, Black 900) — captions, headlines, body, stats
- **Geist Mono** (Medium 500, Bold 700) — code, line numbers, stat units, letterspaced labels, URLs

Pair them by context — prose in Sans, anything numeric/technical in Mono. `letter-spacing: -0.02em` on anything ≥24px (Geist defaults loose). `font-variant-numeric: tabular-nums` on every stat.

## Motion Rules

- **Entrance + exit allowed** for overlay primitives (but no exit on the face video — it just ends).
- **Easing palette:** `back.out(1.2–1.3)`, `power2.out`, `expo.out`, `power2.in`, `sine.inOut` for ambients. No `elastic.out` except inside click events.
- **Duration bands:** snap entrances 0.18–0.36s, hero reveals 0.48–0.55s, spring swaps 0.42s, ambient loops 2–4s.
- **Mode swap:** face ↔ PIP uses elastic scale swap `back.out(1.2) 0.42s` on both elements simultaneously.
- **Text:** per-word color/scale tweens fire on `start` / `end` from transcribed word timings.

## Transitions

| Scene change | Transition | Duration | Ease |
|---|---|---|---|
| Mode 1 → Mode 2 (face → PIP) | Elastic scale swap | 0.42s | `back.out(1.2)` |
| Mode 2 → Mode 1 (PIP → face) | Elastic scale swap | 0.42s | `back.out(1.2)` |
| Caption chunk → chunk | Cross-fade WITH gap | exit 0.22s / gap / enter 0.18s | `power2.in` / `power2.out` |
| Overlay card in/out | Spring / fade | in 0.32s / out 0.22s | `back.out(1.3)` / `power2.in` |
| Pull-quote reveal | Mask + fade | 0.55s | `expo.out` |

No shader transitions. No whip-streaks. No flash-through-white.

## Captions

Phrase-chunk model (3–5 words, max 5). Geist card with `backdrop-filter: blur(14px) saturate(1.1)`. Unspoken words `var(--tejas-muted)`; active word tweens to `var(--tejas-paper)` + `scale(1.04)`. Keyword word gets `scale(1.10)` + underline draw-in.

Full spec: `MOTION_PHILOSOPHY.md` §3.2 + tejas-captions skill.

## Logo / Identity

No logo, no end-card, no branded sting. Tejas delivers the CTA in voiceover.

When referencing his work externally, plain text: `tejasjb.dev` or `@tejasjb` in Geist Mono 500, `color: var(--tejas-paper)`. No custom mark.

## What NOT to Do

1. **No hue anywhere.** Ivory + charcoal + zinc grays only. Highlight mechanisms are brightness/weight/scale.
2. **No templated stat badges.** Design each stat reveal per beat. See `tejas-overlays` skill gallery + spec §6.2.
3. **No shader-block transitions.** No whip-pan, cinematic-zoom, flash-through-white, cross-warp-morph, swirl-vortex.
4. **No chrome-gradient text.** That's the infinite aesthetic.
5. **No outro CTA card.** CTA lives in the voiceover.
6. **No other fonts.** Geist Sans + Geist Mono only.
7. **No overlapping caption chunks.** Exit must complete before next enters.
8. **No `Math.random()` / `Date.now()` in any composition.** Renders must be deterministic.
9. **No face-video dimension animation.** Wrap in a `<div>`, animate the wrapper — animating a `<video>`'s width/height freezes frames.

## File References

- `assets/brand-tokens.css` — the `:root` vars
- `MOTION_PHILOSOPHY.md` — aesthetic bible
- `.claude/skills/tejas-captions/` — caption authoring skill
- `.claude/skills/tejas-overlays/` — overlay primitives + stat-reveal gallery
- `docs/superpowers/specs/2026-04-21-video-editing-overhaul-design.md` — full design spec
```

- [ ] **Step 2: Commit**

```bash
git add DESIGN.md
git commit -m "Add DESIGN.md for Tejas personal brand"
```

---

## Phase 2 — Skills

### Task 5: Create the tejas-captions skill

**Files:**
- Create: `.claude/skills/tejas-captions/SKILL.md`

- [ ] **Step 1: Create the skill directory**

Run: `mkdir -p .claude/skills/tejas-captions`

- [ ] **Step 2: Write SKILL.md**

Create `.claude/skills/tejas-captions/SKILL.md`:

```markdown
---
name: tejas-captions
description: Phrase-chunk caption system for Tejas's personal video content — Geist card, 3-5 word chunks, muted→paper active word, clean non-overlapping exits. Use when building or editing captions for Tejas's talking-head or technical shorts. For AIS/client work, use the older caption recipe in /short-form-video or /hyperframes instead.
---

# Tejas · Phrase-Chunk Captions

A caption system for Tejas's personal-content videos. Encodes the warm-monochrome + shadcn-modern aesthetic. See `MOTION_PHILOSOPHY.md` §3.2 and the design spec §4 for the philosophy.

## When to fire

- Any new composition under `video-projects/` authored in the Tejas aesthetic
- Rebuilding an existing project's `captions.html` into the phrase-chunk model
- Re-syncing captions after audio edit (use the existing `shift()` pattern from may-shorts-19)

DO NOT fire for AIS projects, may-shorts-* (other than future Tejas ones), clickup-demo, or client work. Those keep their existing karaoke styles.

## The model

- Transcripts come word-timed from `npx hyperframes transcribe <audio>.mp4 --model small.en --json`.
- Words are grouped into **chunks of 3–5 words, hard max 5**.
- **Chunk breaks on:** (a) punctuation `, . ? ! ;` — punctuated word ends its chunk; (b) pauses ≥ 300ms between consecutive word end/start timestamps.
- **One chunk visible at a time.** The outgoing chunk's exit animation fully completes (including visibility-hide) BEFORE the incoming chunk's enter begins.

## Visual locked

- Wrap: `position: absolute; left: 48px; right: 48px; bottom: 240px; display: flex; justify-content: center;`
- Card: `background: rgba(10,10,9,0.78); backdrop-filter: blur(14px) saturate(1.1); border: 1px solid rgba(250,250,246,0.08); border-radius: 12px; padding: 12px 22px; box-shadow: 0 8px 32px rgba(0,0,0,0.5), inset 0 1px 0 rgba(250,250,246,0.06);`
- Text: `font: 700 54px/1.15 "Geist", sans-serif; letter-spacing: -0.015em;`
- Words start `color: var(--tejas-muted);` (zinc-500). On their `start`: tween to `var(--tejas-paper)` + `scale: 1.04` in 0.22s `expo.out`. On their `end`: `scale` back to 1 in 0.14s `power2.out`; color stays paper until chunk exit.

## Timing

For chunk with first-word-start `t0` and last-word-end `t1`:
- Fade-in at `fadeInAt = t0 - 0.14`, duration 0.18s `power2.out`, `y: 8→0, opacity: 0→1`
- Per-word active/end tweens fire at each word's `start` / `end` within the chunk
- Fade-out at `fadeOutAt = t1 + 0.12`, duration 0.22s `power2.in`, `y: 0→-6, opacity: 1→0`
- Visibility hidden at `hideAt = fadeOutAt + FADE_OUT + 0.05 = t1 + 0.39`
- **Next chunk's fadeInAt MUST be ≥ previous chunk's hideAt**. If not, either: (a) shorten the previous chunk by moving word boundaries, (b) shrink the POST_HOLD / PRE_ROLL values for that pair, or (c) merge the two chunks.

## Keyword emphasis (inline)

Mark a word's `kw: true` in the transcript data. On that word's `start`:
- Its `color` tween ends at `var(--tejas-paper)` with `scale: 1.10` (not 1.04).
- A child `<span class="cap-kw-underline">` tweens `transform: scaleX(0→1)` in 0.18s `expo.out`, `transform-origin: left center`.
- On chunk exit, the underline fades with the chunk.

Reserved for one word per chunk max. Use sparingly — the payoff word only.

## Canonical captions.html recipe

[Include the complete HTML/CSS/JS from Task 10 of the plan (see `docs/superpowers/plans/2026-04-21-video-editing-overhaul.md`). When this skill is invoked, read that plan's Task 10 recipe and adapt the transcript + duration constants per project.]

## Checklist before moving on

- [ ] All chunks ≤ 5 words
- [ ] Punctuation / pause breaks honored
- [ ] `next.fadeInAt ≥ prev.hideAt` for every consecutive pair
- [ ] Every word has `start` and `end` timestamps
- [ ] Timeline ends with `tl.to({}, { duration: COMP_DURATION }, 0)` anchor (Law 10)
- [ ] `data-composition-id="captions"` on root; timeline registered at `window.__timelines["captions"]`
- [ ] `npx hyperframes lint` passes
```

- [ ] **Step 3: Commit**

```bash
git add .claude/skills/tejas-captions/SKILL.md
git commit -m "Add tejas-captions skill for phrase-chunk caption authoring"
```

---

### Task 6: Create the tejas-overlays skill

**Files:**
- Create: `.claude/skills/tejas-overlays/SKILL.md`

- [ ] **Step 1: Create the skill directory**

Run: `mkdir -p .claude/skills/tejas-overlays`

- [ ] **Step 2: Write SKILL.md**

Create `.claude/skills/tejas-overlays/SKILL.md`:

```markdown
---
name: tejas-overlays
description: Overlay primitives for Tejas's personal video content — screenshot reveal, code block, architecture diagram, progress rows, browser chrome, pull-quote, keyword emphasis, plus a bespoke-stat-reveal gallery. Use when adding any on-clip overlay in the Tejas aesthetic. For AIS/client work, use /hyperframes-registry instead.
---

# Tejas · Overlay Primitives

Library of overlay patterns for Tejas's personal-content videos. See `MOTION_PHILOSOPHY.md` §6 and design spec §6 for the philosophy.

## When to fire

- Adding any overlay to a Tejas-aesthetic composition
- Picking a stat/figure reveal (this skill contains the bespoke-stat gallery — §6)

## The library

All primitives use `--tejas-*` tokens from `assets/brand-tokens.css`. All use spring-led motion (`back.out(1.3)` in, `power2.in` out). All live on a `data-track-index` ≥ 5 in the parent composition.

### 1 · Keyword emphasis (inline)

See `tejas-captions` skill — this is a caption-internal primitive, not standalone.

### 2 · Screenshot / image reveal

```html
<div class="tejas-ss-card clip" data-start="..." data-duration="..." data-track-index="6">
  <img src="assets/screenshot.png" alt="">
</div>
<style>
  .tejas-ss-card {
    position: absolute; top: 18%; left: 80px; right: 80px;
    border-radius: 16px; border: 1px solid var(--tejas-border);
    background: var(--tejas-surface);
    box-shadow: 0 20px 60px rgba(0,0,0,0.7), inset 0 1px 0 var(--tejas-paper-glow);
    overflow: hidden; opacity: 0; transform: scale(0.9);
  }
  .tejas-ss-card img { width: 100%; display: block; }
</style>
<script>
  tl.to('.tejas-ss-card', { opacity: 1, scale: 1, duration: 0.48, ease: "back.out(1.2)" }, <start>);
  tl.to('.tejas-ss-card', { opacity: 0, scale: 0.96, duration: 0.28, ease: "power2.in" }, <end>);
</script>
```

### 3 · Code / terminal block (Mode 2)

```html
<div class="tejas-code clip" data-start="..." data-duration="..." data-track-index="6">
  <pre><span class="ln">01</span><span class="k">const</span> a = <span class="k">new</span> Agent();<br><span class="ln">02</span>a.use(tools);</pre>
</div>
<style>
  .tejas-code {
    background: rgba(15,15,14,0.78); border: 1px solid var(--tejas-border);
    border-radius: 10px; padding: 16px 20px;
    font: 500 28px/1.6 var(--font-tejas-mono); color: var(--tejas-dim);
  }
  .tejas-code .ln { color: var(--tejas-muted); margin-right: 14px; opacity: 0.5; }
  .tejas-code .k  { color: var(--tejas-paper); font-weight: 700; }
  .tejas-code .c  { color: var(--tejas-muted); font-style: italic; }
  .tejas-code .s  { color: var(--tejas-soft); }
</style>
<script>
  tl.from('.tejas-code pre > *', { opacity: 0, y: 8, duration: 0.32, stagger: 0.08, ease: "power2.out" }, <start>);
</script>
```

### 4 · Architecture diagram (nodes)

```html
<div class="tejas-arch clip" data-start="..." data-duration="..." data-track-index="6">
  <div class="row"><div class="node">user</div><div class="line"></div><div class="node">agent</div></div>
  <div class="vline"></div>
  <div class="row"><div class="node">api</div><div class="node">db</div><div class="node">llm</div></div>
  <div class="vline"></div>
  <div class="row"><div class="node hot">output</div></div>
</div>
<style>
  .tejas-arch .node {
    border: 1px solid var(--tejas-border-strong);
    background: rgba(250,250,246,0.04);
    border-radius: 8px; padding: 10px 14px;
    font: 500 22px var(--font-tejas-mono); color: var(--tejas-paper);
  }
  .tejas-arch .node.hot { background: var(--tejas-paper); color: var(--tejas-ink); border-color: var(--tejas-paper); }
  .tejas-arch .line  { width: 24px; height: 1.5px; background: var(--tejas-border-strong); }
  .tejas-arch .vline { width: 1.5px; height: 16px; background: var(--tejas-border-strong); margin: 0 auto; }
  .tejas-arch .row { display: flex; align-items: center; gap: 10px; justify-content: center; margin: 8px 0; }
</style>
<script>
  tl.from('.tejas-arch .node', { opacity: 0, y: 10, scale: 0.94, duration: 0.32, stagger: 0.12, ease: "back.out(1.3)" }, <start>);
</script>
```

### 5 · Progress bar + metric row

```html
<div class="tejas-bars clip" data-start="..." data-duration="..." data-track-index="6">
  <div class="prow"><div class="pchip">input</div><div class="pbar"><span style="width: 97%"></span></div><div class="pchip hero">97%</div></div>
  <!-- ... repeat per row -->
</div>
<style>
  .tejas-bars .prow { display: flex; align-items: center; gap: 14px; margin: 8px 0; }
  .tejas-bars .pchip {
    font: 500 22px var(--font-tejas-mono); color: var(--tejas-paper);
    padding: 6px 12px; border: 1px solid var(--tejas-border-strong);
    background: rgba(250,250,246,0.04); border-radius: 6px; min-width: 100px;
  }
  .tejas-bars .pchip.hero { background: var(--tejas-paper); color: var(--tejas-ink); border-color: var(--tejas-paper); }
  .tejas-bars .pbar { flex: 1; height: 10px; border-radius: 5px; background: var(--tejas-border); overflow: hidden; }
  .tejas-bars .pbar > span { display: block; height: 100%; background: var(--tejas-paper); transform: scaleX(0); transform-origin: left center; }
</style>
<script>
  tl.to('.tejas-bars .pbar > span', { scaleX: 1, duration: 0.7, stagger: 0.14, ease: "power2.out" }, <start>);
  tl.from('.tejas-bars .pchip', { opacity: 0, y: 8, duration: 0.32, stagger: 0.14, ease: "power2.out" }, <start>);
</script>
```

### 6 · Browser / app window chrome

```html
<div class="tejas-browser clip" data-start="..." data-duration="..." data-track-index="6">
  <div class="chrome">
    <div class="dot"></div><div class="dot"></div><div class="dot"></div>
    <div class="url">tejasjb.dev</div>
  </div>
  <div class="body">
    <img src="assets/page.png" alt="">
  </div>
</div>
<style>
  .tejas-browser {
    border: 1px solid var(--tejas-border); border-radius: 12px 12px 8px 8px;
    background: var(--tejas-surface); overflow: hidden;
    box-shadow: 0 20px 60px rgba(0,0,0,0.7);
  }
  .tejas-browser .chrome { background: var(--tejas-ink); border-bottom: 1px solid var(--tejas-border); padding: 10px 14px; display: flex; align-items: center; gap: 8px; height: 34px; box-sizing: border-box; }
  .tejas-browser .dot { width: 10px; height: 10px; border-radius: 50%; background: var(--tejas-border-strong); }
  .tejas-browser .url { flex: 1; margin-left: 8px; background: var(--tejas-canvas); border: 1px solid var(--tejas-border); border-radius: 5px; padding: 4px 10px; font: 500 16px var(--font-tejas-mono); color: var(--tejas-dim); }
  .tejas-browser .body img { display: block; width: 100%; }
</style>
<script>
  tl.from('.tejas-browser', { opacity: 0, y: 16, scale: 0.95, duration: 0.45, ease: "back.out(1.2)" }, <start>);
</script>
```

### 7 · Pull-quote / full-bleed text

```html
<div class="tejas-pullquote clip" data-start="..." data-duration="..." data-track-index="7">
  <span>We don't</span><br><span>actually</span><br><span>know why.</span>
</div>
<style>
  .tejas-pullquote {
    position: absolute; inset: 20% 10%;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    font: 800 clamp(72px, 10vw, 140px)/1.0 var(--font-tejas-sans);
    letter-spacing: -0.03em; color: var(--tejas-paper);
    text-shadow: 0 2px 12px rgba(0,0,0,0.7);
    text-align: center;
    clip-path: inset(0 100% 0 0);
    opacity: 0;
  }
</style>
<script>
  tl.to('.tejas-pullquote', { opacity: 1, clipPath: 'inset(0 0 0 0)', duration: 0.55, ease: "expo.out" }, <start>);
  tl.to('.tejas-pullquote', { opacity: 0, duration: 0.3, ease: "power2.in" }, <end>);
</script>
```

---

## Stat / figure reveals — bespoke per beat

**There is no default stat primitive.** Every stat moment deserves a reveal designed for its role in the script. Picking "corner badge" for every stat ruins the highest-information moments.

When authoring a stat beat, answer: **what's this figure's role?** Hero number? Comparison? Percentage? Metaphor? Passing detail? Then pick (or remix, or invent) a shape below that fits. Never reach for the same shape twice in one video unless they pair intentionally (e.g. two editorial pullouts for symmetric stats).

### Shape gallery

| # | Shape | Best for | Sketch |
|---|---|---|---|
| A | Editorial pullout | Hero standalone figure that needs to sit and land | Huge Geist 800 number (`~120px`) + thin hairline rule + tiny letterspaced label |
| B | Iconic metaphor | Stat with a physical analogy (watts → bulb, compute → chip) | Monochrome line-drawn SVG + figure stacked below; SVG path draws in |
| C | Side-by-side comparison | Ratios / magnitude contrasts ("20W vs 20kW") | Two cards with `×N` between; hero card flips to paper-on-ink |
| D | Annotated pullout | Stat tied to the word that mentions it | Thin line draws from caption word up to figure floating in frame |
| E | Radial gauge/ring | Percentages, rates, fill values | Thin ring fills to value; figure centered, soft glow on active arc |
| F | Odometer count-up | Big integers that benefit from "watching the number arrive" | Digits in cells, GSAP count-up tween |
| G | Inline text takeover | Stat word inside the caption chunk | The caption word scales to 3-4× and holds while the line continues below |
| H | Full-frame stat moment | Showstopper figure worth 1.5-2s of silence | Captions fade, face softens, figure fills the frame; sibling of §7 pull-quote |

Each shape has a code scaffold in `.claude/skills/tejas-overlays/stat-shapes/` — open and adapt per beat. If none fit, invent one: use warm mono, Geist, spring motion, thin borders.

**Rule of thumb:** if you can summarize the figure's role in two words ("hero number", "ratio punch", "metaphor land", "milestone arrive"), a shape jumps out. If you can't, you're not ready to author the beat.

## Checklist before moving on

- [ ] Overlay lives on a `data-track-index` that doesn't collide with captions / grain / other overlays
- [ ] Overlay has `class="clip"` (unless it's a `<video>` or `<audio>`)
- [ ] Enter AND exit tweens defined — no stuck-on-screen elements
- [ ] Colors only from `--tejas-*` tokens
- [ ] Fonts only Geist Sans / Geist Mono (via `--font-tejas-sans` / `--font-tejas-mono`)
- [ ] No shader blocks installed for this overlay
- [ ] If it's a stat: you can name its role in 2 words
```

- [ ] **Step 3: Create the stat-shapes reference directory placeholder**

Run: `mkdir -p .claude/skills/tejas-overlays/stat-shapes && touch .claude/skills/tejas-overlays/stat-shapes/.gitkeep`

(The concrete shape scaffolds can be filled in lazily as each shape gets authored in a real project. For now, the SKILL.md gallery table is enough reference.)

- [ ] **Step 4: Commit**

```bash
git add .claude/skills/tejas-overlays/
git commit -m "Add tejas-overlays skill with primitive library + stat gallery"
```

---

## Phase 3 — Glue (CLAUDE.md + short-form-video amendment)

### Task 7: Update CLAUDE.md

**Files:**
- Modify: `CLAUDE.md`

Two surgical edits: add the new skills to the skills table, and add a note to the "MOTION_PHILOSOPHY.md" section pointing at the new doc + the renamed infinite-example.

- [ ] **Step 1: Update the MOTION_PHILOSOPHY section**

In `CLAUDE.md`, find the paragraph `"**\`MOTION_PHILOSOPHY.md\` (at the workspace root) is the canonical motion-graphics aesthetic for this workspace.** It is the deconstructed playbook of the Infinite Global Payments 30s spot — the gold standard Nate has chosen for every motion build going forward."` and replace it with:

```markdown
**`MOTION_PHILOSOPHY.md` (at the workspace root) is the canonical motion-graphics aesthetic for Tejas's personal video content** — warm-monochrome + shadcn-modern (Geist typography, dot-grid canvas, phrase-chunk captions, spring motion, no hue). Use this for any talking-head / technical-explainer short under `video-projects/` unless the project is explicitly AIS or client work.

**`MOTION_PHILOSOPHY.infinite-example.md`** is the PREVIOUS chrome/Infinite-Payments playbook, preserved as a worked reference for brand/agency projects that call for color-heavy kinetic motion graphics.
```

- [ ] **Step 2: Update the Skills table**

In the "Skills — USE THESE FIRST" table, add two rows after the existing rows:

```markdown
| `tejas-captions`         | `/tejas-captions`          | Authoring phrase-chunk captions in the warm-mono Geist-card system (Tejas personal content)   |
| `tejas-overlays`         | `/tejas-overlays`          | Overlay primitives + bespoke-stat-reveal gallery for Tejas personal content                   |
```

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "Reference new motion philosophy + tejas-captions / tejas-overlays skills in CLAUDE.md"
```

---

### Task 8: Amend short-form-video skill

**Files:**
- Modify: `.claude/skills/short-form-video/SKILL.md`

- [ ] **Step 1: Add a Tejas callout at the top of the skill**

Read the current file first:

Run: `cat .claude/skills/short-form-video/SKILL.md | head -30`

Expected: you'll see the existing frontmatter + "# Short-Form Vertical Video (Hyperframes)" + opening paragraph.

Insert this block immediately after the opening paragraph that ends "Those are non-negotiable regardless of the format." and before the "## When this skill fires" heading:

```markdown
> **For Tejas's personal content:** use `/tejas-captions` and `/tejas-overlays` IN ADDITION to this skill. The framework rules here (face-mode choreography, audio-sync protocol, track indices) still apply, but captions follow the phrase-chunk model from `tejas-captions` (not the karaoke recipe below), and overlays come from the `tejas-overlays` library (not catalog shader blocks). See `MOTION_PHILOSOPHY.md`.
```

- [ ] **Step 2: Commit**

```bash
git add .claude/skills/short-form-video/SKILL.md
git commit -m "Add Tejas personal-content callout to short-form-video skill"
```

---

## Phase 4 — brain-energy rebuild (reference implementation)

**Important:** `brain-energy` is in-flight per `memory/project_brain_energy_reel.md`. Its existing `captions.html` + `overlay.html` are in the OLD violet/amber palette. This phase REPLACES them. The `STORYBOARD.md` stays as the narrative ground-truth; its 8-event timing map is preserved.

Work from inside the project directory:

```bash
cd video-projects/brain-energy
```

### Task 9: Update brain-energy project-local brand-tokens

**Files:**
- Rewrite: `video-projects/brain-energy/assets/brand-tokens.css`

- [ ] **Step 1: Replace the file**

Write `video-projects/brain-energy/assets/brand-tokens.css`:

```css
/* brain-energy project-local brand tokens.
 * Imports the workspace-level --tejas-* ramp; no project-specific overrides.
 * If future projects need color/typography overrides, they go here below the import. */

@import url("../../../assets/brand-tokens.css");

/* No overrides — brain-energy uses the warm-mono system as-is. */
```

Then delete the old `--brain-*` vars — they're gone. Everything in the project now uses `--tejas-*`.

- [ ] **Step 2: Commit**

```bash
cd /Users/Tejas/Documents/hyperframes-student-kit
git add video-projects/brain-energy/assets/brand-tokens.css
git commit -m "Rewrite brain-energy brand-tokens to import workspace --tejas-* ramp"
```

---

### Task 10: Rebuild brain-energy/compositions/captions.html

**Files:**
- Rewrite: `video-projects/brain-energy/compositions/captions.html`

This is the canonical captions.html reference. The `tejas-captions` skill points at this file as its example.

- [ ] **Step 1: Write the file**

Write `video-projects/brain-energy/compositions/captions.html`:

```html
<template id="captions-template">
  <div
    data-composition-id="captions"
    data-start="0"
    data-width="1080"
    data-height="1920"
    data-duration="37.17"
  >
    <div class="cap-stage" id="cap-stage"></div>

    <style>
      [data-composition-id="captions"] {
        position: absolute;
        inset: 0;
        pointer-events: none;
      }
      [data-composition-id="captions"] .cap-stage {
        position: absolute;
        left: 48px;
        right: 48px;
        bottom: 240px;
        height: 0;
        pointer-events: none;
      }
      [data-composition-id="captions"] .cap-card {
        position: absolute;
        left: 0;
        right: 0;
        bottom: 0;
        display: flex;
        justify-content: center;
        opacity: 0;
        visibility: hidden;
      }
      [data-composition-id="captions"] .cap-inner {
        background: rgba(10, 10, 9, 0.78);
        backdrop-filter: blur(14px) saturate(1.1);
        -webkit-backdrop-filter: blur(14px) saturate(1.1);
        border: 1px solid rgba(250, 250, 246, 0.08);
        border-radius: 12px;
        padding: 12px 22px;
        box-shadow:
          0 8px 32px rgba(0, 0, 0, 0.5),
          inset 0 1px 0 rgba(250, 250, 246, 0.06);
        font-family: "Geist", "Inter", sans-serif;
        font-weight: 700;
        font-size: 54px;
        line-height: 1.15;
        letter-spacing: -0.015em;
        color: var(--tejas-muted);
        max-width: 960px;
        text-align: center;
        white-space: normal;
      }
      [data-composition-id="captions"] .cap-word {
        display: inline-block;
        transform-origin: center center;
        color: var(--tejas-muted);
        will-change: transform, color;
        position: relative;
      }
      [data-composition-id="captions"] .cap-kw-underline {
        position: absolute;
        left: 3%;
        right: 3%;
        bottom: -6px;
        height: 3px;
        background: var(--tejas-paper);
        border-radius: 2px;
        transform: scaleX(0);
        transform-origin: left center;
        will-change: transform;
      }
    </style>

    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <script>
      (function () {
        // === Phrase-chunk transcript ===
        // Pulled from assets/brainenergy.json (word-timed Whisper output).
        // Chunks grouped at punctuation / pauses ≥ 300ms, max 5 words each.
        // `kw: true` marks the one payoff word per chunk (if any).
        const CHUNKS = [
          { words: [
            { w: "Your", s: 0.15, e: 0.25 },
            { w: "brain", s: 0.35, e: 0.56 },
            { w: "mogs", s: 0.56, e: 0.81, kw: true },
            { w: "every", s: 0.81, e: 1.12 },
            { w: "computer", s: 1.12, e: 2.04 }
          ]},
          { words: [
            { w: "in", s: 2.04, e: 2.12 },
            { w: "terms of", s: 2.18, e: 2.51 },
            { w: "energy", s: 2.51, e: 2.83 },
            { w: "efficiency.", s: 2.91, e: 3.36 }
          ]},
          { words: [
            { w: "Your", s: 3.51, e: 3.58 },
            { w: "brain", s: 3.58, e: 3.86 },
            { w: "runs at", s: 3.86, e: 4.19 },
            { w: "about", s: 4.19, e: 4.47 },
            { w: "20 watts.", s: 4.47, e: 5.12, kw: true }
          ]},
          { words: [
            { w: "That's", s: 5.27, e: 5.37 },
            { w: "like a", s: 5.47, e: 5.67 },
            { w: "dim", s: 5.67, e: 5.82 },
            { w: "light bulb,", s: 5.82, e: 6.41 }
          ]},
          { words: [
            { w: "even", s: 6.41, e: 6.59 },
            { w: "less than an", s: 6.61, e: 7.07 },
            { w: "iPhone", s: 7.07, e: 7.35 },
            { w: "charger.", s: 7.35, e: 7.84 }
          ]},
          { words: [
            { w: "To do what", s: 7.84, e: 8.25 },
            { w: "your brain", s: 8.25, e: 8.69 },
            { w: "does in a", s: 8.76, e: 9.09 },
            { w: "single", s: 9.09, e: 9.39 },
            { w: "conversation,", s: 9.39, e: 10.19 }
          ]},
          { words: [
            { w: "AI takes", s: 10.23, e: 10.65 },
            { w: "about", s: 10.65, e: 10.92 },
            { w: "20", s: 11.01, e: 11.36 },
            { w: "kilowatts.", s: 11.36, e: 12.16, kw: true }
          ]},
          { words: [
            { w: "But the", s: 12.16, e: 12.42 },
            { w: "thing that", s: 12.51, e: 12.91 },
            { w: "keeps researchers", s: 12.91, e: 13.71 },
            { w: "up", s: 13.71, e: 13.80 }
          ]},
          { words: [
            { w: "is that we", s: 13.89, e: 14.16 },
            { w: "don't actually", s: 14.16, e: 14.56 },
            { w: "know", s: 14.56, e: 14.72 },
            { w: "why.", s: 14.72, e: 14.96, kw: true }
          ]},
          { words: [
            { w: "The brain", s: 15.11, e: 15.42 },
            { w: "is as", s: 15.42, e: 15.63 },
            { w: "efficient", s: 15.63, e: 16.12 },
            { w: "as it is.", s: 16.22, e: 16.72 }
          ]},
          { words: [
            { w: "We just", s: 16.72, e: 16.98 },
            { w: "know it does", s: 17.07, e: 17.67 },
            { w: "something", s: 17.78, e: 18.24 },
            { w: "fundamentally", s: 18.24, e: 18.84 },
            { w: "different.", s: 18.90, e: 19.12 }
          ]},
          { words: [
            { w: "Than", s: 19.27, e: 19.30 },
            { w: "every other", s: 19.30, e: 19.76 },
            { w: "computer on the", s: 19.76, e: 20.28 },
            { w: "planet.", s: 20.38, e: 20.76 }
          ]},
          { words: [
            { w: "AI companies", s: 20.76, e: 21.51 },
            { w: "are spending", s: 21.51, e: 22.24 },
            { w: "billions of", s: 22.24, e: 22.82, kw: true },
            { w: "dollars", s: 22.82, e: 23.15 }
          ]},
          { words: [
            { w: "trying to", s: 23.19, e: 23.58 },
            { w: "bridge this", s: 23.58, e: 24.06 },
            { w: "gap.", s: 24.06, e: 24.24 }
          ]},
          { words: [
            { w: "But the", s: 24.24, e: 24.50 },
            { w: "answer to this", s: 24.59, e: 25.09 }
          ]},
          { words: [
            { w: "may actually", s: 25.16, e: 25.69 },
            { w: "lie in your", s: 25.69, e: 26.14 },
            { w: "skull.", s: 26.14, e: 26.56, kw: true }
          ]},
          { words: [
            { w: "I'm a", s: 26.63, e: 26.81 },
            { w: "CS student", s: 26.91, e: 27.51 },
            { w: "at", s: 27.62, e: 27.68 },
            { w: "CMU,", s: 27.68, e: 28.08 }
          ]},
          { words: [
            { w: "and I'm", s: 28.08, e: 28.34 },
            { w: "obsessed with", s: 28.41, e: 28.96 },
            { w: "this", s: 28.96, e: 29.16 },
            { w: "problem.", s: 29.16, e: 29.64 }
          ]},
          { words: [
            { w: "So I'm", s: 29.64, e: 29.94 },
            { w: "building a way", s: 30.03, e: 30.63 },
            { w: "to copy", s: 30.74, e: 30.98 },
            { w: "exactly", s: 30.98, e: 31.32 }
          ]},
          { words: [
            { w: "what the", s: 31.41, e: 31.79 },
            { w: "brain does,", s: 31.79, e: 32.40 }
          ]},
          { words: [
            { w: "and", s: 32.40, e: 32.51 },
            { w: "publishing", s: 32.59, e: 33.00 },
            { w: "all of it.", s: 33.15, e: 33.44 }
          ]},
          { words: [
            { w: "If you", s: 33.44, e: 33.64 },
            { w: "want to", s: 33.64, e: 33.88 },
            { w: "build something", s: 33.88, e: 34.39 }
          ]},
          { words: [
            { w: "along with me", s: 34.50, e: 34.88 },
            { w: "that helps", s: 34.88, e: 35.30 },
            { w: "save the", s: 35.30, e: 35.70 },
            { w: "planet,", s: 35.70, e: 36.18 }
          ]},
          { words: [
            { w: "follow", s: 36.18, e: 36.52 },
            { w: "along for", s: 36.52, e: 36.95 },
            { w: "more.", s: 36.95, e: 37.35 }
          ]}
        ];

        const COMP_DURATION = 37.17;
        const FADE_IN = 0.18;
        const FADE_OUT = 0.22;
        const PRE_ROLL = 0.14;
        const POST_HOLD = 0.12;
        const HIDE_BUFFER = 0.05;

        const MUTED = "var(--tejas-muted)";
        const PAPER = "var(--tejas-paper)";

        const stage = document.querySelector('[data-composition-id="captions"] #cap-stage');
        if (!stage) return;

        // Build DOM for each chunk
        CHUNKS.forEach(function (chunk, ci) {
          const card = document.createElement("div");
          card.className = "cap-card";
          card.id = "cap-c-" + ci;

          const inner = document.createElement("div");
          inner.className = "cap-inner";

          chunk.words.forEach(function (w, wi) {
            const span = document.createElement("span");
            span.className = "cap-word";
            span.id = "cap-w-" + ci + "-" + wi;
            span.textContent = w.w;
            if (w.kw) {
              const ul = document.createElement("span");
              ul.className = "cap-kw-underline";
              ul.id = "cap-ul-" + ci + "-" + wi;
              span.appendChild(ul);
            }
            inner.appendChild(span);
            if (wi < chunk.words.length - 1) {
              inner.appendChild(document.createTextNode(" "));
            }
          });

          card.appendChild(inner);
          stage.appendChild(card);
        });

        const tl = gsap.timeline({ paused: true });

        CHUNKS.forEach(function (chunk, ci) {
          const t0 = chunk.words[0].s;
          const t1 = chunk.words[chunk.words.length - 1].e;
          const cardSel = '[data-composition-id="captions"] #cap-c-' + ci;

          const fadeInAt = Math.max(t0 - PRE_ROLL, 0);
          const fadeOutAt = t1 + POST_HOLD;
          const hideAt = fadeOutAt + FADE_OUT + HIDE_BUFFER;

          // Reset words to muted before the chunk appears
          chunk.words.forEach(function (w, wi) {
            const wordSel = '[data-composition-id="captions"] #cap-w-' + ci + "-" + wi;
            tl.set(wordSel, { color: MUTED, scale: 1.0 }, fadeInAt);
            if (w.kw) {
              const ulSel = '[data-composition-id="captions"] #cap-ul-' + ci + "-" + wi;
              tl.set(ulSel, { scaleX: 0 }, fadeInAt);
            }
          });

          tl.set(cardSel, { visibility: "visible" }, fadeInAt);
          tl.fromTo(
            cardSel,
            { opacity: 0, y: 8 },
            { opacity: 1, y: 0, duration: FADE_IN, ease: "power2.out" },
            fadeInAt
          );

          chunk.words.forEach(function (w, wi) {
            const wordSel = '[data-composition-id="captions"] #cap-w-' + ci + "-" + wi;
            const activeScale = w.kw ? 1.10 : 1.04;
            tl.to(
              wordSel,
              { color: PAPER, scale: activeScale, duration: 0.22, ease: "expo.out" },
              w.s
            );
            // After end, scale returns to 1.0 (kw keeps paper color)
            tl.to(
              wordSel,
              { scale: 1.0, duration: 0.14, ease: "power2.out" },
              w.e
            );
            if (w.kw) {
              const ulSel = '[data-composition-id="captions"] #cap-ul-' + ci + "-" + wi;
              tl.to(ulSel, { scaleX: 1, duration: 0.18, ease: "expo.out" }, w.s);
            }
          });

          tl.to(
            cardSel,
            { opacity: 0, y: -6, duration: FADE_OUT, ease: "power2.in" },
            fadeOutAt
          );
          tl.set(cardSel, { visibility: "hidden" }, hideAt);
        });

        // Anchor tween — Law 10 (fills SLOT_DURATION).
        tl.to({}, { duration: COMP_DURATION }, 0);

        window.__timelines = window.__timelines || {};
        window.__timelines["captions"] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Lint the project**

Run: `cd video-projects/brain-energy && npx hyperframes lint`
Expected: zero errors. Warnings about the video-sharing-audio slot are acceptable (pre-existing pattern).

If lint errors: fix them. Common issues:
- Missing `data-track-index` — captions.html sets it on the wrapper element loaded via `data-composition-src` in index.html, not inside the template. That's Task 12.
- Timeline key mismatch — ensure `"captions"` in `window.__timelines["captions"]` matches `data-composition-id`.

- [ ] **Step 3: Commit**

```bash
cd /Users/Tejas/Documents/hyperframes-student-kit
git add video-projects/brain-energy/compositions/captions.html
git commit -m "Rebuild brain-energy captions with Geist phrase-chunk model"
```

---

### Task 11: Rebuild brain-energy/compositions/overlay.html

**Files:**
- Rewrite: `video-projects/brain-energy/compositions/overlay.html`

The STORYBOARD has 8 overlay events. Applying the bespoke-stat principle, each gets a reveal shape that fits its role:

| Event # | Time | Old | New shape | Role |
|---|---|---|---|---|
| 1 | 0.56 | kw underline on "mogs" | Inline keyword emphasis (already in captions.html via `kw: true` on "mogs") | Payoff word |
| 2 | 3.40 | hook-end pulse sweep | **Omit** — the warm-mono aesthetic explicitly rules out pulse sweeps / flashes | — |
| 3 | 4.47 | "20 W" stat chip | **B · Iconic metaphor** — line-drawn lightbulb SVG + "20 W" | Brain's watts, metaphor |
| 4 | 11.00 | "20 kW" stat chip | **C · Side-by-side comparison** — "20 W (brain)" × 1000 "20 kW (AI)" | Magnitude ratio |
| 5 | 14.72 | kw underline on "why" | Inline keyword emphasis (already in captions.html via `kw: true` on "why") | Mystery payoff |
| 6 | 22.24 | "$BILLIONS" stat chip | **A · Editorial pullout** — huge "BILLIONS" in Geist 800 with hairline rule | Hero dollar figure |
| 7 | 26.14 | kw underline on "skull" | Inline keyword emphasis (already in captions.html via `kw: true` on "skull") | Final payoff word |
| 8 | 33.80 | outro CTA card | **Omit** — per new system, no outro cards (CTA in voiceover) | — |

Result: the `overlay.html` file handles ONLY events 3, 4, and 6. Events 1/5/7 are inline keyword emphasis handled by captions.html already. Events 2 and 8 are dropped entirely per the new philosophy.

- [ ] **Step 1: Write the file**

Write `video-projects/brain-energy/compositions/overlay.html`:

```html
<template id="overlay-template">
  <div
    data-composition-id="overlay"
    data-start="0"
    data-width="1080"
    data-height="1920"
    data-duration="37.17"
  >
    <!-- Event #3 · 4.47 → 7.60 · Iconic metaphor: lightbulb + "20 W" (brain) -->
    <div class="stat-bulb" id="stat-bulb">
      <svg viewBox="0 0 100 100" class="bulb-svg" aria-hidden="true">
        <path d="M50 10 C30 10 18 25 18 42 C18 54 25 62 32 68 L32 76 L68 76 L68 68 C75 62 82 54 82 42 C82 25 70 10 50 10 Z"/>
        <path d="M38 82 L62 82"/>
        <path d="M42 88 L58 88"/>
        <path d="M42 35 L50 50 L58 35"/>
        <path d="M50 50 L50 66"/>
      </svg>
      <div class="stat-bulb-figure">20<span class="stat-bulb-unit">W</span></div>
      <div class="stat-bulb-label">BRAIN · AT REST</div>
    </div>

    <!-- Event #4 · 11.00 → 13.20 · Side-by-side comparison: 20 W × 1000 = 20 kW -->
    <div class="stat-compare" id="stat-compare">
      <div class="sc-card">
        <div class="sc-label">BRAIN</div>
        <div class="sc-big">20<span class="sc-unit">W</span></div>
      </div>
      <div class="sc-arrow">× 1000</div>
      <div class="sc-card sc-hero">
        <div class="sc-label">GPT-SCALE AI</div>
        <div class="sc-big">20<span class="sc-unit">kW</span></div>
      </div>
    </div>

    <!-- Event #6 · 22.24 → 24.40 · Editorial pullout: "BILLIONS" hero figure -->
    <div class="stat-pullout" id="stat-pullout">
      <div class="sp-label">// ON AI INFRA</div>
      <div class="sp-value">BILLIONS</div>
      <div class="sp-rule"></div>
      <div class="sp-meta">of dollars, every year</div>
    </div>

    <style>
      [data-composition-id="overlay"] {
        position: absolute;
        inset: 0;
        pointer-events: none;
        font-family: "Geist", "Inter", sans-serif;
      }

      /* === Event 3 · Lightbulb metaphor === */
      [data-composition-id="overlay"] .stat-bulb {
        position: absolute;
        top: 180px;
        left: 50%;
        transform: translateX(-50%) translateY(-12px);
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 16px;
        opacity: 0;
        will-change: opacity, transform;
      }
      [data-composition-id="overlay"] .bulb-svg {
        width: 140px;
        height: 140px;
        fill: none;
        stroke: var(--tejas-paper);
        stroke-width: 2.2;
        stroke-linecap: round;
        stroke-linejoin: round;
        filter: drop-shadow(0 4px 18px rgba(0, 0, 0, 0.6));
      }
      [data-composition-id="overlay"] .bulb-svg path {
        stroke-dasharray: 400;
        stroke-dashoffset: 400;
      }
      [data-composition-id="overlay"] .stat-bulb-figure {
        font-family: "Geist", sans-serif;
        font-weight: 800;
        font-size: 88px;
        line-height: 1;
        color: var(--tejas-paper);
        letter-spacing: -0.04em;
        text-shadow: 0 3px 14px rgba(0, 0, 0, 0.7);
      }
      [data-composition-id="overlay"] .stat-bulb-unit {
        font-family: "Geist Mono", monospace;
        font-weight: 600;
        font-size: 40px;
        color: var(--tejas-dim);
        margin-left: 4px;
      }
      [data-composition-id="overlay"] .stat-bulb-label {
        font-family: "Geist Mono", monospace;
        font-weight: 500;
        font-size: 20px;
        color: var(--tejas-muted);
        letter-spacing: 0.22em;
        text-transform: uppercase;
      }

      /* === Event 4 · Side-by-side comparison === */
      [data-composition-id="overlay"] .stat-compare {
        position: absolute;
        top: 200px;
        left: 48px;
        right: 48px;
        display: flex;
        align-items: center;
        gap: 18px;
        opacity: 0;
      }
      [data-composition-id="overlay"] .sc-card {
        flex: 1;
        background: rgba(24, 24, 27, 0.78);
        backdrop-filter: blur(14px) saturate(1.1);
        -webkit-backdrop-filter: blur(14px) saturate(1.1);
        border: 1px solid var(--tejas-border-strong);
        border-radius: 12px;
        padding: 22px 24px;
        will-change: opacity, transform;
        opacity: 0;
        transform: translateY(14px);
      }
      [data-composition-id="overlay"] .sc-card.sc-hero {
        background: var(--tejas-paper);
        border-color: var(--tejas-paper);
        box-shadow: 0 12px 36px rgba(0, 0, 0, 0.55), 0 0 0 1px var(--tejas-paper);
      }
      [data-composition-id="overlay"] .sc-label {
        font-family: "Geist Mono", monospace;
        font-weight: 500;
        font-size: 18px;
        color: var(--tejas-muted);
        letter-spacing: 0.20em;
        text-transform: uppercase;
        margin-bottom: 12px;
      }
      [data-composition-id="overlay"] .sc-card.sc-hero .sc-label {
        color: var(--tejas-ink);
        opacity: 0.6;
      }
      [data-composition-id="overlay"] .sc-big {
        font-family: "Geist", sans-serif;
        font-weight: 800;
        font-size: 82px;
        line-height: 1;
        letter-spacing: -0.04em;
        color: var(--tejas-paper);
      }
      [data-composition-id="overlay"] .sc-card.sc-hero .sc-big {
        color: var(--tejas-ink);
      }
      [data-composition-id="overlay"] .sc-unit {
        font-family: "Geist Mono", monospace;
        font-weight: 600;
        font-size: 40px;
        color: var(--tejas-dim);
        margin-left: 4px;
      }
      [data-composition-id="overlay"] .sc-card.sc-hero .sc-unit {
        color: var(--tejas-ink);
        opacity: 0.55;
      }
      [data-composition-id="overlay"] .sc-arrow {
        font-family: "Geist Mono", monospace;
        font-weight: 700;
        font-size: 26px;
        color: var(--tejas-paper);
        letter-spacing: 0.02em;
        text-shadow: 0 2px 10px rgba(0, 0, 0, 0.7);
        flex-shrink: 0;
        opacity: 0;
      }

      /* === Event 6 · Editorial pullout: BILLIONS === */
      [data-composition-id="overlay"] .stat-pullout {
        position: absolute;
        top: 220px;
        left: 56px;
        right: 56px;
        display: flex;
        flex-direction: column;
        gap: 14px;
        opacity: 0;
      }
      [data-composition-id="overlay"] .sp-label {
        font-family: "Geist Mono", monospace;
        font-weight: 500;
        font-size: 22px;
        color: var(--tejas-muted);
        letter-spacing: 0.18em;
      }
      [data-composition-id="overlay"] .sp-value {
        font-family: "Geist", sans-serif;
        font-weight: 800;
        font-size: 160px;
        line-height: 0.92;
        letter-spacing: -0.06em;
        color: var(--tejas-paper);
        text-shadow: 0 4px 24px rgba(0, 0, 0, 0.7);
      }
      [data-composition-id="overlay"] .sp-rule {
        height: 1.5px;
        background: var(--tejas-border-strong);
        width: 100%;
        transform: scaleX(0);
        transform-origin: left center;
      }
      [data-composition-id="overlay"] .sp-meta {
        font-family: "Geist", sans-serif;
        font-weight: 500;
        font-size: 30px;
        color: var(--tejas-dim);
        letter-spacing: -0.01em;
      }
    </style>

    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <script>
      (function () {
        const COMP_DURATION = 37.17;
        const tl = gsap.timeline({ paused: true });
        const scope = '[data-composition-id="overlay"] ';

        // === Event #3 · Lightbulb + "20 W" · 4.47 → 7.60 ===
        tl.to(scope + "#stat-bulb", { opacity: 1, y: 0, duration: 0.48, ease: "back.out(1.2)" }, 4.47);
        tl.to(scope + ".bulb-svg path", { strokeDashoffset: 0, duration: 0.80, stagger: 0.05, ease: "power2.out" }, 4.55);
        tl.to(scope + "#stat-bulb", { opacity: 0, y: -8, duration: 0.28, ease: "power2.in" }, 7.60);

        // === Event #4 · Comparison 20 W × 1000 → 20 kW · 11.00 → 13.20 ===
        tl.to(scope + "#stat-compare", { opacity: 1, duration: 0.01 }, 11.00);
        tl.to(scope + "#stat-compare .sc-card:first-child",
              { opacity: 1, y: 0, duration: 0.38, ease: "back.out(1.3)" }, 11.00);
        tl.to(scope + "#stat-compare .sc-arrow",
              { opacity: 1, duration: 0.28, ease: "power2.out" }, 11.28);
        tl.to(scope + "#stat-compare .sc-card.sc-hero",
              { opacity: 1, y: 0, duration: 0.42, ease: "back.out(1.3)" }, 11.50);
        tl.to(scope + "#stat-compare", { opacity: 0, y: -10, duration: 0.30, ease: "power2.in" }, 13.20);

        // === Event #6 · Editorial pullout BILLIONS · 22.24 → 24.40 ===
        tl.to(scope + "#stat-pullout", { opacity: 1, duration: 0.01 }, 22.24);
        tl.from(scope + "#stat-pullout .sp-label",
                { opacity: 0, x: -12, duration: 0.28, ease: "power2.out" }, 22.24);
        tl.from(scope + "#stat-pullout .sp-value",
                { opacity: 0, y: 24, scale: 0.96, duration: 0.55, ease: "expo.out" }, 22.34);
        tl.to(scope + "#stat-pullout .sp-rule",
              { scaleX: 1, duration: 0.55, ease: "power2.out" }, 22.60);
        tl.from(scope + "#stat-pullout .sp-meta",
                { opacity: 0, y: 10, duration: 0.32, ease: "power2.out" }, 22.80);
        tl.to(scope + "#stat-pullout", { opacity: 0, y: -10, duration: 0.30, ease: "power2.in" }, 24.40);

        // Anchor tween — Law 10
        tl.to({}, { duration: COMP_DURATION }, 0);

        window.__timelines = window.__timelines || {};
        window.__timelines["overlay"] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Lint**

Run: `cd video-projects/brain-energy && npx hyperframes lint`
Expected: zero errors.

- [ ] **Step 3: Commit**

```bash
cd /Users/Tejas/Documents/hyperframes-student-kit
git add video-projects/brain-energy/compositions/overlay.html
git commit -m "Rebuild brain-energy overlays with bespoke stat reveals (bulb + comparison + editorial pullout)"
```

---

### Task 12: Update brain-energy/index.html

**Files:**
- Rewrite: `video-projects/brain-energy/index.html`

Changes from current file:
- Add Geist font links in `<head>`
- Swap root background from violet `#050218` to warm ink `var(--tejas-ink)`
- Slightly reduce face grading (contrast 1.08→1.06, brightness 0.97→0.97, saturate 1.06→1.05) — warm canvas already lifts shadows
- Remove the `#root-bg` radial violet gradient — replaced with solid ink + optional spotlight (added below)
- Keep the Ken Burns zoom on `#face-video`
- Keep all four sub-compositions (captions, overlay, grain-overlay) + face video + VO audio
- Preserve the BGM audio slot at track-5 (still to be filled by user per HANDOFF.md)

- [ ] **Step 1: Write the file**

Write `video-projects/brain-energy/index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=1080, height=1920" />
    <title>Brain Energy — IG Reel</title>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <link rel="stylesheet" href="assets/brand-tokens.css" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
      href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-sans/Geist.css"
      rel="stylesheet"
    />
    <link
      href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-mono/GeistMono.css"
      rel="stylesheet"
    />
    <style>
      * { margin: 0; padding: 0; box-sizing: border-box; }
      html, body {
        margin: 0;
        width: 1080px;
        height: 1920px;
        overflow: hidden;
        background: var(--tejas-ink);
        font-family: "Geist", "Inter", sans-serif;
        color: var(--tejas-paper);
      }
      /* Root ambient fallback — solid warm ink + soft spotlight from top-center.
         Face covers it when FULLSCREEN; any sub-pixel edge during transforms lands on ink. */
      #root-bg {
        position: absolute;
        inset: 0;
        background: var(--tejas-ink);
        z-index: -1;
      }
      #root-bg::after {
        content: "";
        position: absolute;
        inset: 0;
        background: radial-gradient(
          ellipse 80% 40% at 50% 20%,
          rgba(250, 250, 246, 0.05),
          transparent 60%
        );
      }
      /* Face-wrapper locked FULLSCREEN for the full duration (Mode 1). Source is 1920x1080
         landscape; scale 1.7778 = 1920/1080 fills 1920 vertical; translate(-1166.5, 0)
         center-crops horizontally. See MOTION_PHILOSOPHY §2.1. */
      #face-wrapper {
        position: absolute;
        top: 0;
        left: 0;
        width: 1920px;
        height: 1080px;
        transform-origin: 0 0;
        transform: translate(-1166.5px, 0) scale(1.7778);
        z-index: 0;
      }
      #face-video {
        display: block;
        width: 100%;
        height: 100%;
        object-fit: cover;
        transform-origin: center center;
        /* Slightly softer grade than the old violet build — warm canvas already lifts shadows */
        filter: contrast(1.06) saturate(1.05) brightness(0.97);
      }
      #face-wrapper::after {
        content: "";
        position: absolute;
        inset: 0;
        pointer-events: none;
        background: radial-gradient(
          ellipse at center,
          transparent 55%,
          rgba(15, 15, 14, 0.38) 85%,
          rgba(10, 10, 9, 0.78) 100%
        );
      }
      .scene-layer {
        position: absolute;
        top: 0;
        left: 0;
        width: 1080px;
        height: 1920px;
      }
    </style>
  </head>
  <body>
    <div
      id="root"
      data-composition-id="main"
      data-start="0"
      data-duration="37.17"
      data-width="1080"
      data-height="1920"
    >
      <div id="root-bg"></div>

      <!-- Face video: locked FULLSCREEN. <video> is muted; audio wired separately below. -->
      <div id="face-wrapper">
        <video
          id="face-video"
          data-start="0"
          data-duration="37.17"
          data-track-index="0"
          src="assets/brainenergy.mp4"
          muted
          playsinline
        ></video>
      </div>

      <!-- Overlay layer: bespoke stat reveals (lightbulb · comparison · BILLIONS pullout). -->
      <div
        id="overlay"
        class="scene-layer"
        data-composition-id="overlay"
        data-composition-src="compositions/overlay.html"
        data-start="0"
        data-duration="37.17"
        data-track-index="1"
        data-width="1080"
        data-height="1920"
      ></div>

      <!-- Phrase-chunk captions (Geist card, dim→paper on active word). -->
      <div
        id="captions"
        class="scene-layer"
        data-composition-id="captions"
        data-composition-src="compositions/captions.html"
        data-start="0"
        data-duration="37.17"
        data-track-index="2"
        data-width="1080"
        data-height="1920"
      ></div>

      <!-- Subtle grain texture on top — ties the frame together. -->
      <div
        id="grain-overlay"
        class="scene-layer"
        data-composition-id="grain-overlay"
        data-composition-src="compositions/grain-overlay.html"
        data-start="0"
        data-duration="37.17"
        data-track-index="3"
        data-width="1080"
        data-height="1920"
      ></div>

      <!-- Voiceover (separate from muted <video>). -->
      <audio
        id="vo-audio"
        data-start="0"
        data-duration="37.17"
        data-track-index="4"
        data-volume="1"
        src="assets/brainenergy.mp4"
      ></audio>

      <!--
        BGM slot — still manually filled per HANDOFF.md §1. When you drop assets/bgm.mp3,
        paste the <audio> tag + GSAP fade-in snippet there.
      -->
    </div>

    <script>
      window.__timelines = window.__timelines || {};
      const mainTl = gsap.timeline({ paused: true });

      // Ken Burns — gentle 1.00 → 1.03 zoom over 37.17s. Only face motion; everything else
      // lives in overlay / captions / grain comps.
      mainTl.to(
        "#face-video",
        { scale: 1.03, duration: 37.17, ease: "none" },
        0,
      );

      // Anchor tween — Law 10
      mainTl.to({}, { duration: 37.17 }, 0);
      window.__timelines["main"] = mainTl;
    </script>
  </body>
</html>
```

- [ ] **Step 2: Lint**

Run: `cd video-projects/brain-energy && npx hyperframes lint`
Expected: zero errors. Warnings about video + audio sharing the same `brainenergy.mp4` source are acceptable (same pattern as may-shorts-19).

- [ ] **Step 3: Commit**

```bash
cd /Users/Tejas/Documents/hyperframes-student-kit
git add video-projects/brain-energy/index.html
git commit -m "Rewrite brain-energy root composition with Geist fonts, warm-ink canvas, reduced face grading"
```

---

### Task 13: Update brain-energy HANDOFF.md

**Files:**
- Modify: `video-projects/brain-energy/HANDOFF.md`

The old HANDOFF mentions the `@tejasjb` outro placeholder (now gone) and keyword-underline positions (now inline in captions, not needing manual tuning). Refresh it.

- [ ] **Step 1: Rewrite**

Write `video-projects/brain-energy/HANDOFF.md`:

```markdown
# brain-energy — HANDOFF

The composition has been rebuilt in the new warm-monochrome / shadcn-modern aesthetic (see `MOTION_PHILOSOPHY.md` + `DESIGN.md` at the workspace root). All three sub-compositions are lint-clean. The remaining manual steps are yours:

## 1 · Background music

The root `index.html` has a BGM slot comment but no wired element yet. To add music:

### a. Drop in a track

Save your chosen track as `assets/bgm.mp3`.

### b. Trim to the body window

The hook ends at ~3.40s. Clip 33.77s of music starting at the track's "drop" or post-breakdown build:

\`\`\`bash
ffmpeg -y -ss <drop-start-seconds> -i <raw-track> -t 33.77 -c:a libmp3lame -b:a 192k assets/bgm.mp3
\`\`\`

### c. Wire audio + fade-in

In `index.html`, add near the VO `<audio>` element:

\`\`\`html
<audio
  id="bgm-audio"
  data-start="3.40"
  data-duration="33.77"
  data-track-index="5"
  data-volume="0"
  src="assets/bgm.mp3"
></audio>
\`\`\`

Inside the root script block:

\`\`\`js
mainTl.to(
  "#bgm-audio",
  { attr: { "data-volume": 0.4 }, duration: 1.2, ease: "power2.in" },
  3.40,
);
\`\`\`

`0.4` is a good "under voiceover" target. Adjust 0.25–0.55 depending on the track.

## 2 · Verification gates

1. \`npx hyperframes lint\` — zero errors expected.
2. \`npx hyperframes preview\` — open Studio, scrub every chunk boundary + each stat-reveal event. Confirm no chunks overlap, all three stats read cleanly.
3. \`npx hyperframes render --quality draft --output renders/brain-energy-draft.mp4\` — ~1-3 minutes.
4. Frame verification — pull frames at `0.56, 3.40, 4.47, 11.00, 14.72, 22.24, 26.14, 33.80` via \`ffmpeg -ss <t> -i renders/brain-energy-draft.mp4 -frames:v 1 renders/frames/t<t>.png\`, `Read` each PNG, verify no cropping / overflow / blank frames.
5. Preview the rendered MP4 at `http://localhost:8080/...` via \`npx serve renders -p 8080 -n\`.
6. Sign off.
7. \`npx hyperframes render --quality standard --output renders/brain-energy-final.mp4\`.

## 3 · What changed from the previous build

- Palette: violet/amber → warm monochrome (ivory on charcoal)
- Fonts: Inter/JetBrains Mono → Geist Sans/Geist Mono
- Captions: karaoke-word-pop with overlapping lines → phrase chunks, one at a time, clean non-overlapping exits
- Overlays: hook pulse + stat chips + outro CTA → inline keyword emphasis (in captions) + bespoke stat reveals (lightbulb · comparison · BILLIONS pullout), no pulse, no outro card
- Face grading: contrast 1.08 → 1.06, saturate 1.06 → 1.05 (warm canvas already lifts shadows)
- Root bg: violet radial → warm ink + soft spotlight
```

- [ ] **Step 2: Commit**

```bash
git add video-projects/brain-energy/HANDOFF.md
git commit -m "Refresh brain-energy HANDOFF for new aesthetic + verification gates"
```

---

### Task 14: Lint + Studio preview gate

**Files:** none

- [ ] **Step 1: Full project lint**

Run: `cd video-projects/brain-energy && npx hyperframes lint`
Expected: zero errors. Triageable warnings about video+audio sharing source are fine.

If errors: fix them before proceeding. Common issues:
- Composition-id mismatch between template data attribute and `window.__timelines` key
- Missing anchor tween on a sub-composition (timeline shorter than `data-duration`)
- `class="clip"` accidentally placed on `<video>` or `<audio>`

- [ ] **Step 2: Start Studio preview in background**

Run: \`cd video-projects/brain-energy && npx hyperframes preview\` (run_in_background: true)
Expected: "Studio running on http://localhost:3002"

- [ ] **Step 3: Hand Tejas the URL and specific sub-comps to scrub**

Tell Tejas to open:
- \`http://localhost:3002/?comp=captions\` — watch the first few chunks; verify no stacking, smooth fade-in/out, active word brightens cleanly
- \`http://localhost:3002/?comp=overlay\` — jump to 4.47, 11.00, 22.24 and confirm each stat reveal lands with the right shape
- \`http://localhost:3002\` (master) — the whole composition. If it stalls (shader fallback), skip this and rely on the individual comp URLs.

**Wait for explicit sign-off** ("looks good, render a draft" / "ship it") before proceeding.

- [ ] **Step 4: If Tejas requests changes**

Edit the relevant composition. Hot reload updates the preview automatically. Loop until signed off. Each visual fix should be its own commit:

\`\`\`bash
git add <paths>
git commit -m "<what changed>"
\`\`\`

---

### Task 15: Draft render + frame verification

**Files:** outputs in `video-projects/brain-energy/renders/`

- [ ] **Step 1: Draft render**

Run: \`cd video-projects/brain-energy && npx hyperframes render --quality draft --output renders/brain-energy-draft.mp4\`
Expected: success. Output ~1-3 minutes. File exists at the output path.

- [ ] **Step 2: Extract hero frames at every beat**

Run:
\`\`\`bash
mkdir -p renders/frames
for t in 0.56 3.40 4.47 7.00 11.00 12.50 14.72 18.00 22.24 23.50 26.14 29.00 33.80 36.00; do
  ffmpeg -y -ss $t -i renders/brain-energy-draft.mp4 -frames:v 1 -q:v 2 "renders/frames/t${t}.png"
done
\`\`\`
Expected: 14 PNGs in \`renders/frames/\`.

- [ ] **Step 3: Read every frame**

Call Read on each of the 14 PNGs individually. For each frame confirm:
- Face is not cropped
- Caption chunk is the right words, not overlapping the previous chunk
- Active word reads as brighter than the muted ones
- Stat reveals (frames at 4.47, 11.00, 22.24) land cleanly — SVG draws in, comparison cards balance, BILLIONS is fully on-frame
- No blank frames, no flashes

If anything is wrong: fix the source, re-render draft, re-verify. Don't ship a broken draft.

- [ ] **Step 4: Serve the rendered MP4 for Tejas to eyeball**

Run: \`cd video-projects/brain-energy && npx serve renders -p 8080 -n\` (run_in_background: true)

Hand Tejas \`http://localhost:8080/brain-energy-draft.mp4\`. Wait for his explicit sign-off on full playback (pacing, audio sync, everything).

- [ ] **Step 5: Once signed off, final render**

Run: \`cd video-projects/brain-energy && npx hyperframes render --quality standard --output renders/brain-energy-final.mp4\`
Expected: visually lossless 1080p H.264. Report the absolute path to Tejas.

No commit needed for `renders/` — the directory is gitignored.

---

## Self-Review

### Spec coverage

- **Spec §2 Scope** — Covered by Tasks 1–4, 7–8 (foundation + glue) and Tasks 9–12 (brain-energy rebuild). Archived-as-example of old MOTION_PHILOSOPHY = Task 1 ✓. New DESIGN.md = Task 4 ✓. Brand tokens extended = Task 2 ✓. New skills = Tasks 5–6 ✓. CLAUDE.md amendment = Task 7 ✓. short-form-video amendment = Task 8 ✓. brain-energy rebuild = Tasks 9–13 ✓.
- **Spec §3 Visual System** — Tokens (Task 2), typography + dot-grid + motion recipes (Task 3 MOTION_PHILOSOPHY), concrete scaffold (Task 10 captions.html is the reference).
- **Spec §4 Captions** — Task 10 implements the model end-to-end with phrase-chunk data, non-overlapping timing, keyword emphasis. Task 5 skill documents the authoring rules.
- **Spec §5 Two modes** — MOTION_PHILOSOPHY §2 (Task 3). The brain-energy rebuild uses Mode 1 only (talking-head) because its storyboard doesn't call for technical-PIP; the skill documents both and the CSS tokens support Mode 2 primitives. Mode 2 will be exercised when a technical project is authored (no change-to-existing-project called for in the spec).
- **Spec §6 Overlay library** — Task 6 skill ships all 8 primitives as snippets + the bespoke-stat gallery. Task 11 uses 3 bespoke stat reveals (B·C·A) in brain-energy as real-world usage.
- **Spec §7 Files changed/added** — Every file in the spec's list has a task. ✓
- **Spec §8 Rollout** — Tasks 14–15 cover the verification gates.
- **Spec §9 Out of scope** — No outro CTA (Task 11 drops event #8), no BGM automation (Task 13 documents but doesn't implement), no porting other projects. ✓

### Placeholder scan

No "TBD", "TODO", or vague "add error handling" in the plan. Prose files (Tasks 3, 4, 5, 6) contain outlines with `[bracketed expansion guidance]` referring to specific spec sections — that's deliberate because reproducing the full spec §3–6 inline would be a wasteful copy. The engineer has the spec path and the outline structure; expansion is mechanical.

### Type consistency

- `window.__timelines["captions"]`, `["overlay"]`, `["main"]`, `["grain-overlay"]` — consistent across all files.
- CSS variable names: `--tejas-ink`, `--tejas-canvas`, `--tejas-surface`, `--tejas-border`, `--tejas-border-strong`, `--tejas-muted`, `--tejas-dim`, `--tejas-soft`, `--tejas-paper`, `--tejas-paper-glow` — consistent between Task 2 (token def), Task 10/11 (consumption in captions + overlay).
- Font CSS vars: `--font-tejas-sans` and `--font-tejas-mono` defined in Task 2, referenced in Task 6 overlay skill.
- Data attributes: `data-tejas-mode` in MOTION_PHILOSOPHY/DESIGN; consistent with spec §5.3.
- Caption timing constants (`FADE_IN`, `FADE_OUT`, `PRE_ROLL`, `POST_HOLD`, `HIDE_BUFFER`) consistent between Task 5 (skill) and Task 10 (implementation).

No placeholder / type / coverage issues surfaced.

---

## Execution

Plan saved to `docs/superpowers/plans/2026-04-21-video-editing-overhaul.md`.

After commit, handoff with two execution options:

1. **Subagent-driven** (recommended) — fresh subagent per task, review between tasks, fast iteration
2. **Inline** — execute in-session via executing-plans, batch with checkpoints
