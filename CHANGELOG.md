# Changelog

## v1.1.0 - 2026-12-15

### Added
- Single-file launcher: detects running Discord clients, injects, reopens the same clients (multi client safe).
- New compact overlay: slim L/R meters, `LIMIT` / `ECHO` / `CBR-VBR` switches, gain slider + presets, built-in help page.
- Toast mode for transient status messages.
- Discord-style colour theme.
- True-peak look-ahead limiter option (-1 dBTP ceiling).
- Optional APM bypass for fully raw full-band audio.
- `build.ps1`: detect Discord builds, verify hooks, build everything, auto version naming and zip.

### Fixed
- Stereo guard now handles both 10 ms and 20 ms frames.
- Click-free gain ramping when moving the slider.
- TRUE STEREO verdict uses a level-independent L/R ratio (no longer changes with gain).
- Automatic log rotation at 512 KB.
- Launcher closes Discord gracefully before replacing files.

### Compatibility
- Discord Phoenix Stable, PTB and Canary media engines.
