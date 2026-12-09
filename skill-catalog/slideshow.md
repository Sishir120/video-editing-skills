# slideshow

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `slideshow`
- **Installation Status:** VERIFIED
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\slideshow`
- **Primary Purpose:** Build or port interactive live presentation decks (slides, fragment reveals, branching hotspots, presenter notes) served via `hyperframes present`.
- **Supported Operations:** Top-level slide scenes, `<script type="application/hyperframes-slideshow+json">` deck manifest, absolute-time `fragments`, `slideSequences` branching via `hotspots`, `<hyperframes-slideshow>` + `<hyperframes-player>` wrapper, and live presenter mode.
- **Required Dependencies:** HyperFrames CLI (`present`, `check`, `snapshot`) and modern browser for presenting.
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" check --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" snapshot --at <t,...>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" present <project-dir>`
- **Input Requirements:** HyperFrames composition with top-level slide scenes (no master root wrapper) and static JSON island in `<body>`.
- **Output Artifacts:** Interactive web deck served locally via `hyperframes present` (not an MP4).
- **Integration Opportunities:** Uses `hyperframes-registry` blocks and `figma` components for interactive pitch/product decks.
- **Limitations:** **Never render a deck to MP4** (`render` keeps only the first scene and truncates silently). `ttsScript`, `ttsAudioUrl`, and `ttsDurationMs` fields are reserved and not wired yet. Audience text must be ≥ 40 px at 1920×1080.
- **Verification Methods:** `hyperframes check --json` (verifies `sceneId` resolution, hotspot targets, fragment bounds, non-overlapping main slides) and `snapshot --at` per slide.
- **Applicable Licensing Restrictions:** Governed by `heygen-com/hyperframes` terms.

## Recommendations

- For Zoom screen-sharing, drag the audience tab into its own window; for Google Meet, share the audience browser tab directly.
