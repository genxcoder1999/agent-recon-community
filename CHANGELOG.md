# Changelog

All notable changes to Agent Recon will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.6] - 2026-04-08

### Fixed

- Installer: upgrade instructions now say `agent-recon upgrade` instead of `node cli.js upgrade` for global npm installs (B11)
- Service: display names reference "Agent Recon" generically instead of "Claude Code" (supports multi-agent future)
- CI: Docker Fedora test updated from Fedora 39 (Node 20) to Fedora 41 (Node 22+)

### Added

- Site: macOS and Linux prerequisites added to install documentation
- Site: Windows prerequisites callout added to install section

## [1.0.5] - 2026-04-07

### Fixed

- Windows: process monitor spawned visible PowerShell console window every 2 seconds, creating an infinite loop of flashing windows that persisted after installer exit (B10)
- Windows: added `windowsHide: true` to all child_process calls that spawn PowerShell or background processes (credential store DPAPI, installer env detection, service management, server spawn)

### Added

- Codebase-wide audit test (`windows-hide-audit.test.js`) — prevents future regressions by scanning all source files for bare exec/spawn calls missing `windowsHide: true`

## [1.0.4] - 2026-04-07

### Fixed

- Windows: hook commands now use forward slashes — Git Bash no longer mangles backslash paths (B7)
- Installer: directory validation accepts `start.js` (npm esbuild bundle) in addition to `server.js` (B8)
- Global install: `platform.dataDir()` resolves to user-writable path, eliminating EACCES on Linux/macOS
- CLI: `--version`/`--help` no longer emit spurious non-TTY warning over SSH

### Added

- Windows smoke test (`test/platforms/smoke-test-windows.ps1`) — 9-check PowerShell equivalent of `smoke-test.sh` (B9)

## [1.0.3] - 2026-04-06

### Added

- Installer: `--yes` / `-y` / `--non-interactive` flag for unattended CI and remote installs (accepts all defaults without prompts)
- Installer: auto-detects non-TTY stdin and enables non-interactive mode automatically

### Fixed

- INSTALL.md: build tools moved from prerequisites to troubleshooting (only needed when prebuilts unavailable)
- INSTALL.md: added Ubuntu/Debian warning about `apt install nodejs` shipping old versions (Node 12/18 vs required 22+)
- INSTALL.md: lifecycle event count corrected from 13 to 25
- INSTALL.md: added `--yes`/`--non-interactive` flag documentation to CLI commands

## [1.0.2] - 2026-04-06

### Fixed

- npm package shipped unbundled start.js causing MODULE_NOT_FOUND crash on launch
- Release pipeline: bundle swap now uses npm prepack/postpack lifecycle hooks to prevent timing race
- CI publish step now uses pre-built tarball instead of re-packing from source
- Tarball validation checks that bundled start.js is present before release
- Setup scripts (Linux, macOS, WSL, Windows) now register all 25 Claude Code hook events (was 13, missing v2.1.x events)
- PowerShell setup script now correctly adds `matcher` property for wildcard hook events
- Credential store: server crashed on Linux without `secret-tool` (PBKDF2 fallback required env var to store auto-generated master key)
- Credential store: all file-writing backends now set 0o600 file / 0o700 directory permissions
- Credential files renamed from `.dpapi` to `.cred` (misleading extension on non-Windows platforms)
- `getMasterKey()` error message referenced non-existent `--init-keys` flag

## [1.0.1] - 2026-04-03

### Changed

- Server code bundled into single minified file for IP protection (esbuild)
- npm tarball reduced from 84 to 44 files
- Dynamic LLM provider loading replaced with static mapping for bundle compatibility

### Fixed

- npm publish step added to release workflow (was missing, caused E404 for users)
- .npmignore gaps: excluded internal test procedures, hardware analysis, build tools, CLA

## [1.0.0] - 2026-04-03

### Added

- Real-time event feed with WebSocket streaming from Claude Code hook scripts
- Multi-environment support (Windows, macOS, Linux, WSL, VS Code, tmux)
- Scrolling waveform timeline canvas with per-session swimlanes
- Security classification engine (browser-side regex + server-side YARA-X rules)
- LLM-powered security chain analysis with context-aware risk calibration
- Token cost tracking with Usage API polling and per-session breakdowns
- Per-session AI-generated insights and prompt quality coaching
- Hallucination risk scoring (two-tier: direct evidence + circumstantial signals)
- Environment recommendations based on 7-day rolling analysis
- Session history narratives with LLM-generated title and detail summaries
- Session labels with project-aware naming (<project>:<hex> format)
- Multi-provider LLM abstraction (Anthropic fully implemented; OpenAI, Google stubs)
- Per-pipeline provider and model configuration via settings
- Cross-platform installer CLI (detect, install, upgrade, uninstall)
- OS-native credential storage (DPAPI, Keychain, libsecret, PBKDF2 fallback)
- AES-256-GCM encrypted settings for API keys at rest
- AES-256 encrypted session archives
- PII detection and automatic redaction before storage
- Privacy-respecting telemetry with opt-out and self-service data deletion
- OpenTelemetry export (OTLP/HTTP for logs, traces, metrics)
- Browser-trusted TLS via mkcert (HTTP / mkcert / custom certificate modes)
- Three-tier licensing (Community, Personal, Professional) via Lemonsqueezy
- Feature gating with upgrade overlays for LLM-powered features
- Landing page (agent-recon.net) and storefront integration
- Azure telemetry backend with admin dashboard and compliance review workflow
- In-app documentation modal with tabbed sections
- Comprehensive developer documentation (API reference, architecture, database schema)
- Cross-platform CI (Ubuntu, Windows, macOS Intel/ARM, Docker matrix)
- Platform-aware setup scripts and service templates (launchd, systemd, NSSM)
- Homebrew and Scoop package manager templates

### Security

- Server-side PII scanning with confidence-scored regex detection and redaction
- YARA-X rule-based security classification of tool calls and events
- Gitleaks-compatible secret detection configuration
- IP allowlist restricting server connections to private network ranges (127.x, 10.x, 172.16-31.x, 192.168.x)
- HMAC-SHA256 webhook signature verification for Lemonsqueezy events
- Azure deployment with managed identity, Key Vault, VNet, and firewall hardening
