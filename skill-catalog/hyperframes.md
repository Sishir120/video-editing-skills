# hyperframes

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `hyperframes`
- **Installation Status:** VERIFIED (installed locally with frame presets and `scripts/plugin-cli.mjs`)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\hyperframes`
- **Primary Purpose:** Core composition contract and work loop for rendering HTML/CSS/GSAP compositions to deterministic frame-by-frame video (launch films, explainers, music videos, charts, maps, vertical clips, title cards, captions, overlays).
- **Supported Operations:** Project scaffolding (`init`), website capture (`capture`), multi-scene `compositions/` mounting, paused GSAP timeline registration (`window.__timelines["<id>"]`), studio-editable variables (`data-var-text`, `data-var-src`, `var(--id)`), safe-zone layout, story/spec authoring, and preview/render handoff.
- **Required Dependencies:** Node.js `22.19+` (verified `v24.21.0`), FFmpeg/FFprobe (verified `9.1`), headless Chrome (`chrome-headless-shell` downloaded on demand or via `browser ensure`).
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" doctor --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" init <dir> --skip-skills --skill=hyperframes`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" capture <url> --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" check --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" preview --background`
- **Input Requirements:** `index.html` root composition (`data-duration`), scene sub-compositions in `compositions/`, local assets in `assets/` (no leading `/`), and `@font-face` for non-bundled fonts.
- **Output Artifacts:** Editable HTML composition project, `SPEC.md`, `REVIEW.md`, `.hyperframes/artifacts/snapshots/*.png`, and rendered MP4 via `hyperframes-cli`.
- **Integration Opportunities:** Central hub connecting `hyperframes-cli`, `hyperframes-registry`, `media-use`, `figma`, `remotion-to-hyperframes`, `reverse-any-video`, `style-sampling`, and `slideshow`.
- **Limitations:** Strict determinism contract—no `Date.now()`, unseeded `Math.random()`, network fetches, timers, `repeat: -1`, `play()`/`pause()`/seeking media, or CSS filters on footage (use `media-treatment`).
- **Verification Methods:** `doctor --json`, `check --json` (lint, runtime, layout, contrast), `snapshot --review`, and `REVIEW.md`.
- **Applicable Licensing Restrictions:** No `LICENSE` file bundled in the local skill folder; governed by `heygen-com/hyperframes` repository terms. Note: skill includes optional telemetry (`events --skill=hyperframes`) which the user may decline.

## Recommendations

- Always run commands through `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs"` from the project directory rather than bare `npx hyperframes`.
- Keep all captions/key text inside the 80% title-safe box and visuals inside the 90% action-safe box.
