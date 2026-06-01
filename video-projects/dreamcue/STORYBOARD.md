# dreamcue — STORYBOARD

1080×1920 · 30fps · **50.48s** · Mode 1 fullscreen face the entire time. No captions, no BGM in this pass.

## Narration (full, from `transcript.json`)
> I'm 17, and AMD is backing my research to teach AI to learn while it dreams — and the results are insane.
>
> Your brain doesn't save memories when you study. It saves memories when you sleep. There's a 70 year old brain trick: play a sound when you learn, and play that same sound when you sleep, and it helps you remember that specific thing better.
>
> The way AI learns though is brain dead. When you train a model on new data, it completely starts breaking down the old stuff. This is called catastrophic forgetting.
>
> So I made a dream. I taught llama 600 facts, marked 20% as important, and fed it 2000 new interfering facts. And then I hit a replay pass into old material with a weight that's proportional to how important the old facts were.
>
> The model remembered stuff 221% better, with a 43 point difference between the flagged stuff and baseline.
>
> Follow for a chance to work with me on revolutionary neuromorphic projects like this one.

## Sentence map (snapped to natural punctuation)
| ID | Window | Lead word t | Tail word | Notes |
|---|---|---|---|---|
| S1 | 0.05 → 6.68  | I'm (0.05)        | insane. (6.68)      | Hook — age + AMD + project tease |
| S2 | 6.81 → 17.68 | Your (6.81)       | better. (17.68)     | TMR brain mechanism |
| S3 | 17.73 → 25.84| The (17.73)       | forgetting. (25.84) | AI gap — catastrophic forgetting |
| S4 | 25.88 → 38.48| So (25.88)        | were. (38.48)       | Method — 600/20%/2000 + weighted replay |
| S5 | 38.53 → 46.48| The (38.53)       | baseline. (46.48)   | Result — 221% + 43-pt gap |
| S6 | 46.53 → 50.48| Follow (46.53)    | one. (50.48)        | CTA (voice only, no overlay) |

## Timing table — what gets built

| # | Comp file | Window | Track | Pattern |
|---|---|---|---|---|
| 1 | `s1-credential.html`    | 0.40 → 1.20   | 1 | `17` credential chip — small top-left tag |
| 2 | `s1-amd.html`           | 1.00 → 3.50   | 2 | AMD stroked-square inline-SVG mark + `AMD` label + `MI300X · ROCm` subtitle |
| 3 | `s1-dreamcue.html`      | 4.05 → 6.50   | 3 | `dreamcue` wordmark hero slam on "dreams" — project name reveal |
| 4 | `s2-tmr.html`           | 12.40 → 17.40 | 4 | Sound-wave + sleep-moon + flagged-cell diagram (3-phase build) |
| 5 | `s3-catastrophic.html`  | 23.85 → 26.40 | 5 | `CATASTROPHIC FORGETTING` label card |
| 6 | `s4-method.html`        | 27.40 → 33.40 | 6 | Spec card: `LEARN SET 600 · FLAGGED 20% · INTERFERENCE 2000` — 3-phase build on word-landings |
| 7 | `s4-replay-code.html`   | 33.55 → 38.45 | 7 | Weighted replay code snippet — sample weight ∝ flag |
| 8 | `s5-curve.html`         | 38.20 → 46.50 | 8 | Native SVG retention curve — 3 lines draw in (cued last) |

Bare-face windows:
- 0.00 → 0.40 (0.4s) — first half-word
- 6.50 → 12.40 (5.9s) — brain-analogy setup; face carries the line
- 17.40 → 23.85 (6.5s) — biggest mid-reel breath, lets "brain dead" land in voice alone
- 26.40 → 27.40 (1.0s) — lead-in to method
- 46.50 → 50.48 (4.0s) — closer; CTA in voice only (Law 9)

Total bare-face: ~17.8s of 50.48s ≈ **35%**.

---

