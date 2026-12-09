# Workflow: Final Rendering

**Last Audited:** 2026-12-09

## Purpose
Produce the final deliverable encode (or live presentation server), verify all technical and visual gates, and prepare client handoff.

## Steps

1. **Pre-Render Gate:**
   - For HyperFrames: run `check --json` (0 errors), `preview --background` for user approval (unless no-stops/file requested), and confirm `chrome-headless-shell` is ready (`browser ensure` if needed).
   - For `slideshow`: **STOP**—never render a deck to MP4 (`render` truncates to first scene). Serve via `present <project-dir>` instead.
2. **Execute Render / Export:**
   - `ffmpeg-skill` single export: `export.py in.mp4 --preset <youtube|reels|gif|prores|dnxhr-hq|prores4444|key-fill>`
   - `ffmpeg-skill` platform template: `render.py --template <reels|tiktok|shorts|youtube|all> ...`
   - `hyperframes`: `render --quality delivery -o out.mp4` (or `--docker --strict` / paid `cloud render`)
3. **Post-Render Verification (Mandatory):**
   - Confirm output file exists and is non-empty.
   - Run `probe.py <output> --json` / `ffprobe` to verify duration, resolution, FPS, codecs, and audio streams.
   - Run `check.py <output> --platform <X> --expect-identity S:M` (for `ffmpeg-skill` deliverables).
   - Inspect decoded frames (`look.py <output> --tiles 3x2` or `hyperframes snapshot` / `diff`).

## Exit Criteria
- All QA gates pass with recorded evidence; ready for [delivery-acceptance.md](../quality-assurance/delivery-acceptance.md).
