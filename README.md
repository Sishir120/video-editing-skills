# Video Editing Skills Knowledge Repository

**Last Audited:** 2026-12-09  
**Visibility:** Private Operational Reference  
**Primary Deliverable:** [SKILLS.md](SKILLS.md)

This repository is the central operational reference for Google AI Studio and AI-assisted video-editing projects. It documents verified local skills, CLI capabilities, workflows, quality-assurance gates, and compliance rules discovered during Wave VE-SKILLS-01.

## Repository Structure

- [SKILLS.md](SKILLS.md) — Primary operational handbook, tool-selection matrix, and 14-domain knowledge reference.
- [AI_STUDIO_INSTRUCTIONS.md](AI_STUDIO_INSTRUCTIONS.md) — Reusable system/session instructions for Google AI Studio, production cycle, and bounded-loop template.
- [CONTRIBUTING.md](CONTRIBUTING.md) — Standards for updating skill audits, workflows, and verification evidence.
- [CHANGELOG.md](CHANGELOG.md) — Version history of this knowledge repository.
- [skill-catalog/README.md](skill-catalog/README.md) — Audited catalog of all 11 video-editing skills (verified facts vs. recommendations).
- [workflows/](workflows/project-intake.md) — Stage-by-stage operational workflows (`project-intake.md` through `final-rendering.md`).
- [quality-assurance/](quality-assurance/source-integrity.md) — Independent verification procedures (`source-integrity.md` through `delivery-acceptance.md`).
- [compliance/](compliance/media-licensing.md) — Licensing, advertising review, and platform delivery requirements.
- [DOCUMENTATION_AUDIT.md](DOCUMENTATION_AUDIT.md) — Validation audit results for this repository.
- [SKILL_INVENTORY.csv](SKILL_INVENTORY.csv) — Machine-readable inventory of all 11 audited skills.
- [FILE_MANIFEST.sha256](FILE_MANIFEST.sha256) — SHA-256 integrity manifest for documentation files.

## Verified Environment Snapshot (2026-12-09)

- **OS:** Microsoft Windows 11 Home (`10.0.26300`)
- **FFmpeg / FFprobe:** `9.1-full_build-www.gyan.dev` (GPL-3.0-or-later)
- **Python:** `3.14.7`
- **Node.js:** `v24.21.0`
- **HyperFrames CLI:** `0.10.27` (via `plugin-cli.mjs`)
- **ffmpeg-skill:** `4.40.11` (MIT; 94 capabilities available, 0 required missing; optional `parakeet` and `whisper` not installed)
- **Installed Skills:** 11 of 11 historical inventory skills verified locally under `%USERPROFILE%\.agents\skills\`.
