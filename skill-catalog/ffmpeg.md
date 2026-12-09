# ffmpeg-skill

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `ffmpeg-skill` (v4.40.11)
- **Installation Status:** VERIFIED (94 capabilities available, 0 required missing, 2 optional missing: `parakeet`, `whisper`)
- **Source Repository / Provider:** `kajisho5/ffmpeg-skill` (`https://github.com/kajisho5/ffmpeg-skill.git`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\ffmpeg-skill`
- **Primary Purpose:** Deterministic local video and audio editing via 41 Python stdlib scripts wrapping FFmpeg/FFprobe, plus a contract-derived MCP server (`mcp/server.py`) and 10 platform templates (`templates/*.json`).
- **Supported Operations:** Probe, cut, join, silence/filler removal, reframe/fit, HDR-to-SDR color, captions/karaoke, overlays, lower thirds/graphics, audio cleanup/ducking, multicam/lav sync with drift fix, loudness normalization, stabilization, denoise, deinterlace, speedramp, platform presets, batch processing, and visual contact-sheet review.
- **Required Dependencies:** FFmpeg 6.1+ (verified `9.1-full_build-www.gyan.dev`), Python 3.10+ (verified `3.14.7`), stdlib only (no cloud required). Optional: `openai-whisper` / `parakeet` for local transcription.
- **Important Commands:**
  - `python "<SKILLS>/ffmpeg-skill/scripts/_contract.py" doctor`
  - `python "<SKILLS>/ffmpeg-skill/scripts/probe.py" <input> --json`
  - `python "<SKILLS>/ffmpeg-skill/scripts/cut.py" <input> --start 1:20 --end 2:05`
  - `python "<SKILLS>/ffmpeg-skill/scripts/fit.py" <input> --aspect 9:16 --width 1080 --fit crop`
  - `python "<SKILLS>/ffmpeg-skill/scripts/caption.py" <input> --srt subs.srt`
  - `python "<SKILLS>/ffmpeg-skill/scripts/audio.py" <input> --music bed.mp3 --duck --fade-out 3`
  - `python "<SKILLS>/ffmpeg-skill/scripts/export.py" <input> --preset youtube`
  - `python "<SKILLS>/ffmpeg-skill/scripts/check.py" <output> --platform <platform>`
  - `python "<SKILLS>/ffmpeg-skill/scripts/look.py" <output> --tiles 3x2`
- **Input Requirements:** Local video or audio files (including `.mp4`, `.mov`, `.wav`, `.m4a`, `.mka`); `.srt`/text cues for captions; optional `brand.json` / `project.json`.
- **Output Artifacts:** Processed media files, JSON probe/check reports, PNG contact sheets (`look.py`), XML/FCPXML timeline exports (`render.py --export-timeline`), HTML review screens (`_review.py`).
- **Integration Opportunities:** Core deterministic execution engine for HyperFrames media prep, `reverse-any-video` frame/asset extraction, and standalone social/broadcast delivery pipelines.
- **Limitations:** Does not make editorial taste decisions; `whisper` and `parakeet` are not installed locally so auto-transcription requires external SRT or installing a Whisper engine; emoji rendering is monochrome without `--emoji-assets DIR`; `--highlights` ranks by loudness proxy, not meaning.
- **Verification Methods:** `scripts/_contract.py doctor`, `--dry-run --json` before execution, `check.py --platform X --expect-identity S:M`, `probe.py --json`, and `look.py --tiles 3x2`.
- **Applicable Licensing Restrictions:** Skill is **MIT License** (`Copyright (c) 2026 kajisho5`). Local FFmpeg binary (`ffmpeg 9.1-full_build-www.gyan.dev`) is **GPL-3.0-or-later**.

## Recommendations

- Always run `fit.py` (reframing) **before** `caption.py` so burned captions land inside the target aspect's safe zone.
- Use `render.py project.json --cache DIR` for pipelines of 3+ stages.
