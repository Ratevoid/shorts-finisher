# ShortsFinisher

**One command turns an AI-generated video into a publish-ready Short.**

AI video tools (Kling, Seedance, HappyWan, Muse Video, Runway…) hand you a raw clip: landscape, quiet, soft 720p, no captions. ShortsFinisher does the finishing pass in one command — locally, free, no API keys.

![Before / after](assets/before-after.gif)

```bash
python3 shorts-finisher.py my-clip.mp4 --srt my-clip.srt
```

```
ShortsFinisher report
  input: 1280x720, 10.1s
  output: 1080x1920, 10.1s
  loudness: -28.4 LUFS -> -13.8 LUFS (target -14)
  subtitles: 29 words burned in (karaoke)
  cover: my-clip.cover.jpg
  done in 38.9s -> my-clip.shorts.mp4
```

Every number in the report is measured, not promised: loudness is measured before *and* after with ffmpeg's EBU R128 `loudnorm`.

## What it does

| Step | Detail |
|---|---|
| 📐 9:16 reframe | Center-crop (`--fit crop`, default) or blurred-pad (`--fit pad`) to 1080×1920 |
| 🔊 Loudness | Two-pass EBU R128 normalization to **-14 LUFS** (YouTube/TikTok/Reels target), true-peak -1.5 dB |
| 💬 Karaoke captions | Word-by-word highlighted captions burned in, positioned above platform UI safe zones |
| ✨ Sharpen upscale | 720p → 1080p lanczos + unsharp, fixes the soft AI-video look |
| 🖼️ Cover frame | Extracts a cover JPG next to the output |

## Install

Requirements: Python 3.10+ and [ffmpeg](https://ffmpeg.org/download.html) (with libass — most builds include it).

```bash
git clone https://github.com/Ratevoid/shorts-finisher
cd shorts-finisher
python3 shorts-finisher.py your-video.mp4
```

Optional, for automatic transcription (word-level timestamps, runs locally on CPU):

```bash
pip install faster-whisper
python3 shorts-finisher.py your-video.mp4          # transcribes + burns karaoke captions
python3 shorts-finisher.py your-video.mp4 --model small --lang zh
```

No faster-whisper? Pass any `.srt` with `--srt`, or `--no-subs` to skip captions. Everything else still runs.

## Usage

```
shorts-finisher INPUT [-o OUTPUT] [--srt FILE] [--no-subs] [--fit crop|pad]
                  [--target-lufs -14] [--no-upscale] [--cover FILE]
                  [--model base] [--lang auto]
```

- `-o` output path (default: `INPUT.shorts.mp4`)
- `--fit pad` keep the whole frame with a blurred background instead of cropping
- `--target-lufs` change loudness target (e.g. `-16` for podcast-style)
- `--no-upscale` reframe at native resolution without sharpening upscale
- `--model` faster-whisper model size (`tiny`…`large-v3`); bigger = better captions, slower

## Use it from your AI agent

ShortsFinisher ships an Agent Skill ([`SKILL.md`](SKILL.md)). Drop this repo into your Claude Code / Codex / compatible agent's skills folder and just say:

> "Make this clip publish-ready" / "把这条视频做成能发的"

The agent runs the CLI and reports the measured numbers back to you.

## Honest limitations

- Caption quality depends on the whisper model size; `base` is fast but imperfect. Use `--model small` or larger for final publishes, or supply your own SRT.
- Sharpening is a classic ffmpeg filter, not an AI upscaler — it fixes softness, it doesn't invent detail.
- Center-crop can cut off subjects at frame edges; use `--fit pad` when the full frame matters.

## Contributing

Caption styles, platform presets (TikTok/Reels/Shorts safe zones), and language presets are all welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Small PRs merge fast.

## License

MIT — see [LICENSE](LICENSE).
