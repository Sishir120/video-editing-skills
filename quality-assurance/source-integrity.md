# QA: Source Integrity

**Last Audited:** 2026-12-09

## Objective
Ensure all original client footage, audio stems, and design files remain unaltered and uncorrupted throughout the project.

## Checks

1. **Read-Only Source Discipline:**
   - Never run `--overwrite` against source paths.
   - Never initialize Git, temporary caches, or render outputs inside existing client/project directories unless explicitly directed.
2. **Container & Stream Health:**
   - Run `python "<SKILLS>/ffmpeg-skill/scripts/probe.py" <source> --json`.
   - Confirm exit code 0, expected stream count (`video` / `audio`), and valid duration.
   - If a recording is corrupted, test `export.py <source> --preset copy --repair -o <working_copy>` without touching the original.
3. **Baseline Recording:**
   - Record source resolution, FPS (`r_frame_rate`, `avg_frame_rate`), pixel format, color transfer, and audio sample rate before any edit.
