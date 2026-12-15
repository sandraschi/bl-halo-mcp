# bl-halo-mcp - AGENTS.md

Identity: Fleet wrapper for Brilliant Labs Halo/Frame glasses over BLE + Lua VM.

- Ports: backend 11976 (`bl_halo_mcp.api:app`), frontend 11977 (`web_sota`). No second daemon when NSSM up.
- Env: `BL_HALO_MOCK` (default true), `BL_HALO_DEVICE_MAC`, `BL_HALO_API_URL`. No hardcoded ports.
- State: `data/halo_state.json` (+ photos, lua_apps). Stateless server; JSON file is the store.
- Tools: `halo_device` portmanteau (21 ops), `halo_dashboard` app=True, `halo_help`, `halo_shutdown`.
- Webapp: catch-them-all pages, red `onboarding-cue` + MOCK badges until `connect` live.
- Gates: `just ci` (ruff + pytest), `tsc --noEmit` + `biome check` in web_sota.


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
