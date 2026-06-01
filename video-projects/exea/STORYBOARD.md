# exea — STORYBOARD

1080×1920 · 30fps · **27.18s** · Mode 1 fullscreen face the entire time. No captions, no BGM, no grain in this pass.

## Narration (full, from `assets/transcript.json`)
> Research Lab put me on their advisory board before I could legally drink. And now I have more cloud compute than most AI startup.
>
> It's called exea and we have a direct line to AMD's cloud compute.
>
> And here's the thing, exea isn't just for me. We're actively looking for builders, researchers and anyone with an idea worth trying. We'll give you the team, the compute and everything else you need to make your idea come to life.
>
> So if you've ever had a research idea just sitting there because you didn't have the funding or the resources, this is your shot.
>
> Comment exea and we'll get you in.

## Sentence map (from `assets/transcript.json`)
| ID | Window | Lead word t | Tail word | Notes |
|---|---|---|---|---|
| S1 | 0.01 → 3.34 | Research (0.01) | drink. (3.34) | Hook — advisory-board credential |
| S2 | 3.34 → 6.06 | And (3.34) | startup. (6.06) | Cloud-compute scale flex |
| S3 | 6.10 → 9.18 | It's (6.10) | compute. (9.18) | Brand reveal — exea + AMD |
| S4 | 9.22 → 11.42 | And (9.22) | me. (11.42) | Pivot |
| S5 | 11.42 → 15.42 | We're (11.42) | trying. (15.42) | Audience triple |
| S6 | 15.42 → 19.90 | We'll (15.42) | life. (19.90) | Offer |
| S7 | 19.90 → 25.32 | So (19.90) | shot. (25.32) | Empathy |
| S8 | 25.39 → 27.18 | Comment (25.39) | in. (27.18) | CTA |

## Timing table — what gets built

| # | Comp file | Window | Track | Pattern |
|---|---|---|---|---|
| 1 | `s3-exea-brand.html`  | 6.40 → 9.30   | 2 | `exea` Geist Sans 800 wordmark + `/E/` paper-stroked SVG mark (hero slam on "exea") — twin-mark moment |
| 2 | `s3-amd.html`         | 7.95 → 9.30   | 3 | AMD arrow-square paper-stroked SVG + `AMD` label + `MI300X · ROCm` subtitle, sits beneath exea mark (callback to dreamcue) |
| 3 | `s5-audience.html`    | 12.45 → 15.55 | 4 | Three Geist Sans tags additive on word-landings: `BUILDERS` (12.57) → `RESEARCHERS` (13.08) → `ANY IDEA` (14.56) — lower-third |
| 4 | `s8-comment-cta.html` | 25.30 → 27.18 | 5 | "comment **exea**" chip with subtle pulse, lower-third, exits with audio |

Bare-face windows:
- 0.00 → 6.40 (6.4s) — hook + cloud-compute flex; face carries the credential line alone
- 9.30 → 12.45 (3.15s) — "exea isn't just for me. We're actively" — breath into audience triple
- 15.55 → 25.30 (9.75s) — offer + empathy; longest breath, the line is the content
- Total bare-face: ~19.3s of 27.18s ≈ **71%** — densest "let it breathe" profile of any reel; intentional for a brand-reveal short.

---

## Segment 1 · exea brand mark (6.40 → 9.30s · 2.9s)

### Layout (mid-frame, additive on face)
- Anchored center-frame, vertical stack:
  - `/E/` paper-stroked SVG mark on top, ~220×170px
  - `exea` wordmark beneath, Geist Sans 800, ~120px, `--tejas-paper`, `letter-spacing: -0.04em`
- Centered horizontally; vertical center at ~y=820 (upper-middle, leaves face visible below)
- Bottom-aligned with a thin paper rule (~120px wide, 1px, `--tejas-border-strong`) to anchor against AMD beneath

### Content (`/E/` SVG geometry)
- Two outward-leaning slashes flanking a sans-serif capital E
- 2px stroke, `--tejas-paper`, `stroke-linecap: round`
- ViewBox 0 0 220 170. Left slash: M50 10 L20 160. Right slash: M170 10 L200 160. E: standard 3-bar geometry centered at viewBox midpoint
- All paths share the same stroke weight — flat, no gradients, no glow

