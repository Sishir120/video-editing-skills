# QA: Delivery Acceptance

**Last Audited:** 2026-12-09

## Objective
Confirm all technical, visual, licensing, and client-approval gates are satisfied before marking a deliverable complete.

## Acceptance Checklist

- [ ] **Source Integrity:** Original footage untouched and verified.
- [ ] **Technical Video:** `probe.py` / `ffprobe` matches target duration, resolution, FPS, and codec.
- [ ] **Platform Check:** `check.py --platform <X>` passes (`verified: true`) or `hyperframes check --json` reports 0 errors.
- [ ] **Audio Compliance:** Loudness (LUFS), true peak, and sync verified.
- [ ] **Visual Review:** Contact sheet (`look.py`) or `snapshot` / `REVIEW.md` inspected with no blocking defects.
- [ ] **Compliance:** Media licenses, attributions (e.g., Openverse CC BY), and ad/platform policies cleared.
- [ ] **Human/Client Approval:** Preview or final render approved by client/operator.

## Report Format

Follow the `ffmpeg-skill` report structure (numbers strictly from `--json` / `probe.py`):

```text
Done: final.mp4 — <duration> s, <width>x<height>, <fps> fps, <vcodec>, <acodec> <channels>, <lufs> LUFS
Steps: <step1> -> <step2> -> ...
Check: <platform> — all <N> checks pass (verified: true)
Look: <sheet_or_snapshot_path> (<visual summary>)
Notes: <any VFR conform, mono->stereo, or guidance warnings>
```
