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
6. **Geist everything.** Geist Sans for prose, captions, and titles. Geist Mono for stats, code, labels. No other families.
7. **Thin borders + backdrop-blur — shadcn card feel.** Zinc-800 borders (`#27272a`), 10–12px corners, `backdrop-filter: blur(14px)`, subtle inset highlights.
8. **Stats are bespoke per beat.** No templated corner badge. Each figure gets a reveal designed for its role (magnitude / comparison / metaphor / milestone). See §6.2 of the design spec and the `tejas-overlays` skill gallery.
9. **CTA in the voiceover, not on an end-card.** No outro cards. The video ends on the face or the last technical beat.
10. **Every timeline fills its slot.** End every sub-composition's GSAP timeline with `tl.to({}, { duration: SLOT_DURATION }, 0)`. Hyperframes hides the composition the instant `timeline.duration() < data-duration` — this anchor prevents black-frame flashes.

---

## 1 · Visual Vocabulary

### 1.1 Palette

All color must come from the `--tejas-*` token ramp defined in `assets/brand-tokens.css`. Never use hex literals directly in composition CSS — reference the token so brand-wide changes propagate. The only hue present in the entire system is the slight warmth in `--tejas-paper` (`#fafaf6`). Everything else is neutral zinc.

| Token | Hex | Role | Where used |
|---|---|---|---|
| `--tejas-canvas` | `#0a0a09` | Deepest black — full-bleed surfaces | Root background, dot-grid base, PIP canvas fill |
| `--tejas-ink` | `#0f0f0e` | Charcoal — primary background | Scene backgrounds, card backs, fallback |
| `--tejas-surface` | `#18181b` | Card fill, secondary surfaces | Caption card bg (with alpha), code/arch frames, browser chrome |
| `--tejas-border` | `#27272a` | Card/divider borders (zinc-800) | Caption card border, node borders, code block frame, image cards |
| `--tejas-border-strong` | `#3f3f46` | Emphasis borders (zinc-700) | Active arch nodes, focused primitives |
| `--tejas-muted` | `#71717a` | Secondary text, unspoken words | Caption words at rest, code comments, line numbers, label chips |
| `--tejas-dim` | `#a1a1aa` | Subdued copy (zinc-400) | String literals in code, helper text, meta labels |
| `--tejas-soft` | `#d4d4d8` | Near-white helper (zinc-300) | Hover states, secondary headline text |
| `--tejas-paper` | `#fafaf6` | Warm off-white — primary text | Spoken caption words, hero titles, output node fills, active stats |
| `--tejas-paper-glow` | `rgba(250,250,246,0.08)` | Soft glow | Dot pattern dots, spotlight radial, card inset highlights |

**Discipline:** no hue anywhere. Every "accent" moment uses brightness, weight, or scale to carry meaning. The only allowed gradient is a soft radial `paper-glow → transparent` for spotlighting.

### 1.2 Typography

Two families, always from jsDelivr. Nothing else is permitted.

| Family | Weights loaded | Role |
|---|---|---|
| **Geist Sans** | 400, 500, 600, 700, 800, 900 | Captions, body, titles, pull-quotes, hero numbers |
| **Geist Mono** | 500, 700 | Code blocks, line numbers, stat badges, terminal chips, letterspaced labels, URLs |

**Geist loading recipe — paste into every composition's `<head>`:**

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-sans/Geist.css" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-mono/GeistMono.css" rel="stylesheet">
```

**Conventions:**

- Headline scale uses `clamp()` — no fixed pixel values at root. Display weight = 800+.
- `letter-spacing: -0.02em` on anything over 24px. Geist's default tracking is slightly loose at display sizes; this tightens it to shadcn-native feel.
- `font-variant-numeric: tabular-nums` on every stat, counter, or progress label. Prevents jitter as digits change.
- Pair the families by context: prose and speech in Sans, anything numeric/technical in Mono.

### 1.3 The dot-grid canvas

Every non-face scene (i.e., Mode 2 PIP canvas) uses the shadcn-style dot-grid. The parent element must have `position: relative` set explicitly so the `::before` and `::after` pseudo-elements position correctly.

```css
.tejas-canvas {
  position: relative;                /* required — ::before/::after anchor here */
  background: var(--tejas-canvas);
  background-image: radial-gradient(
    circle,
    var(--tejas-paper-glow) 0.8px,
    transparent 0.8px
  );
  background-size: 22px 22px;
  background-position: 0 0;
}

