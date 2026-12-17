# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v2.6.1-v0.2.6] - 2026-12-17

### Changed

- OpenCode from v2.5.1 to v2.6.1, see the release notes of [v2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0) and [v2.6.1](https://github.com/anomalyco/opencode/releases/tag/v2.6.1)
- `peakimages/alpine` image of the `build` stage from 3.25.0-builder-v0.2.0 to 3.25.1-builder-v0.2.3
- busybox from 1.38.0-r9 to 1.38.0-r13, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/busybox)
- curl from 8.23.0-r0 to 8.24.0-r0, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/curl)
- gh from 2.107.0 to 2.108.0, see its [release notes](https://github.com/cli/cli/releases/tag/v2.108.0)
- mise from 2026.12.6 to 2026.12.10, see its [release notes](https://github.com/jdx/mise/releases/tag/v2026.12.10)

## [v2.5.1-v0.2.5] - 2026-12-11

### Changed

- gh from 2.106.1 to 2.107.0, see its [release notes](https://github.com/cli/cli/releases/tag/v2.107.0)

## [v2.5.1-v0.2.4] - 2026-12-09

### Changed

- OpenCode from v2.4.6 to v2.5.1, see the release notes of [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0) and [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1)
- mise from 2026.12.5 to 2026.12.6, see its [release notes](https://github.com/jdx/mise/releases/tag/v2026.12.6)

## [v2.4.6-v0.2.3] - 2026-12-08

### Changed

- OpenCode from v2.4.5 to v2.4.6, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.6)
- mise from 2026.12.4 to 2026.12.5, see its [release notes](https://github.com/jdx/mise/releases/tag/v2026.12.5)

## [v2.4.5-v0.2.2] - 2026-12-06

### Changed

- mise from 2026.12.3 to 2026.12.4, see its [release notes](https://github.com/jdx/mise/releases/tag/v2026.12.4)

## [v2.4.5-v0.2.1] - 2026-12-05

### Changed

- OpenCode from v2.4.4 to v2.4.5, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)
- xz from 5.8.4-r0 to 5.8.5-r0, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/xz)

### Fixed

- Builds of OpenCode v2.4.5 failing as OpenCode now downloads ripgrep to embed it in its binary, the build skips the download because the image installs ripgrep and OpenCode finds rg on PATH

## [v2.4.4-v0.2.0] - 2026-12-04

### Changed

- Alpine from the 3.24 line to the 3.25 line with its packages, see its [release notes](https://alpinelinux.org/posts/alpine-3.25.0-released/)
- Build stage from the official alpine image to the builder variant of [peakimages/alpine](https://github.com/peakimages/alpine)
- gh from 2.106.0 to 2.106.1, see its [release notes](https://github.com/cli/cli/releases/tag/v2.106.1)
- mise from 2026.12.2 to 2026.12.3, see its [release notes](https://github.com/jdx/mise/releases/tag/v2026.12.3)

### Fixed

- Rebuilds giving another image once Alpine updated binutils or another package of the build stage, every package the build stage installs is now pinned
- Rebuilds of an older commit giving a different image digest per platform once BuildKit or the Dockerfile frontend released a new version, every commit now pins the exact versions of buildx, BuildKit, the Dockerfile frontend and the SBOM generator it builds with

## [v2.4.4-v0.1.2] - 2026-12-03

### Changed

- OpenCode from v2.4.3 to v2.4.4, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.4)
- busybox from 1.37.0-r31 to 1.37.0-r32, see its [package](https://pkgs.alpinelinux.org/package/v3.24/main/x86_64/busybox)
- mise from 2026.11.14 to 2026.12.2, see its [release notes](https://github.com/jdx/mise/releases/tag/v2026.12.2)

## [v2.4.3-v0.1.1] - 2026-11-29

### Changed

- OpenCode from v2.4.2 to v2.4.3, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)

## [v2.4.2-v0.1.1] - 2026-11-26

### Changed

- OpenCode from v2.4.1 to v2.4.2, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.2)

## [v2.4.1-v0.1.1] - 2026-11-26

### Changed

- gh from v2.104.0 to v2.106.0
- mise from v2026.11.9 to v2026.11.14
- zstd from 1.5.7 to 1.6.0

## [v2.4.1-v0.1.0] - 2026-11-23

### Changed

- OpenCode from v2.3.2 to v2.4.1, see the release notes of [v2.4.0](https://github.com/anomalyco/opencode/releases/tag/v2.4.0) and [v2.4.1](https://github.com/anomalyco/opencode/releases/tag/v2.4.1)

## [v2.3.2-v0.1.0] - 2026-11-18

### Changed

- OpenCode from v2.3.1 to v2.3.2, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.3.2)

## [v2.3.1-v0.1.0] - 2026-11-18

### Changed

- OpenCode from v2.3.0 to v2.3.1, see its [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.3.1)

## [v2.3.0-v0.1.0] - 2026-11-17

### Added

- Hardened OpenCode server image on `scratch` with the tools an agent needs, compiled from the tagged source
  - The image runs as the `nonroot` user `65532`, with the OpenCode server on port 4096 or the port of `OPENCODE_PORT`
  - OpenCode generates a password on the first start and keeps it out of the log, `OPENCODE_PASSWORD` or `OPENCODE_PASSWORD_FILE` can be used to set your own of at least 32 characters
  - The health check asks the OpenCode server for its status
  - A read-only root filesystem needs no `/tmp` mount, temporary files then go to `/home/nonroot/.tmp`, cleared on every start
  - `bash`, GNU tools, `git`, `gh`, `curl`, `jq`, `make`, `gcc`, `mise` and an SSH client are pre-installed
  - mise installs the tools of a project into `/home/nonroot` on their first use or from its `mise.toml`
  - A patch can raise npm packages with a known vulnerability before OpenCode does
  - The platforms are `amd64` and `arm64`
