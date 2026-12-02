# Project State

**Project:** InDesignAaronV1.1 — InDesign MCP server, UXP bridge and Copilot panel
**Version:** 1.1.0
**Last activity:** 2026-12-02 — ship pass: beginner API-key flow in the panel
and docs, Inno Setup 7 installer rebuilt from HEAD, branch pushed to the
project repository, live bridge/doctor checks recorded

## Current Status

Feature-complete for 1.1.0 and verified locally:

- `npm test` — 494 tests, 492 pass, 0 fail, 2 skipped (Windows-only UPIA exit-code
  cases)
- `npm run smoke` — MCP stdio handshake passes against the built bundle
- MCP stdio handshake passes against the SEA executable (`indesign-aaron v1.1.0 ready`)
- 143 tools registered: 136 low-level + 7 skill tools
- `npm run build:installer` — Inno Setup 7.1.1 produced
  `dist/installer/InDesignAaronV1.1-1.1.0-windows-setup-unsigned.exe`
- Panel setup is beginner-ready: provider choice fills the base URL and model,
  **Get an API key** opens the provider key page, and `docs/GET-AN-API-KEY.md`
  documents the flow in plain language

## Active Work

None. The tree on `feature/portable-skill-runtime` is the shipping candidate and
is pushed to `mine` (`aaronher1030-glitch/mcp-InDesign`).

### Live validation — 2026-12-02

- Rebuilt SEA started as a bridge: HTTP `127.0.0.1:3000` answered
  `{"connected":false,"queueDepth":0}` and logged the 1.1.0 banner.
- `--doctor` reported `Runtime: v26.13.1 (packaged)`,
  `InDesign: Adobe InDesign 2024`, `Bridge: running, plugin connected: false`.
- `--install-uxp dist/uxp/com.ads.indesign-bridge_ID.ccx` exited 3 with
  `fallback_required` because UPIA is not installed here — the documented
  Desktop `.ccx` fallback path, not a defect.
- `--install-plugin`, `--print-config` and the MCP stdio handshake pass.
- Not verified: the in-InDesign panel round trip. No UXP plugin is installed on
  this machine and UPIA is absent, so the final step needs InDesign open plus a
  double-click on the `.ccx` and one visit to Window > Plugins.

## Blockers/Concerns

Ship-blocking gates that need credentials or hardware, not code:

1. **Unsigned build.** Only
   `dist/installer/InDesignAaronV1.1-1.1.0-windows-setup-unsigned.exe` exists.
   A signed release needs `SIGNTOOL_PATH` plus either
   `CODE_SIGN_CERT_PATH`/`CODE_SIGN_CERT_PASSWORD` or the `AZURE_*` inputs;
   `npm run build:release` fails closed without them.
2. **Pushed to the project repository only.** `feature/portable-skill-runtime`
   tracks `mine` (`aaronher1030-glitch/mcp-InDesign`). `origin` remains the
   upstream fork (`theloniuser/indesign-uxp-server`) and is not pushed to, and
   nothing is merged into the default branch.
3. **UPIA registration and a live panel round trip are unverified.** With no
   UPIA and no installed plugin on this machine, `--selftest` cannot reach a
   connected panel yet. Install Creative Cloud (for UPIA) or open the packaged
   `.ccx` manually, then run `InDesignAaronV1.1.exe --selftest`.
4. **Version mismatch with the parent repo.** This package is `1.1.0`; the parent
   repository tags `v1.0.0 v1.2.0 v1.2.1 v2.0.0`.

## Known limitation

- Layer sorting is not implemented: `src/handlers/documentHandlers.js` reports
  `Layer sorting not implemented in this version`.

### Quick Tasks Completed

| # | Description | Date | Commit | Directory |
|---|-------------|------|--------|-----------|
| 001 | Build Phase 1 of the InDesign UXP bridge — create the minimal plugin and WebSocket bridge server | 2026-02-26 | a38a489 | [001-build-phase-1-of-the-indesign-uxp-bridge](./quick/001-build-phase-1-of-the-indesign-uxp-bridge/) |

### Release verification sequence

```powershell
npm ci --ignore-scripts
npm run prepackage:uxp
npm test
npm run build
npm run smoke
npm run package:uxp
npm run build:installer
npm run build:release   # requires signing inputs
```
