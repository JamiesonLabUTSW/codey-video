# Scripts Reference

## extract-frames.ts

```text
Usage: npx tsx extract-frames.ts <video-path> <start-time> <end-time> [--count N]
```

* **Purpose** – Extracts video frames (default 1 fps) or a specific number of frames (`--count`).
* **Key options**
  * `--count N` – request exactly N frames uniformly spaced over the interval.
  * `start-time` / `end-time` – seconds or `MM:SS` format.
* **Important implementation notes**
  * FPS is calculated as `count / duration` when `--count` is used.
  * Frames are resized to max width **1568 px** and converted to **WebP (quality 80)**.
  * Temporary directory is created via `fs.mkdtemp` and cleaned up on error.

---

## transcribe.ts

```text
Usage: npx tsx transcribe.ts <video-path> <start-time> <end-time>
```

* **Purpose** – Extracts the audio segment, runs Whisper transcription, returns timestamped text.
* **Key options** – None beyond the three positional arguments (times can be `MM:SS`).
* **Implementation highlights**
  * Audio is extracted to a 16 kHz mono WAV to satisfy Whisper.
  * Model discovery order: `base.en.bin → base.bin → tiny.en.bin → tiny.bin → small.en.bin → small.bin`.
  * Timestamps are formatted as `mm:ss.s` and offset by the segment start.
  * Handles missing audio streams (`NO_AUDIO_STREAM`).

---

## get-duration.ts

```text
Usage: npx tsx get-duration.ts <video-path>
```

* **Purpose** – Prints the duration of a video (seconds, one decimal place).
* **Implementation** – Wrapper around `ffprobe`.

---

## download-whisper.js

```text
Usage: npm run download-whisper <model-name>
```

* **Purpose** – Downloads a Whisper model from Hugging Face into `resources/models/`.
* **Supported models** – `base.en`, `base`, `tiny.en`, `tiny`, `small.en`, `small`.
* **Implementation** – Uses `node-fetch` to download the `.bin` file and stores it under `resources/models/`.

---
*All scripts require Node 18+, `ffmpeg`/`ffprobe` installed on the system.*