.tejas-canvas::before {
  /* Soft radial spotlight from top-center — subtle ambient illumination */
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(
    ellipse 80% 40% at 50% 20%,
    rgba(250, 250, 246, 0.05),
    transparent 60%
  );
  pointer-events: none;
}

.tejas-canvas::after {
  /* Edge fade so the dot grid doesn't feel tiled/infinite */
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(
    ellipse at center,
    transparent 30%,
    var(--tejas-canvas) 90%
  );
  mix-blend-mode: multiply;
  pointer-events: none;
}
```

The grain-overlay component (`npx hyperframes add grain-overlay`) runs on top of every scene at `opacity: 0.015` (1.5%) for film texture. Wire it as a sub-composition or directly in the composition's overlay layer.

### 1.4 Motion vocabulary

| Move | Ease | Duration | Notes |
|---|---|---|---|
| Caption chunk enter | `power2.out` | 0.18s | Wrap fades in `y: 8 → 0, opacity: 0 → 1` |
| Caption chunk exit | `power2.in` | 0.22s | Wrap `y: 0 → -6, opacity: 1 → 0` before next chunk enters |
| Per-word arrival (within chunk) | `expo.out` | 0.22s | Color `muted → paper` + `scale: 1 → 1.04 → 1` |
| Card/overlay enter | `back.out(1.3)` | 0.32s | `y: 14 → 0, opacity: 0 → 1` |
| Card/overlay exit | `power2.in` | 0.22s | `y: 0 → -8, opacity: 1 → 0` |
| Face mode swap (face ↔ PIP) | `back.out(1.2)` | 0.42s | Simultaneous scale + translate; same spring on both elements |
| Hero/pull-quote reveal | `expo.out` | 0.55s | `opacity + scale: 0.95 → 1`, optional 0.2s mask-sweep |
| Ken Burns on face | `none` (linear) | full clip | `scale: 1.00 → 1.03` over the clip's full duration |

**No hard cuts. No shader blocks. No whip-streaks. No chromatic splits.** The motion system is spring-led and restrained — it should feel like a well-designed web app moving, not a motion-graphics reel.

---

## 2 · The Two Modes

Every scene in a Tejas video belongs to one of two modes. The mode determines whether the face is the primary visual hero or a supporting presence in a corner. Never mix them in the same scene — commit to one per beat.

### 2.1 Mode 1 — Talking-head (FULLSCREEN face)

The face fills the frame. This is the default for explanatory, narrative, or conversational beats.

**Choreography:**
- Face video fills the full 1080×1920 frame (no margins, no crop). The `<video>` element is wrapped in a `<div class="face-wrapper">` positioned absolutely to cover the frame; the wrapper is what GSAP animates (never the `<video>` itself — see Render Contract rule 9).
- Ken Burns: the wrapper scales from `1.00` to `1.03` via `gsap.to('.face-wrapper', { scale: 1.03, duration: CLIP_DURATION, ease: 'none' })` starting at `data-start`. Subtle — barely perceptible but prevents the static-frame feel.
- Face grading filter applied inline on the `<video>`: `filter: contrast(1.06) saturate(1.05) brightness(0.97)`. Note the slightly reduced contrast (1.06 vs the old 1.08) — the warm canvas lifts shadows naturally so heavy contrast feels overcooked.
- Captions sit at `bottom: 240px` in their Geist card.
- Overlays (stat reveals, pull-quotes, screenshot cards) are additive: they layer on top of the face. The face never moves aside to accommodate them.

### 2.2 Mode 2 — Technical PIP

The face shrinks into a corner rounded-rect while a technical primitive (code block, architecture diagram, progress bars, browser chrome) fills the main canvas. Use for beats where Tejas is narrating something he built.

**Face PIP sizing and position:**
```css
.face-pip {
  position: absolute;
  bottom: 16%;
  right: 6%;
  width: 22%;
  border: 1.5px solid var(--tejas-paper);
  border-radius: 10px;
  overflow: hidden;
}
```

The `<video>` sits inside `.face-pip` without a `class="clip"` (render contract: never put `class="clip"` on `<video>`). The wrapper div `.face-pip` carries `class="clip"` plus `data-start`, `data-duration`, `data-track-index`.

**Canvas area:**
```css
.tejas-pip-canvas {
  position: absolute;
  top: 14%;
  left: 10%;
  right: 10%;
  height: 60%;
}
```

Apply `.tejas-canvas` (dot-grid) styles to `.tejas-pip-canvas`. The technical primitive (code block, arch diagram, etc.) lives inside this div.

**Caption behavior:** captions continue in their card at `bottom: 240px`, now fully over the canvas rather than over the face. No change to caption timing or styling.

### 2.3 The mode swap

When the video transitions between Mode 1 and Mode 2 (or back), both the face wrapper and the PIP canvas animate simultaneously using an elastic scale swap. Never cut between modes — always use the spring.

**Author API:** set `data-tejas-mode` on the scene wrapper div. The root timeline reads these and drives the face-mode tweens; authors do not hand-animate the face wrapper for mode swaps.

```html
<div data-tejas-mode="talking-head" class="clip" data-start="0" data-duration="5.0" data-track-index="0">
  <!-- face wrapper here, captions wired separately -->
