# openmotion

**Last Audited:** 2026-12-09

## Verified Facts

- **Canonical Skill Name:** `openmotion` (historically listed as `openmotion-skill`)
- **Installation Status:** VERIFIED (instruction skill installed locally; cloud MCP server connection is external and not active in this audit)
- **Source Repository / Provider:** `nexu-io/openmotion` (`https://github.com/nexu-io/openmotion.git`, commit `3ef0238065bce471f73cb4c5dd831de12ee35a2f`)
- **Actual Installation Path:** `%USERPROFILE%\.agents\skills\openmotion`
- **Primary Purpose:** Connect to the hosted OpenMotion Cloud Streamable HTTP MCP service to create/edit videos in OpenMotion Cloud Studio or build/remix playable 2D/3D/9:16 browser games with OpenGame.
- **Supported Operations:** Connects to specialist MCP workflows: `openmotion-director` (`openmotion://workflow/director/start`), `openmotion-template-to-video`, `openmotion-recreate`, `openmotion-video-to-template`, `openmotion-production`, `openmotion-media`, and `openmotion-game` (`opendesign://workflow/game/start`). Supports asset import via `openmotion_import_assets` (`prepare_upload` + `upload_ticket`, public HTTPS URL, or workspace `library_asset`).
- **Required Dependencies:** Host MCP client supporting **Streamable HTTP `/mcp`**, **OAuth 2.1** (or workspace Personal Access Token `om_pat_*`), and network access to the deployment origin.
- **Important Commands / Interfaces:**
  - `openmotion_get_project` (MCP tool)
  - `openmotion_import_assets` (MCP tool)
  - MCP `resources/read` on `openmotion://workflow/*/start` and `opendesign://workflow/game/start`
- **Input Requirements:** Creative brief, template ID, project ID, reference video URL/upload, or game brief. Local disk `sourcePath` values are unsupported in cloud deployments.
- **Output Artifacts:** Cloud-hosted OpenMotion video projects/exports or OpenGame playable browser games.
- **Integration Opportunities:** Useful when cloud-hosted template editing, AI media generation, or OpenGame workflows are explicitly requested by the user.
- **Limitations:** Installing the skill installs instructions only—does not bundle a local renderer or CLI. Must NOT use legacy local `stdio` MCP servers or clone the repo to run locally. Technical export validation and human visual acceptance remain separate.
- **Verification Methods:** Verify active host MCP tools use Streamable HTTP pointing to the target deployment origin and respond to `openmotion_get_project`.
- **Applicable Licensing Restrictions:** No `LICENSE` file bundled in the local skill folder; governed by `nexu-io/openmotion` repository and hosted Cloud Studio terms.

## Recommendations

- Prefer `ffmpeg-skill` and `hyperframes` for local deterministic editing; use `openmotion` only when the user explicitly requests OpenMotion Cloud Studio or OpenGame.
