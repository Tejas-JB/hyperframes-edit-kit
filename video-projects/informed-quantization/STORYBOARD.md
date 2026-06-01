# informed-quantization — STORYBOARD

1080×1920 · 30fps · **59.16s** · Mode 1 fullscreen face the entire time. No captions, no BGM in this pass.

## Narration (full)
> I'm 17, and I just got invited to publish my research at the most prestigious neural AI conference in the world on how I reduce the energy cost of llama by 10×.
>
> Your brain doesn't store data perfectly, it stores low-resolution versions, and that's why you can remember a picture of your friend's face, but not the exact pixels themselves.
>
> AI does the exact opposite. A model like llama stores data at a resolution way higher than your brain ever needs.
>
> So I compress the weights of llama way lower, from 16 bits to 4, using a method called int4 quantization. This is biomimicry.
>
> The brain figured out thousands of years ago that you don't need to store data at this resolution, and now I'm just copying it with AI.
>
> I tested this on my GPU, and the energy consumption went from 87 watts to 42. That's a 52% reduction in energy usage per token. And the model quality only degraded by 2.5%.
>
> This is episode 2 in a miniseries, where I use neuroscience to revolutionize the energy cost of AI. If you want to see a high school student reduce the cost of AI by a factor of 10, follow along for more.

## Sentence map (from `transcript.json`, snapped to natural punctuation)
| ID | Window | Lead word t | Tail word | Notes |
|---|---|---|---|---|
| S1 | 0.00 → 9.40 | I'm (0.00) | 10×. (9.40) | Hook — credentials + claim |
| S2 | 9.40 → 17.60 | Your (9.71) | themselves. (17.60) | Brain analogy |
| S3 | 17.60 → 19.56 | AI (17.71) | opposite. (19.56) | Inversion punchline |
| S4 | 19.56 → 24.04 | A (19.84) | needs. (24.04) | Setup |
| S5 | 24.04 → 30.02 | So (24.04) | quantization. (30.02) | Method statement |
| S6 | 30.02 → 31.60 | This (30.02) | biomimicry. (31.60) | Pivot punchline |
| S7 | 31.60 → 37.59 | The (31.91) | AI. (37.59) | Bridge / explainer |
| S8 | 37.60 → 42.80 | I (37.60) | 42. (42.80) | Energy stat |
| S9 | 43.08 → 46.22 | That's (43.08) | token. (46.22) | 52% stat |
| S10 | 46.22 → 49.24 | And (46.22) | 2.5%. (49.24) | Quality stat |
| S11 | 49.24 → 54.64 | This (49.24) | AI. (54.64) | Series identity (no overlay) |
| S12 | 54.64 → 59.16 | If (54.64) | (clipped at file end) | CTA in voice only (no overlay) |

## Timing table — what gets built

| # | Comp file | Window | Track | Pattern |
|---|---|---|---|---|
| 1 | `s1-credential.html` | 2.00 → 6.00 | 1 | NeurIPS wordmark slam (faux-logo treatment, mid-frame) |
| 2 | `s1-stat-10x.html` | 7.70 → 10.50 | 2 | `10×` hero typographic slam (centered, big) |
| 3 | `s2-resolution.html` | 11.00 → 22.80 | 3 | Dual-card resolution comparison (BRAIN 4×4 grid + AI 16×16 grid, 3-phase reveal) |
| 4 | `s3-code.html` | 24.50 → 30.70 | 4 | GPTQ Hessian-informed code snippet, 6 lines, syntax-highlighted, lower-third |
| 5 | `s4-biomimicry.html` | 30.40 → 31.70 | 5 | Brain → OpenAI rosette morph (cross-dissolve + shared rotation) with `BIOMIMICRY` label after morph completes |
| 6 | `s5-power.html` | 38.50 → 43.00 | 6 | `nvidia-smi`-style power-draw card, 87 W → 42 W crossfade on the word "42" |
| 7 | `s6-asymmetric.html` | 43.20 → 49.40 | 7 | Two-row fill-bar card — `ENERGY EFFICIENCY +52%` (52% bar fill) above `QUALITY RETAINED 97.5%` (nearly-full bar with tiny gap) |
| g | `grain-overlay.html` | 0.00 → 59.16 | 8 | 1.5% film grain over everything |

