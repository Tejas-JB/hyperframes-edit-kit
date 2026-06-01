# Reel 6 — exea · BRIEF

## Identity
- **slug:** `exea` (folder); on-screen wordmark says **exea** (lowercase), paired with the `/E/` mark
- **format:** 1080×1920 · 9:16 vertical · 30 fps · Mode 1 fullscreen face throughout
- **duration:** 27.18s (file-bound, Whisper duration matches source)
- **intent:** brand-reveal + open-call recruitment reel — introduce **exea** (AMD-backed cloud-compute platform) and drive "Comment exea" engagement
- **audience:** builders, researchers, indie AI/ML folks who have research ideas but lack funding/compute (LinkedIn, X, IG)
- **series fit:** standalone — not part of the neuroscience miniseries. New brand reveal.

## Narration (full, from `assets/transcript.json`)
> Research Lab put me on their advisory board before I could legally drink. And now I have more cloud compute than most AI startup[s].
>
> It's called exea and we have a direct line to AMD's cloud compute.
>
> And here's the thing, exea isn't just for me. We're actively looking for builders, researchers and anyone with an idea worth trying. We'll give you the team, the compute and everything else you need to make your idea come to life.
>
> So if you've ever had a research idea just sitting there because you didn't have the funding or the resources, this is your shot.
>
> Comment exea and we'll get you in.

## Sentence map (snapped to natural punctuation)
| ID | Window | Lead word t | Tail word | Notes |
|---|---|---|---|---|
| S1 | 0.01 → 3.34 | Research (0.01) | drink. (3.34) | Hook — credential ("advisory board" + age implied) |
| S2 | 3.34 → 6.06 | And (3.34) | startup. (6.06) | Cloud-compute scale flex |
| S3 | 6.10 → 9.18 | It's (6.10) | compute. (9.18) | **Brand reveal — exea + AMD** |
| S4 | 9.22 → 11.42 | And (9.22) | me. (11.42) | Pivot — "it's not just for me" |
| S5 | 11.42 → 15.42 | We're (11.42) | trying. (15.42) | **Audience — builders / researchers / anyone with an idea** |
| S6 | 15.42 → 19.90 | We'll (15.42) | life. (19.90) | Offer — team + compute + everything else |
| S7 | 19.90 → 25.32 | So (19.90) | shot. (25.32) | Empathy — "if you've ever had a research idea sitting there…" |
| S8 | 25.39 → 27.18 | Comment (25.39) | in. (27.18) | **CTA — Comment exea** |

## Talent footage
- `assets/exea.mp4` — iPhone vertical recording, stored as **1920×1080 landscape with content 608×1072 portrait centered between 656px black bars** on each side.
- Face-wrapper transform: `transform: scale(1.791) translate(-660.5px, -4px)` with `transform-origin: 0 0` — crops bars and fills the 1080×1920 canvas (slight horizontal overscan, dropouts < 5px each side).
- Background: bright kitchen, sunglasses on, shirtless. Workable on the face-mode-fullscreen treatment with Mode 1 vignette to focus center.

## Aesthetic — warm-mono / shadcn-modern (per `MOTION_PHILOSOPHY.md`)
- **Strict warm-mono.** Ivory `#fafaf6` on charcoal `#0f0f0e`. No hue anywhere.
- **Geist Sans + Geist Mono only.** No other families.
- **Mode 1 fullscreen face entire run** — additive overlays only. No PIP, no diagram-hero swap.
- **Spring motion** (`back.out(1.2–1.3)` in, `power2.in` out). No shader blocks, no whip pans, no chrome text.
- **No outro CTA card.** Per Law 9, the "Comment exea" line lives in the voiceover. The CTA prompt overlay is a *typographic emphasis on the line*, not a standalone end-card.
- **No grain in this build** (matches dreamcue's opt-out).
- **No captions / no BGM in this build** — Tejas handles separately, like past reels.

## Logo treatment — `/E/` mark (de-glossed, on-brand)
- Source PNG (`assets/exea-logo.png`) has a subtle radial glow. Per Tejas decision: **rebuild as inline paper-stroked SVG** — no gradients, no glow, fully warm-mono.
- Geometry: two outward-leaning slashes flanking a sans-serif capital E. 2px stroke, `--tejas-paper`, `stroke-linecap: round`.
- Paired wordmark: **`exea`** in Geist Sans 800, ~96–112px, `--tejas-paper`, `letter-spacing: -0.04em`.
- Treatment parallels dreamcue's AMD arrow-square — paper-stroked SVG is the system's brand-mark idiom.

## AMD treatment (callback to dreamcue)
- Reuse the dreamcue arrow-square inline SVG mark + `AMD` Geist Sans 800 wordmark + `MI300X · ROCm` Geist Mono subtitle (`--tejas-muted`, letter-spaced 0.18em). Strict warm-mono. Same DOM/CSS shape as `compositions/s1-amd.html` in the dreamcue project — copy and re-time.

## Overlay frequency / intensity profile
- **4 overlay segments** over 27.18s — roughly one segment every 6–7s. Restrained per "clean and effective, not crazy" mandate.
- **No stacked-slam hook** (vs dreamcue's 3-in-6.5s) — the line carries the credential alone, big bare-face open
- **Hero slam mid-reel**: exea wordmark + `/E/` mark on the word "exea" (6.76), with AMD mark fading in beneath on "AMD's" (8.12) — twin-mark beat, the brand-reveal moment
- **Audience triple-build**: BUILDERS · RESEARCHERS · IDEA on word landings 12.57 / 13.08 / 14.56 — three Geist Sans tags, additive (each holds through next), bottom-third
- **CTA prompt**: small "comment **exea**" chip with subtle pulse, lower-third, on the closing line (25.4 → 27.18). Not an end-card — an emphasis-prompt that exits with the audio
- Bare-face windows: 0–6.76 (6.76s hook), 9.18–12.5 (3.3s pivot), 15.4–25.4 (10.0s offer + empathy) — **~74% bare-face**, the densest "let the line breathe" profile of any reel in the system. By design — this is a brand reveal, not a technical explainer.
- All overlays additive on top of fullscreen face — face is hero entire run.
- **Excluded**: no "ADVISORY BOARD" credential chip, no age angle, no captions, no BGM, no grain, no end-card.

## Asset inventory
- `assets/exea.mp4` — talent footage (in)
- `assets/exea-logo.png` — source logo (reference only; we recreate as SVG)
- `assets/transcript.json` — Whisper word-level timestamps
- `assets/brand-tokens.css` — imports workspace `--tejas-*` ramp

## Open items to verify in preview
- Confirm face-wrapper transform crops the side bars cleanly with no visible edge — `scale(1.791) translate(-660.5px, -4px)`.
- Confirm vignette focuses the face given the bright kitchen background.
- Confirm `/E/` SVG geometry reads as the same mark as the supplied PNG.
- Confirm the AMD mark beneath the exea wordmark composes cleanly (vertical stack vs side-by-side — preview will tell).
