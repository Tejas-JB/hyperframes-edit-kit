# Reel 7 — blind-ai · STORYBOARD

**1080×1920 · 30 fps · 27.08s · Mode 1 fullscreen face throughout · warm-mono · no captions / no BGM / no grain**

Denser pacing (Tejas call): 6 bespoke overlay beats + end teaser, ~30% bare-face. All overlays additive on the fullscreen face. Each beat is its own sub-composition; face on track 0, audio last. Bespoke per beat (Law 8) — no templated badges.

## Layout constraint (Tejas call) — TOP BAND ONLY
**Every overlay is anchored to the clear top band above the head.** In the fullscreen-fill crop the hair-top sits at ≈ y520px, so the usable band is **y ≈ 60 → 480px** (top ~25% of the 1920 frame). No overlay drops below ~500px — the face (eyes/mouth, center) is never covered. The background up there is busy (pennant + whiteboard) so every card uses a **solid dark shadcn fill + blur** to cover it and hold paper text. Cards are compact (height ≤ ~430px).

## Timing table

| # | Comp file | Window (s) | Dur | Track | Lock word(s) | Beat |
|---|---|---|---|---|---|---|
| — | `index.html` face-wrapper + `<audio>` | 0 → 27.08 | 27.08 | 0 / 8 | — | Fullscreen face, Ken Burns 1.00→1.03, vignette |
| 1 | `s1-hook.html` | 0.45 → 2.40 | 1.95 | 1 | **blind** (0.61) | Hook word treatment + "results: insane" micro |
| 2 | `s2-compensation.html` | 4.70 → 8.00 | 3.30 | 2 | hearing 5.45 · memory 6.24 · language 7.16 | Sensory-compensation triple build |
| 3 | `s3-lesion.html` | 8.10 → 11.30 | 3.20 | 3 | Qwen 8.34 · modality lesion 9.25 · vision pathways 10.39 | Qwen vision-pathway diagram + lesion strike |
| 4 | `s4-noprompt.html` | 11.45 → 12.95 | 1.50 | 4 | no prompting 11.63 · no fine-tuning 12.42 | Mono constraint chip |
| 5 | `s5-suppress.html` | 13.25 → 16.10 | 2.85 | 5 | vision token stream 13.94 · suppressed 14.95 | Token cells stream → suppressed to ∅ |
| 6 | `s6-recall.html` | 16.55 → 21.10 | 4.55 | 6 | 72% 17.68 · 98% 20.32 | **BASE 72% vs BLIND 98%** — hero stat |
| 7 | `s8-teaser.html` | 25.80 → 27.00 | 1.20 | 7 | dyslexia 26.57 | Subtle "next ▸ AI dyslexia" mono chip |

*(Cut: former beat 7 insight pull-quote — the "holding itself back with its own eyes" line now plays over a bare-face breath into the CTA.)*

**Bare-face windows:** 0 → 0.45 (open) · 2.40 → 4.70 (2.30s, "they develop" breath) · 12.95 → 13.25 · 16.10 → 16.55 · 21.10 → 25.80 (4.7s — insight line + CTA tail over bare face) · 27.00 → end. ≈ 30% bare-face.

---

## Beat detail

### Beat 1 — HOOK · `s1-hook.html` (0.45 → 2.40)
*"I just made AI blind and the results are insane."*
- **Visual:** the word **BLIND** arrives big and centered-upper (Geist Sans 800, paper) as the spoken "blind" lands (0.61). A thin hairline rule draws under it; below, a small Geist Mono kicker `THE RESULTS ARE INSANE` fades in on "insane" (1.81), letterspaced, muted.
- **Motion:** BLIND `y:14→0, opacity:0→1`, `back.out(1.3)`, 0.32s; underline `scaleX:0→1` `expo.out` 0.18s on the word; kicker `power2.out` 0.18s.
- **Eases:** back.out(1.3) · expo.out · power2.out.
- **Exit:** `y:0→-8, opacity→0` `power2.in` 0.22s by 2.40 (fully gone before the compensation breath).

### Beat 2 — SENSORY COMPENSATION · `s2-compensation.html` (4.70 → 8.00)
*"They develop better hearing, sharper memory, and faster language processing."*
- **Visual:** small label `WHEN SIGHT IS LOST` (Geist Mono, muted, letterspaced) top, then three stacked rows build on their word landings — **HEARING** (5.45), **MEMORY** (6.24), **LANGUAGE** (7.16). Each is a shadcn card row (dark fill + zinc border + blur) with a thin leading tick that brightens muted→paper as it arrives. Additive — each holds through the next.
- **Motion:** rows `x:-12→0, opacity:0→1`, `back.out(1.2)` 0.30s, staggered to word times; leading tick `scaleX:0→1` expo.out.
- **Eases:** back.out(1.2) · expo.out · power2.out (label).
- **Exit:** whole card group `y:0→-8, opacity→0` power2.in 0.24s by 8.00.

