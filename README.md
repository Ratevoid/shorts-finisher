# ShortsFinisher 🎬

### Your AI video is not publish-ready. This fixes that in one command.

Kling / Seedance / HappyWan / Muse Video / Runway hand you a raw clip: landscape, quiet, soft 720p, no captions, no hook. **ShortsFinisher is the finishing pass** — locally, free, no API keys, every number measured.

![Before / after](assets/before-after.gif)

```bash
git clone https://github.com/Ratevoid/shorts-finisher && cd shorts-finisher
python3 shorts-finisher.py my-clip.mp4 --hook --compare --style hormozi
```

```
ShortsFinisher report
  input: 1280x720, 10.1s
  output: 1080x1920, 10.1s
  loudness: -28.4 LUFS -> -13.8 LUFS (target -14)
  subtitles: 29 words burned in (hormozi style)
  cover: my-clip.cover.jpg
  hook: best 3s is +35% energy vs average  5.5s-8.5s  peak 8.0s
  energy: ▂▁▄▄▄▅▃▅▆▃
  compare GIF: my-clip.shorts.compare.gif
  done in 47.4s -> my-clip.shorts.mp4
```

## ⚡ The killer features

**🎯 Hook Finder (`--hook`)** — Retention is decided in 3 seconds, but which 3? ShortsFinisher analyzes motion + audio energy per half-second, finds your highest-energy 3s window, reports how far above average it is (+35% above), prints the energy timeline, and grabs your cover frame from the peak moment. No guessing, no scrubbing.

**💬 4 caption styles (`--style`)** — word-by-word karaoke highlighting in `karaoke` / `hormozi` / `neon` / `minimal`, positioned above platform UI safe zones:

![Caption styles: karaoke, hormozi, neon, minimal](assets/styles.png)

**🪞 Compare GIF (`--compare`)** — every run can emit a shareable before/after GIF. Post it, show the diff, done.

## Everything else it does

| Step | Detail |
|---|---|
| 📐 9:16 reframe | Center-crop or blurred-pad to 1080×1920 |
| 🔊 Loudness | Two-pass EBU R128 to **-14 LUFS** (YouTube/TikTok/Reels), measured before *and* after |
| ✨ Sharpen upscale | 720p → 1080p lanczos + unsharp, fixes the soft AI-video look |
| 🖼️ Cover frame | From the energy peak with `--hook`, else a safe default |
| 🎙️ Auto captions | Optional local faster-whisper transcription, or pass any `.srt` |

## Install

Python 3.10+ and [ffmpeg](https://ffmpeg.org/download.html). That's it — stdlib only.

```bash
pip install faster-whisper   # optional, for auto transcription
python3 shorts-finisher.py your-video.mp4 --hook --compare
python3 shorts-finisher.py your-video.mp4 --srt subs.srt --style neon
python3 shorts-finisher.py your-video.mp4 --fit pad --target-lufs -16
```

## Use it from your AI agent

Ships an Agent Skill ([`SKILL.md`](SKILL.md)) for Claude Code / Codex / compatible agents:

> "Make this clip publish-ready" / "把这条视频做成能发的"

The agent runs the CLI and reports the measured numbers back.

## Honest limitations

- Hook energy = motion + audio loudness, not semantics. It finds *intense* moments, not *meaningful* ones.
- Sharpening is a classic ffmpeg filter, not an AI upscaler.
- Caption quality depends on whisper model size; `base` is fast but imperfect.

## Contributing

Caption styles and platform presets are the easiest first PRs — see [CONTRIBUTING.md](CONTRIBUTING.md). MIT licensed.
