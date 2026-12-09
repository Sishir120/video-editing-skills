# Workflow: Video Production

**Last Audited:** 2026-12-09

## Purpose
Execute deterministic video assembly, cuts, reframing, overlays, and motion graphics according to the approved specification.

## Path A: Deterministic Footage Editing (`ffmpeg-skill`)

Follow the prescribed chain order:
`colour → cut → join → silence → fit → caption/overlay → sync → audio → loudness → export`

1. Plan multi-step edits with `--dry-run --json` first.
2. For 3+ stages, initialize a cached project (`render.py project.json --cache DIR`).
3. Prefer lossless cuts (`cut.py`, `join.py --copy --transition none`) when no re-encode is needed.
4. Reframe (`fit.py --aspect 9:16 --width 1080 --fit crop|pad|blur`) **before** burning captions or overlays.
5. Apply HDR→SDR (`color.py --to-sdr`) before downstream filters.

## Path B: Motion Graphics / Composition (`hyperframes`)

1. Initialize (`init <dir> --skip-skills --skill=hyperframes`) or open existing project (`timeline --json`, `history begin --who <agent>`).
2. Install needed blocks/components via `catalog --query` → `add <name> --json`.
3. Author scenes in `compositions/*.html` with `<template>`, `#root`, `class="clip"`, `data-start`, `data-duration`, and paused GSAP timelines registered on `window.__timelines["<id>"]`.
4. Bind copy/brand variables (`data-var-text`, `data-var-src`, `var(--id)`).
5. Apply visual treatments to footage via `media-treatment`, never CSS filters.
6. Run `lint`, `check --json`, and `snapshot` continuously.

## Exit Criteria
- Assembly completes with 0 lint/check errors and visual frames match the storyboard.
