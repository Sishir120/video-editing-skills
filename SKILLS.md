# Video Editing Skills Operational Handbook

**Last Audited:** 2026-12-09  
**Audit Scope:** 11 installed skills under `%USERPROFILE%\.agents\skills\`

---

## 1. AI Video-Editing Responsibilities

AI-assisted video editing separates **deterministic execution**, **creative/structural planning**, and **independent quality assurance**:

- **AI Agent / Gemini:** Reasoning, media inspection interpretation, creative planning, storyboard & editing specification authoring, script orchestration, and QA verification.
- **Deterministic Local Tools:** FFmpeg (`ffmpeg-skill`), HyperFrames (`hyperframes-cli`), and Python/Node.js scripts execute cuts, encodes, composites, and measurements reproducibly.
- **Human / Client:** Creative direction, final editorial taste, brand approval, paid credit/subscription authorization, and delivery acceptance.

> **Invariant:** Never overwrite original source footage. Never claim an edit succeeded without inspecting probe/check outputs and visual frames.

---

## 2. Skill Discovery and Selection

All 11 skills from the historical inventory are **VERIFIED** locally (note: `openmotion-skill` is installed under canonical directory name `openmotion`):

| Historical Name | Canonical Name | Status | Provider / Repo | Primary Role |
|---|---|---|---|---|
| `ffmpeg-skill` | `ffmpeg-skill` | VERIFIED | `kajisho5/ffmpeg-skill` (MIT) | Deterministic FFmpeg/FFprobe processing (41 scripts) |
| `openmotion-skill` | `openmotion` | VERIFIED | `nexu-io/openmotion` | Cloud Streamable HTTP MCP for OpenMotion / OpenGame |
| `hyperframes` | `hyperframes` | VERIFIED | `heygen-com/hyperframes` | HTML-to-video frame-accurate composition contract |
| `hyperframes-cli` | `hyperframes-cli` | VERIFIED | `heygen-com/hyperframes` | CLI for init, lint, check, snapshot, timeline, render |
| `hyperframes-registry` | `hyperframes-registry` | VERIFIED | `heygen-com/hyperframes` | ~450 reusable blocks & components (`catalog`, `add`) |
| `media-use` | `media-use` | VERIFIED | `heygen-com/hyperframes` | Media resolution, TTS, BGM, cutouts, treatments |
| `reverse-any-video` | `reverse-any-video` | VERIFIED | `heygen-com/hyperframes` | Frame-accurate video reconstruction (HyperFrames Pro) |
| `style-sampling` | `style-sampling` | VERIFIED | `heygen-com/hyperframes` | 5 proven series templates (HyperFrames Pro) |
| `figma` | `figma` | VERIFIED | `heygen-com/hyperframes` | Figma assets, tokens, components, motion import |
| `remotion-to-hyperframes` | `remotion-to-hyperframes` | VERIFIED | `heygen-com/hyperframes` | Port Remotion/Lottie/Three.js/canvas to HyperFrames |
| `slideshow` | `slideshow` | VERIFIED | `heygen-com/hyperframes` | Interactive live presenter decks (`hyperframes present`) |

See [skill-catalog/README.md](skill-catalog/README.md) for per-skill details, dependencies, and limitations.

### Tool-Selection Matrix

| Tool / Platform | Intended Responsibility | Verified Local Availability | When to Choose |
|---|---|---|---|
| **FFmpeg (`ffmpeg-skill`)** | Deterministic video/audio cutting, joining, reframing, loudness, captions, platform export | **Yes** (`ffmpeg 9.1`, `ffmpeg-skill 4.40.11`) | Any direct footage edit, trim, silence cut, audio mix, HDR→SDR, or platform encode |
| **HyperFrames (`hyperframes` + CLI)** | Frame-accurate HTML/CSS/GSAP motion graphics, explainers, launch films, data charts | **Yes** (`0.10.27` via `plugin-cli.mjs`) | Motion graphics, animated typography, UI demos, multi-scene HTML compositions |
| **OpenMotion (`openmotion`)** | Cloud-hosted video/template/game authoring via Streamable HTTP MCP | **Skill only** (requires remote MCP + OAuth/PAT) | When user explicitly requests OpenMotion Cloud Studio or OpenGame |
| **Figma (`figma` skill)** | Brand tokens, SVG/PNG layers, HTML components, motion.dev keyframes | **Skill only** (requires `FIGMA_TOKEN`) | Importing approved Figma designs/brand systems into HyperFrames |
| **Python (`3.14.7`)** | Automation, batch orchestration, `ffmpeg-skill` execution, manifest/hash validation | **Yes** | Running `ffmpeg-skill` scripts, `lint_source.py`, batch pipelines, QA checks |
| **Gemini (AI Studio)** | Reasoning, media inspection interpretation, creative planning, spec authoring | **External/Host** | Planning, storyboarding, writing editing specs, interpreting QA sheets |

---

## 3. Media Inspection

Before any edit or timeline plan, probe real media properties—never guess resolution, FPS, color space, or duration.

- **FFmpeg-skill:** `python "<SKILLS>/ffmpeg-skill/scripts/probe.py" input.mp4 --json`
- **HyperFrames:** `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" info` / `timeline --json`
- **Visual inspection:** `python "<SKILLS>/ffmpeg-skill/scripts/look.py" input.mp4 --tiles 3x2` or `hyperframes snapshot`

