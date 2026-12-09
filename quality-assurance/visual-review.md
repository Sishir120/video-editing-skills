# QA: Visual Review

**Last Audited:** 2026-12-09

## Objective
Visually inspect rendered pixels for framing, caption legibility, color accuracy, and transition cleanliness.

## Checks

1. **Generate Visual Evidence:**
   - **FFmpeg-skill:** `python "<SKILLS>/ffmpeg-skill/scripts/look.py" output.mp4 --tiles 3x2`
   - **HyperFrames:** `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" snapshot --review` (or `--at` / `--range` / `--composition`)
   - **Reference/Transition Inspection:** `hyperframes measure frames --range a,b --roi x,y,w,h` for 1–3 frame transition accuracy.
2. **Inspect Contact Sheets / Snapshots:**
   - Verify no flat/grey HDR-to-SDR washout or untoned Log footage.
   - Verify no unintended cropping of faces/subjects on 16:9→9:16 reframes.
   - Verify captions/lower thirds sit inside **80% title-safe** zones and do not collide with TikTok/Reels bottom/right UI.
   - Verify all custom fonts and brand logos rendered cleanly (no fallback tofu boxes or missing glyphs).
3. **Honest Reporting:**
   - If the active environment lacks vision inspection, explicitly state that pixels were not visually inspected.
   - Document findings in `REVIEW.md` (for HyperFrames films) or the `Look:` line of the report.
