# Compliance: Platform Requirements

**Last Audited:** 2026-12-09

## Verified Platform Templates (`ffmpeg-skill`)

`ffmpeg-skill` includes 10 platform templates under `<SKILLS>/ffmpeg-skill/templates/`:
- `youtube.json`
- `youtube-shorts.json`
- `reels.json`
- `tiktok.json`
- `shorts.json`
- `instagram` / `facebook.json`
- `linkedin.json`
- `x.json`
- `podcast.json`
- `audiogram.json`

## Operational Rules

1. **Always Validate Against Target Platform:**
   - Run `python "<SKILLS>/ffmpeg-skill/scripts/check.py" <output> --platform <name>` before delivery.
   - Note that `basis: guidance` warnings reflect the skill's built-in upload limits; always verify current platform upload limits at publish time.
2. **Safe Zones:**
   - **9:16 Vertical (Reels / TikTok / Shorts):** Platform UI covers the bottom and right edges. Keep captions, logos, and CTAs inside the **80% title-safe** zone (`--max-lines 2` recommended for Shorts captions).
   - **HyperFrames:** Keep action inside **90% action-safe** and text/captions inside **80% title-safe**.
3. **Technical Delivery Norms:**
   - Standard SDR web/social delivery: CFR frame rate, H.264/AAC stereo, HDR converted to SDR (`color.py --to-sdr`), loudness normalized (e.g., `-14 LUFS` for social/Reels).
   - Live decks (`slideshow`): Serve via `hyperframes present` (never export as MP4).