## Segment 1 · `17` credential chip (0.40 → 1.20s · 0.8s)

### Layout (small chip, top-left)
- Anchored `top: 120px, left: 64px`
- ~120px wide, ~52px tall — small, peripheral

### Content
- `17` in Geist Mono 700, ~32px, `--tejas-paper`, tabular-nums
- A thin `1px` divider rule `--tejas-border-strong` beneath, ~80px wide
- Tiny `YRS` label below in Geist Mono 14px, letter-spaced 0.20em, `--tejas-muted`, uppercase

### Animation
- 0.40s — chip fades in (`opacity 0 → 1`, `y 6 → 0`, 0.22s `power2.out`)
- 0.22s (word-landing "17") — `17` number pulses (`scale 1 → 1.08 → 1`, 0.28s `back.out(1.5)`)
- 1.00s — chip exits (`opacity 1 → 0`, `y 0 → -4`, 0.20s `power2.in`)
- 1.20s — fully gone

### Why this shape
Smaller than quantization's NeurIPS wordmark by design — it's the first of three stacked micro-slams in the hook. Reads as a personal credential chip without dominating the AMD mark that follows immediately after.

---

## Segment 2 · AMD compute-partner mark (1.00 → 3.50s · 2.5s)

### Layout (mid-frame, upper third)
- Centered around `(540, 700)`, ~340px wide x ~180px tall block

### Content
- **Inline SVG AMD mark** — geometric arrow-square: a square with the top-right + bottom-left corners cut at 45°, with a smaller upward-pointing arrow void in the center. Paper-stroked (2px, `--tejas-paper`), no fill. ~64×64px.
- Right of the mark: `AMD` wordmark — Geist Sans 800, ~56px, `--tejas-paper`, `letter-spacing: -0.04em`
- Below the mark+wordmark row: thin `1.5px` hairline rule, `--tejas-border-strong`, ~240px wide, centered
- Subtitle below: `MI300X · ROCm` — Geist Mono 22px, letter-spaced 0.18em, `--tejas-muted`, uppercase

### Animation
- 1.00s — block container fades in (`opacity 0 → 1`, 0.18s `power2.out`)
- 1.05s — AMD SVG mark draws in (path `stroke-dashoffset` reveal, 0.36s `expo.out`)
- 0.94s (word-landing "AMD") — wordmark scales in (`scale 0.92 → 1`, `opacity 0 → 1`, 0.34s `back.out(1.3)`)
- 1.50s — hairline rule draws (`scaleX 0 → 1`, 0.30s `expo.out`, transform-origin left)
- 1.70s — `MI300X · ROCm` subtitle fades in (`opacity 0 → 1`, `y 6 → 0`, 0.22s `power2.out`)
- 3.10s — full block exits (`opacity 1 → 0`, `y 0 → -8`, 0.30s `power2.in`)
- 3.50s — fully gone

### Why this shape
Strict warm-mono per Law 1 (no AMD red). The arrow-square geometry is unmistakable even desaturated; the wordmark seals it. The `MI300X · ROCm` subtitle quietly flexes the actual hardware — anyone in ML reads it instantly.

---

## Segment 3 · `dreamcue` wordmark slam (4.05 → 6.50s · 2.45s)

### Layout (center-frame, hero typography)
- Centered around `(540, 900)`, hero-scale block

