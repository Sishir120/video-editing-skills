# Workflow: Subtitle Production

**Last Audited:** 2026-12-09

## Purpose
Generate, format, and render accurate, legible captions inside platform safe zones without altering client-approved wording.

## Prerequisites Check

- **Verified Workstation Status (2026-12-09):** `whisper`, `whisper-cpp`, and `parakeet` are **NOT installed** locally.
- If no `.srt` or text cue file is provided, either ask the user for the transcript/SRT or inform them to install a Whisper engine before attempting `--transcribe` / `hyperframes transcribe`.

## Steps

1. **Preserve Exact Wording:**
   - Burn or mux captions **as written**—never rewrite, paraphrase, or shorten dialogue to "make it fit".
2. **Reframe Before Captioning:**
   - Complete all aspect-ratio crops/pads (`fit.py`) first so caption coordinates match the final frame.
3. **Apply Styling & Safe Zones:**
   - `ffmpeg-skill`: `caption.py in.mp4 --srt subs.srt` (burn-in) or `--mode mux` (toggleable); use `--max-lines 2` on Shorts/Reels, `--brand brand.json`, and `--emoji-assets DIR` for color emoji.
   - `hyperframes`: Place all caption groups inside one `data-track-kind="captions"` host within the **80% title-safe** zone, using bundled fonts or `@font-face` in `assets/fonts/`.
4. **Visual Verification:**
   - Inspect rendered frames with `look.py --tiles 3x2` or `hyperframes snapshot` to verify font rendering, line wrapping, contrast, and safe-zone clearance.

## Exit Criteria
- Zero clipped, overlapping, or missing-glyph captions; verified visually on rendered frames.
