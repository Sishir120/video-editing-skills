# remotion-to-hyperframes

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `remotion-to-hyperframes`
- **Installation Status:** VERIFIED (includes `scripts/lint_source.py`, reference guides, and 4-tier test corpus)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\remotion-to-hyperframes`
- **Primary Purpose:** Port existing video code or renders (Remotion, Motion Canvas, Lottie, Three.js, p5.js, canvas, HTML/CSS, Manim, After Effects, Blender) into HyperFrames with frame-by-frame verification.
- **Supported Operations:** Three import levels: **Native** (HTML + GSAP translation), **Hosted** (browser-driven seek protocol for canvas/p5.js/Three.js/Lottie/WebGL), and **Media** (pre-rendered video clips for Manim/AE/Blender/PIL/moviepy). Includes `lint_source.py` pre-flight blocker/warning scanner for Remotion TSX/TS.
- **Required Dependencies:** Python 3 (`lint_source.py`), Node.js, HyperFrames CLI, and source project files (plus optional Remotion PNG/bt709 reference render for `diff`).
- **Important Commands:**
  - `python "<SKILLS>/remotion-to-hyperframes/scripts/lint_source.py" <source_dir>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" diff <original.mp4> . --at <t,...>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" diff <original.mp4> <hf.mp4>`
- **Input Requirements:** Source repository/files and/or reference MP4 render (`Config.setVideoImageFormat("png")` and `bt709` recommended for Remotion).
- **Output Artifacts:** Translated HyperFrames project, `TRANSLATION_NOTES.md`, and `diff` SSIM/worst-cell report.
- **Integration Opportunities:** Bridges existing Remotion/Three.js/Lottie/AE pipelines into Studio-editable HyperFrames compositions.
- **Limitations:** Blockers (`useState`, `useReducer`, `useEffect` with deps, async `calculateMetadata`, React UI kits like MUI/Chakra/shadcn) cannot translate natively and must be hosted or refactored. Wall-clock/live-physics/network code can only import as Media.
- **Verification Methods:** `lint_source.py`, `hyperframes check --json`, and frame-by-frame `hyperframes diff` against the original render.
- **Applicable Licensing Restrictions:** Governed by `heygen-com/hyperframes` terms and the source project's license.

## Recommendations

- Always add `* { box-sizing: border-box; }` in the root `index.html` `<style>` when porting Remotion layouts so bordered/padded elements match dimensions.
