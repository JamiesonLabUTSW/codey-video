# Coding Style & Conventions

## TypeScript

* **Strict mode** – `tsconfig.json` enables `strict`, `noImplicitAny`, `exactOptionalPropertyTypes`, etc.
* **ESM modules** – all files use `import`/`export` and the `"type": "module"` flag in `package.json`.
* **Async/Await** – all I/O is asynchronous (`fs.promises`, `execa`).
* **Error handling** – always `try / catch` with meaningful messages; exit codes are used for CLI scripts.
* **Naming** – `camelCase` for variables/functions, `PascalCase` for classes/types.

## Bash (used via the `Bash` tool)

* Quote all arguments that may contain spaces.
* Prefer `npx tsx <script>.ts` over raw `node` to respect ESM.
* Keep commands short and pipe‑friendly – use `&&` for dependent steps.

## Git

* **Commit messages** – imperative mood, one‑line summary (≤50 chars) followed by an optional blank line and a brief “why” paragraph.
* **No secrets** – never commit `.env`, model binaries, or generated temp files.
* **Pre‑commit hooks** – run `npm run lint` (if added) before committing.

## Documentation

* Front‑matter YAML block in every `SKILL.md` (see existing skill files).
* Markdown files in `docs/` use `##` headings, bullet lists, and code fences.
* Keep the README concise; defer detailed explanations to the `docs/` suite.

---
*Consistent style makes the codebase easier to navigate and reduces onboarding friction.*
