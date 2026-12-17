[简体中文](Home.en) | **English** · [← Back to Forge README](https://github.com/hangox/forge)

# Welcome to the Forge Wiki

This wiki is the comprehensive engineering, user, and operations reference for **Forge** — a self-hosted remote build offloading system that connects everyday developer laptops to shared Linux and macOS build machines over direct P2P/Relay connections.

> [!NOTE]
> **Documentation Baseline**: Every command, configuration key, web route, and architecture boundary in this wiki reflects the shipped codebase (`Rust 1.91+` Edition 2024, `Node.js 22+`, `Iroh 1.0.3`, native Android Studio Plugin). Unshipped or future roadmap proposals are explicitly marked as roadmap directions.

## Reading Paths by Role

### For Application Developers
If your team already runs a Forge cluster and you want to offload Android Gradle or iOS Xcode builds from your laptop, IDE, or AI agent:

1. Read **[Client CLI & Observatory](Client-CLI-and-Observatory.en)** to install `forge`, configure `.forge/config.toml`, run your first build, and inspect live progress in `forge ui`.
2. Read **[IDE & AI Integrations](IDE-and-AI-Integrations.en)** to enable native Android Studio Run/Debug, Antigravity `Forge Build`, Claude Code Status Band, Codex, and `.forge/recipe.md`.
3. Bookmark the diagnostics section in **[Client CLI & Observatory](Client-CLI-and-Observatory.en#diagnostics-remote-help--reporting)** for `forge debug network`, pair-code `forge debug connect`, and `forge report`.

### For Platform & Infrastructure Operators
If you are standing up a private Forge cluster for your engineering team:

1. Start from the companion template **[`forge-workspace`](https://github.com/hangox/forge-workspace)** and follow **[Deployment & Workspace](Deployment-and-Workspace.en)**.
2. Understand the decoupled control/data network requirements and overlay-free Iroh Relay model in **[Architecture & Sync](Architecture-and-Sync.en)**.
3. Review Manager Web operations, runner tags, telemetry, and Slack/Feishu/DingTalk/Generic Webhook alerts in **[Deployment & Workspace](Deployment-and-Workspace.en#manager-web-console--backend-operations)**.

### For Core Contributors & Maintainers
If you are modifying Rust crates, Manager control-plane schemas, plugins, or publishing sanitized releases:

1. Follow **[Development & Contributing](Development-and-Contributing.en)** for Rust `1.91+` / Node `22+` setup, Zod → JSON Schema → `forge-proto` contract verification, and Docker Compose loopback tests.
2. Consult **[Media Capture Guide](Media-Capture-Guide.en)** before updating README screenshots, bilingual SVG diagrams, or demo videos.

## System Component Baseline

| Component | Path | Tech Stack | Core Role |
|---|---|---|---|
| **Forge Manager** | `manager/` | TypeScript · Hono · Drizzle · SQLite | Lightweight control plane: auth, scheduling, leases, mutex, telemetry, alerts, CLI & plugin release serving |
| **Manager Web** | `manager/web/` | React · TypeScript · Tailwind · shadcn/ui | Team console: Dashboard, Jobs, Runners & Telemetry, Relays, Projects, Workspaces, CLI Releases, Reports, Webhooks, Settings |
| **Forge Runner** | `crates/forge-runner/` | Rust `1.91+` · Iroh `1.0.3` · Go static `forge-shim` | Heterogeneous executor (Linux Docker + macOS Native), `SHA-256` CAS store, live SSE log server, artifact serving, timeout guards |
| **Forge Client** | `crates/forge-client/` | Rust `1.91+` · Embedded React `ui-app/` | Single-binary CLI, pre-sync file watcher daemon, delta APK puller, local `forge ui` observatory, `forge debug` & `forge report` |
| **Plugin System & Official `forge-plugin-git`** | `crates/forge-plugin-git/`, `forge-shim` | Rust `1.91+` · Go static | Extensible plugin foundation keeping core engine business-agnostic: Manager distribution (`/v1/plugins`), client `SHA-256` verified cache, `forge-shim` virtualization, and first official plugin `forge-plugin-git` for Git-aware projects |
| **Protocol Crate & Schemas** | `manager/schema/`, `crates/forge-proto/` | Zod → JSON Schema → Rust | Single source of truth for control-plane contracts & cross-language fixtures (`fixtures/protocol/`) |
| **Android Studio Plugin** | `android-studio-plugin/` | Kotlin · IntelliJ Platform (Native) | Native Run/Debug, Build Variant tracking, multi-device & AVD boot, real-device Java breakpoints, versioned NDJSON (`ide-protocol/`) |
| **AI Coding Agent Plugins** | `forge-agy-plugin/`, `forge-cc-plugin/` | TypeScript · MCP App · Hooks | Antigravity (`Forge Build` MCP + `Forge UI` Sidecar), Claude Code (Status Band + skill), Codex (`.codex-plugin/` + skill) |
| **macOS Runner Companion** | `macos-runner-admin/` | SwiftUI (`ForgeRunnerAdmin.app`) | Optional desktop setup/control panel for macOS build hosts with strict 100% CLI config parity |

## Complete Wiki Index

| Page | Summary |
|---|---|
| **[Architecture & Sync](Architecture-and-Sync.en)** | Control vs. data plane split, build sequence diagram, SHA-256 CAS, background pre-sync, **Plugin System (`forge-shim` + `forge-plugin-git`)**, Iroh cross-subnet topology, Android & iOS artifact pull, scheduling & timeouts |
| **[Deployment & Workspace](Deployment-and-Workspace.en)** | `forge-workspace` template, `forge-bootstrap`, Manager/Web, Linux Docker, macOS Native, iOS-on-Linux, Iroh Relay & LNP triage, Manager Web & Webhooks |
| **[Client CLI & Observatory](Client-CLI-and-Observatory.en)** | CLI install & `forge update`, `.forge/config.toml` full schema, tasks & hooks, all subcommands & exit codes, `forge ui`, `forge debug` & `forge report` |
| **[IDE & AI Integrations](IDE-and-AI-Integrations.en)** | Native Android Studio Plugin, Antigravity, Claude Code, Codex, `.forge/recipe.md`, and `examples/android-demo` & `examples/ios-demo` |
| **[Development & Contributing](Development-and-Contributing.en)** | Local build & test commands, protocol schema regeneration, Docker Compose loopback testing, and sanitized release sync workflow |
| **[Media Capture Guide](Media-Capture-Guide.en)** | Existing visual assets, remaining `MEDIA` capture specs, bilingual capture rules, sanitized fixtures, and `<picture>` dark/light theming |
