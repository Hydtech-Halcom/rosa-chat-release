<div align="center">

<img src="assets/icon.png" alt="ROSA Logo" width="100" />

# ROSA Chat Release

**Public release mirror for ROSA Chat, the desktop app for the ROSA Edge AI platform**

[Website](https://rosa.halcom.co.id/)&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;[Releases](https://github.com/Hydtech-Halcom/rosa-chat-release/releases)

</div>

---

## About ROSA

[ROSA](https://rosa.halcom.co.id/) is HydTech's edge AI platform for on-device inference on NVIDIA Jetson: OpenAI-compatible serving, a modular AI Gateway, MQTT Gateway, and model pipelines. ROSA Chat is the desktop companion app for managing that stack.

This repository holds **no application code**. It exists so devices can download releases and check for updates.

## Installation

### Windows x64

Download the `.exe` installer (NSIS, per-user) from the latest release and run it.

### Linux ARM64 (NVIDIA Jetson, Raspberry Pi)

```bash
sudo apt install ./rosa-chat-<version>-<date>-linux-arm64.deb
```

A `.deb` cannot be cross-built from Windows. Linux builds run on Linux ARM64 hosts.

## Release Channels

| Channel | Release tag | Notes |
| --- | --- | --- |
| **Dev** | `dev-latest` | Pre-release dev build. Auto-updated by the dev updater key. |
| **Production** | `rosa-chat-v<version>-<date>` | Signed stable builds for Jetson and Windows. |

### Dev build

- Moving tag `dev-latest`, replaced on every dev publish.
- Version format: `0.4.2-dev.1` (serialized debug bundle, identifier `com.halcom.rosa-chat-dev`).
- Published assets:

| File | Description |
| --- | --- |
| `rosa-chat-dev-v<version>-<date>-windows-x64.exe` | Windows NSIS installer |
| `rosa-chat-dev-v<version>-<date>-linux-arm64.deb` | Debian package for ARM64 |
| `*.sig` | Tauri updater signatures |
| `latest-dev.json` | Tauri updater manifest (version, URLs, per-platform signatures, notes) |

### Production build

- Tags: `rosa-chat-v<version>-<date>` or semantic `v<version>`.
- Assets per release:

| File | Description |
| --- | --- |
| `rosa-chat-<version>-<date>-windows-x64.exe` / `.msi` | Windows installers (NSIS / MSI) |
| `rosa-chat-<version>-<date>-linux-arm64.deb` | Debian package for ARM64 |
| `rosa-chat-backend-<version>-<date>.tar.gz` | Backend source bundle |
| `SHA256SUMS.txt`, `release-manifest.json` | Checksums and build metadata |

## Project Overview

ROSA Chat is a native desktop app to manage, interact with, and monitor the ROSA AI Edge stack on edge devices (NVIDIA Jetson AGX Orin) and development platforms (Linux, Windows, macOS). It is a management and interaction layer only: it talks to the AI Gateway, MQTT Gateway, and local runtime over their existing HTTP/WebSocket APIs.

Key features: startup gate, dashboard, chat workspace with SSE streaming and tool execution, AI Gateway and MQTT Gateway management, runtime integration, realtime monitoring, product-key activation with hardware Edge ID verification, and settings.

Tech stack: Tauri 2 (Rust), React 19, TypeScript, Vite, TanStack Router/Query, Tailwind CSS, shadcn/ui. Target platforms: Linux ARM64 (P0), Linux x64 and Windows x64 (P1).

## License

Proprietary, HydTech.
