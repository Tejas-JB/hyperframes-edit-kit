# Reel — Presonance · BRIEF

## Identity
- **slug:** `presonance-reel`
- **format:** 1080×1920 · 9:16 vertical · 30 fps · Mode 1 fullscreen face throughout
- **duration:** 37.34s (file-bound)
- **intent:** product-launch reel announcing Presonance (predict-content-engagement-via-neural-models tool, piloting with Meta)
- **audience:** AI/ML-curious creators, marketers, agency leads — LinkedIn, X, IG

## Talent footage
- `assets/talent.mp4` — 1920×1080 landscape, h264 + aac stereo 48kHz, ~82 MB
- Crop to 9:16 via face-wrapper transform: `scale(1.7778) translate(-1166.5, 0)` — same pattern as kv-caching and informed-quantization

## Aesthetic — warm-mono / shadcn-modern (matches kv-caching + informed-quantization)
- Tokens: `--tejas-*` ramp via `assets/brand-tokens.css` → workspace `assets/brand-tokens.css`
- Typography: Geist Sans (prose, hero, slams) + Geist Mono (code, stats, labels) — jsDelivr `geist@1.3.1`
- Motion: spring-led — `back.out(1.3)` enters · `power2.in` exits · `expo.out` for hero reveals · `power2.out` utility · `sine.inOut` ambient micro-pulses
- **No grain** (user call — departure from priors)
- No shaders, no chrome gradients, no whip-streaks, no outro CTA card
- Ken Burns 1.00 → 1.02 over 37.34s

## Audio
- Single VO track from `assets/talent.mp4` (delivered with the recording)
- No captions in this build (matches kv-caching and IQ pattern — face + voice carry the line)
- No BGM in this build (user handles separately)

## Overlay frequency / intensity profile
- **4 overlay segments over 37.34s** ≈ 1 every 9.3s — right in the priors' density band (kv-caching 1/10.7, IQ 1/9.9)
- Coverage: ~9.2s overlay / ~28.1s bare-face = 25% / 75% — lighter than priors' 63%/37%, per user's "don't force 37%, strike a good hooking balance" call
- Two deliberate breaths: the cold open (14.85s of bare-face hook → S2 → S3 lead) and the closer (9.60s through "frame by frame" tail + S5 punchline + S6 CTA setup)
- All overlays additive on top of fullscreen face — face is hero entire run
- Bespoke per beat per Law 8 — no templated badges

## Beat plan (locked with user)

| # | Comp | Window | Track | Lock word | Concept |
|---|---|---|---|---|---|
| 1 | `s3-counter.html`   | 14.85 → 20.05 | 1 | `35` (16.05) | Hero centered odometer ramps 01→35, locks on spoken "35", caption `MODELS · DIFFERENT REGIONS`, holds through "all talking to each other" |
| 2 | `s4-metrics.html`   | 21.30 → 23.05 | 2 | `optimize for` (22.18–22.74) | Side-of-frame metric list: 4 items fade in 0.20s stagger — Buyer intent · Click-through rate · Watch time · Brand recall — holds through "optimize for", exits before "predicts" |
| 3 | `s4-proof.html`     | 25.40 → 26.20 | 3 | post-"perform" (25.51) / pre-"exact" (25.94) | 0.80s flash of Page 1 of the Presonance report — `assets/presonance-report.png`. Card scales in `0.94→1`, holds 0.48s, fades out |
| 4 | `s6-cta.html`       | 35.80 → 37.25 | 4 | `comment` (36.02) | Subtle `↓ comment` chip, bottom-center, Geist Mono 20px paper. Enters before "comment", micro-bob on the word, fades. No follow button. |

Bare-face windows: 0.00 → 14.85 (cold open, 14.85s) · 20.05 → 21.30 (1.25s) · 23.05 → 25.40 (2.35s) · 26.20 → 35.80 ("frame by frame" tail + full S5 punchline + S6 CTA setup, 9.60s) · 37.25 → 37.32 (negligible)

## Asset inventory
- `assets/talent.mp4` — talent footage (in)
- `assets/brand-tokens.css` — token import shim → workspace `assets/brand-tokens.css` (in)
- `assets/presonance-report.png` — 1273×1800 PNG from PDF page 1 (in, ~178 KB). Page 1 chosen as: most cohesive cover-summary impression at 0.8s glance · contains brand header `PRESONANCE · Neural Analytics Report` · reinforces metric-list overlay (both contain "BUYER INTENT")
- `transcript.json` — Whisper word-level transcript (in)
- **No external imagery, no logos, no stock, no BGM file.** All overlay content is hand-authored CSS / Geist text + the one PDF-derived PNG.

## Layer stack (track indices)
```
[bg]      #root-bg                  ink + radial spotlight
[track 0] face-wrapper > <video>    landscape→9:16 crop, Ken Burns 1.00→1.02 over 37.34s
[track 1] s3-counter                14.85 → 20.05   `35` hero odometer
[track 2] s4-metrics                21.30 → 23.05   4-item metric list
[track 3] s4-proof                  25.40 → 26.20   PDF page 1 proof flash
[track 4] s6-cta                    35.80 → 37.25   `↓ comment` chip
[track 5] <audio src="talent.mp4">  0     → 37.34
```

No `grain-overlay` track this time (user call).

## Render contract checklist
- One paused GSAP timeline per composition on `window.__timelines["<id>"]`
- Anchor tween `tl.to({}, { duration: SLOT_DURATION }, 0)` at end of every timeline (Law 10)
- No `Math.random()`, no `Date.now()`, no fetch
- `<video>` is `muted`; audio is sibling `<audio>`
- No `class="clip"` on any `<video>` or `<audio>` element
- Sub-compositions wired via `<template data-composition-src="…">` — auto-link to parent
- All color values reference `--tejas-*` tokens, no hex literals
- Geist Sans + Geist Mono loaded from jsDelivr (`geist@1.3.1`)

## Render plan
- Draft: `npx hyperframes render --quality draft --output renders/presonance-reel-draft.mp4`
- Final: `npx hyperframes render --quality standard --output renders/presonance-reel-final.mp4`
- Two preview gates (Studio at port 3002 → eyeballed before any render; serve renders at port 8080 → eyeballed before final)
- Visual verification mandatory: ffmpeg-extract one frame per overlay landing word + transitions, Read every PNG in context before declaring the draft good

## Open items / verify at preview
- The proof-flash window (0.80s) is tight. May need to nudge to 0.65–1.0s based on perceived legibility at preview gate 1.
- The `35` counter ramp duration (1.00s) lands the lock exactly on the spoken "35" — but if Whisper's 16.05 is off by 50–100ms, the lock may feel late or early. Verify in Studio, nudge the ramp start time accordingly.
- The CTA `↓ comment` chip exists outside the prior reels' Law-9-strict pattern. Confirm read at preview — if it feels YouTuber-y or steps on the line, easy to remove.
- PDF page choice: Page 1 (Neural readout summary) is the chosen proof shot. Pages 2 (predicted retention) and 3 (brain-region activation) are alternative PNGs we can swap to if Page 1 feels generic at preview.