---

## 4. Creative Development

1. Clarify destination platform, aspect ratio, target duration, and language before editing.
2. For HyperFrames narratives over ~15 s, draft 3 distinct storylines first, then lock a numeric `SPEC.md` (durations, safe zones, shot list).
3. For proven explainer formats, evaluate `style-sampling` (requires HyperFrames Pro) or `hyperframes-registry` blocks before building from scratch.

---

## 5. Storyboard Creation

- Map every shot to exact start/end times (`seconds` or `frame / fps` rounded down).
- When importing Figma storyboards (`figma` skill), treat frames as **keyframes/states** of shared elements—never as static slides.
- Record audio cues, B-roll cutaways, and caption safe zones (`80%` title-safe, `90%` action-safe) per shot.

---

## 6. Timeline Planning

- **FFmpeg-skill pipeline order:** `colour → cut → join → silence → fit → caption/overlay → sync → audio → loudness → export`. Use `render.py project.json --cache DIR` for 3+ stages.
- **HyperFrames timeline:** Declare root `data-duration` on `index.html`; mount sub-compositions in `compositions/` with `class="clip"`, `data-start`, `data-duration`. Use `timeline move|trim|split|set|apply --plan --json` before mutating.

---

## 7. FFmpeg Execution

- Always run `scripts/<name>.py --dry-run --json` before multi-step or destructive jobs.
- Prefer `--copy` / lossless cuts when no re-encode is required (note: `-c copy` cuts snap to keyframes).
- Use `--overwrite` only on intermediate/output job files, never on originals.
- Verify output with `check.py OUTPUT --platform X --expect-identity S:M` and `probe.py`.

---

## 8. OpenMotion and Animation

- `openmotion` connects to a remote **Streamable HTTP `/mcp`** endpoint using OAuth 2.1 or `om_pat_*` PAT—never install a legacy local `stdio` server.
- For local deterministic animation, prefer **HyperFrames** (GSAP paused timelines registered on `window.__timelines["<id>"]`, no `Date.now()`, no unseeded `Math.random()`, no `requestAnimationFrame`).
- Port existing Remotion/Lottie/Three.js/p5.js projects via `remotion-to-hyperframes` (Native, Hosted, or Media tier).

---

## 9. HyperFrames Workflows

1. `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" doctor --json` (verify Node, FFmpeg, Chrome).
2. `init <dir> --skip-skills --skill=hyperframes` (or `capture <url>` for website demos).
3. Search registry first: `catalog --query "<english move>" --json` → `add <name> --json`.
4. Validate continuously: `lint` → `check --json` (must have 0 errors; watch `sweep_static`).
5. Inspect frames: `snapshot` under `.hyperframes/artifacts/snapshots/`.
6. Preview (`preview --background`) for approval, then `render --quality delivery -o out.mp4` (or `present` for `slideshow` decks—never render slideshows to MP4).

---

## 10. Audio Engineering

- **Voice cleanup:** `audio.py in.mp4 --voice` or `--denoise`.
- **Music & ducking:** `audio.py in.mp4 --music bed.mp3 --duck --fade-out 3`.
- **Sync & drift:** `sync.py camera.mp4 mic.wav --replace-audio [--fix-drift]` (confidence `< 0.3` is suspect).
- **Loudness:** `loudness.py` / `normalize-audio`; verify true peak to prevent clipping.
- **HyperFrames audio rules:** Every `<audio>` requires an `id`; `<video>` keeps sound only with `data-has-audio="true"`, otherwise `muted`.

