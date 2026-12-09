# QA: Audio Validation

**Last Audited:** 2026-12-09

## Objective
Verify audio stream presence, synchronization, loudness compliance, and absence of clipping or unintended silence.

## Checks

1. **Stream & Channel Verification:**
   - Confirm via `probe.py --json` / `ffprobe` that audio stream exists (unless intentionally muted), sample rate (e.g., 48 kHz), and channel layout (stereo) match platform requirements.
2. **Loudness & Clipping Check:**
   - Verify integrated loudness (LUFS) meets target (e.g., `-14 LUFS` for social/YouTube) and true peak remains below clipping threshold (`<= -1.0 dBTP`).
3. **Sync & Drift Verification:**
   - For `sync.py` runs, verify `confidence >= 0.3` in JSON output; reject or manually inspect if `< 0.3`.
4. **HyperFrames Audio Mix Verification:**
   - Confirm every `<audio>` element has a unique `id` and no `<video>` inadvertently plays duplicate/unwanted audio (`muted` vs `data-has-audio="true"`).
   - Inspect `hyperframes audio` / waveform if needed.