</div>

<div data-tejas-mode="technical-pip" class="clip" data-start="5.0" data-duration="8.5" data-track-index="0">
  <div class="tejas-pip-canvas tejas-canvas">
    <!-- architecture / code / progress bars here -->
  </div>
</div>
```

The root GSAP timeline reads `[data-tejas-mode]` elements and drives the face-wrapper + pip-canvas tweens accordingly (see §3.5 for the wiring snippet).

---

## 3 · Concrete Recipes (copy-paste patterns)

### 3.1 Composition shell

The live reference implementation is `video-projects/brain-energy/index.html`. The skeleton below is the minimum correct starting point for a new Tejas personal-content project.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tejas — [project name]</title>

  <!-- Geist fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-sans/Geist.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-mono/GeistMono.css" rel="stylesheet">

  <!-- GSAP -->
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>

  <!-- Warm-mono token ramp -->
  <link rel="stylesheet" href="assets/brand-tokens.css">

  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--tejas-canvas);
      font-family: var(--font-tejas-sans);
      overflow: hidden;
    }

    #main {
      position: relative;
      width: 1080px;
      height: 1920px;
      background: var(--tejas-ink);
      overflow: hidden;
    }
  </style>
</head>
<body>
  <!-- Root composition: data-width/height match meta.json dimensions -->
  <div
    id="main"
    data-composition-id="main"
    data-start="0"
    data-width="1080"
    data-height="1920"
  >

    <!-- Face video (muted; audio in sibling <audio>) -->
    <!-- NOTE: no class="clip" on <video> — render contract rule 2 -->
    <div class="face-wrapper clip" data-start="0" data-duration="30" data-track-index="0">
      <video src="assets/clip.mp4" muted playsinline></video>
    </div>

    <!-- Audio track -->
    <audio src="assets/clip.mp4" data-start="0" data-duration="30" data-track-index="1"></audio>

    <!-- Captions sub-composition -->
    <template data-composition-src="compositions/captions.html"></template>

    <!-- Overlay sub-composition -->
    <template data-composition-src="compositions/overlay.html"></template>

    <!-- Grain overlay (always last, always lowest opacity) -->
    <template data-composition-src="compositions/grain-overlay.html"></template>

  </div>

  <script>
    (function () {
      const DURATION = 30; // total seconds — match data-duration of root composition

      const tl = gsap.timeline({ paused: true });

      // Ken Burns on face wrapper (Mode 1 default)
      tl.to('.face-wrapper', { scale: 1.03, duration: DURATION, ease: 'none' }, 0);

      // Anchor tween — keeps timeline.duration() >= DURATION
      tl.to({}, { duration: DURATION }, 0);

      window.__timelines = window.__timelines || {};
      window.__timelines['main'] = tl;
    })();
  </script>
</body>
</html>
```

**Key constraints baked in:**
- `data-composition-id` matches the timeline key in `window.__timelines`.
- `<video>` has no `class="clip"`. Its wrapper div has `class="clip"` instead.
- GSAP timeline registered paused before any external code can call `.play()`.
- Anchor `tl.to({}, { duration: DURATION }, 0)` prevents black-frame flash.
- No `Math.random()` anywhere.

### 3.2 Caption card — Geist phrase chunks

