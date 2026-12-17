[简体中文](Client-CLI-and-Observatory.en) | **English** · [← Wiki Home](Home.en)

# Client CLI, Configuration & Local Observatory

`forge` is a single self-contained Rust binary (`crates/forge-client/`) that serves as the CLI, background file-watcher daemon, local web observatory (`forge ui`), and remote diagnostics toolkit.

## Installation & Explicit Updates

Install directly from your team's Forge Manager instance (downloads and verifies `SHA-256` automatically):

```bash
# macOS (arm64) & Linux (x86_64)
curl -fsSL https://forge.example.com/install.sh | sh
```

```powershell
# Windows (x86_64 — evolving platform support)
irm https://forge.example.com/install.ps1 | iex
```

- **Explicit Manual Upgrade (`forge update`)**: Fetches the active release manifest from Manager, verifies binary checksums, and replaces the local executable. Upgrades are **explicitly manual** (`forge update`) — silent background auto-update is not enabled.
- **Old CLI Version Cleanup (`forge prune`)**: Reclaims old CLI binary directories under the install root that are no longer referenced (works offline; supports `--dry-run` to preview reclaimable space).
- **Plugin System & On-Demand Plugins (`forge-plugin-git`)**: Forge keeps its core engine generic and delivers project-specific capabilities via on-demand plugins fetched from Manager (`/v1/plugins`) with dual-layer `SHA-256` verification into `~/.forge/plugins/`. Currently, the first official built-in plugin (`forge-plugin-git`) pairs with remote `forge-shim` virtualization so Git-aware projects work cleanly without syncing `.git/`.

## Complete `.forge/config.toml` Reference

Every project repository stores its remote build configuration at `.forge/config.toml`. Top-level `manager_url` is mandatory (there is no implicit global fallback).

```toml
name = "demo-android-app"
manager_url = "https://forge.example.com"
token = "fgp_replace_with_project_token"
tags = ["android-docker"]

[images.build]
source = "registry"
image = "registry.example.com/android-build:jdk17-sdk35"

[sync]
# Default excludes: [".git", ".git/**", "**/build/**", ".gradle/**", ".kotlin/**", ".xcode.env.local"]
exclude = [".git", ".git/**", "**/build/**", ".gradle/**", ".kotlin/**", ".idea/**"]
max_materialized_bytes = "8GiB"

[[cache]]
volume = "/srv/forge/cache/demo-android-app/gradle"
mount = "/home/builder/.gradle"

[run]
image = "build"
user = "1000:1000"
network = "host"
env = { GRADLE_USER_HOME = "/home/builder/.gradle" }
artifacts = ["**/build/outputs/apk/debug/**/*.apk"]

[[hooks]]
on = "client"
phase = "before"
script = [["bash", ".forge/hooks/preflight.sh"]]
timeout_secs = 60

[tasks.debug-apk]
image = "build"
tags = ["android-docker"]
user = "1000:1000"
network = "host"
script = [["./gradlew", ":app:assembleDebug", "--no-daemon"]]
artifacts = ["**/build/outputs/apk/debug/**/*.apk"]

[relay]
enabled = true
```

### Configuration Field Reference

| Section / Key | Required | Current Behavior |
|---|---|---|
| `name`, `manager_url`, `token` | Yes | Project identifier, Manager base URL, and scoped project token (`fgp_*` prefix). |
| `tags` | Recommended | Default runner routing tags; matched strictly against Manager-assigned runner tags. |
| `[images.<key>]` | Docker only | Defines named build images (`deny_unknown_fields`): `source = "registry"` with full registry-qualified `image = "..."`; `source = "dockerfile"` with `dockerfile` + optional `context`; or `source = "archive"` with `archive`. |
| `[sync].exclude` | Optional | Glob patterns excluded from CAS sync. Globset requires both `".git"` (for worktree pointer files) and `".git/**"` (for directory contents). |
| `[sync].max_materialized_bytes` | Optional | Upper bound for materialized remote workspace size (default `8GiB`; raise e.g. to `"12GiB"` for large iOS Pods trees). |
| `[[cache]]` | Optional | Host `volume` mounted to container `mount`. Operators must pre-create and `chown` host directories to match `[run].user`. |
| `[run]` | Optional | Default execution context (`image`, `user`, `network`, `env`, `artifacts`) used by `forge run <cmd>`. |
| `[relay]` | Optional | `enabled = true \| false` (`deny_unknown_fields`). Keep `[relay]` at the bottom or avoid placing top-level keys below table headers. |

> [!IMPORTANT]
> **Mandatory `.forge/*/**` Sync Exclusion Rule**: `forge-client` forcibly excludes subdirectories under `.forge/` (such as `.forge/hooks/`) from remote workspace sync. Keep local `on = "client"` hook scripts under `.forge/hooks/`, and place any script that must execute **on the remote runner** directly at `.forge/` root (for example `.forge/build-ios-linux.sh`).

## Named Tasks & Unified Four-Slot Hooks

Named tasks (`[tasks.<name>]`) provide repeatable recipes with explicit configuration — they do **not** implicitly inherit `[run]` fields so every task stays self-contained.

