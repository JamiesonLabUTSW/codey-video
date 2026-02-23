# Architecture Overview

```mermaid
graph TD
    Plugin[.claude-plugin] --> Skills[skills/]
    Skills --> Scripts[scripts/]
    Scripts --> FFmpeg[ffmpeg]
    Scripts --> Whisper[Whisper (CPU)]
    Skills --> Resources[resources/models]
    subgraph Claude Code
        subgraph Haiku Sub‑Agent
            direction TB
            A[Run Bash -> TS script] --> B[Read temporary files]
            B --> C[Reason & answer]
        end
    end
```

## High‑level flow
1. **User invokes a skill** (`/codey-video:<skill> …`).
2. The skill’s `SKILL.md` tells a Haiku sub‑agent to run a Bash command that calls one of the TypeScript scripts under `scripts/`.
3. The script performs heavy‑weight work (ffmpeg frame extraction, Whisper transcription) and writes structured output (file paths, timestamps) to a temporary directory.
4. The sub‑agent reads those files with the **Read** tool, synthesises visual and audio information, and returns the final answer.

### Why this design?
* **Symlink sharing** – each skill symlinks to the single `scripts/` and `resources/` directories, guaranteeing that updates to preprocessing code instantly affect every skill.
* **Sub‑agent isolation** – heavy processing runs in a sandboxed sub‑agent with limited tool access, keeping the main agent lightweight and cost‑effective.
* **Node/TS stack** – avoids Python dependencies, leverages `execa` for robust subprocess handling, and works natively on macOS/Linux/Windows (with symlink support).

---
*Further details on each component are in the following docs.*
