# Reel 5 — dreamcue · BRIEF

## Identity
- **slug:** `dreamcue` (folder); on-screen wordmark says **dreamcue**
- **format:** 1080×1920 · 9:16 vertical · 30 fps · Mode 1 fullscreen face throughout
- **duration:** 50.48s (file-bound, Whisper duration matches source)
- **intent:** technical-explainer reel, episode 3 in the neuroscience-inspired-AI miniseries (after kv-caching · informed-quantization)
- **audience:** technical-curious AI/ML readers (LinkedIn, X, IG)

## Talent footage
- `assets/dreamcue.mp4` (was `Dreamcue.mp4` at workspace root, copied into project)
- 1920×1080 landscape, h264 + aac, ~114MB
- Crop to 9:16 via face-wrapper transform: `scale(1.7778) translate(-1166.5, 0)` — same pattern as informed-quantization + kv-caching projects

## Aesthetic — warm-mono / shadcn-modern
- Tokens: `--tejas-*` ramp imported via `assets/brand-tokens.css` → `../../../assets/brand-tokens.css`
- Typography: Geist Sans (prose, hero, slams) + Geist Mono (code, stats, labels) — jsDelivr `geist@1.3.1`
- Motion: spring-led — `back.out(1.3)` enters · `power2.in` exits · `expo.out` for hero reveals · `power2.out` utility · `sine.inOut` ambient
- No shaders, no chrome gradients, no whip-streaks, no outro CTA card
- No grain in this build (Tejas opted out)

## Audio
- Single VO track from `assets/dreamcue.mp4` (delivered with the recording)
- No captions on this reel (matches kv-caching + informed-quantization pattern — face + voice carry the line)
- BGM deferred — Tejas adds separately

## Overlay frequency / intensity profile
- **8 overlay segments** over 50.48s — roughly one segment every 5–8s (no grain in this build)
- **Hook is deliberately denser than quantization** (per Tejas's "higher action hook" ask): 3 micro-slams stacked in first 6.5s (`17` chip · AMD mark · `dreamcue` wordmark on the word "dreams")
- Body matches quantization's intensity (~one overlay every 8s after the hook)
- Bare-face windows: brain-analogy breath (6.5 → 12.4 ≈ 5.9s), AI-gap breath (17.4 → 23.85 ≈ 6.5s), method lead-in (26.5 → 27.4 ≈ 0.9s), closer (46.5 → 50.48 ≈ 4.0s)
- Total bare-face: ~17s of 50.5s ≈ **33%** (vs quantization's 37% — denser overall, density concentrated in hook)
- All overlays additive on top of fullscreen face — face is hero entire run

## AMD treatment (Law 1 exception decision)
- **Logo-only**: AMD's geometric arrow-square mark rendered as paper-stroked inline SVG (no fill, 2px stroke, `--tejas-paper`). Small `AMD` label beside it in Geist Sans 800.
- Subtitle below: `MI300X · ROCm` in Geist Mono, letter-spaced 0.18em, `--tejas-muted`
- **Strict warm-mono — no AMD red anywhere.** Law 1 holds. The mark is unmistakable in paper-on-ink.

## Retention curve treatment (the hero artifact)
- Rebuilt **natively** in inline SVG + CSS using `--tejas-*` tokens. Source data: `/Users/Tejas/Documents/dreamcue/results/locked/metrics.json` (3 arms × 9 checkpoints × 3 seeds).
- 3 lines:
  - **no-replay** — `--tejas-muted`, 2px stroked-dotted (`stroke-dasharray: 2 4`), collapses 98% → 0% over 9 checkpoints
  - **uniform replay** — `--tejas-soft`, 2.5px solid, sits ~30% mid-late
  - **cued replay** — `--tejas-paper`, 3px solid (the winner — heaviest stroke), holds ~64% late
- Animation: x-axis + y-axis hairlines draw first (200ms each), then each line draws via `stroke-dashoffset` reveal: no-replay first (~600ms), uniform second (~600ms), cued **last** (~700ms with a slight scale pulse on its endpoint dot at the word "221%" t=40.44s). Endpoint dots pulse on word-landings.
- NO 43-pt callout / NO equal-compute badge — Tejas says the numbers in VO; the chart visuals carry it.

## Asset inventory
- `assets/dreamcue.mp4` — talent footage (in)
- `assets/brand-tokens.css` — token import shim (in)
- `transcript.json` — word-level transcript at project root (in, 170 words, 50.48s duration)
- **No external imagery, no logos as image files, no audio, no stock assets.** All overlay content is hand-authored CSS / SVG / Geist text. AMD mark is inline SVG.
- **External data source (read at author-time, baked into SVG):** `/Users/Tejas/Documents/dreamcue/results/locked/metrics.json` for retention-curve coordinates. The JSON is NOT loaded at render-time — coordinates are computed once and hard-coded into the SVG paths (Law: no fetch in render).

## What's actually built in this pass
- Root `index.html` with face-wrapper landscape→9:16 crop, Ken Burns 1.0 → 1.03 over 50.48s, 8 sub-composition slots wired
- 8 overlay sub-compositions under `compositions/`. No grain.
- No `compositions/components/` — no installed catalog blocks
- Lint clean before any render

## Layer stack (track indices)
```
[bg]       #root-bg                    ink + radial spotlight
[track 0]  face-wrapper > <video>      landscape→9:16 crop, Ken Burns 1.0→1.03 over 50.48s
[track 1]  s1-credential               0.40  →  1.20   "17" credential chip (top-left, small)
[track 2]  s1-amd                      1.00  →  3.50   AMD stroked-square + label + MI300X·ROCm subtitle
[track 3]  s1-dreamcue                 4.05  →  6.50   dreamcue wordmark slam (lands on "dreams")
[track 4]  s2-tmr                     12.40  → 17.40   sound-wave + sleep-moon diagram, 3-phase build
[track 5]  s3-catastrophic            23.85  → 26.40   CATASTROPHIC FORGETTING label card
[track 6]  s4-method                  27.40  → 33.40   spec card building in 3 phases (600 / 20% / 2000)
[track 7]  s4-replay-code             33.55  → 38.45   weighted replay code snippet
[track 8]  s5-curve                   38.20  → 46.50   native retention curve, 3 lines draw in, cued holds high
[track 9]  <audio src="dreamcue.mp4">  0     → 50.48
```

## Determinism + render contract
- One paused GSAP timeline per composition on `window.__timelines["<id>"]`
- Anchor tween `tl.to({}, { duration: SLOT_DURATION }, 0)` at end of every timeline (Law 10)
- No `Math.random()`, no `Date.now()`, no fetch
- `<video>` is `muted`; audio is sibling `<audio>`
- No `class="clip"` on any `<video>` or `<audio>` element
- Sub-compositions wired via `<div data-composition-src="…">` slots (matching the informed-quantization pattern) — auto-link to parent
- Retention-curve coordinates pre-computed from `metrics.json` and hard-coded into SVG `<path d="…">` strings — no JSON fetch at render-time

## Render plan
- Draft: `npx hyperframes render --quality draft --output renders/dreamcue-draft.mp4`
- Final: `npx hyperframes render --quality standard --output renders/dreamcue-final.mp4`
- Two preview gates (Studio at port 3002 → eyeballed before any render; serve renders at port 8080 → eyeballed before final)
- Visual verification mandatory: ffmpeg-extract one frame per overlay landing word + transitions, Read every PNG in context before declaring the draft good
