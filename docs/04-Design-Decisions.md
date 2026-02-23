# Design Decisions

## Symlink‑Based Sharing

* **Why**: Avoids duplication of `scripts/` and `resources/` across each skill. A single source of truth means any bug‑fix or feature addition instantly propagates to all skills.
* **How**: Each skill directory contains symlinks:
  ```
  scripts -> ../../scripts
  resources -> ../../resources
  ```
* **Cross‑platform concerns** – Windows developers must enable Developer Mode or run Git with `core.symlinks=true` to preserve symlinks.

## Sub‑Agent Isolation

* **Purpose**: Heavy preprocessing (ffmpeg, Whisper) runs in a Haiku sub‑agent with a limited toolset (Bash, Read). This isolates expensive work from the main Claude Code agent, keeping token usage low.
* **Workflow**:
  1. Sub‑agent receives a prompt to run a Bash command.
  2. Bash invokes a TypeScript script (`tsx …`), which writes output to a temporary directory.
  3. Sub‑agent reads those files and constructs the final answer.
* **Benefits**: Lower cost, deterministic environment, easier debugging.

## Model Preference Order

The `transcribe.ts` script searches for Whisper models in the following order:
```
base.en.bin → base.bin → tiny.en.bin → tiny.bin → small.en.bin → small.bin
```
This ensures the highest‑quality model available is used without requiring user input.

## Why Node/TS over Python?

* **Unified ecosystem** – the plugin already depends on npm packages for ffmpeg (`execa`) and image processing (`sharp`). Adding Python would introduce a second runtime.
* **Fast startup** – `tsx` launches scripts instantly, ideal for short‑lived CLI tools.
* **Type safety** – TypeScript catches many bugs at compile time, improving reliability.

---
*These decisions balance developer ergonomics, runtime performance, and ease of distribution.*