#### CSS (put in the captions sub-composition's `<style>`)

```css
.cap-card {
  position: absolute;
  left: 48px;
  right: 48px;
  bottom: 240px;
  background: rgba(10, 10, 9, 0.78);
  backdrop-filter: blur(14px) saturate(1.1);
  border: 1px solid rgba(250, 250, 246, 0.08);
  border-radius: 12px;
  padding: 12px 22px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5),
              inset 0 1px 0 rgba(255, 255, 255, 0.06);
  overflow: hidden;
}

.cap-inner {
  display: flex;
  flex-wrap: wrap;
  gap: 0 0.22em;
  align-items: baseline;
}

.cap-word {
  display: inline-block;
  font: 700 54px/1.15 "Geist", sans-serif;
  letter-spacing: -0.015em;
  color: var(--tejas-muted);
  transform-origin: center bottom;
  will-change: color, transform;
}

/* Keyword emphasis — underline draw-in sibling */
.cap-kw-underline {
  display: block;
  position: absolute;
  bottom: -3px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--tejas-paper);
  transform: scaleX(0);
  transform-origin: left center;
}
```

#### Timing recipe

For each chunk where `t0` = first-word start timestamp and `t1` = last-word end timestamp:

- **Wrap fade-in** at `t0 - 0.14`: `power2.out`, 0.18s, `y: 8 → 0, opacity: 0 → 1`.
- **Per-word active tween** fires at each word's `start`: `expo.out`, 0.22s, `color: muted → paper, scale: 1 → 1.04`. On word's `end`: `power2.out`, 0.14s, `scale: 1.04 → 1`; color stays paper until chunk exits.
- **Keyword underline** (if `kw: true`): at word's `start`, `expo.out`, 0.18s, `scaleX: 0 → 1`.
- **Wrap fade-out** at `t1 + 0.12`: `power2.in`, 0.22s, `y: 0 → -6, opacity: 1 → 0`.
- **Visibility reset** at `t1 + 0.34`: set `opacity: 0`, reset word colors to `muted`, reset scale.
- **Next chunk's fade-in** waits until `t1 + 0.34` (the visibility-reset timestamp). Non-overlap is non-negotiable: `next.fadeInAt >= prev.hideAt`.

#### Timing in GSAP (example for two chunks)

```javascript
// Chunk 1: words ["So", "this", "brain"] at t0=1.2, t1=2.1
// Chunk 2: words ["uses", "20", "watts"] at t0=2.5, t1=3.3

const HIDE_1 = 2.1 + 0.34; // = 2.44 — chunk 1 fully gone by here
const ENTER_2 = Math.max(2.5 - 0.14, HIDE_1); // must be >= 2.44

tl
  // Chunk 1 wrap enter
  .fromTo('#chunk-1', { y: 8, opacity: 0 }, { y: 0, opacity: 1, duration: 0.18, ease: 'power2.out' }, 1.2 - 0.14)

  // Chunk 1 word arrivals
  .to('#chunk-1 [data-word="0"]', { color: 'var(--tejas-paper)', scale: 1.04, duration: 0.22, ease: 'expo.out' }, 1.2)
  .to('#chunk-1 [data-word="1"]', { color: 'var(--tejas-paper)', scale: 1.04, duration: 0.22, ease: 'expo.out' }, 1.55)
  .to('#chunk-1 [data-word="2"]', { color: 'var(--tejas-paper)', scale: 1.04, duration: 0.22, ease: 'expo.out' }, 1.85)

  // Chunk 1 wrap exit
  .to('#chunk-1', { y: -6, opacity: 0, duration: 0.22, ease: 'power2.in' }, 2.1 + 0.12)
  .set('#chunk-1', { opacity: 0 }, 2.44)

  // Chunk 2 wrap enter (delayed to respect non-overlap)
  .fromTo('#chunk-2', { y: 8, opacity: 0 }, { y: 0, opacity: 1, duration: 0.18, ease: 'power2.out' }, ENTER_2)
  // ... word arrivals for chunk 2 follow the same pattern
```

### 3.3 Stat reveals — bespoke per beat

**There is no default stat primitive.** Every stat beat deserves a reveal tailored to what the figure means and how it lands in the script. A generic badge in the corner is explicitly anti-pattern (Law 8, §5 of this file).

