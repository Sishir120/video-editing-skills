# QA: Video Validation

**Last Audited:** 2026-12-09

## Objective
Independently verify technical video stream compliance after encoding or rendering—never rely solely on tool exit codes.

## Checks

1. **Automated Platform & Identity Check (`ffmpeg-skill`):**
   ```powershell
   python "$env:USERPROFILE\.agents\skills\ffmpeg-skill\scripts\check.py" output.mp4 --platform <platform> --expect-identity <S:M>
   ```
   - Fix all format errors. Fix duration, aspect, FPS, or loudness failures implied by the request. Report any `basis: guidance` warnings.
2. **HyperFrames Contract Check:**
   ```powershell
   node "$env:USERPROFILE\.agents\skills\hyperframes\scripts\plugin-cli.mjs" check --json
   ```
   - Must report 0 errors; investigate `sweep_static` (3s+ static frames) and contrast warnings.
3. **FFprobe / Probe Verification:**
   - Confirm file is non-empty.
   - Confirm exact width×height, CFR FPS (or intended NTSC fraction), duration matching specification, and expected video codec/pixel format (`yuv420p` for standard SDR delivery, or alpha preserved if `--keep-alpha`).
4. **Regression / Reference Diff (when applicable):**
   - `check.py new.mp4 --compare old.mp4 --expect-changed <range|none>`
   - `hyperframes diff <original.mp4> <rendered.mp4>` for `reverse-any-video` or `remotion-to-hyperframes`.
