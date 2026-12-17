[简体中文](Media-Capture-Guide.en) | **English** · [← Wiki Home](Home.en)

# Media Capture Guide & Visual Asset Inventory

This page tracks every live visual asset already shipped in the Forge public showcase alongside the structured checklist for remaining screenshots and demo videos.

## Captured Visual Assets Inventory

All 46 assets below are sanitized, verified, and live in the README and Wiki today:

| Asset File | Type | Theme / Locale | Where Used |
|---|---|---|---|
| `hero-banner.png` / `hero-banner-zh.png` | Raster Banner | EN & ZH | `forge/README(.en).md` top showcase |
| `forge-logo.svg` | Vector Logo | Neutral | `forge/README(.en).md` & `forge-workspace/README(.en).md` header |
| `arch-forge-{light,dark}.svg` | Layered Vector SVG | EN Light & Dark | `forge/README.en.md` & `Architecture-and-Sync.en` |
| `arch-forge-zh-{light,dark}.svg` | Layered Vector SVG | ZH Light & Dark | `forge/README.md` & `Architecture-and-Sync` |
| `arch-workspace-{light,dark}.svg` | Layered Vector SVG | EN Light & Dark | `forge-workspace/README.en.md` & `Deployment-and-Workspace.en` |
| `arch-workspace-zh-{light,dark}.svg` | Layered Vector SVG | ZH Light & Dark | `forge-workspace/README.md` & `Deployment-and-Workspace` |
| `arch-plugin-{light,dark}.svg` / `arch-plugin-zh-{light,dark}.svg` | Plugin Architecture Vector SVG (4 files) | EN & ZH, Light & Dark | `Architecture-and-Sync(.en)` Plugin System section |
| `arch-network-topo-{light,dark}.svg` / `arch-network-topo-zh-{light,dark}.svg` | Cross-Subnet Engineering Network Topology Vector SVG (4 files) | EN & ZH, Light & Dark | `Architecture-and-Sync(.en)` & `Deployment-and-Workspace(.en)` |
| `seq-build-flow-{light,dark}.svg` / `seq-build-flow-zh-{light,dark}.svg` | Build Sequence Vector SVG (4 files) | EN & ZH, Light & Dark | `Architecture-and-Sync(.en)` End-to-End Build Lifecycle |
| `client-ui-en-{light,dark}.png` | Real `forge ui` Capture (`1440×900 @2x`) | EN Light & Dark | `forge/README.en.md` & `Client-CLI-and-Observatory.en` (side-by-side comparison) |
| `client-ui-zh-{light,dark}.png` | Real `forge ui` Capture (`1440×900 @2x`) | ZH Light & Dark | `forge/README.md` & `Client-CLI-and-Observatory` (side-by-side comparison) |
| `client-ui-en-{light,dark}-annotated.png` | Annotated `forge ui` Callout Map (①–⑥, `1440×900 @2x`) | EN Light & Dark | `forge/README.en.md` & `Client-CLI-and-Observatory.en` (adaptive `<picture>`) |
| `client-ui-zh-{light,dark}-annotated.png` | Annotated `forge ui` Callout Map (①–⑥, `1440×900 @2x`) | ZH Light & Dark | `forge/README.md` & `Client-CLI-and-Observatory` (adaptive `<picture>`) |
| `client-ui-demo-{en,zh}.mp4` | Real Interactive `forge ui` Demo Video (H.264 `yuv420p`, `1440×900`) | EN & ZH | `forge/README(.en).md` & `Client-CLI-and-Observatory(.en)` |
| `antigravity-forge-build-ui.png` | Real IDE Capture | Single | `forge/README(.en).md` & `IDE-and-AI-Integrations(.en)` |
| `claude-code-forge-band.png` | Real Claude Code `AbovePrompt` Mod Capture (Build stage, `@2x`) | Single | `forge/README(.en).md` & `IDE-and-AI-Integrations(.en)` |
| `claude-code-forge-band-sync.png` | Real Claude Code `AbovePrompt` Mod Capture (Sync stage, `@2x`) | Single | `IDE-and-AI-Integrations(.en)` |
| `manager-dashboard-{en,zh}.png` | Manager Web `/` Capture (`1440×900 @2x`) | EN & ZH | `forge/README(.en).md` & `Deployment-and-Workspace(.en)` |
| `manager-telemetry-{en,zh}.png` | Manager Web `/runner-telemetry` Full-Page Capture (`@2x`) | EN & ZH | `forge/README(.en).md` & `Deployment-and-Workspace(.en)` |
| `manager-job-detail-{en,zh}.png` | Manager Web `/jobs/:id` Full-Page Capture (`@2x`) | EN & ZH | `forge/README(.en).md` & `Deployment-and-Workspace(.en)` |
| `manager-relays-{en,zh}.png` | Manager Web `/relays` Capture (`1440×900 @2x`) | EN & ZH | `forge/README(.en).md` & `Deployment-and-Workspace(.en)` |
| `manager-webhooks-{en,zh}.png` | Manager Web `/webhooks` Capture (`1440×900 @2x`) | EN & ZH | `forge/README(.en).md` & `Deployment-and-Workspace(.en)` |