Bare-face windows: 0.00 → 2.00 (cold open), 6.00 → 7.70 (hook breath), 22.80 → 24.50 (lead-in to code), 31.70 → 38.50 (post-biomimicry breath, longest), 49.40 → 59.16 (closer, ~10s).

---

## Segment 1 · NeurIPS credential (2.0 → 6.0s · 4.0s)

### Layout (mid-frame, additive on face)
- Centered around `(540, 760)` — upper third
- Width auto, height ~160px
- No card chrome — pure typographic logo treatment

### Content
- Big italic wordmark: **`NeurIPS`** — Geist Sans 800 italic, ~140px, `--tejas-paper`, `letter-spacing: -0.04em`
- Below: a thin 1px hairline rule, `--tejas-border-strong`, ~260px wide, centered
- Small `2026` beneath — Geist Mono 22px, letter-spaced 0.18em, `--tejas-muted`

### Animation
- 2.00s — hairline rule draws in left→right (`scaleX 0 → 1`, 0.36s `expo.out`, transform-origin left)
- 2.10s — `NeurIPS` wordmark fades + scales in (`opacity 0 → 1`, `scale 0.94 → 1`, 0.40s `back.out(1.3)`)
- 2.40s — `2026` chip fades in (`opacity 0 → 1`, `y 6 → 0`, 0.22s `power2.out`)
- 5.60s — full block exits (`opacity 1 → 0`, `y 0 → -8`, 0.36s `power2.in`)
- 6.00s — fully gone

### Why this shape
You said "just the NeurIPS name like a logo." Italic wordmark + hairline + tiny year is the minimum-viable credential. No claims about paper title or status — the wordmark itself does all the work.

---

## Segment 2 · `10×` hero stat (7.70 → 10.50s · 2.8s)

### Layout
- Centered around `(540, 880)` — center-of-frame
- Two-line block: hero number + subtitle

### Content
- Hero: **`10×`** — Geist Sans 800, ~280px, `--tejas-paper`, `letter-spacing: -0.05em`, `font-variant-numeric: tabular-nums`
- Subtitle: `LLAMA ENERGY ↓` — Geist Mono 22px, letter-spaced 0.18em, `--tejas-muted`, all caps
- A small `↓` arrow integrated into the subtitle

### Animation
- 7.70s — block container fades in (`opacity 0 → 1`, 0.18s `power2.out`)
- 7.80s — `10` digit slams in (`scale 1.4 → 1`, `opacity 0 → 1`, 0.34s `back.out(1.4)`)
- 8.05s — `×` glyph slides in from right (`x 16 → 0`, `opacity 0 → 1`, 0.26s `back.out(1.3)`)
- 8.25s — subtitle fades in (`opacity 0 → 1`, `y 8 → 0`, 0.22s `power2.out`)
- 8.83s — **the word "10×" lands in audio** — at this beat the hero number gets a 4% scale-pulse + paper-glow flash (180ms, `back.out(1.5)`)
- 10.10s — block exits (`opacity 1 → 0`, `y 0 → -10`, 0.40s `power2.in`)
- 10.50s — fully gone

