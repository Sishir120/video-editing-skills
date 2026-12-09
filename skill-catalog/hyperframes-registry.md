# hyperframes-registry

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `hyperframes-registry`
- **Installation Status:** VERIFIED
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\hyperframes-registry`
- **Primary Purpose:** Search and install ~450 ready-made HyperFrames blocks (full-scene timelines) and components (reusable snippets) as editable local source.
- **Supported Operations:** Keyword or semantic (`--on-device`, ~33 MB model download) catalog search (`catalog --query`), installing blocks/components (`add <name>` or `add <tag>`), and reporting search misses (`feedback --search-miss`).
- **Required Dependencies:** HyperFrames CLI (`plugin-cli.mjs`); network access required for `add` (even for previously installed items); `catalog` works offline from cached manifest.
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" catalog --query "<english query>" --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" add <name> --json`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" add <name> --vars '{"title":"..."}' --json`
- **Input Requirements:** English search queries (non-English queries return `No searchable words in query`); target HyperFrames project.
- **Output Artifacts:** Editable source files under `compositions/<name>.html` (blocks) or `compositions/components/<name>.html` (components), plus mount snippet printed to stdout/JSON.
- **Integration Opportunities:** Used before hand-building transitions, lower thirds, HUDs, caption styles, charts, camera moves, or 3D/shader backgrounds in `hyperframes`, `slideshow`, and `remotion-to-hyperframes`.
- **Limitations:** Catalog is indexed in English only; `add` requires network access; `--on-device` semantic search requires user consent for the ~33 MB download.
- **Verification Methods:** Run `hyperframes check --json` and `snapshot` after wiring installed blocks/components.
- **Applicable Licensing Restrictions:** Governed by `heygen-com/hyperframes` terms.

## Recommendations

- Always search `catalog --query` before writing custom CRT scanlines, glitch effects, film grain, charts, or caption animations.
