# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v2.4.4-v0.2.0] - 2026-12-04

### Changed

- alpine image from 3.24.4 to 3.25.0, see its [tags](https://hub.docker.com/_/alpine/tags?name=3.25.0)
- Alpine branch of the packages from v3.24 to v3.25, the branch of the base image
- musl from 1.2.6-r3 to 1.2.6-r7, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/musl)
- libstdc++ from 15.2.0-r5 to 15.2.0-r9, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/libstdc++)
- busybox from 1.37.0-r32 to 1.38.0-r9, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/busybox)
- bash from 5.3.9-r1 to 5.3.9-r2, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/bash)
- git from 2.54.1-r0 to 2.56.1-r0, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/git)
- ripgrep from 15.1.0-r0 to 16.0.0-r0, see its [package](https://pkgs.alpinelinux.org/package/v3.25/community/x86_64/ripgrep)
- coreutils from 9.11-r0 to 9.11-r3, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/coreutils)
- findutils from 4.10.0-r1 to 4.11.0-r2, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/findutils)
- sed from 4.9-r2 to 4.10-r0, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/sed)
- openssh-client-default from 10.3_p1-r2 to 10.6_p2-r0, see its [package](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/openssh-client-default)
- gh from 2.106.0 to 2.106.1, see its [release notes](https://github.com/cli/cli/releases/tag/v2.106.1)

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