### Why this shape
This is the closer of the hook — needs to land hard. Different shape from the kv-caching `720× more energy` punchline (centered + multi-line + arrow integrated, vs that one's left/right `≪` separator). Same intensity class.

---

## Segment 3 · Dual-card resolution comparison (11.00 → 22.80s · 11.8s)

### Layout (lower-third, side-by-side)
- Both cards anchored at bottom area, top edge ~`y: 1280`, bottom ~`y: 1640`
- Card width 460px each, gap 40px, centered horizontally on frame
- BRAIN card on left, AI card on right
- Cards have shadcn-style chrome: `--tejas-surface` background with rgba alpha 0.78, 1px `--tejas-border` border, 12px corners, `backdrop-filter: blur(14px) saturate(1.1)`

### Content per card
**BRAIN card (left):**
- Header label `BRAIN` — Geist Mono 22px, letter-spaced 0.16em, `--tejas-muted`, top
- Body: 4×4 grid of cells, total ~360×360px, 8px gap. Each cell `--tejas-surface` with subtle paper-glow, varying alphas (deterministic, seeded). One cell highlighted `--tejas-paper` to feel "stored"
- Footer: `LOW RESOLUTION` — Geist Mono 18px, letter-spaced 0.12em, `--tejas-paper`

**AI card (right):**
- Header label `AI` — same typography
- Body: 16×16 grid of cells, same total area but cells ~22×22px. Many varying alphas (deterministic, seeded). High visual density
- Footer: `HIGH RESOLUTION` — same typography

### Animation — 3 phases
**Phase A (11.00 → 13.50, BRAIN enters):**
- 11.00s — BRAIN card frame slides up (`y 14 → 0`, `opacity 0 → 1`, 0.36s `back.out(1.3)`)
- 11.20s — BRAIN cells stagger fade in (4×4 = 16 cells, 0.05s stagger, each 0.16s `power2.out`)
- 12.00s — BRAIN footer label fades in (0.20s `power2.out`)

**Phase B (18.50 → 19.80, AI enters on the inversion):**
- 18.50s — AI card frame slides in from right (`x 24 → 0`, `opacity 0 → 1`, 0.42s `back.out(1.3)`)
- 18.89s — **the word "opposite" lands** — AI cells stagger-fade in (16×16 = 256 cells, 0.005s stagger, each 0.12s `power2.out`)
- 19.40s — AI footer label fades in

**Phase C (21.80 → 22.20, "way higher" emphasis):**
- 21.80s — a subtle 4% scale-pulse on AI card (0.20s, `sine.inOut`) signaling "way higher"
- (no new copy — restraint)

**Exit (22.40 → 22.80):**
- 22.40s — both cards fade out together (`opacity 1 → 0`, `y 0 → -8`, 0.36s `power2.in`)
- 22.80s — fully gone

### Why this shape
The brain analogy is the central concept. Abstract grid data-viz (no face photos, no stock imagery) keeps it warm-mono native. The 3-phase build means it earns its 11.8s of screen time without going stale — BRAIN sits → AI joins → both pulse on emphasis → both exit together. Different from kv-caching's `s2-split` (which had AI/BRAIN scrolling text strips); same intensity class.

---

## Segment 4 · GPTQ code snippet (24.50 → 30.70s · 6.2s)

### Layout (lower-third card)
- Card anchored at `left: 36px`, `right: 36px`, `bottom: 220px`
- Same shadcn chrome as resolution cards: surface bg with rgba 0.94, 1.5px `--tejas-border`, 14px corners, `backdrop-filter: blur(14px) saturate(1.05)`
- Padding: 28px 36px
- Subtle left rail in `--tejas-border-strong` (1.5px, full card height) — file-marker accent

### Content (Geist Mono 26px, line-height 1.55)
```python
# hessian-informed weight quantization (gptq)
H        = 2.0 * X @ X.T / X.shape[1]
H[diag]  += 0.01 * H.diag().mean()
L        = cholesky(inverse(H))
for i in range(d):
    W_q[:, i] = quantize(W[:, i] / L[i, i], bits=4)
```

### Color mapping (`ck-*` token classes, kv-caching pattern)
| Class | Token | Use |
|---|---|---|
| `ck-c` | `--tejas-muted` | comments |
| `ck-id` | `--tejas-soft` | identifiers (`H`, `L`, `W_q`, `X`) |
| `ck-kw` | `--tejas-paper` (700) | keywords (`for`, `in`, `range`) |
| `ck-fn` | `--tejas-paper` | functions (`cholesky`, `inverse`, `quantize`) |
| `ck-op` | `--tejas-dim` | operators (`@`, `=`, `*`, `/`, `+=`, `(`, `)`, `,`, `:`) |
| `ck-num` | `--tejas-soft` | numbers (`2.0`, `0.01`, `4`) |

### Animation
- 24.50s — card frame slides up (`y 14 → 0`, `opacity 0 → 1`, 0.34s `back.out(1.3)`)
- 24.70s — **left rail draws** (`scaleY 0 → 1`, 0.36s `expo.out`, transform-origin top)
- 24.85s — comment line fades in (`opacity 0 → 1`, `y 6 → 0`, 0.18s `power2.out`)
- 25.00s — code lines stagger in 1-by-1 (5 lines, 0.32s stagger, each 0.18s `power2.out` + slight `y 4 → 0`)
- 29.31s — **the word "quantization" lands** — underline draws under `bits=4` on the last line (`scaleX 0 → 1`, 0.30s `expo.out`, transform-origin left, color `--tejas-paper`)
- 30.40s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 30.70s — fully gone (just before BIOMIMICRY slams)

### Why this shape
The GPTQ shape sells "technical and impressive": real Hessian math (`H = X @ X.T`, Cholesky factorization, per-channel `bits=4` cast) — every line carries weight, no filler. Underline on `bits=4` (not on `quantize` function call) because the bit-width IS the story.

---

## Segment 5 · BIOMIMICRY — brain → ChatGPT morph (30.40 → 31.70s · 1.3s)

### Layout
- SVG container centered around `(540, 800)` — upper-mid frame
- Container size 280 × 280px
- Word label centered at `(540, 980)` below the SVG
- No card chrome — pure illustration on top of face

### Content
- **Brain SVG** (paper-stroked, 2.5px stroke, no fill) — stylized brain outline with 6 visible folds, hand-authored. Roughly hemisphere outline + cerebellum + 6 "S" curves for folds. Color `--tejas-paper`. ~240×220px.
- **OpenAI rosette SVG** (paper-stroked, 2.5px stroke, no fill) — the ChatGPT/OpenAI knot, 6-fold radial symmetry with overlapping looped curves. Hand-authored. ~240×240px.
- Label: **`BIOMIMICRY`** — Geist Sans 800, ~52px, `--tejas-paper`, `letter-spacing: -0.04em`. Hairline rule above (1px, 180px wide, `--tejas-border-strong`).

### Animation — cross-dissolve with shared rotation
- 30.40s — brain SVG starts entering: paths draw in via `stroke-dashoffset` reveal (8 paths total, stagger 0.02s, each 0.30s `power2.out`). Simultaneously container fades in (`opacity 0 → 1`, 0.20s).
- 30.55s — brain fully drawn, holds.
- 30.65s — **word "biomimicry" lands** — morph begins:
  - Brain SVG: rotates `0 → 90°` + scales `1 → 0.7` + fades `opacity 1 → 0`, 0.42s `power2.inOut`
  - Rosette SVG (already in DOM, hidden): simultaneously rotates `0 → 90°` + scales `0.7 → 1` + fades `opacity 0 → 1`, 0.42s `power2.inOut`
  - Both share the same center transform-origin so the rotation feels like a single object morphing
- 31.07s — morph complete, rosette held at peak
- 31.10s — `BIOMIMICRY` label hairline + word fade in beneath (hairline `scaleX 0 → 1` 0.22s `expo.out`; word `opacity 0 → 1, y 6 → 0` 0.22s `power2.out`)
- 31.45s — full block exits (`opacity 1 → 0`, `scale 1 → 0.96`, 0.25s `power2.in`)
- 31.70s — fully gone

### Why this shape
Visual storytelling for the philosophical pivot — the brain literally becoming the ChatGPT logo executes the entire concept of "biomimicry: AI copied from brain" without needing a definition card. The shared rotation makes it read as a single morph, not a cross-fade. The word `BIOMIMICRY` arrives after the morph completes — confirms what the viewer just saw. Earns its 1.3s by carrying the most semantic weight in the reel.

### Implementation notes
- Both SVGs hand-authored as inline SVG with `<path>` elements. No external assets, no morph plugin needed.
- The "morph" is engineered as a cross-dissolve with shared rotation (not a true path-morph) — same visual effect, deterministic, no GSAP MorphSVGPlugin dependency.
- Brain path geometry: outline + central fissure + 6 hemispheric folds. Rosette geometry: 6 overlapping `<path d="M ... Q ..." />` curves arranged radially with rotation transforms.
- Both SVGs use `stroke-dasharray` / `stroke-dashoffset` to support draw-in reveal on entrance.

---

## Segment 6 · nvidia-smi power card (38.50 → 43.00s · 4.5s)

### Layout (mid-frame, terminal aesthetic)
- Card anchored center-frame around `(540, 800)`, width 880px, height auto
- Background `rgba(15, 15, 14, 0.92)` (deeper than other cards — feels more "terminal"), 1.5px `--tejas-border` border, 12px corners
- `backdrop-filter: blur(14px) saturate(1.05)`
- Padding: 24px 32px

### Content (Geist Mono throughout)
**Header strip** (top, ~16px tall, separated by hairline rule below):
- Left: `nvidia-smi · GPU 0` — 16px, letter-spaced 0.10em, `--tejas-muted`
- Right: a small "●" status dot in `--tejas-paper` with 6% opacity glow

**Body** — single power-readout row:
- Left label: `Power Draw` — 28px, `--tejas-muted`
- Separator: `:` with comfortable spacing
- Value: starts at `87 W` — 36px, `--tejas-paper`, 700 weight, tabular-nums
- After crossfade: `42 W` in `--tejas-paper` with a faint `87 W` strike-through ghost behind, fading as it exits

### Animation
- 38.50s — card slides in (`y 14 → 0`, `opacity 0 → 1`, 0.40s `back.out(1.3)`)
- 38.70s — header strip fades in (0.18s `power2.out`)
- 38.85s — body row fades in with `87 W` value (0.22s `power2.out`)
- 41.18s — **the word "87" lands** — `87 W` value gets a 3% scale-pulse + glow (180ms `back.out(1.5)`)
- 42.05s — **just before "42" lands** — value crossfade begins:
  - `87 W` value: `opacity 1 → 0.18`, `y 0 → -6`, 0.20s `power2.in` (fades to faint ghost behind)
  - `42 W` value enters: `opacity 0 → 1`, `y 6 → 0`, 0.22s `power2.out`, slight scale `1.06 → 1`
- 42.09s — `42 W` value lands precisely on spoken "42"
- 42.70s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 43.00s — fully gone (just before "52%" lands at 43.29 in next segment)

### Why this shape
nvidia-smi callback is ML-engineering catnip — recognizable to anyone who's trained a model. Different from kv-caching's `s4-results` (which was 3 sequential row reveals); same "stat-on-a-card" intensity class. The mid-word value crossfade synchronized to the audio is the technical flex.

---

## Segment 7 · Fill-bar trade-off card (43.20 → 49.40s · 6.2s)

### Layout (lower-third, two-row stack)
- Card anchored `left: 36px`, `right: 36px`, `bottom: 240px`
- Surface bg rgba 0.86, 1px border, 14px corners, blur 14px
- Padding: 28px 36px
- Two stacked rows; a thin divider between

### Content — both rows reframed as positives (no down arrows)
**Row 1 (the gain):**
- Top label: `ENERGY EFFICIENCY` — Geist Mono 22px, letter-spaced 0.16em, `--tejas-muted`, top-aligned
- Right of label: `+52%` — Geist Sans 800, 64px, `--tejas-paper`, tabular-nums, `letter-spacing: -0.04em`
- Below the label/value row: a horizontal fill bar
  - Track: full card width minus padding, 12px tall, `--tejas-border` background, 6px corners
  - Fill: `--tejas-paper` (paper-bright), grows from 0 → **52% width** during reveal, 6px corners, slight inset shadow

**Row 2 (the retention):**
- Top label: `QUALITY RETAINED` — Geist Mono 22px, letter-spaced 0.16em, `--tejas-muted`
- Right of label: `97.5%` — Geist Sans 700, 44px, `--tejas-soft`, tabular-nums, `letter-spacing: -0.03em`
- Below: a horizontal fill bar
  - Track: same dimensions as Row 1
  - Fill: `--tejas-soft` (slightly dimmer than paper, signals "retained, not gained"), grows from 0 → **97.5% width**, leaving a tiny ~2.5% gap on the right that reads as the cost
  - Optional: at the very right edge of the bar, a subtle 2px paper-glow tick marking where 100% would be — makes the gap legible

The asymmetry now communicates "huge gain on top, near-perfect retention below" — both rows tell good-outcome stories via different bar fills.

### Animation
- 43.20s — card frame slides up (`y 14 → 0`, `opacity 0 → 1`, 0.36s `back.out(1.3)`)
- 43.29s — **word "52%" lands** — Row 1 reveals:
  - `ENERGY EFFICIENCY` label fades in (`opacity 0 → 1`, 0.20s `power2.out`)
  - `+52%` value scales in (`scale 1.15 → 1`, `opacity 0 → 1`, 0.32s `back.out(1.4)`)
  - Fill bar track fades in (0.20s `power2.out`)
  - Fill grows: `width 0 → 52%`, 0.85s `expo.out` — the bar expansion is the visual centerpiece, lasts past the spoken word
- 45.50s — divider line draws between rows (`scaleX 0 → 1`, 0.28s `expo.out`)
- 47.20s — Row 2 setup: `QUALITY RETAINED` label fades in (0.20s `power2.out`)
- 47.40s — Row 2 fill bar track fades in (0.20s `power2.out`)
- 47.50s — Row 2 fill begins growing: `width 0 → 97.5%`, 0.95s `power2.out` — slow steady fill so by the time "2.5%" is spoken it's almost-but-not-quite full
- 48.35s — **word "2.5%" lands** — at this exact frame the fill bar reaches its 97.5% target. The remaining gap on the right edge becomes legible. Simultaneously `97.5%` value scales in (`scale 1.1 → 1`, `opacity 0 → 1`, 0.28s `back.out(1.3)`).
- 48.55s — paper-glow tick marker pulses softly at the right edge, drawing the eye to the small unused 2.5% gap (0.30s, `sine.inOut`)
- 49.10s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 49.40s — fully gone

### Why this shape
Reframes both stats as positive outcomes via fill — neither row reads as a loss. Energy: a bar growing fills 52% of available space (visualizes the gain). Quality: a bar growing fills nearly the entire space (visualizes the retention), with the tiny 2.5% gap on the right communicating the cost without using "loss" language. The viewer reads "we gained 52% efficiency, we kept 97.5% of the quality" — both wins. The asymmetric fill widths (52% vs 97.5%) preserves the magnitude story.

---

## Segment 8 · Grain (0.00 → 59.16s · 59.16s)

### Layout
Full-bleed, `mix-blend-mode: overlay`, container opacity `0.30` (down from kv-caching's `0.55`). The underlying noise rgba values stay the same, so effective on-screen density is roughly **0.8%** — sub-perceptible texture rather than visible grain. If the draft still reads as too "grainy" we can push lower at the preview gate.

### Animation
None. Static `tl.to({}, { duration: 59.16 }, 0)` anchor only.

---

## Bare-face windows (deliberate)
| Window | Duration | Purpose |
|---|---|---|
| 0.00 → 2.00 | 2.0s | Cold open — face introduces self before any UI |
| 6.00 → 7.70 | 1.7s | Hook breath — between credential and 10× slam |
| 22.80 → 24.50 | 1.7s | Lead-in to code — gives the card room to enter clean |
| 31.70 → 38.50 | 6.8s | Post-biomimicry breath — by far the longest, most important — lets the philosophical beat sit before the stat dump |
| 49.40 → 59.16 | 9.8s | Closer — series identity + CTA in voice only, no overlay (Tejas Law 9) |

Total bare-face: ~22s of 59.16s ≈ 37% of the runtime is overlay-free face. Same density profile as kv-caching.

---

## Render contract checklist
- [ ] Every overlay element has `class="clip"`, `data-start`, `data-duration`, `data-track-index`
- [ ] No `class="clip"` on `<video>` or `<audio>`
- [ ] Each sub-composition's GSAP timeline registered on `window.__timelines["<id>"]` (key matches `data-composition-id`)
- [ ] Anchor tween `tl.to({}, { duration: SLOT_DURATION }, 0)` at end of every sub-composition timeline
- [ ] Root timeline registered on `window.__timelines["main"]` with Ken Burns + anchor
- [ ] Sub-compositions wired via `<template data-composition-src="…">` in `index.html`
- [ ] All color values reference `--tejas-*` tokens, no hex literals
- [ ] No `Math.random()` / `Date.now()` anywhere (deterministic)
- [ ] Geist Sans + Geist Mono loaded from jsDelivr (`geist@1.3.1`)
- [ ] `npx hyperframes lint` passes from inside the project folder

## Open items / verify in preview
- The Whisper transcript reports 61.06s but the file is 59.16s — last 3 words ("for more") may be partially clipped in source. If audible truncation is noticeable in the rendered draft, decide whether to (a) accept it (CTA still parses), (b) re-record those 3 words, or (c) trim the visual end to ~58.5s.
- Word-landing timestamps are Whisper-derived (small.en model). Sub-second drift is possible. Verify in Studio preview — the GSAP timing on `s5-power` (87→42 crossfade) and `s6-asymmetric` (52% reveal landing on word) is the most sensitive.
