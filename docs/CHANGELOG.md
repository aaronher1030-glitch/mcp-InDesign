# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-02

The Copilot release: a single Windows executable that is an MCP server, a bridge
and a portable skill runtime, plus an in-app panel and a one-click installer.

### 🚀 Added
- **Portable skill runtime**: six skills (`safe-layout-edit`, `text-typography-edit`,
  `align-distribute`, `image-reframe`, `style-consistency`, `multi-page-consistency`)
  exposed as MCP tools, as MCP prompts (`indesign.<skill_id>`) and as
  `indesign://skills/<id>` resources. Each skill declares the tools it may and may
  not use, and forbids `execute_indesign_code`, `close_document`, `print_book`,
  `package_document` and `save_document`.
- **Structured edit plans**: `plan_edit` validates, normalizes and versions a
  target-bound plan, classifies its risk (one page, at most five existing targets
  and reversible allowlisted steps is low risk; everything else is high risk) and
  infers target fingerprints. A different plan version voids an approval.
- **Guarded execution**: `apply_edit_plan` re-inspects the document immediately
  before execution, aborts with `STALE_PLAN` on any change, copies the saved
  `.indd` for high-risk plans and rolls back automatically on failure.
  `rollback_edit` replays the inverse journal, or restores the guarded backup for
  high-risk plans (and reports `ROLLBACK_CONFLICT` if the document changed since).
- **Verification**: `verify_layout` always runs structural checks — unexpected
  additions, removals and renames, overset text, out-of-bounds content, missing
  links and fonts, duplicate styles. Visual review is optional; without it the
  result is reported as `structurally_checked_only`, never a full pass.
- **Direct view**: `preview_layout` renders pages to PNG and opens the first one
  in the system viewer.
- **In-app Copilot**: the UXP panel chat (model adapters, tool loop, approval
  card, settings) talking to the bridge over HTTP `127.0.0.1:3000` and WebSocket
  `127.0.0.1:3001`, with an optional `BRIDGE_TOKEN` bearer requirement.
- **One-click Windows installer**: per-user Inno Setup build that installs under
  `%LOCALAPPDATA%\Programs\InDesignAaronV1.1`, merges only the
  `mcpServers.indesign` entry into detected MCP clients (with timestamped
  backups), registers the packaged `.ccx` through Adobe's UPIA, and falls back to
  an owned Desktop `.ccx` copy when UPIA is missing or rejects the package.
- **Signed release pipeline**: `build:release` preflights the signing inputs,
  signs and verifies the SEA and the staged setup, and only then publishes the
  signed installer. It fails closed when signing or verification fails.
- **Help and documentation**: in-server `help` command (tool-specific help,
  category filtering, multiple output formats), `MCP_INSTRUCTIONS.md`,
  `LLM_PROMPT.md`, the Download & Install Guide and the START-HERE installer guide.

### 🔧 Enhanced
- Tool surface is now **143 tools**: 136 low-level InDesign tools plus 7
  high-level skill tools (documents, pages, spreads, master spreads, text and
  tables, styles, colors, graphics, layers, page items, groups, books, export and
  utilities).
- Session management reworked to an EventTarget-based system with import/export.
- Image placement accepts absolute paths with scaling from 1% to 1000% and
  multiple fit modes.
- Fine-grained error reporting and input validation across all handlers.

### 🔒 Security
- Updated the production dependency tree so `@modelcontextprotocol/sdk` resolves
  `cross-spawn` 7.1.2, closing the Windows command-injection advisory
  (GHSA-ghv9-86vm-4v8m).
- Removed the open `node-tar` extraction advisories by moving the (unused) `tar`
  development dependency to 8.0.5.
- Model API keys are held in memory for the active chat session only: they are
  never written to installer config, MCP config, plans, artifacts or logs.

### 🐛 Fixed
- RGB to CMYK conversion used when creating color swatches.
- Font name formatting when applying fonts from ExtendScript.
- Image path resolution and placement error handling.
- Style application during text frame creation.
- Session persistence across tool calls.

### 📚 Documentation
- **MCP Instructions**: setup and usage guide for MCP clients.
- **LLM Prompt**: concise guidance for AI assistants using the server.
- **README**: capabilities, safety workflow and troubleshooting.
- **Help System**: built-in, tool-specific documentation via the `help` command.

### 🧪 Testing
- **`npm test`**: 494 tests, 2 skipped — the skipped cases are Windows-only
  UPIA exit-code paths. Test files cover the skill runtime, plans, inspector,
  journal, backup, verifier, page renderer, visual review, bridge auth, MCP config
  merging, InDesign discovery, the UXP installer, install CLI, installer source,
  UXP packaging and the signing pipeline.
- **Smoke tests**: MCP stdio handshake against the built bundle and against the
  SEA executable.

### 🔧 Technical Improvements
- Modular handler architecture with a dedicated handler class per tool family.
- Typed tool definitions with parameter validation.
- Graceful recovery from missing resources and invalid inputs.
- Optimized ExtendScript execution and response handling.

## [1.0.0] - 2025-07-26

### 🎉 Initial Release
- **Core MCP Server**: Model Context Protocol implementation for Adobe InDesign
- **Document Management**: Create, open, save, and manage InDesign documents
- **Page Operations**: Add, delete, and manipulate pages
- **Content Creation**: Text frames, graphics, and basic styling
- **Basic Export**: PDF and image export capabilities
- **35+ Tools**: Initial set of InDesign automation tools

---

## Version History

### v1.1.0 (Current)
- Portable skill runtime, structured plans, guarded apply/verify/rollback, direct
  view, in-app Copilot, one-click installer and signed-release pipeline
- 143 tools (136 low-level + 7 skill tools)
- Security update for `cross-spawn` (production) and `tar` (development only)
- Verified by `npm test` (494 tests, 2 Windows-only skips) and MCP smoke tests

### v1.0.0
- Initial release with core MCP functionality
- Basic InDesign automation capabilities
- 35+ tools for document and content management

---

## Release notes

- Version numbers track `package.json`, `src/version.js`, the UXP
  `plugin/manifest.json` and `installer/indesign-aaron.iss`; keep them in step.
- The parent repository (`aaronher1030-glitch/mcp-InDesign`) tags its own
  releases (`v1.0.0` … `v2.0.0`); those tags do not map one-to-one onto this
  package's versions.

---

## Migration Guide

### From v1.0.0 to v1.1.0

#### New Features
- Use the `help` command to explore new functionality
- Leverage image scaling with `place_image`
- Take advantage of smart positioning for better layouts
- Use the enhanced color management system
- Prefer `inspect_layout` → `plan_edit` → `apply_edit_plan` → `verify_layout`
  over ad-hoc tool calls; `rollback_edit` reverses the change

#### Breaking Changes
- None - all existing functionality remains compatible

#### Deprecations
- None in this release

---

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
