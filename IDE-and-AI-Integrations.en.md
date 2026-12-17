[简体中文](IDE-and-AI-Integrations.en) | **English** · [← Wiki Home](Home.en)

# IDE & AI Coding Agent Integrations

Forge meets engineers inside the tools they already live in — whether clicking standard Run/Debug in Android Studio or delegating build-test loops to Antigravity, Claude Code, and Codex.

## Native Android Studio Plugin

Located in `android-studio-plugin/`, the official Kotlin / IntelliJ Platform plugin (targeting **Android Studio 2025.3+ / 2026.x**) replaces local Gradle compilation with Forge remote builds while preserving the native Android developer workflow:

| Capability | Shipped Behavior |
|---|---|
| **Zero-Muscle-Memory Run & Debug** | Reuses native Android App Run/Debug configurations (`Run` & `Debug` toolbar buttons) — no parallel custom run config to maintain. |
| **Automatic Build Variant Tracking** | Follows the active Android Studio Build Variant (product flavor + build type) automatically when synthesizing Gradle tasks. |
| **Multi-Device & Offline AVD Boot** | Installs pulled APKs across multiple selected physical devices and automatically boots offline Android Virtual Devices (AVDs) before installation. |
| **Real-Device Java Breakpoint Debugging** | Verifies APK `debuggable` flag, launches with `wait-for-debugger`, and attaches native `ddmlib` + IntelliJ XDebug Java debugger seamlessly for live breakpoints. |
| **Layered Remote vs. Local Status** | Clearly separates remote compilation phases (`Submit → Sync → Queue → Build → Artifacts`) from local APK install & debugger attach progress. |
| **Crash Recovery (`forge attach`)** | Persists active job references so if Android Studio restarts mid-build, the plugin can re-attach to the running remote job via `forge attach` instead of starting over. |
| **Versioned NDJSON Protocol** | Communicates with `forge` CLI via strictly JSON-Schema-validated NDJSON events (`ide-protocol/schema/`) and `forge capabilities` handshake negotiation. |

## AI Coding Agent Ecosystem

### Antigravity Native Plugin (`forge-agy-plugin/`)

Built specifically for Antigravity (`plugin/.antigravity-plugin/plugin.json`), the native plugin pairs structured MCP tooling with live visual feedback:

- **`Forge Build` MCP App**: Exposes the `show_progress` tool that renders an embedded interactive build panel directly inside the conversation sidebar — live 5-stage timings, runner log tail, and recent build history.
- **`Forge UI` Sidecar**: Opens the full local `forge ui` observatory inside a persistent Antigravity auxiliary pane when you want deep multi-workspace inspection without leaving the IDE.

<div align="center">
  <img src="./assets/antigravity-forge-build-ui.png" alt="Antigravity Forge Build MCP Panel displaying live stages, logs, and recent builds" width="520" />
</div>

### Claude Code Plugin (`forge-cc-plugin/.claude-plugin/`)

- Bundles the official `forge` engineering skill plus real-time **Status Band** hooks (`hooks/register.tsx`, requires **Claude Code `>= 2.1.290`**).
- Displays compact live remote build stage & runner status in Claude Code's `AbovePrompt` band while isolating builds per session and keeping conversation context clean.

<table>
  <tr>
    <th align="center">Build Stage & Runner Logs</th>
    <th align="center">Source Sync Throughput & ETA</th>
  </tr>
  <tr>
    <td><img src="./assets/claude-code-forge-band.png" alt="Claude Code AbovePrompt Status Band in Build stage" width="100%" /></td>
    <td><img src="./assets/claude-code-forge-band-sync.png" alt="Claude Code AbovePrompt Status Band in Sync transferring stage" width="100%" /></td>
  </tr>
</table>

### Codex Plugin (`forge-cc-plugin/.codex-plugin/`)

- Shares the same `forge` skill workflow and pairs with `forge ui --no-open` URL handoff so Codex can trigger builds, monitor structured `--output ndjson` status, and link the developer directly into the local observatory.

## Host Rules (`AGENTS.md`) & Project Build Recipes (`.forge/recipe.md`)

Forge uses a clean two-layer instruction model so human engineers and multiple AI agents never drift out of sync:

| Layer | File | Purpose & Guardrails |
|---|---|---|
| **Repository Rules** | `AGENTS.md` (+ `CLAUDE.md` `@AGENTS.md` shim) | Single source of truth for Codex, Antigravity, and Claude Code (`<= 24,000` bytes). Verified automatically by `node forge/scripts/check-agent-configs.ts --root .`. |
| **Project Build Recipe** | `.forge/recipe.md` | Checked into each application repository to document exact verified build commands, flavor/scheme names, task names (`--task`), signing requirements, and known caveats. |

### Safety Rules for `.forge/recipe.md`

1. **Always Read First**: AI agents invoking `forge` on an app repository read `.forge/recipe.md` and `.forge/config.toml` before running any build command.
2. **Never Guess Signing Credentials**: For real-device iOS `.ipa` exports or release-signed Android APKs, `.forge/recipe.md` specifies the approved local signing task (`forge pull --task export-ipa <job_id>`). Agents must **never** guess Apple Team IDs, provisioning profiles, Bundle IDs, or keystore passwords.
3. **Keep Secrets Out of Git**: Signing keystores, `.p12` certificates, and project tokens belong in local Keychain / secret vaults or untracked local overrides — never inside `.forge/recipe.md`.

## End-to-End Demo Projects (`examples/`)

The companion [`forge-workspace`](https://github.com/hangox/forge-workspace) template ships two self-contained demo repositories for verifying your cluster before onboarding production codebases:

| Demo Project | Route Verified | Highlights |
|---|---|---|
| **`examples/android-demo`** | Linux Docker Runner (`tags = ["android-docker"]`) | Minimal Gradle APK build, persistent `[[cache]]` volume verification, Plugin System (`forge-plugin-git` + `forge-shim`) Git metadata replay, and delta APK pull. |
| **`examples/ios-demo`** | Dual-Route: macOS Native Runner **and** optional iOS-on-Linux (`tags = ["linux", "ios-linux"]`) | Demonstrates Simulator builds, unsigned arm64 `.xcarchive` cross-compilation (`CODE_SIGNING_ALLOWED=NO`), and local macOS Keychain signing via `forge pull --task export-ipa <job_id>`. |