> [!TIP]
> **Asset Path Mapping**: Inside the local preview bundle, Markdown pages reference `./assets/<file>`. When publishing to the main `forge` GitHub repository and `<repo>.wiki.git`, mirror these files to `docs/assets/<file>` (or host under a dedicated wiki `assets/` folder) and update relative links accordingly.

## Bilingual Capture Policy

Follow two simple rules whenever recording new screenshots or demo clips:

1. **Bilingual UI Surfaces (Both EN & ZH Required)**: For interfaces that support locale switching (such as `forge ui` and Manager Web), capture matching **English and Simplified Chinese** pairs — plus Light & Dark variants where theme switching is supported.
2. **Single-Version Demos & Clips (Default to Chinese UI)**: For screen recordings (`.mp4` / `.gif`) or single-locale IDE captures where maintaining two separate recordings is impractical, default to the **Simplified Chinese UI** with clear English/Chinese captions in surrounding docs.

## Remaining Media Capture Checklist

Use the structured specs below when recording the remaining 2 video showcase assets (`MEDIA-01`, `MEDIA-02`, and `MEDIA-06` have been captured and shipped above):

> [!NOTE]
> **[MEDIA-04 · Demo Video] Native Android Studio Plugin — Run/Debug & Breakpoint Hit**
> - **Target view**: Android Studio `2025.3+` toolbar Run/Debug click → remote Gradle build progress → multi-device APK install → real-device Java breakpoint hit in XDebug
> - **Format & size**: MP4 (H.264, `1920 × 1080`, `30 fps`, `15–30s`, single version defaulting to Chinese UI)
> - **Asset path**: `docs/assets/demo-android-studio-debug.mp4`
> - **Notes**: Keep project name as `demo-android-app` (`com.example.demoapp`), highlight Build Variant selection, remote/local layered status, and debugger variable inspection.

> [!NOTE]
> **[MEDIA-05 · Demo Video] CLI & AI Agent Workflow — `forge run`, Antigravity & Claude Code Band**
> - **Target view**: Split-screen capture of `forge run` / Antigravity `Forge Build` panel or Claude Code bottom Status Band driving a remote build from prompt to pulled APK
> - **Format & size**: MP4 (H.264, `1920 × 1080`, `30 fps`, `15–30s`, single version defaulting to Chinese UI)
> - **Asset path**: `docs/assets/demo-ai-agent-workflow.mp4`
> - **Notes**: Showcase `.forge/recipe.md` discovery and live stage updates without log spam (the standalone `forge ui` interactive walkthrough is already shipped as `client-ui-demo-{en,zh}.mp4`).

## Sanitized Demo Data Guidelines

Before taking any screenshot or recording, verify every visible string uses sanitized fixture identifiers:

| Entity | Approved Public Placeholder | Never Show |
|---|---|---|
| **Developer Hostname** | `dev-mbp-01`, `dev-laptop-02` | Real personal names or corporate laptop serials |
| **Runner Names** | `runner-linux-01`, `runner-linux-02`, `runner-macos-01` | Internal team prefixes or real server names |
| **Project & Package IDs** | `demo-android-app`, `demo-ios-app`, `mobile-sdk`, `com.example.demoapp` | Internal business apps or proprietary SDK names |
| **Artifacts & Domains** | `demo-app-1.8.0-debug.apk`, `forge.example.com`, `registry.example.com` | Internal Git hosts, real LAN/WAN IPs, or `fgp_*` real tokens |

## GitHub `<picture>` Light/Dark Embed Template

Use GitHub's native `<picture>` pattern so diagrams and screenshots adapt automatically when readers toggle GitHub's theme:

```html
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/example-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/example-light.png" />
    <img src="docs/assets/example-light.png" alt="Descriptive alt text" width="100%" />
  </picture>
</div>
```
