# Workflow: Footage Analysis

**Last Audited:** 2026-12-09

## Purpose
Measure exact technical properties of all source media before planning cuts, reframes, or color pipelines.

## Steps

1. **Probe All Inputs:**
   ```powershell
   python "$env:USERPROFILE\.agents\skills\ffmpeg-skill\scripts\probe.py" input.mp4 --json
   ```
   Record: duration, width×height, `r_frame_rate` vs `avg_frame_rate` (VFR detection), `pix_fmt`, `color_transfer` (HDR/Dolby Vision/Log), audio sample rate, channels, and loudness.
2. **Detect Scenes / Cuts / Silences (when editing footage):**
   - Silence ranges: `silence.py in.mp4` (`--speech-aware` for natural pauses)
   - Scene/cut timestamps: `scenes.py in.mp4` (or `hyperframes measure cuts <video>` for jump cuts/punch-ins)
   - Crop/letterbox bounds: `cropdetect.py in.mp4`
3. **Visual Inspection:**
   - Generate a contact sheet: `look.py in.mp4 --tiles 3x2`
   - Inspect for framing, exposure/color casts, burned-in text, or watermarks.
4. **Flag Anomalies:**
   - **VFR phone/screen clips:** Will conform to CFR on re-encode.
   - **HDR / Dolby Vision:** Requires `color.py --to-sdr` for SDR delivery.
   - **Corrupted container:** Test `export.py in.mp4 --preset copy --repair`.

## Exit Criteria
- Complete JSON probe metrics and visual contact-sheet notes recorded for every input file.
