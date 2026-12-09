# reverse-any-video

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `reverse-any-video`
- **Installation Status:** VERIFIED (requires **HyperFrames Pro** account at runtime)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\reverse-any-video`
- **Primary Purpose:** Rebuild an existing video file as an editable, frame-accurate HyperFrames HTML project verified frame-by-frame against the original.
- **Supported Operations:** Probed project initialization (`reverse start`), fine-grained cut detection (`measure cuts` including jump cuts and punch-ins), ROI frame inspection (`measure frames`), HTML component reconstruction, sub-asset cropping, HeyGen presenter re-shooting, and frame-by-frame comparison (`diff`).
- **Required Dependencies:** HyperFrames CLI, HyperFrames Pro subscription, FFmpeg/FFprobe, Python, and `media-use` / HeyGen (if re-shooting presenters).
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" reverse start <video> --dir <project>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" measure cuts <video>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" measure frames --range a,b --roi x,y,w,h`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" diff <video> . --at t1,t2`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" diff <video> <rendered.mp4>`
- **Input Requirements:** Source video file the user has legal rights to recreate; exact source dimensions and FPS (`30000/1001` preserved for NTSC).
- **Output Artifacts:** Editable HyperFrames project, `REVERSE.md` summary, and `diff` verification metrics.
- **Integration Opportunities:** Pairs with `ffmpeg-skill` for sub-asset extraction and `media-use` for logo resolution or presenter re-shoots.
- **Limitations:** Requires HyperFrames Pro (`billing` upgrade if on Free); never plays the original's whole frame; `diff` must account for fractional rates/non-standard aspect ratios (render locally if cloud render rejects them).
- **Verification Methods:** `hyperframes check`, `diff <video> . --at ...` during build, and full `diff <video> <out.mp4>` after render.
- **Applicable Licensing Restrictions:** Only reverse videos the user has explicit rights to use; governed by `heygen-com/hyperframes` Pro terms.

## Recommendations

- Compute clip start times as `frame / fps` rounded down (e.g., frame 83 at 30 fps = `2.766666`, not `2.767`) to avoid 1-frame drift.
