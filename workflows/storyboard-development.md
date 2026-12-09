# Workflow: Storyboard Development

**Last Audited:** 2026-12-09

## Purpose
Map the approved creative plan into a time-coded, shot-by-shot blueprint with exact visual, audio, and safe-zone bindings.

## Steps

1. **Structure Timeline Beats:**
   - Assign `start` and `duration` (in seconds, or `frame / fps` rounded down) for every scene or cut.
   - If syncing to music, extract beat timestamps first (`hyperframes beats --json` or `ffmpeg-skill/scripts/scenes.py --beats`).
2. **Handle Figma Storyboards (if applicable):**
   - Order frame-sized nodes by `absoluteBoundingBox.x`.
   - Treat neighbouring frames containing the same element as **keyframes of one animated element**, not separate still slides.
   - Parse text nodes below frames as motion notes, not on-screen copy.
3. **Specify Layers & Safe Zones:**
   - Main visual/action elements inside **90% action-safe**.
   - Captions, lower thirds, and key titles inside **80% title-safe** (avoiding TikTok/Reels bottom and right UI overlays).
   - Map B-roll cutaways, J/L audio leads/lags, and graphic overlays per beat.
4. **Client / User Gate:**
   - Present storyboard for approval before full production or paid asset generation.

## Exit Criteria
- Time-coded storyboard approved, with all assets, transitions, and safe-zone constraints specified.