### Four Hook Slots (`[[tasks.<name>.hooks]]`) & Current Execution Boundaries

| Slot (`on` + `phase`) | Where It Runs | Current Runtime Status | Typical Use Case |
|---|---|---|---|
| `client` + `before` | Developer machine before sync | **Live via top-level `[[hooks]]`** (`forge run`); task-level hook is `--dry-run` preview only | Local preflight checks, generated version metadata, env assertions |
| `runner` + `before` | Remote runner before main `script` | **Schema & `--dry-run` preview only** (`forge run` rejects with `EXIT=2`) | Remote tool checks or workspace preparation |
| `runner` + `after` | Remote runner after main `script` | **Schema & `--dry-run` preview only** (`forge run` rejects with `EXIT=2`) | Remote artifact post-checks or packaging summaries |
| `client` + `after` | Developer machine after artifacts are pulled | **Live via `forge pull --task <name> <job_id>`** | Local macOS Keychain IPA signing (`examples/ios-demo` `[tasks.export-ipa]`) |

### Task Execution & CLI Overrides

```bash
# Preview the resolved task command, hooks, image, and tags without running
forge run --task debug-apk --dry-run

# Run a single-step task with no before_script or task-level hooks
forge run --task debug-apk

# Preview ad-hoc JSON-argv --append-before or hook overrides with --dry-run
forge run --task debug-apk --append-before '["echo","Starting build"]' --dry-run
forge run --task debug-apk --no-hook client.before --dry-run

# Two-step remote unsigned build + local client.after signing pattern
forge run --task ios-linux-archive --no-pull
forge pull --task export-ipa <job_id>
```

> [!NOTE]
> **Strict Task Runtime Gate (No Silent Ignores)**: Currently, `forge run --task <name>` executes **single-step `script` tasks with no `before_script` and no task-level hooks**; tasks declaring `before_script`, multi-step `script`, or task-level hooks pass `--dry-run` resolution preview but are explicitly rejected on live `forge run` (`EXIT=2`) rather than silently skipping steps. The two active hook entry points are: (1) top-level `[[hooks]]` (`client.before`, executed by `forge run` prior to submission) and (2) task-level `client.after` (executed via `forge pull --task <name> <job_id>` with `FORGE_CONTEXT_FILE` and `FORGE_RESULT_DIR`). If a `client.after` hook fails, `forge` exits with code **`6` (`LocalActionFailed`)** while leaving the remote job `succeeded` so you can fix local tooling and re-run `forge pull --task` without rebuilding remotely.

Supported task CLI overrides: `--task <name>`, `--dry-run`, `--hook <json>`, `--append-hook <json>`, `--no-hook <on.phase>`, `--before <json-argv>`, `--append-before <json-argv>`, and `--no-before`.

## CLI Subcommands & Exit Codes

> **Explicit `run` Required**: Legacy implicit invocations (`forge <cmd>` / `forge -- <cmd>`) are retired. Always invoke `forge run <cmd>` or `forge run --task <name>`. Global structured output is available via `--output json` or `--output ndjson`.

| Subcommand | Description |
|---|---|
| `forge run [opts] <cmd...>` | Submit a remote build, stream live progress/logs, and pull matched artifacts (unless `--no-pull`). |
| `forge ui [--no-open]` | Launch or reveal the daemon-embedded local web build observatory (`127.0.0.1`). |
| `forge status` | Validate `.forge/config.toml`, Manager reachability, project auth, and matching runners. |
| `forge jobs` | List recent build jobs for the current project / workspace. |
| `forge runners` | Inspect available runners, tags, and online states visible to the project. |
| `forge logs <job_id> [--client] \| --report <report_id>` | Fetch remote runner build logs via Manager proxy; pass `--client` (or `--report <report_id>`) to retrieve `client.log` from uploaded `forge report` diagnostic bundles (`GET /v1/jobs/:jobId/reports` + `GET /v1/reports/:id`). |
| `forge inspect <job_id>` | Show detailed job metadata, stage timings, transport route, and artifact manifest. |
| `forge attach <job_id>` | Re-attach to an in-flight remote build (also used by Android Studio crash recovery). |
| `forge pull [--task <name>] <job_id>` | Download (or delta-pull) build artifacts and optionally run a task's `client.after` hook. |
| `forge cancel <job_id>` | Cancel a queued or running remote job cleanly. |
| `forge history <rm\|restore\|gc\|trash>` | Manage local build history entries shown in `forge ui` (supports soft-delete & restore). |
| `forge daemon <run\|start\|stop\|status>` | Control the background pre-sync & local UI daemon process. |
| `forge debug <state\|network\|connect\|info\|exec>` | Run local diagnostics or initiate pair-code remote troubleshooting sessions. |
| `forge report [job_id]` | Collect sanitized client logs, network diagnostics, and build state and upload to Manager `/reports`. |
| `forge update` | Explicitly check for and install a newer CLI release from Manager. |
| `forge prune [--dry-run]` | Reclaim unreferenced old CLI version directories under the local install root (offline-capable). |
| `forge capabilities` | Emit structured client protocol & feature capabilities for IDE/plugin negotiation. |

