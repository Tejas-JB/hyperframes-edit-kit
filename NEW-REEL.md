# NEW REEL — Kickoff Protocol

> **Trigger:** Run `/new-reel` (or paste/@-mention this file) right after dropping a raw talking-head `.mp4` at the workspace root.
> **Goal:** Contextualize on this workspace + the recent reels, then immediately drive `make-a-video` → `short-form-video` to a finished 9:16 reel. One light confirmation checkpoint, then go.

You are starting a **new Instagram Reel** in Tejas's personal AI/ML series. Follow this protocol top-to-bottom. Do **not** skip the preview/verification gates the skills enforce.

---

## Step 1 — Contextualize (read before anything else)

Read these in order. They define the workspace, the aesthetic, and — most importantly — the **edit/overlay frequency and intensity baseline**:

1. `CLAUDE.md` — workspace rules, render contract, skill table (already in context; skim for the render contract).
2. `MOTION_PHILOSOPHY.md` — the canonical aesthetic. **Read §0 (10 Laws) and §4 (pre-flight checklist) in full**, every time. This is non-negotiable discipline.
3. The **baseline reels** — read each one's `BRIEF.md` **and** `STORYBOARD.md`:
   - `video-projects/dreamcue/`
   - `video-projects/informed-quantization/`
   - `video-projects/kv-caching/`
4. **Auto-glance for newer work:** `ls -t video-projects/` — if any reel folder is *more recently modified* than the three above, read its `BRIEF.md` + `STORYBOARD.md` too. The baseline should reflect the latest finished work, not a frozen list.

Awareness (don't read end-to-end, just know they exist and use them when building):
- `/tejas-captions` — phrase-chunk caption system (Geist card, muted→paper active word).
- `/tejas-overlays` — overlay primitives + bespoke stat-reveal gallery.

---

## Step 2 — Internalize the baseline (the whole point of this prompt)

The three reels above (plus anything newer) are the **gold standard for how busy a reel should feel** — specifically:

- **Edit frequency** — how often the on-screen composition changes.
- **Overlay frequency** — how many beats get a graphic overlay (code block, stat reveal, screenshot, diagram, receipt, etc.) vs. plain face.
- **Overlay intensity** — how loud/animated each overlay is.

**Match the *intensity and frequency*, not the specific edits.** Do **not** copy the exact overlays, scene order, or animation choices from those reels — each new reel earns its own bespoke beats (MOTION_PHILOSOPHY §3.3: stat reveals are designed per-beat, never templated). The baseline is a *calibration*, not a template.

**You can dial it up or down for this reel** — denser, sparser, punchier, calmer — whatever the content wants. When in doubt, land near the baseline. Confirm the pacing intent in Step 4.

### Pre-decided constants (these are the same every reel — **do NOT re-ask them** in the interview)

| | |
|---|---|
| **Intent** | Instagram Reel — short-form vertical, personal channel |
| **Audience** | AI/ML curious · builders-in-public · Tejas's followers |
| **Dimensions / fps** | 1080 × 1920 (9:16) · 30 fps |
| **Format** | Talking-head, fullscreen face the whole time (MOTION_PHILOSOPHY Mode 1). Center-crop the native 1920×1080 with a `translate + scale` transform. Subtle Ken Burns (~`scale 1.00 → 1.03`), filter `contrast(1.06) saturate(1.05) brightness(0.97)`. |
| **Aesthetic** | warm-mono / shadcn-modern per `MOTION_PHILOSOPHY.md`. **No hue** — accents move on brightness/weight/scale. Geist Sans (prose) + Geist Mono (code/stats). Paper `#fafaf6`, ink `#0f0f0e`, zinc ramp. Film grain ≤ 1.5%. Spring-led motion. **No shader blocks, no whip-pans, no chrome gradients, no stamp slams.** |
| **Overlays** | Bespoke per beat via `/tejas-overlays`. Subtle (see saved feedback): fullscreen face + captions + ambient + corner chips + designed stat/code/screenshot beats. |
| **Duration** | Locked to the delivered audio — comes from the transcript, not a guess. |
| **Structure** | Rule-of-threes: hook ≈ 15–20% · body ≈ 55–65% · outro ≈ 20–25% with a breathing tail. **No outro card** — CTA is delivered in the voiceover. |

Because the format is always 9:16 talking-head, `make-a-video` will hand off to `/short-form-video` at its Gate 5 — expect that and let it.

---

## Step 3 — Find the dropped reel

The raw recording is the **most recently added video file at the workspace root** (`*.mp4` / `*.mov`). Run `ls -t *.mp4 *.mov` at the root and take the newest. Ignore the older source files already there (`Dreamcue.mp4`, `Exea.mp4`, `Presonance Reel.mp4`, `blindAudio.mp4`, etc.) unless they're clearly the new drop.

If it's ambiguous which file is the new one, ask.

---

## Step 4 — Confirm, then go (one checkpoint)

Post a **3–4 line summary**, then proceed without waiting for a long back-and-forth:

1. **Baseline understood** — one line on the edit/overlay cadence you're calibrating to (cite the reels you read).
2. **Video found** — the filename you'll use as talent, and the proposed project slug (`video-projects/<kebab-slug>/`).
3. **What you still need** — the small set of *per-video* questions below.

Then immediately:

- **Transcribe** the dropped video: `npx hyperframes transcribe <root-video> --model small.en --json` → this gives word-level timestamps and locks the duration. Re-stage the video into `video-projects/<slug>/assets/talent.mp4`.
- **Invoke `/make-a-video`** and run its gates — but skip the pre-decided constants above; only ask the genuinely new things:
  - **Topic framing** — what's the core idea / the one-sentence hook? (you'll infer most of this from the transcript — confirm, don't interrogate)
  - **Series role** — standalone, or part of the brain-efficient-AI series? Reel number?
  - **Pacing dial** — match the baseline cadence, or push it denser / pull it sparser this time?
  - **Captions + BGM scope** — build phrase-chunk captions (`/tejas-captions`) and a music bed this pass, or is Tejas handling those separately? (kv-caching left both to Tejas; dreamcue/quantization may differ — ask.)
  - **Hero assets** — any specific stats, code snippets, screenshots, diagrams, or b-roll this reel needs? (drives the bespoke overlay beats)
- Then **propose the STORYBOARD** (beat table + per-beat overlays calibrated to the baseline), iterate with Tejas, and build.

---

## Step 5 — Build discipline (don't let the skills' gates slip)

`make-a-video` + `short-form-video` own the build, but hold these hard gates:

1. `npx hyperframes lint` — zero errors before any preview.
2. **Studio preview (Gate 1)** — `npx hyperframes preview` in background; hand Tejas the localhost URL (+ per-comp URLs) and **wait for explicit sign-off** before any render.
3. **Draft render + frame verification** — extract a frame at every beat boundary and **`Read` every PNG** (cropped face? right face-mode? captions readable/on-brand? overlay lands on the right word? no overflow/blank frames?). Never claim done without looking.
4. **MP4 preview (Gate 2)** — `npx serve renders -p 8080 -n`, hand Tejas the URL, **wait for sign-off** on motion + audio sync.
5. **Final render** — `npx hyperframes render --quality standard --output renders/<slug>-final.mp4`. Report the path.

Work **inside the project folder** (`cd video-projects/<slug>`) for every CLI command. Never put `index.html` or `assets/` at the workspace root.

---

**Start now: Step 1.**