The `tejas-overlays` skill ships a **gallery of reveal shapes** — reference patterns, not drop-in components. When authoring a scene with a stat, read the shape gallery and pick (or remix, or invent) the one that fits this specific beat.

**The 8 shapes (full reference in `tejas-overlays` skill):**

1. **Editorial pullout** — huge (~120px, Geist 800) number + thin hairline rule + micro letterspaced label. Magazine feel. For hero figures that need to land and sit.
2. **Iconic metaphor** — monochrome SVG line drawing (lightbulb for watts, chip for compute, brain for cognition) + figure stacked below. SVG path draws in. For stats with a strong physical metaphor.
3. **Side-by-side comparison** — two stat cards with `×N` or `vs` between them; hero value in paper-on-ink. For magnitude/ratio beats.
4. **Annotated pullout** — thin SVG line draws from the spoken word in the caption to the figure floating elsewhere in the frame. For stats visually tethered to their mention.
5. **Radial gauge / ring** — thin ring fills to the value, figure centered. For percentages, rates, fill-values.
6. **Odometer count-up** — digits in discrete cells count from 0 → target. Control-panel feel. For big integers that benefit from watching the number arrive.
7. **Inline text takeover** — the caption chunk itself temporarily scales the stat word to 3–4× and holds while the line continues below. No separate element at all.
8. **Full-frame stat moment** — captions fade, face softens, the figure fills the frame for 1.2–1.8s before returning. Sibling of the pull-quote pattern.

**Author guidance before picking a shape:** (a) What does the figure MEAN — magnitude, ratio, milestone, detail? Match the shape. (b) Does the stat have a physical metaphor? Use the icon shape. Does it compare to another stat? Use comparison. Is it a percentage? Use the ring. Is it the hero number of the whole video? Full-frame it. (c) If no shape fits, invent one — the token system and easing palette give you the vocabulary; the arrangement is up to the beat.

**Editorial pullout example:**

```html
<div class="stat-pullout clip" data-start="4.2" data-duration="2.8" data-track-index="3">
  <div class="stat-pullout__number">20W</div>
  <hr class="stat-pullout__rule">
  <div class="stat-pullout__label">average resting power</div>
</div>

<style>
.stat-pullout {
  position: absolute;
  top: 22%;
  left: 10%;
  opacity: 0;
}
.stat-pullout__number {
  font: 800 clamp(80px, 11vw, 120px) / 1 "Geist", sans-serif;
  letter-spacing: -0.03em;
  color: var(--tejas-paper);
  font-variant-numeric: tabular-nums;
}
.stat-pullout__rule {
  border: none;
  border-top: 1px solid var(--tejas-border-strong);
  margin: 12px 0 10px;
}
.stat-pullout__label {
  font: 500 20px / 1.3 "Geist Mono", monospace;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--tejas-muted);
}
</style>
```

GSAP entry: `tl.fromTo('.stat-pullout', { y: 14, opacity: 0 }, { y: 0, opacity: 1, duration: 0.32, ease: 'back.out(1.3)' }, 4.2)`

**Side-by-side comparison example:**

```html
<div class="stat-compare clip" data-start="8.5" data-duration="3.0" data-track-index="3">
  <div class="stat-compare__card stat-compare__card--dim">
    <div class="stat-compare__val">20kW</div>
    <div class="stat-compare__desc">GPU cluster</div>
  </div>
  <div class="stat-compare__sep">vs</div>
  <div class="stat-compare__card stat-compare__card--hero">
    <div class="stat-compare__val">20W</div>
    <div class="stat-compare__desc">human brain</div>
  </div>
</div>

<style>
.stat-compare {
  position: absolute;
  top: 20%;
  left: 8%;
  right: 8%;
  display: flex;
  align-items: center;
  gap: 20px;
  opacity: 0;
}
.stat-compare__card {
  flex: 1;
  border: 1px solid var(--tejas-border);
  border-radius: 10px;
  padding: 20px 16px;
  text-align: center;
}
.stat-compare__card--hero {
  background: var(--tejas-paper);
  border-color: var(--tejas-paper);
}
.stat-compare__val {
  font: 800 52px/1 "Geist", sans-serif;
  letter-spacing: -0.03em;
  font-variant-numeric: tabular-nums;
  color: var(--tejas-paper);
}
.stat-compare__card--hero .stat-compare__val {
  color: var(--tejas-ink);
}
.stat-compare__desc {
  font: 500 18px/1.4 "Geist Mono", monospace;
  color: var(--tejas-muted);
  margin-top: 6px;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}
.stat-compare__card--hero .stat-compare__desc {
  color: var(--tejas-border-strong);
}
.stat-compare__sep {
  font: 600 28px/1 "Geist Mono", monospace;
  color: var(--tejas-muted);
  flex-shrink: 0;
}
</style>
```

