# Workflow: Audio Production

**Last Audited:** 2026-12-09

## Purpose
Produce clean, synchronized, non-clipping audio with balanced voiceover, music ducking, SFX, and platform-compliant loudness.

## Steps

1. **Sync Multi-Source Audio (if applicable):**
   - `sync.py camera.mp4 mic.wav --replace-audio [--fix-drift]`
   - Reject or manually verify if sync `confidence < 0.3`.
2. **Clean Voice Tracks:**
   - `audio.py in.mp4 --voice` (or `--denoise`) to reduce hiss/room noise.
   - Remove filler/pauses only when requested (`silence.py --speech-aware`).
3. **Sourcing Voiceover / Music / SFX:**
   - Check `media-use resolve --type bgm|sfx` (HeyGen free catalog if signed in; Openverse CC BY with attribution).
   - Note: Local `Kokoro` TTS and `MusicGen` are **not installed** on this workstation; use HeyGen Voice Turbo (3 min/mo free) or user-supplied audio unless local tools are installed.
4. **Mix & Duck:**
   - `audio.py in.mp4 --music bed.mp3 --duck --fade-out 3`
   - Place SFX in numeric seconds (`--effects FILE --effects-start S`).
   - In HyperFrames: ensure every `<audio>` has a unique `id`; keep `<video>` sound only via `data-has-audio="true"`, otherwise `muted`.
5. **Normalize Loudness:**
   - `loudness.py` / `hyperframes normalize-audio` (e.g., `-14 LUFS` for social/YouTube).
   - Verify true peak to ensure normalization did not introduce clipping.

## Exit Criteria
- Synchronized, ducked mix within target LUFS and true-peak ceiling.
