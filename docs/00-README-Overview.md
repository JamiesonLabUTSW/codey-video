# Code‑Video Plugin – Overview

This repository provides a **Claude Code plugin** that adds three multimodal video‑analysis skills:

* **query‑video‑segment** – answer a question about a specific segment of a video (frames + audio).
* **generate‑video‑outline** – produce a timestamped chapter outline for the entire video.
* **generate‑transcript** – transcribe the audio track with timestamps.

All three skills share a common preprocessing stack implemented in **TypeScript** under `scripts/`:
* **ffmpeg** extracts frames.
* **Whisper** (via `@fugood/whisper.node`) transcribes audio.
* Results are cached in temporary directories and then fed to a lightweight Haiku sub‑agent for the final multimodal reasoning.

The plugin can be installed directly from this repository or via a local Claude Code marketplace (see `docs/08-Release-&-Marketplace.md`).

---
*For a deeper dive, see the subsequent documentation files in the `docs/` folder.*