GSAP entry: `tl.fromTo('.stat-compare', { y: 14, opacity: 0 }, { y: 0, opacity: 1, duration: 0.32, ease: 'back.out(1.3)' }, 8.5)`

### 3.4 Technical-mode primitives

These snippets live inside `.tejas-pip-canvas` in a Mode 2 scene. Use `position: absolute` for placement within the canvas area.

#### Code / terminal block

```html
<div class="code-block">
  <div class="code-line" data-line="0">
    <span class="ln">01</span>
    <span class="kw">def</span>
    <span class="name"> forward</span><span class="dim">(self, x):</span>
  </div>
  <div class="code-line" data-line="1">
    <span class="ln">02</span>
    <span class="dim">    return </span><span class="kw">self</span><span class="dim">.net(x)</span>
  </div>
</div>

<style>
.code-block {
  background: rgba(15, 15, 14, 0.78);
  border: 1px solid var(--tejas-border);
  border-radius: 10px;
  padding: 16px;
  font: 500 28px / 1.6 "Geist Mono", monospace;
}
.ln {
  color: var(--tejas-muted);
  margin-right: 14px;
  user-select: none;
}
.kw  { color: var(--tejas-paper);  font-weight: 700; }
.name{ color: var(--tejas-soft); }
.dim { color: var(--tejas-muted); }
.str { color: var(--tejas-dim); font-style: italic; }
.code-line { opacity: 0; }
</style>
```

GSAP entry: `tl.to('.code-line', { opacity: 1, y: 0, duration: 0.2, ease: 'power2.out', stagger: 0.08 }, SCENE_START)`

#### Architecture diagram (nodes + connectors)

```html
<svg class="arch-connectors" style="position:absolute;inset:0;width:100%;height:100%;overflow:visible;">
  <path class="arch-edge" d="M 120 80 L 120 200" />
  <path class="arch-edge" d="M 120 200 L 280 200" />
</svg>

<div class="arch-node" style="top:40px;left:60px;">Input</div>
<div class="arch-node" style="top:170px;left:60px;">Layer 1</div>
<div class="arch-node arch-node--active" style="top:170px;left:220px;">Output</div>

<style>
.arch-node {
  position: absolute;
  border: 1px solid var(--tejas-border-strong);
  background: rgba(250, 250, 246, 0.04);
  border-radius: 8px;
  padding: 10px 14px;
  font: 500 22px "Geist Mono", monospace;
  color: var(--tejas-paper);
  opacity: 0;
}
.arch-node--active {
  background: var(--tejas-paper);
  color: var(--tejas-ink);
  border-color: var(--tejas-paper);
}
.arch-edge {
  stroke: var(--tejas-muted);
  stroke-width: 1.5;
  fill: none;
  stroke-dasharray: 200;
  stroke-dashoffset: 200;
}
</style>
```

GSAP entry:
```javascript
// Draw edges first, then stagger nodes in
tl.to('.arch-edge', { strokeDashoffset: 0, duration: 0.5, ease: 'power2.out', stagger: 0.12 }, SCENE_START)
  .to('.arch-node',  { opacity: 1, y: 0, duration: 0.28, ease: 'back.out(1.3)', stagger: 0.12 }, SCENE_START + 0.2)
```

#### Progress bar + metric row

