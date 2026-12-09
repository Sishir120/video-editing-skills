# figma

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `figma`
- **Installation Status:** VERIFIED (requires user-provided `FIGMA_TOKEN` at runtime)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\figma`
- **Primary Purpose:** Import Figma assets, brand tokens, HTML components, connector-assisted motion, and state-based storyboards into HyperFrames projects at build time.
- **Supported Operations:** Export SVG/PNG layers (`figma asset`), extract brand colors/typography (`figma tokens`), convert frames to editable HTML (`figma component`), normalize connector motion (`motionContextToDocs` → `motionToGsap`), and verify motion fidelity (`scripts/verify-motion.mjs`).
- **Required Dependencies:** `FIGMA_TOKEN` (read-only File content + File metadata, plus Library content for non-Enterprise tokens) in shell or `.env`; Node.js; optional Figma connector for motion/shaders.
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" figma asset '<url|fileKey:nodeId>' --format svg|png --scale 2 --description "..."`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" figma tokens <fileKey>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" figma component '<url|fileKey:nodeId>'`
  - `node "<SKILLS>/figma/scripts/verify-motion.mjs" --reference <export.mp4> --render <render.mp4> --crop WxH+X+Y`
- **Input Requirements:** `FIGMA_TOKEN` set by user (never pasted into chat), Figma file keys/node IDs, or native MP4/PNG exports for shaders.
- **Output Artifacts:** Frozen local assets in `.media/`, `compositions/components/<name>/`, `.media/figma-cache/`, and `.media/figma-bindings.jsonl`.
- **Integration Opportunities:** Feeds brand variables and UI components directly into `hyperframes` and `slideshow` projects.
- **Limitations:** Renders never call Figma; shaders flatten on REST export (require native PNG/MP4 export from user); `/v1/images` times out past ~12 IDs per call (batch ~4); never leave a Figma URL in final compositions.
- **Verification Methods:** Compare imported HTML components against `figma asset --format png`; run `verify-motion.mjs` (must score ≥ 15 dB).
- **Applicable Licensing Restrictions:** Respect Figma file access permissions and brand/design asset ownership; governed by `heygen-com/hyperframes` terms.

## Recommendations

- Always run `figma tokens` before `figma component` so fills bind to CSS variables (`var(--slug, #literal)`) rather than hard-coded hex values.
- Treat Figma storyboard strips as keyframes of shared elements, never as static slides.
