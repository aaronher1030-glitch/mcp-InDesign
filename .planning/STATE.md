# Project State

**Project:** InDesignAaronV1.1 — InDesign MCP server, UXP bridge and Copilot panel
**Version:** 1.1.0
**Last activity:** 2026-12-02 — release-hardening pass: dependency advisories
closed, changelog and planning records corrected, artifacts rebuilt from HEAD

## Current Status

Feature-complete for 1.1.0 and verified locally:

- `npm test` — 494 tests, 492 pass, 0 fail, 2 skipped (Windows-only UPIA exit-code
  cases)
- `npm run smoke` — MCP stdio handshake passes against the built bundle
- MCP stdio handshake passes against the SEA executable (`indesign-aaron v1.1.0 ready`)
- 143 tools registered: 136 low-level + 7 skill tools

## Active Work

None. The tree on `feature/portable-skill-runtime` is the shipping candidate.

## Blockers/Concerns

Ship-blocking gates that need credentials or hardware, not code:

1. **Unsigned build.** Only
   `dist/installer/InDesignAaronV1.1-1.1.0-windows-setup-unsigned.exe` exists.
   A signed release needs `SIGNTOOL_PATH` plus either
   `CODE_SIGN_CERT_PATH`/`CODE_SIGN_CERT_PASSWORD` or the `AZURE_*` inputs;
   `npm run build:release` fails closed without them.
2. **Branch not pushed.** `feature/portable-skill-runtime` is ahead of
   `origin/main`, and `origin` is the upstream fork
   (`theloniuser/indesign-uxp-server`), not the target repository
   (`aaronher1030-glitch/mcp-InDesign`).
3. **No target-environment validation.** UPIA registration on a clean Windows
   profile and a live InDesign `--selftest` have not been run on a target machine.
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