```html
<div class="metric-row">
  <span class="metric-label">accuracy</span>
  <div class="metric-bar">
    <div class="metric-fill" style="--target: 94%"></div>
  </div>
  <span class="metric-value">94%</span>
</div>

<style>
.metric-row {
  display: flex;
  gap: 14px;
  align-items: center;
  opacity: 0;
}
.metric-label {
  font: 500 22px "Geist Mono", monospace;
  color: var(--tejas-muted);
  letter-spacing: 0.04em;
  text-transform: uppercase;
  min-width: 120px;
}
.metric-bar {
  flex: 1;
  height: 10px;
  border-radius: 5px;
  background: var(--tejas-border);
  overflow: hidden;
}
.metric-fill {
  height: 100%;
  width: 0%;
  border-radius: 5px;
  background: var(--tejas-soft);
}
.metric-value {
  font: 700 22px "Geist Mono", monospace;
  color: var(--tejas-paper);
  font-variant-numeric: tabular-nums;
  min-width: 52px;
  text-align: right;
}
</style>
```

GSAP entry:
```javascript
tl.to('.metric-row',  { opacity: 1, duration: 0.2, ease: 'power2.out', stagger: 0.14 }, SCENE_START)
  .to('.metric-fill', { width: 'var(--target)', duration: 0.7, ease: 'power2.out', stagger: 0.14 }, SCENE_START + 0.1)
```

#### Browser / app window chrome

```html
<div class="browser-chrome">
  <div class="browser-titlebar">
    <div class="browser-dots">
      <span class="dot"></span>
      <span class="dot"></span>
      <span class="dot"></span>
    </div>
    <div class="browser-url">your-app.dev</div>
  </div>
  <div class="browser-content">
    <img src="assets/screenshot.png" alt="" style="width:100%;display:block;">
  </div>
</div>

<style>
.browser-chrome {
  background: var(--tejas-surface);
  border: 1px solid var(--tejas-border);
  border-radius: 12px 12px 8px 8px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.7);
  overflow: hidden;
  opacity: 0;
}
.browser-titlebar {
  height: 34px;
  border-bottom: 1px solid var(--tejas-border);
  display: flex;
  align-items: center;
  padding: 0 12px;
  gap: 10px;
}
.browser-dots { display: flex; gap: 6px; }
.dot {
  width: 10px; height: 10px;
  border-radius: 50%;
  background: var(--tejas-muted);
  opacity: 0.5;
}
.browser-url {
  font: 500 14px "Geist Mono", monospace;
  color: var(--tejas-muted);
  letter-spacing: 0.01em;
}
</style>
```

GSAP entry: `tl.fromTo('.browser-chrome', { scale: 0.92, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.48, ease: 'back.out(1.2)' }, SCENE_START)`

### 3.5 Mode swap wiring

The root timeline reads all `[data-tejas-mode]` elements and schedules the face-wrapper + pip-canvas tweens at the boundary between scenes. Authors declare the mode on each scene wrapper; this reader translates declarations into GSAP tweens. Place this in `index.html`'s root timeline script.

```javascript
(function () {
  const DURATION = 30; // match your video's total seconds

  const tl = gsap.timeline({ paused: true });

  // Ken Burns baseline (always running)
  tl.to('.face-wrapper', { scale: 1.03, duration: DURATION, ease: 'none' }, 0);

  // Read mode declarations and wire swaps
  const modeScenes = Array.from(document.querySelectorAll('[data-tejas-mode]'));

  modeScenes.forEach((scene, i) => {
    const mode    = scene.dataset.tejasMode;
    const start   = parseFloat(scene.dataset.start || 0);
    const SWAP    = 0.42;
    const ease    = 'back.out(1.2)';

    if (mode === 'talking-head') {
      // Face expands to full; pip canvas exits (if present)
      tl.to('.face-wrapper', {
        bottom: 'auto', right: 'auto', width: '100%',
        borderRadius: 0, border: 'none',
        duration: SWAP, ease
      }, start)
        .to('.tejas-pip-canvas', {
          opacity: 0, scale: 0.9,
          duration: SWAP, ease: 'power2.in'
        }, start);

    } else if (mode === 'technical-pip') {
      // Face shrinks to PIP; pip canvas enters
      tl.to('.face-wrapper', {
        bottom: '16%', right: '6%', width: '22%',
        borderRadius: '10px',
        duration: SWAP, ease
      }, start)
        .fromTo('.tejas-pip-canvas', { opacity: 0, scale: 0.9 }, {
          opacity: 1, scale: 1,
          duration: SWAP, ease
        }, start);
    }
  });

  // Anchor tween
  tl.to({}, { duration: DURATION }, 0);

  window.__timelines = window.__timelines || {};
  window.__timelines['main'] = tl;
})();
```