### Beat 3 — MODALITY LESION · `s3-lesion.html` (8.10 → 11.30)
*"So I took Qwen and applied a modality lesion to its vision pathways."*
- **Visual:** a minimal architecture stack (dark shadcn card, upper-center): two input pathways → model node labeled **Qwen** (Geist Mono). The **vision** pathway is struck through with a paper hairline (a clean "lesion" cut) on "modality lesion" (9.25); the `[vision]` node dims to muted + a small `✕` lesion mark draws on it as "vision pathways" lands (10.39). Term callout `MODALITY LESION` (Geist Mono, letterspaced) anchors below.
- **Motion:** card `back.out(1.3)` 0.34s; Qwen node label brightens on 8.34; SVG lesion stroke draws via `strokeDashoffset` expo.out 0.4s on 9.25; vision node `color→muted` + `✕` pop `back.out(1.4)` on 10.39.
- **Eases:** back.out(1.3) · expo.out · back.out(1.4) · power2.in.
- **Exit:** `opacity→0, y→-8` power2.in 0.22s by 11.30.

### Beat 4 — CONSTRAINT CHIP · `s4-noprompt.html` (11.45 → 12.95)
*"No prompting and no fine tuning."*
- **Visual:** one slim Geist Mono chip, lower-center: `NO PROMPTING · NO FINE-TUNING` (paper on dark blurred pill, zinc border). Two halves arrive on their words (11.63 / 12.42) with the `·` separator already present.
- **Motion:** chip `y:10→0, opacity:0→1` back.out(1.2) 0.28s; second half word brightens muted→paper expo.out on 12.42.
- **Eases:** back.out(1.2) · expo.out · power2.in.
- **Exit:** `opacity→0` power2.in 0.20s by 12.95.

### Beat 5 — TOKEN SUPPRESSION · `s5-suppress.html` (13.25 → 16.10)  *(dense-ask beat)*
*"I intercepted the vision token stream and suppressed it during inference."*
- **Visual:** a single horizontal **token stream** — a row of ~8 small Geist Mono cells reading `[img]` (vision tokens) stream in left→right as "vision token stream" lands (13.94). On "suppressed" (14.95) each cell collapses in sequence to `∅` (paper→muted, scale 1→0.9, a thin strike line sweeps the row). A tiny `during inference` mono caption sits beneath, dim. Data-feel, not decorative.
- **Motion:** cells in: stagger 0.05s, `opacity:0→1, y:6→0` power2.out; suppression: stagger 0.045s `color→muted`, glyph swap to `∅`, strike line `scaleX:0→1` expo.out across the row.
- **Eases:** power2.out · expo.out · power2.in.
- **Exit:** row `opacity→0` power2.in 0.22s by 16.10.

### Beat 6 — RECALL: 72% → 98% · `s6-recall.html` (16.55 → 21.10)  *(HERO)*
*"The base model had a 72% recall, the blind model a 98%."*
- **Visual:** side-by-side comparison (MOTION_PHILOSOPHY §3.3 shape 3). Left card **BASE · 72%** (dim, zinc border). A `→` between. Right card **BLIND · 98%** (hero — paper fill, ink text). Left enters on "72%" (17.68); right enters on "98%" (20.32) and its number **counts up 72 → 98** (odometer feel, ~0.6s, tabular-nums) locking on the word. `RECALL` micro-label under both.
- **Motion:** left `y:14→0, opacity:0→1` back.out(1.3) 0.32s on 17.68; arrow draw expo.out; right card `back.out(1.3)` + count-up `power2.out`, small scale pulse 1→1.04→1 on lock.
- **Eases:** back.out(1.3) · expo.out · power2.out.
- **Exit:** hold through 21.10, then group `opacity→0, y→-8` power2.in 0.24s.

### Beat 7 — TEASER · `s8-teaser.html` (25.80 → 27.00)  *(top-band)*
*"…what happens when I give AI dyslexia."*
- **Visual:** a subtle **top-center** Geist Mono chip `next ▸ AI dyslexia` (dark blurred pill, zinc border) with a micro-bob on "dyslexia" (26.57), exits with the audio. A next-reel tease for the new miniseries, not a follow-CTA card — kept understated (Tejas: keep it).
- **Motion:** `opacity:0→1, y:8→0` back.out(1.2) 0.28s; micro-bob `y:0→-3→0` sine.inOut.
- **Exit:** `opacity→0` power2.in 0.20s by 27.00.

---

## Track map
```
[bg]      #root-bg                  ink + radial spotlight + side/top vignette
[track 0] face-wrapper > <video>    pillarbox→9:16 fill (scale 1.7778 translate(-656,0)), KB 1.00→1.03
[track 1] s1-hook                   0.45  → 2.40
[track 2] s2-compensation           4.70  → 8.00
[track 3] s3-lesion                 8.10  → 11.30
[track 4] s4-noprompt               11.45 → 12.95
[track 5] s5-suppress               13.25 → 16.10
[track 6] s6-recall                 16.55 → 21.10
[track 7] s8-teaser                  25.80 → 27.00
[track 8] <audio src="talent.mp4">   0     → 27.08
```

## Open items to confirm at preview
- Face-wrapper y-nudge (exea needed -4px) and vignette strength against the bright cream background.
- **Head clearance:** every overlay must sit in the y≈60→480 top band, clear of the hair-top (~520px). Verify at frame-check.
- 98% count-up lock landing exactly on the spoken "98" (20.32) — nudge ramp start if Whisper is off.
