# Reel 7 — blind-ai · BRIEF

## Identity
- **slug:** `blind-ai`
- **format:** 1080×1920 · 9:16 vertical · 30 fps · Mode 1 fullscreen face throughout
- **duration:** 27.08s (file-bound; Whisper transcript matches source)
- **intent:** technical-explainer reel — "I made AI blind." Applied a *modality lesion* to Qwen's vision pathways; recall jumped 72% → 98%. Neuroscience sensory-compensation framing.
- **series:** kickoff of a **new miniseries** (sensory-deprivation / neuroplasticity of AI). **No on-screen episode callout** (Tejas decision).
- **audience:** technical-curious AI/ML (LinkedIn, X, IG)

## Narration (from `transcript.json`, 97 words, 27.08s)
> I just made AI blind and the results are insane. When humans lose their sight, their bodies start compensating. They develop better hearing, sharper memory, and faster language processing. So I took **Qwen** and applied a **modality lesion** to its vision pathways. No prompting and no fine tuning. I intercepted the vision token stream and suppressed it during inference. The base model had a **72% recall**, the blind model a **98%**. It turns out the model was holding itself back with its own eyes. Follow if you want to see what happens when I give AI dyslexia.

## Talent footage
- `assets/talent.mp4` — **portrait phone recording pillarboxed into 1920×1080**: content region `crop=608:1080:656:0` (608-wide portrait centered between 656px black bars each side). h264 + AAC stereo 48k.
- Face-wrapper transform (exea pattern, NOT the landscape center-crop): `transform: scale(1.7778) translate(-656px, 0)` with `transform-origin: 0 0` — crops the bars and fills 1080×1920. Fine-tune the y-nudge at preview (exea needed -4px).
- Background is **bright** (cream wall, whiteboard, pennant). Mode-1 side+top vignette to sink the edges; all overlays carry their own dark shadcn-card fills so paper text reads against the bright face.
- Ken Burns: `scale 1.00 → 1.03` over 27.08s, ease `none`. Filter `contrast(1.06) saturate(1.05) brightness(0.97)`.

## Aesthetic — warm-mono / shadcn-modern (per `MOTION_PHILOSOPHY.md`)
- **Strict warm-mono.** Ivory `#fafaf6` on charcoal `#0f0f0e`. No hue. All color from `--tejas-*` tokens via `assets/brand-tokens.css`.
- **Geist Sans** (prose, hero, labels) + **Geist Mono** (stats, code, token cells, chips) — jsDelivr `geist@1.3.1`.
- **Mode 1 fullscreen face entire run** — additive overlays only. No PIP swap, no shaders, no whip pans, no chrome text, no stamp slams (spring-led only).
- **No outro CTA card** (Law 9) — "Follow…" lives in the voiceover.
- **No captions, no BGM, no grain** in this build — Tejas adds separately (matches kv-caching / dreamcue / exea).

## Pacing — PUSH DENSER (Tejas call)
- **7 bespoke overlay beats** over 27.08s (incl. a dedicated vision-token-suppression beat) ≈ one beat every ~3–4s through the body. Reads denser than the technical priors.
- Bare-face windows: open (0 → 0.45) · compensation lead-in (2.40 → 4.70, 2.3s breath) · CTA tail (~24.1 → end, ~3s) + small gaps between beats. ≈ **26% bare-face** — denser end of the band by design.
- All overlays additive on top of fullscreen face — face is hero entire run. Bespoke per beat (Law 8) — no templated badges.

## Hero artifacts
- **72% → 98% recall** — the hero stat. Side-by-side BASE vs BLIND comparison; 98 counts up and locks on the spoken word.
- **modality lesion** — bespoke clinical/architecture diagram: Qwen with its vision pathway struck through.
- **vision token stream** — token cells stream in then suppress to `∅` during inference (data-feel beat).
- **sensory-compensation triple** — hearing / memory / language sharpen on word landings.

## Asset inventory
- `assets/talent.mp4` — talent footage (in)
- `assets/brand-tokens.css` — token import shim → workspace `--tejas-*` ramp (in)
- `transcript.json` — Whisper word-level transcript (in)
- **No external imagery, logos, audio, or stock.** All overlay content hand-authored CSS / SVG / Geist text.

## Render contract checklist
- One paused GSAP timeline per composition on `window.__timelines["<id>"]`
- Anchor tween `tl.to({}, { duration: SLOT_DURATION }, 0)` ending every timeline (Law 10)
- No `Math.random()`, no `Date.now()`, no fetch
- `<video>` is `muted`; audio is a sibling `<audio>`; no `class="clip"` on `<video>`/`<audio>`
- Sub-compositions wired via `<template data-composition-src="…">` — auto-link to parent
- All color values reference `--tejas-*` tokens, no hex literals

## Render plan
- Draft: `npx hyperframes render --quality draft --output renders/blind-ai-draft.mp4`
- Final: `npx hyperframes render --quality standard --output renders/blind-ai-final.mp4`
- Two preview gates (Studio 3002 → eyeballed before any render; serve renders 8080 → eyeballed before final)
- Visual verification mandatory: ffmpeg-extract one frame per overlay landing word + transitions, Read every PNG before declaring the draft good
