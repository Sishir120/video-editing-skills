# hyperframes-cli

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `hyperframes-cli`
- **Installation Status:** VERIFIED (`plugin-cli.mjs` tested; CLI v`0.10.27` responded `ok: true` to `doctor --json`)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\hyperframes-cli`
- **Primary Purpose:** CLI operations for scaffolding, linting, checking, snapshotting, editing timelines, managing project history, previewing, and rendering HyperFrames projects.
- **Supported Operations:** `init`, `capture`, `info`, `compositions`, `timeline` (`move`, `trim`, `split`, `set`, `duplicate`, `delete`, `apply`, `undo`, `ids`), `lint`, `check`, `snapshot`, `keyframes`, `compare`, `audio`, `preview`, `present`, `render` (`--quality draft|looks|delivery`, `--docker --strict`, `--batch`), `cloud`, `lambda`, `cloudrun`, `share`, `history`, `doctor`, `browser`, `clean`, `memory`.
- **Required Dependencies:** Node.js `22.19+` (`v24.21.0` verified), FFmpeg/FFprobe (`9.1` verified), Chrome (`chrome-headless-shell` downloads on first render or `browser ensure`). Optional: Docker for `--docker --strict`, cloud credentials for `cloud`/`lambda`/`cloudrun`.
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" lint`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" check --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" snapshot --at <t,...>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" timeline move <ref> --start <s> --plan --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" render --quality delivery -o out.mp4`
- **Input Requirements:** Valid HyperFrames project directory; non-TTY/CI jobs should pin `--cli-version <exact-version>`.
- **Output Artifacts:** JSON diagnostics, `.hyperframes/artifacts/snapshots/*.png`, timeline edit receipts, rendered MP4s (`renders/{name}.mp4` in batch mode).
- **Integration Opportunities:** Execution backbone for all HyperFrames-based skills (`hyperframes`, `slideshow`, `figma`, `remotion-to-hyperframes`, `reverse-any-video`).
- **Limitations:** No CLI command changes root `data-duration` (edit HTML directly); `validate`/`inspect`/`layout` are deprecated aliases of `check`; `captions` is not a CLI command (use `transcribe`).
- **Verification Methods:** `check --json` (0 errors), `snapshot` visual PNG inspection, `ffprobe` duration/dimensions check on rendered MP4.
- **Applicable Licensing Restrictions:** Governed by `heygen-com/hyperframes` terms; `cloud render` requires a paid HyperFrames plan.

## Recommendations

- Always pass `--plan --json` before mutating timelines, and save `apply` receipts for safe `timeline undo`.
