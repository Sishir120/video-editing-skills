# Contributing

This repository documents verified video-editing skills, operational workflows, QA gates, and compliance rules.

## Rules for Updates

1. **Verify before documenting:** Never document a command, flag, script, or tool capability without verifying it in the installed skill's files or live CLI `--help` / `doctor` output.
2. **Distinguish facts from recommendations:** Clearly separate verified capabilities (observed in local files/CLI) from operational recommendations or optional cloud features.
3. **Preserve attribution and licensing:** Summarize third-party skill instructions concisely; do not copy entire third-party skill repositories without confirming redistribution rights.
4. **No secrets or client data:** Never commit API keys, tokens, `.env` files, personal paths containing credentials, or private client footage/assets.
5. **Update validation artifacts:** After any documentation change, re-run repository validation to update `DOCUMENTATION_AUDIT.md`, `SKILL_INVENTORY.csv`, and `FILE_MANIFEST.sha256`.
