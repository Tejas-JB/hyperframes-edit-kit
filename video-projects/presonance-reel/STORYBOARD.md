# presonance-reel — STORYBOARD

1080×1920 · 30fps · **37.34s** · Mode 1 (fullscreen face) the entire time. No captions, no BGM, **no grain** (departure from priors — user call).

## Timing table

| Segment | Window | Comp file | Track | Lock word | Internal events |
|---|---|---|---|---|---|
| 1 — `35` hero odometer | 14.85 → 20.05 | `s3-counter.html` | 1 | `35` (16.05) | Card fades in → counter ramps 01→35 → locks on word → caption appears → micro-pulse on "brain" → exit |
| 2 — Metric list | 21.30 → 23.05 | `s4-metrics.html` | 2 | `optimize for` (22.18–22.74) | 4 items fade in 0.20s stagger → hold through "optimize for" → fade out before "predicts" |
| 3 — Proof flash (PDF page 1) | 25.40 → 26.20 | `s4-proof.html` | 3 | post-"perform" (25.51), pre-"exact" (25.94) | Card scales in 0.94→1 + opacity → 0.48s hold → fade out |
| 4 — `↓ comment` chip | 35.80 → 37.25 | `s6-cta.html` | 4 | `comment` (36.02) | Chip slides in from below → micro-bob on spoken word → fade out |

Bare-face windows: **14.85s open** (S1 hook + S2 brain claim + S3 lead) · 1.25s · 2.35s · **9.60s closer** (S4 tail + S5 punchline + S6 CTA setup) · 0.07s tail.

---

## Full narration (word-aligned, source of truth)

> [0.04–4.72] I built a tool that can literally predict exactly what you think, and I'm piloting it with **meta**.
>
> [4.80–10.03] Right now, the most advanced AI in the world can predict how a brain lights up when fed a piece of content.
>
> [10.03–20.00] I take that infrastructure and predict exactly how every individual responds and the tangible actions they'll take, with **35** different models sitting on different parts of the **brain** all talking to each other.
>
> [20.08–29.36] You upload a piece of content and tell it what you're trying to **optimize for**, and it predicts exactly how your video is going to **perform** and the **exact edits** to make, frame by frame, pixel by pixel.
>
> [29.44–33.92] Every ad ever made was a guess, every hook, every thumbnail, but that ends now.
>
> [34.00–37.32] All along if you want to be a part of this journey, **comment** for opportunities.

(Bold = beat anchor words.)

---

## Segment 1 · `35` hero odometer (14.85 → 20.05 · 5.20s)

**Voiceover lock:** "...with **35** different models sitting on different parts of the **brain** all talking to each other."

### Layout (center-frame, additive on face)
- Card anchored center horizontally, vertically centered around `top: 720`
- Card width ~720px, padding 36px 48px
- Card chrome: `var(--tejas-surface)` bg at 0.92 alpha, 1.5px `var(--tejas-border)` border, 14px radius, `backdrop-filter: blur(14px) saturate(1.05)`
- No card chrome on the number itself — number sits inside the card