---

## 11. Subtitle Production

- **Local transcription status:** `whisper` and `parakeet` are **not installed** on this workstation (`doctor` confirmed). Provide an `.srt` or `cues.txt`, or install `whisper-cpp` / `openai-whisper` before requesting auto-transcription.
- **Burn-in vs. mux:** `caption.py in.mp4 --srt subs.srt` (default burn-in) or `--mode mux` for toggleable tracks.
- **Order of operations:** Always crop/reframe (`fit.py`) **before** burning captions so text stays inside platform safe zones. Never rewrite or shorten client-supplied caption text.

---

## 12. Media Licensing

- Verify usage rights before reversing (`reverse-any-video`), sampling, or embedding third-party media.
- `media-use`: Openverse SFX requires CC BY attribution; HeyGen/Stock assets follow account plan terms; never redraw brand logos (use `media-use resolve --type logo` or official SVG).
- Local `ffmpeg-skill` is MIT-licensed; installed FFmpeg 9.1 build is `GPL-3.0-or-later`.

---

## 13. Advertising Compliance

- Respect platform UI safe zones (TikTok/Reels bottom and right overlays).
- Verify claims, disclosures, brand colours/fonts (`--brand brand.json` or Figma tokens), and audio loudness compliance before client handoff.

---

## 14. Rendering and Encoding

- **FFmpeg-skill:** `export.py in.mp4 --preset youtube|reels|gif|prores|dnxhr-hq|prores4444|key-fill` or `render.py --template reels`. Conforms VFR phone/screen clips to CFR on re-encode; use `--keep-alpha` when preserving transparency.
- **HyperFrames:** `render --quality draft|looks|delivery -o out.mp4`, `--docker --strict` for reproducibility, or `cloud render` (paid plan). Note: `chrome-headless-shell` downloads on first render or `browser ensure`.

---

## 15. Independent Quality Assurance

1. **Automated check:** `check.py OUTPUT --platform X` (`ffmpeg-skill`) or `hyperframes check --json`.
2. **Metadata probe:** Confirm duration, resolution, FPS, codecs, audio channels, and LUFS via `ffprobe` / `probe.py`.
3. **Visual frame review:** `look.py OUTPUT --tiles 3x2` or `hyperframes snapshot` / `hyperframes diff`.
4. **Comparison:** `check.py final.mp4 --compare master.mp4` for quality/change verification.

---

## 16. Final Delivery

Deliver only after QA passes and client/human approval is recorded:
- Output file path(s) and `ffprobe`-verified specs (duration, resolution, FPS, video/audio codecs, LUFS).
- Summary of steps executed, checks passed, and visual sheet inspected.
- Preservation confirmation that all original source files remain untouched.

---

## Operational Knowledge by Domain (A–N)

### A. Video Ingestion and Source Integrity
- **Tools:** `ffmpeg-skill` (`probe.py`, `proxy.py`, `export.py --preset copy --repair`), `hyperframes` (`capture`, `reverse start`).
- **When:** Every new project intake or corrupted recording.
- **Workflow:** Copy/read from source without in-place mutation → `probe.py --json` → flag VFR, HDR/Dolby Vision, Log footage, or corrupted containers.
- **Failure modes:** Overwriting originals; treating VFR screen recordings as CFR; ignoring HDR metadata.
- **Verification:** `probe.py --json` exits 0; SHA-256 or file-size match on archived originals.

### B. Video Metadata and Media Inspection
- **Tools:** `ffprobe`, `ffmpeg-skill` (`probe.py`, `metadata.py`, `scenes.py`, `cropdetect.py`, `report.py`), `hyperframes` (`info`, `measure cuts`).
- **When:** Planning edits, detecting cuts/scenes, checking stream counts.
- **Workflow:** Run `probe.py --json`; for cut detection use `scenes.py` or `hyperframes measure cuts` (catches jump cuts/punch-ins).
- **Failure modes:** Planning from filename assumptions; missing NTSC fractional FPS (`30000/1001`).
- **Verification:** Cross-check `nb_streams`, `r_frame_rate`, `avg_frame_rate`, `pix_fmt`, `color_transfer`.