### Animation
- **6.40s** (lead-in to word "exea") — mark + wordmark group enters: `y 16 → 0`, `opacity 0 → 1`, 0.34s `back.out(1.3)`
- **6.76s** (word-landing "exea") — wordmark micro-scale-pulse `1 → 1.04 → 1`, 0.28s `back.out(1.5)`; SVG strokes complete a `stroke-dashoffset: length → 0` draw-in (0.32s `expo.out`)
- **9.10s** — bottom rule fades `opacity 0 → 1`, `scaleX 0 → 1`, 0.20s `expo.out` (just before the AMD card below exits)
- **9.20s** — group exits `opacity 1 → 0`, `y 0 → -8`, 0.30s `power2.in`

### Why this shape
The whole reel pivots on this word. Hero treatment, vertical stack puts the mark above the wordmark (mark reads first, name confirms). Bottom rule anchors against AMD beneath to compose them as one block. Pulse on the word-landing makes the eye lock; strokes drawing in feels handmade vs stamped.

---

## Segment 2 · AMD mark (7.95 → 9.30s · 1.35s)

### Layout (sits beneath the exea block, mid-frame)
- Anchored beneath the `/E/` + `exea` stack with ~40px gap below the bottom rule
- Horizontal layout: AMD arrow-square mark (left, ~52×52px) + `AMD` wordmark (right, Geist Sans 800, ~44px)
- Subtitle below the row: `MI300X · ROCm` in Geist Mono, ~18px, `--tejas-muted`, `letter-spacing: 0.18em`, uppercase