### Content
- **`dreamcue`** — Geist Sans 800, italic, ~140px, `--tejas-paper`, `letter-spacing: -0.04em`. Lowercase deliberately (project's actual brand styling per PRD).
- Below: thin `1.5px` hairline rule, `--tejas-border-strong`, ~280px wide, centered
- Subtitle below: `dream · cue · replay` — Geist Mono 22px, letter-spaced 0.20em, `--tejas-muted`, lowercase, dot-separated

### Animation
- 4.05s — container fades in (`opacity 0 → 1`, 0.18s `power2.out`)
- 4.32s (word-landing "dreams") — `dreamcue` wordmark slams in:
  - `opacity 0 → 1`, `scale 1.12 → 1`, `y 8 → 0`, 0.42s `back.out(1.4)`
  - 80ms later: `dream` portion subtly brighter (color `--tejas-paper`) while the rest stays paper — but with a 2% wider tracking suggesting the "cue" is the appended concept. Or skip this and keep the wordmark uniform — decide at preview.
- 4.78s — hairline rule draws (`scaleX 0 → 1`, 0.30s `expo.out`, transform-origin center)
- 4.95s — `dream · cue · replay` subtitle fades in (`opacity 0 → 1`, `y 6 → 0`, 0.22s `power2.out`)
- 5.20s — subtle 3% scale-pulse on the whole block (`sine.inOut`, 0.30s) — settles
- 6.10s — block exits (`opacity 1 → 0`, `y 0 → -10`, 0.35s `power2.in`)
- 6.50s — fully gone

### Why this shape
The word "dreams" at 4.32s is the perfect landing for the project name — the hook line literally announces what the project is called. Italic lowercase reads as the actual brand styling (per PRD). Hero scale because this is the third and largest of the hook slams — the payoff.

---

## Segment 4 · TMR brain mechanism diagram (12.40 → 17.40s · 5.0s)

### Layout (lower-third, single horizontal diagram)
- Anchored bottom area, `top: ~1280px, bottom: ~1700px`, full-width minus 60px gutter
- Three "stages" arranged left-to-right with arrows between
- Behind the diagram: a thin shadcn card frame — rgba surface 0.78, 1px border `--tejas-border`, 12px corners, backdrop-blur 14px

### Content
Three glyph stages with arrows between:

**Stage A (LEARN, left):**
- Top label: `LEARN` — Geist Mono 18px, letter-spaced 0.20em, `--tejas-muted`, uppercase
- Glyph: a small sound-wave SVG (3-4 stacked `<path>` arcs of increasing amplitude) in `--tejas-paper`, paper-stroked
- Below glyph: a small `[★]` flagged-memory cell (12×12px) in `--tejas-paper` fill, 2px corners

**Arrow** → between stages, in `--tejas-muted`, drawn as a thin hairline with a chevron tip

**Stage B (SLEEP, center):**
- Top label: `SLEEP`
- Glyph: a crescent-moon SVG outline (paper-stroked) with the same sound-wave overlaid faintly inside the moon
- Below glyph: nothing (no memory cell yet — it's being acted on)

**Arrow** → between stages

**Stage C (RETAIN, right):**
- Top label: `RETAIN`
- Glyph: the `[★]` flagged-memory cell again, now scaled up 1.4× and with a soft paper-glow halo (`box-shadow: 0 0 24px var(--tejas-paper-glow)`)
- Below glyph: a tiny `+` mark in `--tejas-soft`

### Animation — 3 phases tied to word-landings
**Phase A (12.40 → 13.50, "play a sound when you LEARN"):**
- 12.40s — card frame slides up (`y 14 → 0`, `opacity 0 → 1`, 0.36s `back.out(1.3)`)
- 12.55s — Stage A label fades in (0.20s `power2.out`)
- 12.71s (word "sound") — sound-wave glyph draws in (path stroke-dashoffset reveal, 0.32s `expo.out`)
- 12.95s — `[★]` memory cell fades in (`opacity 0 → 1`, `scale 0.7 → 1`, 0.22s `back.out(1.3)`)
- 13.20s — Arrow A→B draws (`scaleX 0 → 1`, 0.26s `expo.out`, transform-origin left)

**Phase B (14.04 → 15.20, "play that same sound when you SLEEP"):**
- 14.04s — Stage B label fades in (0.20s `power2.out`)
- 14.20s — moon glyph draws in (path stroke-dashoffset reveal, 0.34s `expo.out`)
- 14.73s (word "sleep") — sound-wave inside the moon ghosts in faintly (`opacity 0 → 0.5`, 0.28s `power2.out`) — the cue is being re-played during sleep
- 15.00s — Arrow B→C draws (`scaleX 0 → 1`, 0.26s `expo.out`, transform-origin left)

**Phase C (15.68 → 17.30, "helps you remember that specific thing BETTER"):**
- 15.68s — Stage C label fades in (0.20s `power2.out`)
- 15.90s — `[★]` cell re-appears scaled up at Stage C (`scale 0 → 1.4`, `opacity 0 → 1`, 0.32s `back.out(1.4)`)
- 17.18s (word "better") — paper-glow halo pulses on the retained cell (`box-shadow` from 0 0 0 → 0 0 24px → 0 0 12px, 0.4s `sine.inOut`); subtle 4% scale-pulse on Stage C

**Exit (17.10 → 17.40):**
- 17.10s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 17.40s — fully gone

### Why this shape
The diagram literally shows the TMR protocol: cue paired with memory at LEARN → same cue replays during SLEEP → flagged memory retained better. Three phases tied to "sound", "sleep", "better" word-landings make the visualization arrive exactly as the concept is being spoken. Sound-wave SVG + moon glyph + memory-cell halo are warm-mono native — no need for stock imagery.

---

## Segment 5 · `CATASTROPHIC FORGETTING` label card (23.85 → 26.40s · 2.55s)

### Layout (mid-frame, label card)
- Centered around `(540, 850)`, ~880px wide, ~140px tall
- Shadcn card chrome: rgba surface 0.82, 1.5px border `--tejas-border`, 12px corners, backdrop-blur 14px
- Padding 24px 32px

### Content
- Tiny header: `THIS IS CALLED` — Geist Mono 16px, letter-spaced 0.18em, `--tejas-muted`, uppercase
- Hero label: `CATASTROPHIC FORGETTING` — Geist Sans 800, ~52px, `--tejas-paper`, `letter-spacing: -0.025em`, uppercase
- Subtitle below: `when new training erases the old` — Geist Mono 18px, `--tejas-dim`, lowercase, letter-spaced 0.04em

### Animation
- 23.85s — card slides up (`y 14 → 0`, `opacity 0 → 1`, 0.36s `back.out(1.3)`)
- 24.00s — header `THIS IS CALLED` fades in (0.20s `power2.out`)
- 24.32s (word-landing "catastrophic") — hero label slams in:
  - `opacity 0 → 1`, `scale 1.08 → 1`, `y 6 → 0`, 0.36s `back.out(1.4)`
  - 80ms later: a thin underline draws under `FORGETTING` (`scaleX 0 → 1`, 0.30s `expo.out`, transform-origin left, color `--tejas-paper`)
- 25.04s (word-landing "forgetting") — full hero-label pulses (`scale 1 → 1.03 → 1`, 0.28s `back.out(1.5)`)
- 25.40s — subtitle fades in (`opacity 0 → 1`, `y 6 → 0`, 0.22s `power2.out`)
- 26.10s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 26.40s — fully gone

### Why this shape
The technical term is what makes the AI-gap beat land — naming the failure mode is the whole point. A single confident label card is the right primitive (smaller than dual-cards, more emphasis than a chip). The underline + word-pulse on "forgetting" make the term feel weighty without piling on decorations.

---

## Segment 6 · Method spec card (27.40 → 33.40s · 6.0s)

### Layout (lower-third, three-row stat card)
- Anchored `left: 36px, right: 36px, bottom: 280px`
- Surface rgba 0.86, 1.5px border, 14px corners, backdrop-blur 14px
- Padding 28px 36px
- Three stacked rows; thin dividers between

### Content (three rows, each Geist Mono label + Geist Sans value)
| Row | Label | Value | Suffix |
|---|---|---|---|
| 1 | `LEARN SET`     | `600`   | `facts`           |
| 2 | `FLAGGED`       | `20%`   | `as important`    |
| 3 | `INTERFERENCE`  | `2 000` | `new facts`       |

- Labels: Geist Mono 22px, letter-spaced 0.16em, `--tejas-muted`, uppercase, left-aligned
- Values: Geist Sans 800, 52px, `--tejas-paper`, tabular-nums, right-aligned per row
- Suffixes: Geist Mono 18px, `--tejas-dim`, lowercase, after the value with comfortable spacing

### Animation — 3 phases tied to word-landings
- 27.40s — card frame slides up (`y 14 → 0`, `opacity 0 → 1`, 0.36s `back.out(1.3)`)
- 27.55s — Row 1 label fades in (0.20s `power2.out`)
- 27.73s (word "600") — Row 1 value `600` scales in (`scale 1.15 → 1`, `opacity 0 → 1`, 0.32s `back.out(1.4)`), suffix `facts` follows 0.12s later (0.20s `power2.out`)
- 28.90s — Row 2 label fades in + divider line draws (0.22s)
- 29.17s (word "20%") — Row 2 value `20%` scales in (same shape as Row 1)
- 30.50s — Row 3 label fades in + divider line draws (0.22s)
- 30.78s (word "2000") — Row 3 value `2 000` scales in (same shape; note thin-space separator for readability)
- 33.05s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 33.40s — fully gone (clean exit just before the code-snippet card enters at 33.55s)

### Why this shape
Three numbers, three reveals, all tied to word-landings — the rhythm matches the spoken setup. Right-aligned values + left-aligned labels reads as a control-panel readout, on-brand with the shadcn aesthetic. No icons (Law 8 calls for bespoke shapes; here the bespoke choice is the three-row reveal sequence itself).

---

## Segment 7 · Weighted replay code snippet (33.55 → 38.45s · 4.9s)

### Layout (lower-third card, same chrome as method card)
- Anchored `left: 36px, right: 36px, bottom: 240px`
- Surface rgba 0.94, 1.5px border, 14px corners, backdrop-blur 14px, padding 28px 36px
- Subtle left rail in `--tejas-border-strong` (1.5px, full card height) — file-marker accent

### Content (Geist Mono 26px, line-height 1.55)
```python
# weighted replay — flagged facts sampled more often
w = 5.0 if fact.flagged else 1.0
for fact in sample(learn_set, weight=w, n=B):
    replay(fact)
```

### Color mapping (`ck-*` token classes, same pattern as quantization s3-code)
| Class | Token | Use |
|---|---|---|
| `ck-c`  | `--tejas-muted` | comments |
| `ck-id` | `--tejas-soft`  | identifiers (`w`, `fact`, `learn_set`, `B`) |
| `ck-kw` | `--tejas-paper` (700) | keywords (`for`, `in`, `if`, `else`) |
| `ck-fn` | `--tejas-paper` | functions (`sample`, `replay`) |
| `ck-op` | `--tejas-dim`   | operators (`=`, `(`, `)`, `:`, `,`, `.`) |
| `ck-num`| `--tejas-soft`  | numbers (`5.0`, `1.0`) |

### Animation
- 33.55s — card frame slides up (`y 14 → 0`, `opacity 0 → 1`, 0.34s `back.out(1.3)`)
- 33.71s (word "replay pass") — left rail draws (`scaleY 0 → 1`, 0.34s `expo.out`, transform-origin top)
- 33.80s — comment line fades in (`opacity 0 → 1`, `y 6 → 0`, 0.18s `power2.out`)
- 33.95s — code lines stagger in 1-by-1 (3 lines, 0.28s stagger, each 0.18s `power2.out` + slight `y 4 → 0`)
- 35.92s (word "proportional") — emphasis on the weight token: `w = 5.0` row pulses (subtle `scale 1 → 1.03 → 1`, 0.28s `back.out(1.5)`); a thin underline draws under `weight=w` (`scaleX 0 → 1`, 0.30s `expo.out`)
- 38.15s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`)
- 38.45s — fully gone (clean exit just before the retention-curve enters at 38.20s — slight overlap is fine, exits on different tracks)

### Why this shape
The code makes the weighting mechanism concrete in 3 lines: flagged facts get a 5× weight, sampled into the replay budget, replayed. That's the entire trick. Underline on `weight=w` lands on "proportional" — the spoken word reveals exactly what the code expresses. Same chrome as quantization's GPTQ card (Tejas's standard code-card shape).

---

## Segment 8 · Native retention curve (38.20 → 46.50s · 8.3s)

### Layout (mid-frame, chart card)
- Anchored `left: 60px, right: 60px, top: 540px, height: 700px` — large, hero-scale chart
- Surface rgba 0.82, 1.5px border `--tejas-border`, 14px corners, backdrop-blur 14px, padding 36px 40px
- Inside: a chart area + a tiny header strip

### Content
**Header strip** (top of card, ~30px tall):
- Left: `retention curve` — Geist Mono 18px, letter-spaced 0.12em, `--tejas-muted`, lowercase
- Right: a small triple-dot legend — three small swatches with labels
  - small dotted line + `no-replay` (Geist Mono 14px, `--tejas-muted`)
  - small thin solid line + `uniform` (Geist Mono 14px, `--tejas-soft`)
  - small thick solid line + `cued` (Geist Mono 14px, `--tejas-paper`, 700)

**Chart area** (~520×580px inside the card):
- Y-axis: hairline `--tejas-border-strong`, 1px stroke, drawn first. Ticks at 0% / 25% / 50% / 75% / 100% labeled in Geist Mono 14px, `--tejas-muted`, tabular-nums, right-aligned beside ticks.
- X-axis: hairline `--tejas-border-strong`, 1px stroke. Tick labels at the 9 interference checkpoints (0, 1, 2, 3, 4, 5, 6, 7, 8) in Geist Mono 14px, `--tejas-muted`. Axis label `interference step` centered below in Geist Mono 14px, letter-spaced 0.10em, `--tejas-muted`.

**Three line paths** (pre-computed from `metrics.json`):
- All three start at the same point (~98% at step 0 — the post-learn state, before interference)
- **no-replay (muted, dotted)** — flagged_mean: `[0.983, 0.025, 0.008, 0.011, 0.008, 0.0, 0.0, 0.003, 0.0]` → collapses to floor
- **uniform (soft, solid 2.5px)** — flagged_mean: `[0.983, 0.644, 0.511, 0.386, 0.339, 0.314, 0.314, 0.333, 0.292]` → sits around 30%
- **cued (paper, solid 3.5px)** — flagged_mean: `[0.983, 0.642, 0.597, 0.606, 0.544, 0.564, 0.628, 0.625, 0.639]` → holds around 64%
- Each line has an endpoint dot at step 8: 5px radius circle, paper-glow halo on the cued endpoint

### Animation
- 38.20s — card slides up (`y 14 → 0`, `opacity 0 → 1`, 0.40s `back.out(1.3)`)
- 38.40s — header strip + legend fade in (0.22s `power2.out`)
- 38.55s — Y-axis hairline draws (`scaleY 0 → 1`, 0.30s `expo.out`, origin bottom)
- 38.65s — X-axis hairline draws (`scaleX 0 → 1`, 0.30s `expo.out`, origin left)
- 38.85s — Y-axis tick labels fade in (stagger 0.04s, each 0.16s `power2.out`)
- 38.95s — X-axis tick labels + axis label fade in
- 39.20s — **no-replay** line draws via `stroke-dashoffset` (0.65s `power2.out`); endpoint dot lands at 39.85s
- 39.40s — **uniform** line draws via `stroke-dashoffset` (0.70s `power2.out`); endpoint dot lands at 40.10s
- 39.80s — **cued** line draws via `stroke-dashoffset` (0.85s `power2.out`); endpoint dot lands at 40.65s
- 40.44s (word-landing "221%") — cued endpoint dot pulses (`scale 1 → 1.4 → 1`, 0.32s `back.out(1.5)`) + paper-glow halo intensifies briefly (0.36s `sine.inOut`)
- 42.15s (word-landing "43") — the vertical visual gap between cued and uniform endpoints is naturally visible; no extra callout (per Tejas's note: VO already states the number)
  - subtle 2% scale-pulse on the entire chart card (`sine.inOut`, 0.32s) — emphasizes the result without adding new text
- 46.10s — card exits (`opacity 1 → 0`, `y 0 → -10`, 0.35s `power2.in`)
- 46.50s — fully gone (clean cut before the bare-face closer)

### Why this shape
The retention curve is the publishable artifact — the single most important visual in the reel. Native SVG + warm-mono palette + cued-line-drawn-last + paper-glow on the winner endpoint = the chart visualizes the result without needing a separate callout. The 8.3s slot earns itself: axis setup (~1.0s) → three lines draw sequentially (~2.5s) → cued endpoint pulses on "221%" (~0.3s) → holds for "43-pt difference" line (~3.5s) → exit. Pacing matches the VO precisely.

### Implementation notes
- Coordinates pre-computed at author-time from `/Users/Tejas/Documents/dreamcue/results/locked/metrics.json` and hard-coded into SVG `<path d="…">` strings — no JSON fetch at render-time (determinism).
- Chart area coordinate system: 520px wide × 580px tall, origin top-left. Map (step, accuracy) → `(step / 8 * 520, (1 - accuracy) * 580)`.
- `stroke-dasharray` set to each path's total length, `stroke-dashoffset` animated from total → 0 for the draw-in effect.

---

## Render contract checklist
- [ ] Every overlay element has `class="clip"`, `data-start`, `data-duration`, `data-track-index`
- [ ] No `class="clip"` on `<video>` or `<audio>`
- [ ] Each sub-composition's GSAP timeline registered on `window.__timelines["<id>"]` (key matches `data-composition-id`)
- [ ] Anchor tween `tl.to({}, { duration: SLOT_DURATION }, 0)` at end of every sub-composition timeline
- [ ] Root timeline registered on `window.__timelines["main"]` with Ken Burns + anchor
- [ ] Sub-compositions wired via `<div data-composition-src="…">` slots in `index.html`
- [ ] All color values reference `--tejas-*` tokens, no hex literals
- [ ] No `Math.random()` / `Date.now()` / `fetch()` anywhere
- [ ] Retention-curve coordinates baked into SVG paths at author-time (no runtime JSON load)
- [ ] Geist Sans + Geist Mono loaded from jsDelivr (`geist@1.3.1`)
- [ ] `npx hyperframes lint` passes from inside the project folder

## Open items to verify in preview
- The AMD arrow-square SVG geometry needs to feel like the real mark even desaturated — verify recognizability in Studio.
- Hook density: 3 micro-slams in 6.5s is the target — verify in Studio that the AMD mark has room to land before `dreamcue` slams.
- TMR diagram: confirm the three stages read as a left-to-right progression and the flagged-cell halo on "better" is the visual climax.
- Retention curve: confirm the 3 lines are distinguishable (dotted-muted, thin-soft, thick-paper) at 1080×1920 viewing size. May need stroke-width tweaks.
- Method spec card 3-phase reveal: verify the number scales feel synchronized to the spoken "600 / 20% / 2000".
- Word-landing timestamps are Whisper-derived. Sub-second drift is possible. Verify in Studio — the cued-endpoint pulse on "221%" (40.44s) and the spec-card 3-phase reveal (27.73 / 29.17 / 30.78) are the most sensitive.
