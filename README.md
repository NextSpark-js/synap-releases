# Synap Desktop — Releases

Official release binaries for [Synap Desktop](https://synap.app), the knowledge management app for professionals and teams.

## Downloads

Check the [Releases](https://github.com/NextSpark-js/synap-releases/releases) page for the latest version.

| Platform | Architecture | Format |
|----------|-------------|--------|
| macOS | Apple Silicon (M1/M2/M3/M4) | `.dmg` |
| macOS | Intel | `.dmg` |
| Windows | x64 | `.exe` (NSIS installer) |

## Auto-Updates

Synap Desktop checks for updates automatically on startup. When a new version is available, a non-intrusive banner appears with the option to download and install the update without leaving the app.

The app verifies the cryptographic signature of every update before installing to ensure authenticity.

## About This Repository

This repository hosts only the compiled release binaries. The source code is maintained in a separate private repository.

Releases are published automatically via CI/CD when a new version is tagged.
