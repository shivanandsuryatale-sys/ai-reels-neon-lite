---
name: "ai-reels-neon-lite"
description: "Starter version: makes a 9:16 Hindi/Hinglish reel in a Dark Neon Tech theme with a static character sticker, basic captions, and Playwright-to-FFmpeg rendering."
---

# ai-reels-neon-lite

Build a 9:16 dark neon tech explainer reel (starter edition). Reply in short Hinglish (Roman).

## 1. Flow
1. Topic: user's topic, or 4 options via AskUserQuestion. Default: step tutorial, 30-45 s.
2. Verify changeable facts with web search.
3. Script in Devanagari for TTS, shown as a screen/voiceover table. Wait for OK.
4. Voice: user attaches their final voiceover audio file. Do not spend TTS credits unasked.
5. Character: user attaches a single character PNG sticker (or use simple icon cards if missing).
6. Build HTML frames, render via Playwright + FFmpeg, and send final MP4.

## 2. Theme (720x1280, 30 fps)
- Background `#0a0d1f`; subtle dot grid `rgba(39,224,255,.22)`, 32 px; soft cyan/purple glow blobs.
- Cards: fill `#141a35`, 3 px `#27e0ff` border, 20 px radius.
- Text `#eef4ff`. Cyan `#27e0ff`, magenta `#ff3fd0`, purple `#8b5cff`, lime `#d9ff3f`.
- Dark text only on lime or cyan fills; white text on all others.
- Fonts: `baloo-2` (700/800), `kalam` (700), `space-mono`.

## 3. Layout & Basic Motion
- Step header: mono `// step N · name`, 48 px heading with one magenta word, top-right step badge.
- Content area (y 200-850): clean UI cards matching the spoken step.
- Static character sticker bottom-left (380 px tall) with gentle float; caption bubble bottom-right (`x392 w305 y990`, max 3 words).
- Basic fade/slide transitions between scenes. No watermark unless given.

## 4. Audio Timing & Render
- Use `ffmpeg silencedetect -35dB d=0.2` to split phrases and distribute caption timing proportionally by text length.
- One self-contained HTML page with deterministic `frame(t)` function (`audio_time = t - 0.2`).
- Capture JPEG frames via headless Playwright and encode with `ffmpeg -c:v libx264 -crf 20 -pix_fmt yuv420p` + AAC audio.
