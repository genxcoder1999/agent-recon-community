# Changelog

All notable changes to Agent Recon will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.6] - 2026-04-08

### Fixed

- Installer: upgrade instructions now say `agent-recon upgrade` instead of `node cli.js upgrade` for global npm installs
- Service: display names updated for consistency

### Added

- Site: macOS and Linux prerequisites added to install documentation
- Site: Windows prerequisites callout added to install section

## [1.0.5] - 2026-04-07

### Fixed

- Windows: process monitor spawned visible console window every 2 seconds, creating an infinite loop of flashing windows that persisted after installer exit
- Windows: background process calls now suppress visible console windows

## [1.0.4] - 2026-04-07

### Fixed

- Windows: hook commands now use forward slashes — Git Bash no longer mangles backslash paths
- Installer: directory validation now works correctly with npm-installed packages
- Global install: data directory resolves to user-writable path, eliminating EACCES on Linux/macOS
- CLI: `--version`/`--help` no longer emit spurious non-TTY warning over SSH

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

- npm package startup crash on launch
- Setup scripts now register all 25 hook events (was 13, missing v2.1.x events)
- PowerShell setup script now correctly adds `matcher` property for wildcard hook events
- Credential store: server crashed on Linux without `secret-tool` (automatic fallback now works)
- Credential store: file permissions now set correctly for security
- Credential files renamed from `.dpapi` to `.cred` (consistent cross-platform naming)
- Improved error messages for credential store initialization

## [1.0.1] - 2026-04-03

### Fixed

- npm publish step added to release workflow (packages now available immediately after release)

## [1.0.0] - 2026-04-03

### Added

- Real-time event feed with WebSocket streaming from hook scripts
- Multi-environment support (Windows, macOS, Linux, WSL, VS Code, tmux)
- Scrolling waveform timeline canvas with per-session swimlanes
- Security classification engine
- LLM-powered security chain analysis with context-aware risk calibration
- Token cost tracking with Usage API polling and per-session breakdowns
- Per-session AI-generated insights and prompt quality coaching
- Hallucination risk scoring (two-tier: direct evidence + circumstantial signals)
- Environment recommendations based on 7-day rolling analysis
- Session history narratives with LLM-generated title and detail summaries
- Session labels with project-aware naming
- Multi-provider LLM abstraction
- Per-pipeline provider and model configuration via settings
- Cross-platform installer CLI (detect, install, upgrade, uninstall)
- OS-native credential storage (DPAPI, Keychain, libsecret, PBKDF2 fallback)
- AES-256-GCM encrypted settings for API keys at rest
- AES-256 encrypted session archives
- PII detection and automatic redaction before storage
- Privacy-respecting telemetry with opt-out and self-service data deletion
- OpenTelemetry export (OTLP/HTTP for logs, traces, metrics)
- Browser-trusted TLS via mkcert (HTTP / mkcert / custom certificate modes)
- Three-tier licensing (Community, Personal, Professional)
- Feature gating with upgrade overlays for LLM-powered features
- Landing page and storefront integration
- In-app documentation modal with tabbed sections
- Comprehensive documentation
- Platform-aware setup scripts and service templates (launchd, systemd, NSSM)
- Homebrew and Scoop package manager templates

### Security

- Server-side PII scanning with confidence-scored detection and redaction
- Rule-based security classification of tool calls and events
- IP allowlist restricting server connections to local and private networks
- Webhook signature verification
