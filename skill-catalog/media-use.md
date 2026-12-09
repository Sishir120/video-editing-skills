# media-use

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `media-use`
- **Installation Status:** VERIFIED (local `whisper-cpp`, `Kokoro` TTS, and `MusicGen` BGM are **not installed** per `hyperframes doctor --json`)
- **Source Repository / Provider:** `heygen-com/hyperframes` (`https://github.com/heygen-com/hyperframes.git`, commit `bdf2ba171cc42682e67011c1a1175d779388dbf0`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\media-use`
- **Primary Purpose:** Source, generate, treat, and mix media assets (music, SFX, images, icons, logos, voiceover, avatars, cutouts, transcripts, and color grades) for HyperFrames projects.
- **Supported Operations:** Asset resolution (`media-use resolve`), AI generation (`media-use generate` for music, image, avatar, video, lipsync, cutout), local media treatments (`media-treatment`), grade comparison (`grade-compare`), background removal (`remove-background`), TTS (`tts`), transcription (`transcribe`), beat detection (`beats`), and loudness normalization (`normalize-audio`).
- **Required Dependencies:** HyperFrames CLI; HeyGen sign-in (`auth login`) for HeyGen music/asset catalog and Free-tier Voice Turbo (3 min/mo); HeyGen credits for paid `generate` calls; optional local fallbacks (`whisper-cpp`, `kokoro-onnx`, `MusicGen`, `heygen` CLI).
- **Important Commands:**
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" auth status`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" media-use resolve --type <type> --intent "<desc>" --project <dir>`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" media-use generate --type <type> ...`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" media-treatment ...`
  - `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" beats --json`
- **Input Requirements:** Project directory, media intent description, optional `.hyperframes/credit-limit.json` (`{"credits": N}`).
- **Output Artifacts:** Local project files tracked in `.media/` ledger (`resolve`), `--out` paths (`generate`), or `assets/`.
- **Integration Opportunities:** Supplies all media, treatments, and beat maps for `hyperframes`, `reverse-any-video`, `style-sampling`, and `figma`.
- **Limitations:** Renders never fetch remote media; local `whisper-cpp`, `Kokoro`, and `MusicGen` are currently missing on this workstation; never redraw brand logos by hand.
- **Verification Methods:** `auth status`, `grade-compare`, `snapshot` on treated footage, and ledger verification in `.media/`.
- **Applicable Licensing Restrictions:** Openverse SFX requires **CC BY** attribution; HeyGen catalog/generation follows HeyGen account plan and credit terms; logos via theSVG/GitHub avatar/favicon remain subject to brand owner rights.

## Recommendations

- Run `auth status` before any HeyGen-dependent call, and enforce `.hyperframes/credit-limit.json` whenever paid generation is authorized.
