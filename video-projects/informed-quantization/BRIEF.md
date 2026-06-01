# Reel 4 — INT4 Quantization · BRIEF

## Identity
- **slug:** `informed-quantization` (folder); on-screen copy says **INT4**
- **format:** 1080×1920 · 9:16 vertical · 30 fps · Mode 1 fullscreen face throughout
- **duration:** 59.16s (file-bound; Whisper transcript reports 61.06s — last 3 words "for more" may be slightly clipped in source recording, verify in preview)
- **intent:** technical-explainer reel, second in a miniseries on neuroscience-inspired AI energy efficiency
- **audience:** technical-curious AI/ML readers (LinkedIn, Twitter/X, IG)

## Talent footage
- `assets/talent.mp4` (was `Reel 3.mp4` at workspace root, moved into project)
- 1920×1080 landscape, h264+aac, ~135MB
- Crop to 9:16 via face-wrapper transform: `scale(1.7778) translate(-1166.5, 0)` — same pattern as kv-caching project

## Aesthetic — warm-mono / shadcn-modern
- Tokens: `--tejas-*` ramp imported via `assets/brand-tokens.css` → `../../../assets/brand-tokens.css`
- Typography: Geist Sans (prose, hero, slams) + Geist Mono (code, stats, labels) — jsDelivr `geist@1.3.1`
- Motion: spring-led — `back.out(1.3)` enters · `power2.in` exits · `expo.out` for hero reveals · `power2.out` utility · `sine.inOut` ambient
- No shaders, no chrome gradients, no whip-streaks, no outro CTA card
- Grain at ~1.5% opacity over the full reel

## Audio
- Single VO track from `assets/talent.mp4` (delivered with the recording)
- No captions on this reel (matches kv-caching pattern — face + voice carry the line)
- BGM deferred — Tejas adds separately (no `<audio id="bgm">` slot in this build)

## Overlay frequency / intensity profile
- **6 overlay segments + grain** over 59.16s — roughly one segment every 8–10s
- Bare-face windows: S7 bridge (31.6 → 38.5, ~7s) and the entire closer (49.4 → 59.2, ~10s)
- Carries forward kv-caching's intensity and frequency without copying its shapes or timepoints
- All overlays additive on top of fullscreen face — face is hero entire run

## Asset inventory
- `assets/talent.mp4` — talent footage (in)
- `assets/brand-tokens.css` — token import shim (in)
- `assets/talent.json` (will not be auto-generated; transcript at project root, see below)
- `transcript.json` — word-level transcript at project root (in)
- **No external imagery, logos, audio, or stock assets needed.** All overlay content is hand-authored CSS / SVG / Geist text.

## What's actually built in this pass
- Root `index.html` with face-wrapper landscape→9:16 crop, Ken Burns 1.0 → 1.03 over 59.16s, 8 sub-composition slots wired
- 6 overlay sub-compositions + 1 grain sub-composition under `compositions/`
- No `compositions/components/` — no installed catalog blocks
- Lint clean before any render

## Layer stack (track indices)
```
[bg]      #root-bg                  ink + radial spotlight
[track 0] face-wrapper > <video>    landscape→9:16 crop, Ken Burns 1.0→1.03 over 59.16s
[track 1] s1-credential             2.0   →  6.0    NeurIPS wordmark slam
[track 2] s1-stat-10x               7.7   → 10.5    "10×" hero stat
[track 3] s2-resolution             11.0  → 22.8    Brain/AI dual-card resolution comparison
[track 4] s3-code                   24.5  → 30.7    GPTQ Hessian-informed code snippet
[track 5] s4-biomimicry             30.4  → 31.7    Brain → OpenAI rosette morph + BIOMIMICRY label
[track 6] s5-power                  38.5  → 43.0    nvidia-smi 87W → 42W card
[track 7] s6-asymmetric             43.2  → 49.4    52% / 2.5% asymmetric delta card
[track 8] grain-overlay             0     → 59.16   ~0.8% film grain (subtle, can be dropped at preview)
[track 9] <audio src="talent.mp4">  0     → 59.16
```

## Determinism + render contract
- One paused GSAP timeline per composition on `window.__timelines["<id>"]`
- Anchor tween `tl.to({}, { duration: SLOT_DURATION }, 0)` at end of every timeline (Law 10)
- No `Math.random()`, no `Date.now()`, no fetch
- `<video>` is `muted`; audio is sibling `<audio>`
- No `class="clip"` on any `<video>` or `<audio>` element
- Sub-compositions wired via `<template data-composition-src="…">` — auto-link to parent

## Render plan
- Draft: `npx hyperframes render --quality draft --output renders/informed-quantization-draft.mp4`
- Final: `npx hyperframes render --quality standard --output renders/informed-quantization-final.mp4`
- Two preview gates (Studio at port 3002 → eyeballed before any render; serve renders at port 8080 → eyeballed before final)
- Visual verification mandatory: ffmpeg-extract one frame per overlay landing word + transitions, Read every PNG in context before declaring the draft good
