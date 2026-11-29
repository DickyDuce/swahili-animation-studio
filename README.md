# Swahili Animation Studio

A script-to-video pipeline for **animated marketing shorts in Swahili** (and other languages). One business idea goes in. A finished 60-second vertical video comes out: script, voice timing, 3D scenes, captions, original music, QA and phone-safe exports.

Built and used to produce the animated TikTok/Instagram series for my AI automation business in Mombasa, Kenya.

> This repo is a showcase. The full source is private.

## Demo

**"Saluni Inayopoteza Wateja Usiku"** (*The salon that loses customers at night*): a salon owner loses bookings because she can't answer WhatsApp while working. An AI assistant fixes it.

- 15 s Story cut: [`media/01-saluni-story-15s.mp4`](media/01-saluni-story-15s.mp4)
- Full short: 71 s, 17 shots, 6 sets, narrated in Swahili

| | | |
|---|---|---|
| ![Salon](media/carousel-1.jpg) | ![Matatu stage](media/street-stage.jpg) | ![AI fix](media/carousel-3.jpg) |

## What it does

```
idea ─► script ─► voice ─► word timings ─► 3D scenes ─► soundtrack ─► render ─► QA ─► exports
        (8-beat     (own     (whisper.cpp,    (three.js in   (synthesized   (Remotion)  (frame-by-  (final, 15 s Story
        formula)    voice)   aligned to the   Remotion)      Afro beat +                frame)      cut, carousel, cover)
                             approved script)                SFX + mix)
```

- **Story layer:** an 8-beat script formula for business shorts (hook, escalation, "unaona" analogy, the fix, payoff), with English glosses for non-Swahili reviewers.
- **Voice timing:** whisper.cpp word timestamps, aligned letter by letter to the approved script, so the captions always use the script's spelling. Handles multi-part recordings (overlap detection + stitching with room tone). Works for any language written with spaces between words.
- **Scenes:** flat 2D cartoon characters drawn in Canvas2D, placed in a painted 3D world with ink outlines, thin-lens depth of field, bloom and a colour grade. Deterministic frames, rendered headless with Remotion.
- **Captions:** one word at a time, timed to the voice.
- **Sound:** an original light Afro beat (log drum, shaker, marimba, kalimba) and SFX, synthesized with numpy/scipy, ducked under the voice, mastered to -14 LUFS. No samples, no copyright claims.
- **QA + exports:** per-frame checks (black/white/frozen/pop frames, loudness), contact sheets, a 15 s Story cut, carousel stills, and yuv420p/faststart re-encodes that play on every phone and in VLC.
- **Human checkpoints:** script, voice, stills and final video each need approval before the next stage.

## Stack

TypeScript · React 19 · Remotion 4 · three.js / React Three Fiber · postprocessing · Python (numpy, scipy, Pillow) · whisper.cpp · ffmpeg

## Results

- Short 01 produced end to end on an entry-level laptop (4 threads, 4 GB RAM): ~2 h overnight render at 720x1280.
- Reusable world and cast: new shorts reuse sets and characters, so the expensive part is done once.

## Contact

Want animated shorts for your business, or a pipeline like this built for your team? Open an issue or reach me through my GitHub profile.
