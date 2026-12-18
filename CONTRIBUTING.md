# Contributing to ShortsFinisher

Small PRs merge fast. Good first contributions:

- **Caption styles** — new ASS style presets (font, colors, highlight, position)
- **Platform presets** — safe-zone margins / loudness targets for TikTok, Reels, Shorts, Bilibili, Xiaohongshu
- **Language presets** — whisper model + font recommendations per language
- **Bug fixes** — especially ffmpeg filtergraph edge cases on Windows/macOS

## Ground rules

1. **Stdlib + ffmpeg only** for the core CLI. Optional features may use optional dependencies (like faster-whisper) but must degrade gracefully when they're missing.
2. **Measured, not promised.** If your change affects loudness, resolution, or captions, the report output must still print real measured numbers.
3. Keep it one file (`shorts-finisher.py`) unless there's a strong reason to split.
4. Test with a real clip before opening the PR and paste the report output in the PR description.

## Dev setup

```bash
git clone https://github.com/Ratevoid/shorts-finisher
cd shorts-finisher
python3 shorts-finisher.py demo/demo-input.mp4 --srt demo/demo.srt
```

No build step, no dependencies to install (ffmpeg aside).
