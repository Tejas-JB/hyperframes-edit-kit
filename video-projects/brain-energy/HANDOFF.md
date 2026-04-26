# brain-energy — HANDOFF

The composition has been rebuilt in the new warm-monochrome / shadcn-modern aesthetic (see `MOTION_PHILOSOPHY.md` + `DESIGN.md` at the workspace root). All three sub-compositions are lint-clean. The remaining manual steps are yours:

## 1 · Background music

The root `index.html` has a BGM slot comment but no wired element yet. To add music:

### a. Drop in a track

Save your chosen track as `assets/bgm.mp3`.

### b. Trim to the body window

The hook ends at ~3.40s. Clip 33.77s of music starting at the track's "drop" or post-breakdown build:

```bash
ffmpeg -y -ss <drop-start-seconds> -i <raw-track> -t 33.77 -c:a libmp3lame -b:a 192k assets/bgm.mp3
```

### c. Wire audio + fade-in

In `index.html`, add near the VO `<audio>` element:

```html
<audio
  id="bgm-audio"
  data-start="3.40"
  data-duration="33.77"
  data-track-index="5"
  data-volume="0"
  src="assets/bgm.mp3"
></audio>
```

Inside the root script block:

```js
mainTl.to(
  "#bgm-audio",
  { attr: { "data-volume": 0.4 }, duration: 1.2, ease: "power2.in" },
  3.40,
);
```

`0.4` is a good "under voiceover" target. Adjust 0.25–0.55 depending on the track.

## 2 · Verification gates

1. `npx hyperframes lint` — zero errors expected.
2. `npx hyperframes preview` — open Studio, scrub every chunk boundary + each stat-reveal event. Confirm no chunks overlap, all three stats read cleanly.
3. `npx hyperframes render --quality draft --output renders/brain-energy-draft.mp4` — ~1-3 minutes.
4. Frame verification — pull frames at `0.56, 3.40, 4.47, 11.00, 14.72, 22.24, 26.14, 33.80` via `ffmpeg -ss <t> -i renders/brain-energy-draft.mp4 -frames:v 1 renders/frames/t<t>.png`, `Read` each PNG, verify no cropping / overflow / blank frames.
5. Preview the rendered MP4 at `http://localhost:8080/...` via `npx serve renders -p 8080 -n`.
6. Sign off.
7. `npx hyperframes render --quality standard --output renders/brain-energy-final.mp4`.

## 3 · What changed from the previous build

- Palette: violet/amber → warm monochrome (ivory on charcoal)
- Fonts: Inter/JetBrains Mono → Geist Sans/Geist Mono
- Captions: karaoke-word-pop with overlapping lines → phrase chunks, one at a time, clean non-overlapping exits
- Overlays: hook pulse + stat chips + outro CTA → inline keyword emphasis (in captions) + bespoke stat reveals (lightbulb · comparison · BILLIONS pullout), no pulse, no outro card
- Face grading: contrast 1.08 → 1.06, saturate 1.06 → 1.05 (warm canvas already lifts shadows)
- Root bg: violet radial → warm ink + soft spotlight