### C. Editing and Timeline Construction
- **Tools:** `ffmpeg-skill` (`cut.py`, `join.py`, `silence.py`, `broll.py`, `insert.py`, `sequence.py`, `render.py`), `hyperframes-cli` (`timeline`, `history`).
- **When:** Trimming, assembling multi-clip edits, J/L cuts, B-roll, or HTML scene sequencing.
- **Workflow:** `cut.py` (lossless if keyframe-aligned) → `silence.py` → `join.py` → `broll.py`; or `hyperframes timeline apply plan.json --json`.
- **Failure modes:** `-c copy` landing on wrong frame; overlapping clips in HyperFrames; `data-duration` mismatch.
- **Verification:** `probe.py` duration match; `hyperframes check --json` 0 errors.

### D. FFmpeg Filters and Encoding
- **Tools:** `ffmpeg-skill` (`fit.py`, `color.py`, `crop.py`, `stabilize.py`, `denoise.py`, `deinterlace.py`, `speedramp.py`, `export.py`).
- **When:** Reframing (16:9→9:16), HDR→SDR, stabilization, slow-mo interpolation, final transcode.
- **Workflow:** `color.py --to-sdr` before filters → `fit.py --aspect 9:16 --width 1080 --fit crop|pad|blur` → `export.py`.
- **Failure modes:** Dropping alpha (`--keep-alpha` omitted); 70% width loss on naive 16:9→9:16 crop; flat HDR-to-SDR without tone-mapping.
- **Verification:** `look.py --tiles 3x2` visual inspection + `check.py`.

### E. Audio Editing and Mixing
- **Tools:** `ffmpeg-skill` (`audio.py`, `loudness.py`, `sync.py`, `waveform.py`), `hyperframes` (`normalize-audio`, `beats`, `tts`, `media-use`).
- **When:** Voice cleanup, music ducking, multicam/lav sync, loudness normalization.
- **Workflow:** `sync.py` → `audio.py --voice` → `audio.py --music ... --duck` → `loudness.py`.
- **Failure modes:** Sync confidence `< 0.3`; post-normalization clipping; missing `id` on HyperFrames `<audio>` tags.
- **Verification:** Check LUFS + true peak in `--json` output; listen/inspect waveform.

### F. Motion Graphics and Animation
- **Tools:** `hyperframes`, `hyperframes-registry`, `figma`, `remotion-to-hyperframes`, `ffmpeg-skill` (`graphics.py`, `overlay.py`).
- **When:** Animated titles, lower thirds, UI product demos, data visualizations, shaders.
- **Workflow:** Search `hyperframes catalog` → `add` block/component → bind GSAP timeline to `window.__timelines` → `check --json`.
- **Failure modes:** Using `Date.now()`, `repeat: -1`, `requestAnimationFrame`, or CSS `transform` alongside GSAP transforms; tweening `.clip` visibility directly.
- **Verification:** `hyperframes check --json` + `hyperframes snapshot` at key timestamps.

### G. Typography and Subtitles
- **Tools:** `ffmpeg-skill` (`caption.py`), `hyperframes` (`references/captions.md`), `hyperframes-registry` (caption components).
- **When:** Burned-in social captions, karaoke highlights, toggleable `.srt` muxing.
- **Workflow:** Obtain verified `.srt`/text → reframe video first → burn captions inside 80% title-safe zone → bundle custom fonts via `@font-face` in `assets/fonts/`.
- **Failure modes:** Missing script/CJK font; monochrome emoji without `--emoji-assets DIR`; 3+ lines overflowing Shorts safe zones; auto-transcribing without Whisper/Parakeet installed.
- **Verification:** `look.py` / `snapshot` confirms legibility, wrapping, and safe-zone placement.

### H. Visual Storytelling and Pacing
- **Tools:** `hyperframes` (`story.md`, `motion.md`), `style-sampling`, `ffmpeg-skill` (`scenes.py --highlights`, `cut.py --snap beats`).
- **When:** Narrative explainers, launch films, beat-synced reels, highlight reels.
- **Workflow:** Define 3 storylines → lock numeric `SPEC.md` → align cuts to `hyperframes beats --json` or `scenes.py --beats`.
- **Failure modes:** Assuming `--highlights` measures semantic importance (it ranks by loudness/motion proxy); static 3s+ holds failing `sweep_static`.
- **Verification:** Review `REVIEW.md` and `snapshot --range` / `keyframes`.

