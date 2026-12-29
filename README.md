<h1 align="center">
  <img align="top" width="44" src="https://raw.githubusercontent.com/TerminusDeus/redream-linux-release/refs/heads/main/assets/logo44.png">
  <span>Redream Linux Releases</span>
</h1>


<p align="center">
  <a href="https://github.com/TerminusDeus/redream-linux-release/releases/latest" target="_blank"><img alt="release" src="https://img.shields.io/github/v/release/TerminusDeus/redream-linux-release?label=release&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://github.com/TerminusDeus/redream-linux-release/actions/workflows/release.yml" target="_blank"><img alt="build" src="https://img.shields.io/github/actions/workflow/status/TerminusDeus/redream-linux-release/release.yml?branch=main&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
</p>

## Overview

GitHub Action that converts the latest **Redream** (`https://redream.io/download`) Linux `x86_64` `.tar.gz` development build into a portable **AnyLinux AppImage** and publishes it as a GitHub Release.

## Why?

Redream on Linux:
- ❌ Only ships a `.tar.gz` archive for `x86_64`
- ❌ Doesn't auto-update on Linux
- ❌ Doesn't provide a fixed versioned download URL

This makes it hard for Linux users to keep Redream up to date, so this action solves that by:
- Scraping the latest Linux `x86_64` development build from `redream.io/download`
- Validating that the resolved `.tar.gz` download exists (HTTP 200) before building
- Checking if that version already exists as a GitHub release
- If not, extracting the `redream` binary, converting it to a self-contained AnyLinux AppImage with [`quick-sharun`](https://pkgforge-dev.github.io/Anylinux-AppImages/HOW-TO-MAKE-THESE.html), generating a SHA256 checksum, and publishing a release

Linux users can then update via GitHub releases, scripts, or AppImage managers using a consistent URL.

## Available Downloads

Each release includes:
- **x86_64 (AMD/Intel AppImage)**: `Redream-<VERSION>-x86_64.AppImage`
- **SHA256 checksum**: `Redream-<VERSION>-x86_64.AppImage.sha256`

`<VERSION>` is the upstream Redream development build version (for example `1.5.0-1240-gc41f7f2`).

> Only Linux `x86_64` AnyLinux AppImage builds are published. ARM64 and ARMv7 are not supported.

## Install & Update with `bin`

Install and track the latest Redream AppImage via the [`bin`](https://github.com/marcosnils/bin) CLI:

```bash
bin install -a https://github.com/TerminusDeus/redream-linux-release
```

Update to the latest release:

```bash
bin update redream.appimage
```

## Setup Auto Updates with Gear Lever

To automate updates for your Redream AppImage on Linux, use [Gear Lever](https://github.com/mijorus/gearlever). It supports update sources like GitHub releases and wildcard URLs.

- **x86_64 (AppImage)**
  ```
  https://github.com/TerminusDeus/redream-linux-release/releases/download/*/Redream-*-x86_64.AppImage
  ```

Gear Lever can automatically resolve wildcard update URLs from GitHub releases so new Redream builds are picked up without manual downloads. For more detailed instructions, refer to the [update guide](https://mijorus.it/posts/gearlever/update-url-info/).

## Linux Runtime Notes

- The AppImage is `x86_64` only.
- Built with OpenGL, Vulkan, and PulseAudio support deployed via `quick-sharun`.
- Packaged as an **AnyLinux AppImage** (`uruntime` + `sharun`), so it runs on `x86_64` systems without requiring `libfuse2` or host `glibc` dependencies (falling back automatically to user namespaces or extraction if FUSE is unavailable).
- Your system's graphics drivers still provide the actual OpenGL/Vulkan implementation.

## 📅 Release Status
- **⏳ Last Released On**: 2026-12-29 00:06:20 UTC
- **🔄 Last Run**: 2026-12-29 00:06:20 UTC
