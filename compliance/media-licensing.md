# Compliance: Media Licensing

**Last Audited:** 2026-12-09

## Skill & Tool Licenses (Verified)

- **`ffmpeg-skill`:** MIT License (`Copyright (c) 2026 kajisho5`).
- **Local FFmpeg / FFprobe (`9.1-full_build-www.gyan.dev`):** GPL-3.0-or-later.
- **`hyperframes` family (9 skills) & `openmotion`:** No local `LICENSE` file bundled in `.agents/skills/`; governed by their respective GitHub repositories (`heygen-com/hyperframes`, `nexu-io/openmotion`) and hosted service terms.

## Media Asset Rules

1. **Client Footage & Reference Videos:** Only process or reverse (`reverse-any-video`) videos the client/user has explicit legal rights to use.
2. **Stock & Sound Effects (`media-use`):**
   - **Openverse SFX:** Requires **CC BY** attribution in project credits/metadata.
   - **HeyGen Music & Asset Search:** Governed by HeyGen account plan terms.
3. **Brand Logos:** Never redraw brand logos by hand; resolve official marks (`media-use resolve --type logo` or client-supplied SVG/Figma assets).
4. **Style Sampling (`style-sampling`):** Strictly prohibited from using any inspiration creator's face, voice, footage, logo, or show name.
5. **Knowledge Repository Attribution:** Summarize third-party skill documentation with attribution and links; never redistribute entire third-party repositories without confirming rights.