### I. Reference-Video Analysis
- **Tools:** `reverse-any-video` (`reverse start`, `measure cuts`, `measure frames`, `diff`), `style-sampling`, `ffmpeg-skill` (`scenes.py`, `look.py`).
- **When:** Recreating a reference video or sampling a proven style (requires HyperFrames Pro for `reverse` and `templates pull`).
- **Workflow:** Probe exact dimensions/FPS → `measure cuts` → inspect consecutive frames around transitions → rebuild HTML components + cut sub-assets → `diff`.
- **Failure modes:** Quarter-second contact sheets missing 1–3 frame flashes; using `init` default 1920×1080 instead of source dimensions.
- **Verification:** `hyperframes diff <orig> <out>` SSIM, cut alignment, and worst-cell sheet.

### J. Media Sourcing and Licensing
- **Tools:** `media-use` (`resolve`, `generate`, `tts`), `figma` (`asset`, `tokens`), `ffmpeg-skill` (`background.py`).
- **When:** Sourcing BGM, SFX, logos, stock/AI imagery, voiceover, or brand assets.
- **Workflow:** `auth status` → check local/free sources first (theSVG, Openverse CC BY, HeyGen free catalog) → respect `.hyperframes/credit-limit.json`.
- **Failure modes:** Redrawing brand logos by hand; exceeding credit limits; unattributed CC BY assets; missing `FIGMA_TOKEN`.
- **Verification:** Ledger record in `.media/` or `--json` metadata; license attribution logged.

### K. Design and Composition
- **Tools:** `figma` (`tokens`, `component`), `hyperframes` (`assets/frame-presets/`), `hyperframes-registry`, `slideshow`.
- **When:** Translating brand guidelines, Figma frames, or interactive presentation decks.
- **Workflow:** Import `figma tokens` → `figma component` → compare against `figma asset --format png` → bind `data-var-*` variables.
- **Failure modes:** Text drift vs. Figma render; `data-figma-unresolved` tokens; rendering a `slideshow` to MP4 instead of `present`.
- **Verification:** Visual pixel comparison against Figma PNG export; `hyperframes check --json`.

### L. Quality Assurance
- **Tools:** `ffmpeg-skill` (`check.py`, `verify.py`, `look.py`, `_review.py`), `hyperframes-cli` (`check`, `snapshot`, `diff`, `grade-compare`).
- **When:** After every picture, audio, or timeline change and before delivery.
- **Workflow:** Automated lint/check → `probe.py`/`ffprobe` numeric verification → `look.py`/`snapshot` visual inspection.
- **Failure modes:** Trusting exit 0 without reading `--json` metrics; skipping visual inspection on text/crop edits.
- **Verification:** `check.py` all checks pass (`verified: true`); `REVIEW.md` signed off.

### M. Export and Delivery
- **Tools:** `ffmpeg-skill` (`export.py`, `render.py --template`), `hyperframes-cli` (`render`, `cloud render`, `present`, `share`).
- **When:** Finalizing deliverables for YouTube, Reels, TikTok, Shorts, X, ProRes masters, or live decks.
- **Workflow:** Select platform preset/template → render to new output path → run `check.py --platform X` → `ffprobe` confirm → deliver.
- **Failure modes:** Platform aspect/duration/loudness mismatch; truncated slideshow MP4; missing `--proxy` on unusual codecs.
- **Verification:** Non-empty output file, `ffprobe` stream match, `check.py` pass, visual spot-check.

### N. Automation and Scripting
- **Tools:** `ffmpeg-skill` (`batch.py`, `render.py project.json --cache`, `mcp/server.py`, `_contract.py`), `hyperframes-cli` (`render --batch`, `--docker --strict`, `lambda`, `cloudrun`).
- **When:** Multi-file folder processing, cached multi-stage pipelines, CI/headless rendering.
- **Workflow:** Prototype with `--dry-run --json` → pin `--cli-version` in unattended HyperFrames runs → run `batch.py --jobs auto` or `render --batch rows.json`.
- **Failure modes:** Unpinned floating CLI versions in CI; uncached re-renders; shell quoting errors on Windows paths.
- **Verification:** Inspect batch JSON summary/exit codes and spot-check rendered outputs.
