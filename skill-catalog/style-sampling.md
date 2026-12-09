# style-sampling

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `style-sampling`
- **Installation Status:** VERIFIED (requires **HyperFrames Pro** account at runtime)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\style-sampling`
- **Primary Purpose:** Produce new video episodes in 5 proven explainer/documentary styles using verified Pro templates on the user's own topic, voice, and (where applicable) face.
- **Supported Operations:** Five Pro templates: `collage-explainer` (English policy/history), `finance-explainer` (Chinese presenter deep-dive), `animated-science-explainer` (English drawn science), `3d-brand-explainer` (English 3D brand breakdown), and `3d-true-crime` (English dark 3D case reconstruction).
- **Required Dependencies:** HyperFrames CLI, HyperFrames Pro subscription (`auth status` + `templates pull`), and user-supplied voice (plus face for `finance-explainer`).
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" auth status`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" templates pull <slug>`
- **Input Requirements:** User topic, template selection, voice (and face if required), plus storyboard and draft approvals.
- **Output Artifacts:** Pulled `templates/<slug>/` workspace, storyboard, draft preview, and final episode render.
- **Integration Opportunities:** Uses `media-use` kit tools for generated assets under `.hyperframes/credit-limit.json`.
- **Limitations:** Strictly a HyperFrames Pro feature; only supports the 5 listed slugs (other styles must route to `reverse-any-video` or `hyperframes/references/look.md`); must pull template fresh per session.
- **Verification Methods:** `templates pull` hash verification against HeyGen's files, storyboard/draft user gates, and `hyperframes check --json`.
- **Applicable Licensing Restrictions:** Strictly prohibits using the original inspiration creators' faces, voices, footage, logos, or show names in any generated episode.

## Recommendations

- Confirm template choice and Pro authentication before pulling or generating any paid assets.
