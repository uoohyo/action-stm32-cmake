<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <img src="./.github/action-stm32-cmake_banner.png" alt="action-stm32-cmake_banner" width="800" />
</p>

<p align="center">
  <a href="https://github.com/uoohyo/action-stm32-cmake/actions/workflows/sync-versions.yml"><img src="https://img.shields.io/github/actions/workflow/status/uoohyo/action-stm32-cmake/sync-versions.yml?branch=main&label=sync&logo=github-actions&style=flat-square" alt="Sync STM32CubeCLT Versions" /></a>
  <a href="https://github.com/uoohyo/action-stm32-cmake/releases"><img src="https://img.shields.io/github/v/release/uoohyo/action-stm32-cmake?logo=github&style=flat-square" alt="GitHub Release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License: MIT" /></a>
  <a href="https://github.com/uoohyo/docker-stm32-cmake/blob/main/docs/versions.md"><img src="https://img.shields.io/badge/STM32CubeCLT-v1.11--v1.23-blue?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEyIDJDNi40OCAyIDIgNi40OCAyIDEyczQuNDggMTAgMTAgMTAgMTAtNC40OCAxMC0xMFMxNy41MiAyIDEyIDJ6bTAgMThjLTQuNDEgMC04LTMuNTktOC04czMuNTktOCA4LTggOCAzLjU5IDggOC0zLjU5IDgtOCA4eiIvPjwvc3ZnPg==&style=flat-square" alt="STM32CubeCLT Versions" /></a>
  <a href="https://hub.docker.com/r/uoohyo/stm32-cmake"><img src="https://img.shields.io/docker/v/uoohyo/stm32-cmake?label=docker-stm32-cmake&logo=docker&sort=semver&style=flat-square" alt="Docker Image" /></a>
</p>
<!-- markdownlint-enable MD033 MD041 -->

