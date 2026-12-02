# InDesign UXP Bridge — Roadmap

## Project Goal

Build a UXP plugin + Node.js bridge that enables external tools (MCP servers,
scripts) to control InDesign via the UXP API, then ship it as one Windows
executable with an in-app Copilot panel and a one-click installer.

## Milestones

### Milestone 1: UXP Bridge Phase 1 — Plugin + Bridge Scaffold
**Goal:** Minimal working UXP plugin and WebSocket bridge server. Prove the
round-trip: external Node.js server ↔ UXP plugin ↔ InDesign DOM.

**Status:** Complete (2026-02-26, commit `a38a489`).

### Milestone 2: MCP server and low-level tool surface
**Goal:** Expose the InDesign handlers as MCP tools behind a stdio server, with an
HTTP + WebSocket bridge so the panel can share one process.

**Status:** Complete — 136 low-level tools across documents, pages, spreads,
master spreads, text and tables, styles, colors, graphics, layers, page items,
groups, books, export and utilities.

### Milestone 3: Portable skill runtime
**Goal:** Six portable skills with a plan schema, inspector, journal, backup,
verifier and optional visual review, each enforcing its own allowed/forbidden tool
policy, surfaced as MCP tools, prompts and resources.

**Status:** Complete — 143 tools registered (136 low-level + 7 skill tools).

### Milestone 4: Distribution — installer and signed release
**Goal:** A per-user Windows installer that registers the packaged UXP `.ccx`
through Adobe UPIA (with a Desktop fallback), merges only the
`mcpServers.indesign` entry into detected MCP clients, and a signing pipeline
that verifies before publishing and fails closed.

**Status:** Installer complete (unsigned). Signed release blocked on SignTool and
certificate or Azure Trusted Signing credentials; live InDesign/UPIA validation
still needs a target machine.

---
*Created: 2026-02-26*
*Updated: 2026-12-02*