### Content (AMD geometry)
- Paper-stroked inline SVG of AMD's geometric arrow-square logo (same as `dreamcue/compositions/s1-amd.html`)
- 2px stroke, no fill, `--tejas-paper`, `stroke-linejoin: round`
- ViewBox 0 0 100 100. (Exact path: lift from dreamcue's `s1-amd.html`.)

### Animation
- **7.95s** (lead-in to word "AMD's") — group enters: `y 10 → 0`, `opacity 0 → 1`, 0.28s `back.out(1.2)`
- **8.12s** (word-landing "AMD's") — mark stroke `stroke-dashoffset` draw-in 0.26s `expo.out`; wordmark `opacity 0 → 1` 0.20s `power2.out`
- **8.41s** (word-landing "cloud") — subtitle fades in: `opacity 0 → 1`, 0.18s `power2.out`
- **9.20s** — group exits with the exea block above: `opacity 1 → 0`, `y 0 → 6`, 0.30s `power2.in`

### Why this shape
Same arrow-square treatment as dreamcue — reinforces the system idiom (paper-stroked SVG for partner logos). Sits beneath exea so the brand-reveal reads as **exea, powered by AMD** in one visual chord. `MI300X · ROCm` quietly flexes the hardware to anyone who reads it.

---

## Segment 3 · Audience triple build (12.45 → 15.55s · 3.1s)

### Layout (lower-third, three-tag horizontal/stacked card)
- Anchored bottom-third, centered horizontally, y ≈ 1380 (face stays visible above)
- Three tag chips stacked vertically with ~16px gap between rows. Each chip:
  - Geist Sans 800, ~52px, `--tejas-paper`, `letter-spacing: -0.02em`
  - Geist Mono prefix arrow `→` ~32px, `--tejas-muted`, ~14px gap before the word
  - Bottom rule (~80px wide, 1px, `--tejas-border-strong`) beneath each line for definition

### Content
1. `→ BUILDERS`
2. `→ RESEARCHERS`
3. `→ ANY IDEA`

### Animation — 3 phases tied to word-landings
- **12.45s** (lead-in) — card frame appears: `opacity 0 → 1`, `y 14 → 0`, 0.30s `back.out(1.3)` (empty, just chrome)
- **12.57s** (word "builders") — Row 1 fades in: `opacity 0 → 1`, `y 8 → 0`, 0.24s `back.out(1.5)`; rule beneath draws `scaleX 0 → 1`, 0.24s `expo.out`
- **13.08s** (word "researchers") — Row 2 fades in: same shape, 0.24s `back.out(1.5)`
- **14.56s** (word "idea") — Row 3 fades in: same shape, 0.26s `back.out(1.5)`; tiny `scale 1 → 1.03 → 1` pulse on the row 0.32s
- **15.42s** (word "trying") — entire group exits: `opacity 1 → 0`, `y 0 → -10`, 0.30s `power2.in`

### Why this shape
Rule of threes. The line literally lists three categories; the overlay mirrors that structure. Tags hold (not exit-then-replace) so by 15s all three are visible — viewer sees the full audience pitch in one frame. Lower-third keeps the face dominant. The `→` arrows give it a "list of recipients" feel without being a literal email/checkbox.

---

## Segment 4 · Comment-Exea CTA prompt (25.30 → 27.18s · 1.88s)

### Layout (lower-third, single-line chip)
- Anchored bottom-third, centered horizontally, y ≈ 1480
- Single rounded chip ~620px wide, ~88px tall, `backdrop-filter: blur(14px)`, `border: 1px solid var(--tejas-border)`, `border-radius: 12px`
- Subtle inner shadow + a thin `2px` accent rule on the top edge for shadcn-card feel
- Inside the chip:
  - Small `→` arrow (Geist Mono ~22px, `--tejas-muted`) on the left
  - "comment" in Geist Sans 500, ~32px, `--tejas-muted`
  - `exea` in Geist Sans 800, ~36px, `--tejas-paper`, slightly larger and lighter to pop
  - Trailing "to get in" optional micro-text (Geist Mono ~18px, `--tejas-muted`) — **omit if it crowds**; the VO covers it

### Animation
- **25.30s** (lead-in to "Comment") — chip enters: `opacity 0 → 1`, `y 12 → 0`, `scale 0.96 → 1`, 0.30s `back.out(1.3)`
- **25.79s** (word "Ixia"/"exea") — `exea` word inside the chip micro-pulses: `scale 1 → 1.06 → 1`, 0.30s `back.out(1.6)`; faint paper-glow ring outside the chip pulses `opacity 0 → 0.35 → 0` over 0.45s
- **26.86s** (word "in") — chip holds, no pulse
- **27.10s** — chip exits: `opacity 1 → 0`, `y 0 → -8`, 0.18s `power2.in` (lands inside the file end at 27.18s; no orphan frames)

### Why this shape
Per Law 9, **the CTA lives in the voice** — this overlay reinforces the *spelling* (since Whisper heard "Ixia" and viewers won't necessarily catch it audibly) without becoming an end-card. The chip is a prompt, not a sign-off. Exits *with* the audio so the video ends on the face, not on a card. Pulse on "exea" cements the brand spelling at the moment he says it.

---

## Render contract checklist
- [ ] Root `<div id="root" data-composition-id="main" data-start="0" data-duration="27.18" data-width="1080" data-height="1920">`
- [ ] Face video: `<video muted>` inside `#face-wrapper` (animate wrapper, never the `<video>` itself); `data-track-index="0"`
- [ ] Face-wrapper transform: `scale(1.791) translate(-660.5px, -4px)` with `transform-origin: 0 0` — crops the 656px black side bars
- [ ] `<audio>` sibling sourced from `assets/exea.mp4` at `data-track-index="9"` (or above all scene tracks)
- [ ] Every scene `<div>` carries `class="scene-layer"`, `data-composition-id`, `data-composition-src`, `data-start`, `data-duration`, `data-track-index`, `data-width="1080"`, `data-height="1920"`
- [ ] Each sub-composition timeline ends with `tl.to({}, { duration: SLOT_DURATION }, 0)` — Law 10/11 anchor
- [ ] Each sub-composition registers exactly one timeline at `window.__timelines["<data-composition-id>"]`, key matches `data-composition-id` exactly
- [ ] Main timeline gentle 1.00 → 1.03 Ken Burns scale on `#face-video` over 27.18s, ease `none`
- [ ] No `Math.random()`, no `Date.now()`, no unseeded PRNGs
- [ ] No shader blocks, no chrome-gradient text, no whip-streaks, no `class="clip"` on `<video>` or `<audio>`

## Open items to verify in preview
- Face-wrapper transform crops both 656px side bars cleanly with no visible edge or letterbox seam
- `/E/` SVG geometry reads as the same brand mark as the supplied PNG (we may iterate on slash angles)
- exea-on-top + AMD-beneath stack composes cleanly without overlapping the face's mid-frame area
- CTA chip width doesn't crowd; chip exits exactly with audio (27.10s start, 27.18s gone)
- Vignette focuses face against the bright kitchen background