**Important:** never animate `width`, `height`, `top`, `left` directly on a `<video>` element (Render Contract rule 9). The mode swap tweens `'.face-wrapper'` (the containing `<div>`), never the `<video>` inside it. The `<video>` is sized to `width: 100%; height: 100%; object-fit: cover` inside the wrapper.

---

## 4 · Pre-flight Checklist

Run through this before claiming any composition is done. Lint passing is not sufficient — the checklist is the gate.

- [ ] Palette: only `--tejas-*` tokens used (no hex literals, no hue)
- [ ] Typography: Geist Sans + Geist Mono only; no other families loaded or referenced
- [ ] `letter-spacing: -0.02em` on all text elements >= 24px
- [ ] `font-variant-numeric: tabular-nums` on every stat, counter, or metric label
- [ ] Captions: max 5 words per chunk; one chunk visible at a time; no stacking
- [ ] Non-overlap rule: `next.fadeInAt >= prev.hideAt` (verified in timeline, not just in code)
- [ ] Every timed `<div>` has `class="clip"`, `data-start`, `data-duration`, `data-track-index`
- [ ] No `class="clip"` on any `<video>` or `<audio>` element
- [ ] Every sub-composition timeline ends with `tl.to({}, { duration: SLOT_DURATION }, 0)`
- [ ] Timeline key in `window.__timelines` exactly matches `data-composition-id`
- [ ] Face video is `muted`; audio is a sibling `<audio>` element
- [ ] `<video>` dimensions are never animated directly — wrapper `<div>` is animated instead
- [ ] No `Math.random()` / `Date.now()` / unseeded PRNGs anywhere
- [ ] No shader blocks, no chrome-gradient text, no whip-streaks, no flash-through-white
- [ ] No outro CTA card
- [ ] Grain overlay on every scene at <= 1.5% opacity
- [ ] Stats are bespoke (no templated badge) — each one justified by its role in the beat
- [ ] Dot-grid canvas present on every Mode 2 (PIP) scene
- [ ] Mode swap animated (elastic spring) — never a hard cut between modes
- [ ] `npx hyperframes lint` passes with zero errors from the project folder
- [ ] Studio preview (`npx hyperframes preview`) eyeballed and signed-off before any render
- [ ] Draft render frames extracted and visually verified (face not cropped, captions on-brand, no blank frames)

---

## 5 · Anti-patterns

These are the failure modes that turn a Tejas video into something generic or broken. The "why" is in the Laws above.

- **Corner stat badge for every stat** — use a bespoke shape per beat. Law 8. The `tejas-overlays` skill gallery has 8 shapes; pick one or invent a ninth.
- **Hue anywhere** — violet, cyan, amber, neon accents are ruled out. Brightness/weight/scale are the only accent mechanisms.
- **Two caption chunks visible at once** — stacking or bleed-over. Fixed by the non-overlap rule. If it happens in a draft render, the `next.fadeInAt >= prev.hideAt` constraint was violated.
- **Shader-block transitions** — `whip-pan`, `flash-through-white`, `cinematic-zoom`, `cross-warp-morph`, `swirl-vortex` — all are the wrong aesthetic. Law 4.
- **Outro CTA cards** — Law 9. Tejas delivers CTA in voiceover.
- **Chrome-gradient text** — that is the Infinite aesthetic. Use `color: var(--tejas-paper)` on a dark background.
- **Animating `<video>` dimensions** — freezes frames under Puppeteer/Chromium. Wrap in `<div>`, animate the wrapper. Render Contract rule 9.
- **Missing anchor tween** — a sub-composition whose `tl.duration()` is shorter than `data-duration` will cause a black-frame flash. Always close every timeline with `tl.to({}, { duration: SLOT_DURATION }, 0)`. Law 10.
- **Hardcoded hex in composition CSS** — use `var(--tejas-*)` tokens. Hex literals make brand-wide tweaks require grep-and-replace.
- **Unseeded randomness** — any `Math.random()` or `Date.now()` in a composition makes renders non-deterministic. Different frames on every render pass will corrupt the MP4. Use a seeded PRNG if you need variation.
- **Both face and diagram as visual heroes simultaneously** — the frame cannot serve two masters. If you want to show a diagram while keeping the face prominent, use a fullscreen screenshot or pull-quote on top of the face (Mode 1 overlay), not a PIP split.
