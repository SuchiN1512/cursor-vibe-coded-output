# AGENTS.md

## Project overview

This repo builds an interactive, Discord-style prototype that walks a viewer through four "multi-agent design patterns for fostering belonging in online communities" (source brief: `vignettes.md`).

- `vignettes.md` — the design brief / source material (the four patterns and step-by-step vignette flows).
- `index.html` — the implemented prototype: one self-contained file (inline CSS + vanilla JS, no frameworks, no build step).

## Cursor Cloud specific instructions

- This is a **static, no-build, no-dependency** project. There is nothing to `npm install` / `pip install`; the deliverable is a single self-contained `index.html` (vanilla HTML/CSS/JS).
- **Run it** by serving the repo root with any static file server, then open `index.html` in a browser. Python is preinstalled, so the simplest dev server is:
  ```bash
  python3 -m http.server 8000   # then open http://localhost:8000/index.html
  ```
  Opening the file via `file://` also works, but a static server is preferred for browser testing.
- **No lint/test tooling is configured** (no linters, no test framework, no CI). "Testing" means opening the prototype in a browser and stepping through a scenario.
- The four scenarios live in the `PATTERNS` array inside the inline `<script>` in `index.html`. To change scenario copy/steps, edit that data structure — there is no separate data file.
