# brain-energy — STORYBOARD

1080×1920 · 30fps · **37.17s** total.  Face stays FULLSCREEN the entire time.

## Narration (full)

> "Your brain **mogs** every single computer in terms of energy efficiency. Your brain runs at about **20 watts**. That's like a dim light bulb — even less than an iPhone charger. To do what your brain does in a single conversation, AI takes about **20 kilowatts**. But the thing that keeps researchers up is that we don't actually know **why** the brain is as efficient as it is. We just know that it does something **fundamentally different** than every other computer on the planet. AI companies are spending **billions of dollars** trying to bridge this gap. But the answer to this may actually lie in your **skull**. I'm a CS student at **CMU**, and I'm obsessed with this problem. So I'm building a way to copy exactly what the brain does and publishing all of it. If you want to build something along with me that helps save the planet — follow along for more."

## Act map

| Act | Window | Role |
|---|---|---|
| **Hook** | 0.00 – 3.50s | "Your brain mogs every single computer in terms of energy efficiency." One sentence, attention grab. |
| **Body** | 3.50 – 26.60s | The case: stats (20W vs 20kW), mystery (why?), stakes (billions), answer (skull). |
| **Outro** | 26.60 – 37.17s | "I'm a CS student, obsessed, building in public. Follow along." |

## Overlay events (the full list — eight total)

| # | t-start | t-end | Pattern | Content | Ease |
|---|---|---|---|---|---|
| 1 | 0.56 | 0.85 | Keyword underline | under **"mogs"** in caption line — electric purple gradient sweep | `power2.out` in, `power2.in` out |
| 2 | 3.40 | 3.80 | Hook-end pulse | horizontal glow sweep (left→right, `--brain-pulse` → transparent), 0.4s, marks hook→body cut | `power3.in` |
| 3 | 4.47 | 7.60 | Stat chip (top-right) | **"20 W"** big, mono-font, amber border, backdrop-blur | `back.out(1.3)` in, `power2.in` out |
| 4 | 11.00 | 13.20 | Stat chip (top-right) | **"20 kW"** replaces the previous chip, value in amber, small delta arrow "×1000" under it | `back.out(1.3)` in, `power2.in` out |
| 5 | 14.72 | 15.90 | Keyword underline | under **"why"** in caption line | `power2.out` in, `power2.in` out |
| 6 | 22.24 | 24.40 | Stat chip (top-right) | **"$BILLIONS"**, amber, with tiny "// on AI infra" label in mono | `back.out(1.3)` in, `power2.in` out |
| 7 | 26.14 | 27.30 | Keyword underline | under **"skull"** in caption line — the payoff word | `expo.out` in, `power2.in` out |
| 8 | 33.80 | 37.17 | Outro CTA card | lower-third, "Building a brain-efficient AI →  @tejasjb" (placeholder — confirm in HANDOFF.md), 4.2s hold to end | `expo.out` in, no exit |

**Nothing else.** No stamps, no X-slashes, no shader transitions, no emoji pops.

## Layer stack (by track index)

```
track 0 — face-wrapper + <video>        fullscreen, Ken Burns 1.00 → 1.03 over 37.17s
track 1 — compositions/overlay.html     eight events above
track 2 — compositions/captions.html    karaoke word-pop
track 3 — compositions/grain-overlay.html   subtle 3/5/7px noise, mix-blend overlay, alpha 0.015–0.03
track 4 — <audio id="vo">                VO from brainenergy.mp4, volume 1.0
track 5 — <audio id="bgm">               empty slot, volume 0 (user fills later)
```

## Caption-underline coupling

Because the underline (#1, #5, #7) must sit directly under specific caption words, the underline animations live **inside `overlay.html`** but reference word IDs emitted by `captions.html` in the DOM. `captions.html` assigns every word a deterministic id of the form `cap-w-<segIdx>-<wIdx>`. `overlay.html` queries those by absolute position at render time (frozen in a `tl.set()` at the event start).

If word-rect lookup feels fragile: the fallback is to position the underline at a fixed x/y inside `overlay.html` based on visual inspection of the draft render, then iterate. The karaoke color pop (cyan→amber in captions.html) already emphasizes the word on its own — the underline is an extra beat of emphasis on the three payoff words, not a correctness requirement.

## Hook-end pulse spec (event #2)

```
div.pulse-sweep (position: absolute; top: 0; left: -20%; width: 140%; height: 100vh;
                 background: linear-gradient(90deg, transparent 0%, var(--brain-pulse) 35%,
                             rgba(255,255,255,0.5) 50%, var(--brain-pulse) 65%, transparent 100%);
                 opacity: 0.55; mix-blend-mode: screen; filter: blur(40px);)

gsap.fromTo(sweep,
  { xPercent: -100, opacity: 0 },
  { xPercent: 100, opacity: 0.55, duration: 0.4, ease: "power3.in",
    onComplete: () => gsap.to(sweep, { opacity: 0, duration: 0.2 }) });
```

Lands 0.04s after "efficiency." ends and 0.11s before "Your" of next sentence — fills the micro-pause.

## Outro CTA card spec (event #8)

```
position: absolute; bottom: 260px; left: 60px; right: 60px;
padding: 40px 48px;
background: linear-gradient(135deg, rgba(26,11,61,0.72), rgba(61,26,107,0.72));
backdrop-filter: blur(14px) saturate(1.1);
border: 1px solid rgba(196,181,253,0.35);
border-radius: 28px;
text-align: center;
font-family: var(--font-display);

Line 1 (chrome, 44px, weight 700):  "Building a brain-efficient AI"
Line 2 (amber, 32px, weight 700, mono):  "→  @tejasjb"
```

@handle is a placeholder. **User confirms in HANDOFF.md before final render.**
