# Changelog

All notable changes to the CSS Soccer Server will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] - 2026-12-19

### Fixed
- Server crash on round start on 64-bit Linux after the CS:S Dec 15, 2026 update: built on css-server 1.1.3, which ships a SourceMod gamedata override with corrected linux64 team score offsets (Soccer Mod sets the team score every round)

## [1.1.1] - 2026-12-18

### Changed
- Rebuilt on css-server 1.1.2 (latest CS:S dedicated server files from Steam, SourceMod 1.12 git7267) with Soccer Mod v1.5.27

## [1.1.0] - 2026-12-02

### Added
- `css-update` tool (from css-server 1.1.1) for updating SourceMod, MetaMod, SM-RIPExt and Soccer Mod in place from the container shell
- Engine file sync on startup: newer MetaMod/SourceMod/RIPExt files from the image reach a mounted `addons/` volume automatically, without downgrading in-place updates (`CSS_SYNC_ADDONS=0` to disable)

### Changed
- Built on css-server 1.1.1 (SourceMod 1.12 git7264, MetaMod 1.12 git1231, latest CS:S files) with Soccer Mod v1.5.27
- Latest Soccer Mod tag resolved via GitHub's `/releases/latest` redirect instead of the rate-limited API
- CI cache-bust so every build resolves and downloads the latest Soccer Mod release instead of reusing a cached one
- CI: bumped to current GitHub Actions majors (checkout v7, Docker actions v4/v6/v7, all on Node 24) and always pull the latest base image

## [1.0.0] - 2026-02-19

### Added
- Docker image extending css-server base with Soccer Mod, maps, and skins
- Automatic Soccer Mod version resolution from GitHub releases
- Docker Compose stack with MariaDB and soccer-stats services
- Soccer-specific entrypoint with volume auto-population for cfg, addons, maps, materials, models, and sound
- Server config, mapcycle, and MOTD templates
- Soccer Mod config files (admins, skins, downloads, GK areas, join/leave sounds, map defaults)
- GitHub Actions CI/CD pipeline with GHCR publishing
- `+hostname` command line parameter for proper hostname display
- Healthcheck using `srcds_linux64`
- Stats URL environment variable for soccer-stats integration