### Exit Code Semantics

| Code | Name | Meaning |
|---|---|---|
| `0` | `Success` | Command or remote build succeeded. |
| `1` | `RemoteFailure` | Remote build command returned a non-zero exit code. |
| `2` | `Usage` | Invalid arguments, invalid `.forge/config.toml`, or deterministic policy rejection. |
| `3` | `Infra` | Network, Manager, runner, or transport infrastructure failure. |
| `4` | `NotReady` | Transient retryable state (e.g., no matching runner ready yet or lease busy). |
| `6` | `LocalActionFailed` | Local `client.after` hook failed after a succeeded remote build (remote status stays `succeeded`). |
| `130` | `Canceled` | Interrupted locally (`Ctrl+C` / `SIGINT`). |

*Note for `forge debug exec`*: Uses `CommandExit::Passthrough` — returns the exact remote command exit code, `124` on remote timeout, `125` on Forge transport/session failure, and `130` on local cancellation.

## Local Build Observatory (`forge ui`)

Running `forge ui` starts (or connects to) the local daemon's embedded React web app on `127.0.0.1:<port>` and opens your default browser. It provides:

- **Multi-workspace build history** with instant search, status badges, and soft-delete/restore (`forge history`).
- **5-stage timing breakdown** (`Submit → Sync → Queue → Build → Artifacts`) with live runner log tailing.
- **Delta APK savings & synced file diff** showing exact transferred bytes vs. reused ZIP entries and changed source files.
- **Iroh transport telemetry** (direct QUIC vs. Relay path, active peer latency).
- **Light & dark adaptive UI** plus seamless remote viewing on a phone or secondary machine via `forge ui --no-open` + SSH port forwarding (`ssh -L <port>:127.0.0.1:<port> <host>`).

<div align="center">
  <video src="./assets/client-ui-demo-en.mp4" controls autoplay muted loop playsinline width="100%"></video>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/client-ui-en-dark-annotated.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/client-ui-en-light-annotated.png" />
    <img src="./assets/client-ui-en-light-annotated.png" alt="Annotated Forge Local Build Observatory (forge ui) highlighting areas 1 through 6" width="100%" />
  </picture>
</div>

| Area | Feature Annotation |
|---|---|
| **① Top Control Bar** | Local workstation identity & daemon status, Light/Dark theme switch, EN/ZH toggle, Troubleshooting drawer, Overview & Start Build buttons, and active/queued counters. |
| **② Multi-Project History Sidebar** | Project/workspace grouping, status filters, mini health strips, quick rerun/new build triggers, and local history cleanup / trash restore. |
| **③ Job Header & 5-Stage Timing Cards** | Full command, Iroh direct/relay route & runner info, one-click Rerun / Rerun with edited command, and `Submit → Sync → Queue → Build → Artifacts` stage breakdown. |
| **④ Live Colorized Log Stream** | Real-time SSE log streaming, follow/wrap toggles, instant keyword highlight filter, `build.log` path copy, and fullscreen view. |
| **⑤ Artifacts & Delta Pull Card** | Output size, APK delta pull savings (`11.6 MB` vs. `172 MB` saved), `SHA-256` digest, and Copy Path / Open Folder / Install / Download actions. |
| **⑥ Duration, Sync Diff & Event Timeline** | Historical duration comparison, incremental synced file list (`A`/`M`/`D`), runner environment summary, and full state-transition event timeline. |

<table>
  <tr>
    <th align="center">☀️ Light Theme</th>
    <th align="center">🌙 Dark Theme</th>
  </tr>
  <tr>
    <td><img src="./assets/client-ui-en-light.png" alt="Forge Local Build Observatory — Light Theme" width="100%" /></td>
    <td><img src="./assets/client-ui-en-dark.png" alt="Forge Local Build Observatory — Dark Theme" width="100%" /></td>
  </tr>
</table>

## Diagnostics, Remote Help & Reporting

### Local Health & macOS LNP Checks

```bash
# Inspect local daemon state, endpoints, and cached manifests
forge debug state

# Probe Manager, Runner, and Iroh Relay paths (explicitly detects macOS Local Network Privacy blocks)
forge debug network
```

### Zero-Trust Pair-Code Remote Help

When a developer hits an environment or connectivity issue and needs help from an operator or AI agent on another machine — without sharing SSH keys or exposing inbound ports:

```bash
# 1. Developer starts a time-bounded remote help session and shares the pair code
forge debug connect --ttl 1h --symptom "Gradle build stalls during sync"

# 2. Helper inspects the developer's environment summary via the pair code
forge debug info <PAIR_CODE>

# 3. Helper executes bounded diagnostic commands over the reverse tunnel
forge debug exec <PAIR_CODE> --timeout 60s -- 'forge debug network'
```

### One-Command Diagnostic Report

```bash
# Package recent client logs, environment summary, and job context into Manager /reports
forge report <job_id>

# Retrieve uploaded client.log diagnostic bundles via Manager (by job ID or report ID)
forge logs <job_id> --client
forge logs --report <report_id>
```
