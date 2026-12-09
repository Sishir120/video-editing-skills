# Workflow: Project Intake

**Last Audited:** 2026-12-09

## Purpose
Establish clear deliverables, target platforms, constraints, licensing status, and tool readiness before touching media.

## Steps

1. **Identify Deliverable Type:**
   - Direct footage edit / social reformat / broadcast encode → `ffmpeg-skill`
   - Motion graphics / explainer / UI demo / data video → `hyperframes`
   - Live interactive deck → `slideshow`
   - Reference reconstruction / style episode → `reverse-any-video` / `style-sampling` (requires HyperFrames Pro)
   - Cloud Studio / OpenGame → `openmotion` (requires Streamable HTTP MCP + OAuth/PAT)
2. **Capture Core Requirements:**
   - Target platform(s) and aspect ratio (`16:9`, `9:16`, `1:1`, etc.)
   - Target duration and language
   - Brand assets (`brand.json`, Figma file key, fonts, logo)
   - Caption/subtitle requirements and source transcript/SRT availability
   - Credit/budget limits (`.hyperframes/credit-limit.json` if paid generation is used)
3. **Run Environment Pre-flight (as needed):**
   - `python "<SKILLS>/ffmpeg-skill/scripts/_contract.py" doctor`
   - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" doctor --json`
4. **Secure Source Integrity:**
   - Confirm original footage paths are read-only. Create a dedicated working/output directory.
   - Verify rights/licenses for all client and third-party assets.

## Exit Criteria
- Written objective, platform targets, confirmed local/cloud tool availability, and isolated output path.
