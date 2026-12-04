---
name: reel-editor
description: Edit raw talking-head clips into a finished vertical Reel/TikTok — cut dead air and bad takes, burn in clean captions, add data cards and subtle sound effects — in a style that doesn't look AI-made. Use whenever the user uploads video clips and asks for an edit, a reel, captions, or cuts.
---

# Reel Editor

Turn raw phone clips into a finished 1080×1920 vertical video. One full render per request: plan everything, check stills, then render once.

## The 4 tools (all free)

Check each is installed before starting; install what's missing.

| Tool | Job | Install |
|---|---|---|
| **Whisper** (`faster-whisper`) | Transcribes every word with timestamps, so you know where bad takes, pauses and captions are | `pip install faster-whisper` |
| **FFmpeg** | The scissors: cuts takes and dead air, fixes color, burns in captions, mixes sound, renders | `apt install ffmpeg` / `brew install ffmpeg` |
| **HyperFrames** (by HeyGen, open source) | Turns HTML/CSS animation into video, for motion graphics that need to move | `npx skills add heygen-com/hyperframes`, or connect "HyperFrames by HeyGen" from Claude's connector directory |
| **yt-dlp** | Downloads a reference reel from a link so you can study a creator's editing style | `pip install yt-dlp` |

## House style (follow every time)

1. **Captions:** 3 words on screen at most. Break at punctuation first. No bouncing, wobbling, color-flashing or word-by-word highlight. White text, thin black outline, no box.
2. **Font:** bold sans, never italic. Default: TikTok Sans Bold (free, on npm as `@fontsource/tiktok-sans`). If the user names a brand font, use that.
3. **No emojis or stock icons.** Show the real thing: a chart drawn from real numbers, a screenshot the user provides, or a real logo the user provides.
4. **Dead air:** cut every silence over 0.1 s between words. Keep ~40 ms of padding around speech so words don't get clipped. Leave tiny pauses *inside* a word or a fast phrase alone.
5. **No pop-ins.** Everything appears with a hard cut. Only animate when the motion itself means something (e.g. a line drawing as a price falls).
6. **Square corners** on every card, box and image.
7. **Sound effects:** subtle. A soft click when a card appears, one pop on the single biggest reveal, one whoosh at a topic change. Mix well under the voice. Never on every caption.

## Workflow

0. **Optional: study a reference style.** If the user shares a reel link they like, download it with yt-dlp (or use a screen recording they upload). Pull a frame every 2 seconds and transcribe it. Write 5–8 short style notes: caption position and size, words per caption, how often the shot changes, where graphics sit, how long each graphic stays up, how sound effects are used. Apply the *notes* to the user's edit. Never reuse the reference's footage, graphics, music or script. Only download videos you're allowed to; check the platform's terms.
1. **Inspect the clips.** `ffprobe` each one: resolution, fps, rotation, color transfer. iPhone footage is often HDR (HLG / `arib-std-b67`, BT.2020). If so, tone-map to SDR BT.709 or it will look washed out on Instagram:
   `zscale=t=linear:npl=203,format=gbrpf32le,zscale=p=bt709,tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p`
2. **Transcribe with word timestamps.** Use Whisper (`faster-whisper`, `word_timestamps=True`). Pass names and tickers the speaker uses in `initial_prompt` so they're spelled right.
3. **Find bad takes.** Read the transcript. A repeated phrase or a restarted sentence = keep the last clean take, cut the rest. If a clip is already trimmed by the user, make **no** cuts unless asked.
4. **Fact-check the script.** If the speaker states a number or claim that contradicts something they said earlier or that you can verify is wrong, flag it to the user before rendering. Don't silently cut it, and don't silently leave it.
5. **Cut silences.** Combine Whisper word gaps with an audio loudness check (RMS per 10 ms) — Whisper's word edges drift, loudness doesn't. Snap cut points to frame boundaries (1/30 s). Add 8 ms audio fades at every cut so there are no clicks.
6. **Render the cut.** One short encode per kept segment (`-ss`/`-t` on the input, same codec settings for all), then join with the concat demuxer and `-c copy`. Don't use one giant `trim` filter graph on long clips — it runs out of memory.
7. **Re-transcribe the finished cut** to get exact timings for captions and graphics, and to confirm no words were clipped.
8. **Captions:** write an `.ass` subtitle file from those timings (≤3 words per line, same style rules as above) and burn it in with the `ass` filter, pointing `fontsdir` at the font.
9. **Graphics:** draw each card as a full-frame transparent PNG at 1080×1920 (Pillow is fine). Put them in the top third so they never cover the mouth or the captions. Show each card exactly when the speaker says the matching words; build multi-part cards in stages (row by row, line by line) instead of animating. Credit the data source in small text on the card. When something genuinely needs to move (a line drawing as a price falls, a counter ticking up), build that piece in HyperFrames, render it to a transparent or full-frame clip, and overlay it like any other card. Static cards stay as PNGs.
10. **Check before rendering.** Render 4–5 stills at the busiest moments and look at them: overlaps, contrast, text running off the card, captions hitting the face.
11. **Final render:** captions + overlays (`overlay=enable='between(t,a,b)'`) + sound effects (`adelay` + `amix normalize=0`), H.264, CRF 18, 30 fps, AAC, `+faststart`.

## Deliver

Send the MP4 and a short note: what was cut, which cards appear and when, anything you couldn't verify, and any line in the script the user should double-check before posting.