The [action-stm32-cmake](https://github.com/uoohyo/action-stm32-cmake) GitHub Action provides an automated environment for building STM32 projects using CMake and the [STM32CubeCLT](https://www.st.com/en/development-tools/stm32cubeclt.html) (STMicroelectronics Command Line Tools). This action facilitates continuous integration and delivery (CI/CD) for embedded STM32 projects, leveraging pre-built Docker images with all necessary tools pre-installed.

## Overview

This action uses **pre-built Docker images** from [docker-stm32-cmake](https://github.com/uoohyo/docker-stm32-cmake) with STM32CubeCLT already installed. Build time is typically **1–3 minutes** for pulling the image and building your project.

> **Note:** This action runs inside a Docker container and requires a **Linux** runner (e.g. `ubuntu-22.04`).

Supported STM32CubeCLT versions: **v1.11.1 – v1.21.0** (see [available versions](https://github.com/uoohyo/docker-stm32-cmake/blob/main/docs/versions.md))

## Usage

To use this action in your workflow, add the following steps to your `.github/workflows` YAML file:

```yaml
name: Build STM32 CMake Project

on:
    push:
        branches: [ main ]
    pull_request:
        branches: [ main ]

jobs:
    build:
        runs-on: ubuntu-22.04
        steps:
        - uses: actions/checkout@v5
        - name: Build with STM32CubeCLT
          uses: uoohyo/action-stm32-cmake@v1.21.0
          with:
              project-path: 'firmware'
              build-config: 'Release'
              build-target: 'all'
```

## Selecting a STM32CubeCLT Version

The STM32CubeCLT version is determined by the **action tag** you specify. Each tag corresponds to a specific STM32CubeCLT version from [docker-stm32-cmake](https://github.com/uoohyo/docker-stm32-cmake).

### Version Tag Examples

```yaml
# Use a specific STM32CubeCLT version (recommended for reproducible builds)
- uses: uoohyo/action-stm32-cmake@v1.21.0

# Use the latest patch version within v1.21.x
- uses: uoohyo/action-stm32-cmake@v1.21

# Use the latest minor version within v1.x
- uses: uoohyo/action-stm32-cmake@v1
```

### Available Versions

See the full list of supported STM32CubeCLT versions in [docker-stm32-cmake/docs/versions.md](https://github.com/uoohyo/docker-stm32-cmake/blob/main/docs/versions.md) or check the [releases page](https://github.com/uoohyo/action-stm32-cmake/releases).

## Inputs

### project-path (required)

The relative path from the repository root to the CMake project directory containing `CMakeLists.txt`. This path is resolved against the repository root (`/github/workspace`) inside the Docker container.

```yaml
with:
    project-path: 'path/to/cmake/project'
```

### build-config (optional)

The CMake build type/configuration. Common values include `Debug` or `Release`.

```yaml
with:
    build-config: 'Release'  # Optional, defaults to 'Debug'
```

Default Value: If not specified, the build configuration defaults to `Debug`.

### build-target (optional)

The CMake build target to compile. Use `all` to build all targets, or specify a specific target name defined in your `CMakeLists.txt`.

```yaml
with:
    build-target: 'firmware.elf'  # Optional, defaults to 'all'
```

Default Value: If not specified, the build target defaults to `all`.

### cmake-args (optional)

Additional CMake arguments to pass during configuration. Useful for defining custom variables, toolchain files, CMake presets, or other CMake options.

**Using CMake Presets:**

```yaml
with:
    cmake-args: '--preset Debug'
```

**Using Custom Variables:**

```yaml
with:
    cmake-args: '-DCMAKE_TOOLCHAIN_FILE=../cmake/stm32-gcc.cmake -DTARGET_MCU=STM32F407VG'
```

**Note:** When using `--preset`, the `build-config` parameter is ignored as the preset defines its own configuration.

Default Value: If not specified, no additional arguments are passed to CMake.

## Included Tools

The Docker image includes the following tools from STM32CubeCLT:

| Component               | Description                                    |
| ----------------------- | ---------------------------------------------- |
| **STM32CubeMX**         | STM32 initialization code generator            |
| **STM32CubeProgrammer** | STM32 programming and debugging tool           |
| **GNU ARM Toolchain**   | arm-none-eabi-gcc for ARM Cortex-M compilation |
| **CMake**               | Build system generator (v3.22+)                |
| **Ninja**               | Fast build system                              |
| **Git**                 | Version control                                |

## Example Workflows

### Basic CMake Build

```yaml
- uses: uoohyo/action-stm32-cmake@v1.21.0
  with:
    project-path: 'firmware'
    build-config: 'Debug'
```

### Multi-Target Build

```yaml
- uses: uoohyo/action-stm32-cmake@v1.21.0
  with:
    project-path: 'firmware'
    build-config: 'Release'
    build-target: 'bootloader.elf'
```

### Custom Toolchain

```yaml
- uses: uoohyo/action-stm32-cmake@v1.21.0
  with:
    project-path: 'firmware'
    build-config: 'Release'
    cmake-args: '-DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-arm.cmake'
```

### CMake Presets (STM32CubeMX Projects)

Projects generated by STM32CubeMX include CMakePresets.json for multi-configuration builds:

```yaml
- uses: uoohyo/action-stm32-cmake@v1.21.0
  with:
    project-path: 'firmware'
    cmake-args: '--preset Debug'
    # Note: build-config is ignored when using presets
```

Using presets with a build matrix:

```yaml
jobs:
  build:
    runs-on: ubuntu-22.04
    strategy:
      matrix:
        preset: [Debug, Release, MinSizeRel]
    steps:
      - uses: actions/checkout@v5
      - name: Build ${{ matrix.preset }}
        uses: uoohyo/action-stm32-cmake@v1.21.0
        with:
          project-path: 'firmware'
          cmake-args: '--preset ${{ matrix.preset }}'
```

**Requirements:**
- CMakePresets.json must exist in your project
- The preset must define a `binaryDir` pattern (typically `build/${presetName}`)

## License

[MIT License](./LICENSE)

Copyright (c) 2026 [uoohyo](https://github.com/uoohyo)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Release verification

See [release propagation and verification](docs/release-verification.md) for stage-specific readiness, manual recovery, and immutable tag behavior.

### Quoting `cmake-args`

Arguments support whitespace separators, single/double quotes, and backslash escapes.
For example, `--preset "Custom Debug" -DNAME="hello world"` preserves each quoted
value as one argument. Empty quoted arguments are preserved; unmatched quotes and
trailing escapes fail explicitly. Shell expansion is never performed: `$HOME`,
`$(command)`, backticks, globs, and shell operators are passed as literal text.
Use CMake presets for complex toolchain settings. This behavior applies to refs
containing the parser update, not to older immutable toolchain tags.

### Republishing Action fixes for existing versions

Toolchain tags identify both a pinned compiler image and an Action implementation.
Changing `main` alone does not update existing tagged code. The manual existing-version
refresh procedure in [release verification](docs/release-verification.md) republishes
explicitly selected deployed refs with verified backup branches, recovery ledgers, and
expected-old-OID leases. It preserves each toolchain version's Docker pin and does not
change the installation model. Scheduled synchronization never opts into this mode.

Test the final implementation and coordinate the exact version list before running
refresh. Partial failure is not atomic; inspect the recorded per-version results.

## Automatic downstream verification

The Docker documentation workflow sends a `repository_dispatch` after reading registry availability. This Action reconciles deployed full-version tags, Releases and aliases, updates its badge using successfully reconciled releases, then notifies the sample repository. Weekly and manual runs also reconcile missed notifications. A notification means verification was requested, not that the samples passed.

Set `PAT_TOKEN` with Contents write access to the sample repository for cross-repository notifications. The repository's `GITHUB_TOKEN` cannot write to a different repository. Notification failures fail the workflow and can be retried without moving valid full-version tags. Existing Action tags retain their source unless a maintainer uses the explicit selected refresh workflow and its backup ledger. An image digest change still causes the samples to revalidate that version.
