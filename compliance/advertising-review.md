# Compliance: Advertising Review

**Last Audited:** 2026-12-09

## Purpose
Ensure commercial, promotional, and social deliverables meet brand, disclosure, and visual safety standards prior to publication.

## Review Checklist

1. **Brand Consistency:**
   - Apply approved brand colors, typography, and logos (`--brand brand.json` in `ffmpeg-skill` or `figma tokens` CSS variables in HyperFrames).
   - Never substitute unapproved fonts or hand-drawn logo approximations.
2. **Caption & Claim Accuracy:**
   - Burn/mux approved copy and captions **verbatim**; never alter legal disclaimers, product claims, or pricing text.
   - Ensure disclosures (`#ad`, `#sponsored`, or regulatory text) sit inside the **80% title-safe** zone with legible contrast (`hyperframes check --json` contrast audit).
3. **Audio & Visual Clarity:**
   - Ensure voiceover/disclosures are clearly audible over music (use `--duck`).
   - Avoid rapid unwarned flashing frames.
4. **Client Sign-Off:**
   - Obtain explicit human/client approval on storyboard and final preview before publishing or delivering ad creatives.
