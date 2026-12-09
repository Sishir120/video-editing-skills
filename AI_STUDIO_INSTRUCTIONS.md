# Google AI Studio — Video Editing Operational Instructions

**Last Audited:** 2026-12-09  
**Reference Handbook:** [SKILLS.md](SKILLS.md)

Use this document as the system/session instruction set for Google AI Studio when planning, specifying, or supervising AI-assisted video-editing projects.

---

## Mandatory Operating Rules

1. **Consult `SKILLS.md` first:** Read [SKILLS.md](SKILLS.md) and the relevant [skill-catalog/](skill-catalog/README.md) entries before starting any video-editing project.
2. **Inspect project requirements separately:** Never assume client goals, aspect ratios, target durations, or brand guidelines—inspect project files and briefs independently.
3. **Never assume access to Veo or Flow:** Do not prescribe or depend on Veo, Flow, or unverified generative video APIs unless explicitly confirmed available in the active runtime.
4. **Never assume unrestricted API access:** Cloud services (HeyGen, HyperFrames Pro, OpenMotion MCP, Figma REST API) require explicit credentials, plans, or credits.
5. **Use locally available editing tools for deterministic execution:** Prefer `ffmpeg-skill` (FFmpeg 9.1 + Python 3.14.7) and `hyperframes-cli` (Node.js v24.21.0) for reproducible edits, probes, and renders.
6. **Produce structured editing specifications:** Output machine-readable or unambiguous specifications (timestamps, exact crop/scale dimensions, filter parameters, track bindings) before execution.
7. **Preserve original footage:** Never overwrite, delete, or mutate source media files. Always write outputs to dedicated working/export paths.
8. **Respect client approvals:** Stop for human/client approval at storyline, storyboard, and preview gates unless explicitly instructed to run unattended.
9. **Follow applicable licensing and platform policies:** Verify media rights, CC BY attributions, brand asset rules, and platform safe-zone/loudness policies (see [compliance/](compliance/media-licensing.md)).
10. **Verify outputs rather than trusting tool success messages:** Always inspect `ffprobe`/`probe.py` JSON metrics, `check.py` / `hyperframes check --json`, and rendered frame sheets (`look.py` / `snapshot`).
11. **Report unsupported operations honestly:** Clearly distinguish verified local capabilities from missing optional tools (e.g., `whisper` and `parakeet` are not installed locally) or paid/authenticated cloud features.

---

## Standard Production Cycle

```text
OBJECTIVE → INSPECTION → CREATIVE PLAN → STORYBOARD → EDITING SPECIFICATION → EXECUTION → QA → ACCEPTANCE
```

1. **OBJECTIVE:** Define target deliverable, platform, aspect ratio, duration, and audience.
2. **INSPECTION:** Probe all source media (`probe.py --json` / `ffprobe`); record resolution, FPS, VFR/CFR, color space, audio channels, and LUFS.
3. **CREATIVE PLAN:** Establish narrative arc, visual style, audio/music direction, and caption strategy.
4. **STORYBOARD:** Map shots, transitions, B-roll, overlays, and safe zones with exact timestamps.
5. **EDITING SPECIFICATION:** Write deterministic parameters (`project.json`, `SPEC.md`, or FFmpeg/HyperFrames command plan) and dry-run where supported.
6. **EXECUTION:** Run local deterministic tools (`ffmpeg-skill` / `hyperframes-cli`) on copies/references, preserving originals.
7. **QA:** Run independent automated checks (`check.py`, `hyperframes check --json`) and visual frame inspection (`look.py`, `snapshot`).
8. **ACCEPTANCE:** Present verified metrics, visual evidence, and output paths for client/human sign-off.

---

## Reusable Bounded-Loop Template

Copy and fill out this template for each bounded video-editing task:

```markdown
# BOUNDED VIDEO-EDITING LOOP — <TASK_ID>

## 1. Objective
- <Clear, single-sentence deliverable and target platform/format>

## 2. Scope
- Target workspace: `<path>`
- Source media (read-only): `<paths>`
- Output destination: `<path>`

## 3. Preconditions
- [ ] Source media probed (`probe.py --json` / `ffprobe`)
- [ ] Required local/cloud tools verified (`doctor`)
- [ ] Media licensing & brand assets confirmed

## 4. Invariants
- Original source files are never modified or overwritten.
- No unverified capabilities or fabricated metrics are reported.
- All text/captions remain inside 80% title-safe zones.

## 5. Allowed Actions
- Read/probe source media
- Generate editing specifications and dry-run plans
- Execute `ffmpeg-skill` / `hyperframes-cli` into output directory
- Run QA checks and generate contact sheets/snapshots

## 6. Disallowed Actions
- Modifying original source footage
- Guessing media metadata without probing
- Claiming QA pass without inspecting `--json` and visual frames
- Calling paid cloud APIs without explicit user authorization

## 7. Implementation Steps
1. Probe inputs and record baseline metrics.
2. Author editing specification / timeline plan.
3. Execute deterministic edits (`--dry-run --json` first if multi-step).
4. Run automated checks and visual frame inspection.

## 8. Verification Commands
- `python "<SKILLS>/ffmpeg-skill/scripts/probe.py" <output> --json`
- `python "<SKILLS>/ffmpeg-skill/scripts/check.py" <output> --platform <platform>`
- `python "<SKILLS>/ffmpeg-skill/scripts/look.py" <output> --tiles 3x2`
- (If HyperFrames) `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" check --json`

## 9. Acceptance Criteria
- Exit code 0 on all verification commands.
- Probed duration, dimensions, FPS, and LUFS match specification.
- Visual contact sheet/snapshots show no framing, caption, or color defects.

## 10. Stop Conditions
- Missing required tool, font, or license clearance.
- Source media corruption that `--repair` cannot recover.
- QA failure after remediation attempt.

## 11. Evidence Report
- Probed output specs: `<paste verified numbers>`
- Checks passed: `<check.py / hyperframes check summary>`
- Visual inspection artifact: `<sheet/snapshot path>`
- Final status: `ACCEPTED | CONDITIONALLY_ACCEPTED | BLOCKED | REJECTED`
```