### Content
- Hero number: **`35`** — Geist Sans 800, ~220px, `--tejas-paper`, `letter-spacing: -0.05em`, `font-variant-numeric: tabular-nums`. Counter element with two-digit width reserved (so 01→09→35 doesn't shift).
- Caption (below, with 24px gap): **`MODELS · DIFFERENT REGIONS`** — Geist Mono 22px, letter-spaced 0.18em, `--tejas-muted`, uppercase
- Thin hairline rule above the caption: 1px `--tejas-border-strong`, ~180px wide, centered

### Animation
- **14.85s** — card frame fades in (`opacity 0 → 1, scale 0.96 → 1`, 0.22s `back.out(1.3)`). Counter element initialized to `01`, holds.
- **15.05s** — counter ramps `01 → 35` over 1.00s. Ease: custom — start fast, decelerate to lock. Implemented as a tweened proxy `count: 1 → 35` with `Math.floor` + `onUpdate` writing to the DOM. Tabular-nums keeps width steady.
- **15.30s** — hairline rule draws in (`scaleX 0 → 1`, 0.30s `expo.out`, transform-origin left)
- **15.40s** — caption fades in (`opacity 0 → 1, y 4 → 0`, 0.22s `power2.out`)
- **16.05s** — counter LOCKS at `35` on the spoken word. Simultaneously: 4% scale-pulse on the number (`scale 1 → 1.04 → 1`, 0.18s `back.out(1.5)`) + brief paper-glow background flash on the card (`background: rgba(250,250,246,0.04) → transparent`, 0.30s `power2.out`)
- **18.44s** — "brain" lands — micro-pulse on the number (`scale 1 → 1.03 → 1`, 0.16s `sine.inOut`), nothing else moves
- **19.80s** — card exits (`opacity 1 → 0, y 0 → -8`, 0.25s `power2.in`)
- **20.05s** — comp ends (anchor tween)

### Why this shape
The corner-counter pattern violated Law 8 (templated badge, your own rejected pattern). Hero-centered odometer with bespoke caption + ramp + lock-pulse honors Law 8 because: (1) hero-sized, not a chip; (2) the ramping motion IS the visual story — "35 models" feels accumulated, not asserted; (3) the lock + flash on the spoken word makes the number land; (4) the caption qualifies the figure with semantic context ("different regions" anchors the brain-modeling claim); (5) appears once and only once, for this beat. Different shape from kv-caching's `s4-results` (sequential row reveal) and IQ's `s1-stat-10x` (scale-slam) — same intensity class.

---

## Segment 2 · Metric list (21.30 → 23.05 · 1.75s)

**Voiceover lock:** "...tell it what you're trying to **optimize for**..."

### Layout (right-side overlay — face stays focus)
- Card position: `right: 60px, top: 760px` — right third of frame, vertically center-ish
- Width: ~440px, padding 28px 32px
- Card chrome: `var(--tejas-surface)` bg at 0.90 alpha, 1px `var(--tejas-border)` border, 12px radius, `backdrop-filter: blur(14px)`
- Top label inside card: **`OPTIMIZE FOR`** — Geist Mono 16px, letter-spaced 0.20em, `--tejas-muted`, uppercase, 18px bottom margin
- 4 stacked items below: Geist Sans 28px, weight 600, `--tejas-paper`, line-height 1.65, vertical stack with 14px gap

### Content (4 stacked items, in this order)
1. `Buyer intent`
2. `Click-through rate`
3. `Watch time`
4. `Brand recall`

### Animation
- **21.30s** — card frame slides in from right (`x: 30 → 0, opacity 0 → 1`, 0.22s `back.out(1.3)`)
- **21.40s** — `OPTIMIZE FOR` top label fades in (0.16s `power2.out`)
- **21.50s** — items stagger fade in 0.20s apart: each `opacity 0 → 1, y 6 → 0`, 0.18s `power2.out`
  - 21.50 — `Buyer intent`
  - 21.70 — `Click-through rate`
  - 21.90 — `Watch time`
  - 22.10 — `Brand recall`
- 22.10 → 22.85 — all 4 visible, no motion. Speaker says "optimize for" (22.18–22.74).
- **22.85s** — card fades out (`opacity 1 → 0, y 0 → -6`, 0.20s `power2.in`)
- **23.05s** — comp ends (before "predicts" at 23.08)

### Why this shape
The metric list adds info the voice doesn't say — "optimize for *what*?" gets a tangible answer in 4 words. Right-side placement keeps the speaker visible to the left. The 4 items cover all three target audiences (agency · creator · brand) in one column without numbers or UI mockup. Side-of-frame card pattern is fresh — neither kv-caching nor IQ used a right-anchored card.

---

## Segment 3 · Proof flash — PDF page 1 (25.40 → 26.20 · 0.80s)

**Voiceover lock:** "...exactly how your video is going to **perform** [PROOF] and the **exact edits** to make..."

### Layout (mid-frame, additive on face)
- Card position: centered horizontally, `top: 460` (upper-mid, leaves face read below)
- Width: 720px, height auto (preserves PDF aspect ~1273×1800 → display ~720×1018)
- Card chrome: 1.5px `var(--tejas-border)` border, 10px radius, `box-shadow: 0 24px 60px rgba(0,0,0,0.5)` — slight elevation
- Content: `<img src="assets/presonance-report.png">` rendered inside the card with `width: 100%, height: auto, display: block, border-radius: 10px`

### Animation
- **25.40s** — card scales + fades in (`opacity 0 → 1, scale 0.94 → 1`, 0.12s `power2.out`)
- 25.52 → 26.00 — hold at full opacity, no motion (0.48s)
- **26.00s** — card fades out (`opacity 1 → 0, scale 1 → 1.02`, 0.20s `power2.in`)
- **26.20s** — comp ends

### Why this shape
The proof flash is near-subliminal — viewer reads "real product, real report, BUYER INTENT, charts, brand header `PRESONANCE`" in 0.8s. Located in the natural breath between "perform" (25.51) and "exact edits to make" (25.94) so it doesn't fight a word. The slight scale-out exit hints at a "snapshot taken" feel without animating anything fancy.

---

## Segment 4 · `↓ comment` chip (35.80 → 37.25 · 1.45s)

**Voiceover lock:** "...**comment** for opportunities."

### Layout (bottom-center overlay — face stays focus)
- Chip position: centered horizontally, `bottom: 280px` (above safe-zone for IG/Reels chrome but visible)
- Auto width based on content, padding 14px 22px
- Chip chrome: `var(--tejas-surface)` bg at 0.92 alpha, 1px `var(--tejas-border)` border, 999px radius (full pill), `backdrop-filter: blur(10px)`

### Content
- Inner row: `↓` arrow + `comment` text
  - Arrow: Unicode `↓` — Geist Sans 22px, `--tejas-paper`, 8px right margin
  - Text: `comment` — Geist Mono 20px, letter-spaced 0.10em, `--tejas-paper`, lowercase

### Animation
- **35.80s** — chip slides in from below (`y 14 → 0, opacity 0 → 1`, 0.18s `back.out(1.3)`)
- 35.98 → 36.02 — chip rests at full opacity
- **36.02s** — "comment" word lands — micro-bob on the arrow (`y 0 → 3 → 0`, 0.20s `sine.inOut`) + 3% scale-pulse on the chip (`scale 1 → 1.03 → 1`, 0.18s `back.out(1.5)`)
- 36.20 → 37.10 — chip holds steady
- **37.10s** — chip fades out (`opacity 1 → 0, y 0 → 4`, 0.15s `power2.in`)
- **37.25s** — comp ends (anchor tween fills to 1.45s total)

### Why this shape
Lightest possible in-frame affordance. No "FOLLOW" button graphic, no end-card, no big CTA stamp — just a directional pointer that gestures toward the action. Honors the spirit of Law 9 (CTA in voiceover, not on an end-card) while addressing your call that a tiny on-frame cue helps the viewer act. The reel still ends on the face, not on the chip.

---

## Layer wiring (root index.html)

```
[bg]      #root-bg                  ink + radial spotlight
[track 0] face-wrapper > <video>    landscape→9:16 crop, Ken Burns 1.00→1.02 over 37.34s
[track 1] s3-counter                14.85 → 20.05
[track 2] s4-metrics                21.30 → 23.05
[track 3] s4-proof                  25.40 → 26.20
[track 4] s6-cta                    35.80 → 37.25
[track 5] <audio src="talent.mp4">  0     → 37.34
```

Root timeline: Ken Burns + anchor tween only. Sub-composition timelines auto-link.

---

## Determinism + render contract checklist

- [ ] No `Math.random()` / `Date.now()` in any composition
- [ ] Every timed `<div>` has `class="clip"` + `data-start` + `data-duration` + `data-track-index`
- [ ] No `class="clip"` on `<video>` — wrapper has it instead
- [ ] `<video>` is `muted`; sibling `<audio>` carries the VO
- [ ] Every sub-comp timeline ends with `tl.to({}, { duration: SLOT_DURATION }, 0)`
- [ ] Timeline keys in `window.__timelines` match `data-composition-id` exactly
- [ ] All color via `var(--tejas-*)` — no hex literals
- [ ] All text Geist Sans / Geist Mono — no other families
- [ ] No shader blocks installed
- [ ] No outro card
- [ ] No grain overlay (user call)
