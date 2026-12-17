[简体中文](Deployment-and-Workspace.en) | **English** · [← Wiki Home](Home.en)

# Deployment, Workspace & Operations Guide

Forge cleanly separates generic open-source engine code (`forge`) from team-specific infrastructure state (`forge-workspace`). This guide covers production cluster rollout, runner architectures, self-hosted Iroh Relay networking, and Manager Web operations.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-workspace-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-workspace-light.svg" />
    <img src="./assets/arch-workspace-light.svg" alt="Forge Workspace and Production Cluster Topology" width="100%" />
  </picture>
</div>

## Why Pair `forge` with `forge-workspace`

| Concern | `forge` (Public Engine Submodule) | `forge-workspace` (Your Private Ops Repo) |
|---|---|---|
| **Contains** | Manager, Rust Runner & Client, plugins, schemas, Dockerfiles, tests | Real host inventories (`machines/`), verification logs (`records/`), 4 ops AI skills, `examples/` |
| **Secret Boundary** | Never contains real IPs, hostnames, SSH paths, or tokens | Holds real non-secret topology; still enforces **zero-plaintext secrets** (inject via secret vault or `0600` temp files) |
| **Upgrading Upstream** | `cd forge && git fetch --tags && git checkout vX.Y.Z` | Commit updated submodule pointer cleanly with zero merge conflicts against infra files |

## 5-Step Production Rollout via `forge-bootstrap`

1. **Create Your Private Ops Repo**: Open [`https://github.com/hangox/forge-workspace`](https://github.com/hangox/forge-workspace), click **`Use this template`**, and clone recursively:
   ```bash
   git clone --recurse-submodules https://github.com/<your-team>/forge-workspace.git
   cd forge-workspace
   ```
2. **Populate Sanitized Inventory (`machines/`)**: Open the workspace root in **Antigravity**, **Claude Code**, or **Codex** and invoke the **`forge-bootstrap`** skill. Record every host with the mandatory three-element identity (**Hostname + IP + Role**) in `machines/machine.md` and `machines/topology.md`, then run read-only preflight checks (`machines/env-checklist.md`).
3. **Deploy Services & Runners**: Use **`forge-deploy`** to deploy `forge-manager` + `forge-web`, Linux Docker Runners, and macOS Native Runners.
4. **(Optional, only when needed) Deploy Self-Hosted Iroh Relay**: Skip this step if workstations and runners sit on the same reachable subnet or can use default public relays; only follow **`iroh-relay-deploy`** to stand up `iroh-relay` (`v1.0.3`) and register it in Manager's RelayMap when subnets are isolated (e.g., Wi-Fi vs. wired LAN) or air-gapped.
5. **Validate End-to-End**: Verify Manager Web and runners via **`forge-admin`**, then run `examples/android-demo` and `examples/ios-demo` before onboarding production repositories.

## Deploying Core Services

### Control Plane: `forge-manager` & `forge-web`
- **`forge-manager`** runs Node.js `22+` with a persistent SQLite volume (Drizzle migrations applied automatically), serving the control-plane API (`/v1/*`), admin API (`/api/*`), self-hosted CLI releases (`/install.sh`, `/install.ps1`, `/v1/client/latest`), and plugin distribution APIs (`/v1/plugins`, `/v1/admin/plugins`, `/api/plugins`).
- **`forge-web`** serves the static React SPA and reverse-proxies `/api/*` and `/v1/*` behind TLS termination.
- Always configure a strong admin password and scoped CI release tokens via environment variables / secret vault — never commit credentials into compose files or `machines/`.

### Linux Docker Runner (`executor_kind = "docker"`)
- Ideal for **Android Gradle** and optional **iOS-on-Linux** containerized builds.
- Uses Docker-outside-of-Docker (DooD) with **identical host-to-container workspace paths** so the runner and ephemeral build containers share exact bind mounts without path ambiguity.
- Pre-create and `chown` persistent cache directories (e.g., `mkdir -p /srv/forge/cache/<project> && chown -R 1000:1000 /srv/forge/cache/<project>`) on every matching runner host before running a project with `[[cache]]`; otherwise Docker creates root-owned directories that non-root Gradle containers cannot write to.
- Assign explicit `tags` in Manager Web (e.g., `["android-docker"]` or `["linux", "ios-linux"]`). Remember the scheduling rule: **tags express ownership/routing, not automatic capability probing**.
- Image source support: `source = "registry"` (recommended in production; always use full registry-qualified image refs), `source = "dockerfile"` (content-hash tagged auto-build caching), and `source = "archive"`.

### macOS Native Runner & `ForgeRunnerAdmin.app`
- Runs directly on macOS build hosts (`executor_kind = "macos-native"`) for native `xcodebuild` Simulator and Device builds with per-developer isolated workspace slots.
- Managed via `launchd` (`gui/$UID` for session management or `/Library/LaunchDaemons/com.forge.native-runner.plist` for boot-time auto-start).
- Optional companion desktop app **[`macos-runner-admin/`](https://github.com/hangox/forge/tree/main/macos-runner-admin)** (`ForgeRunnerAdmin.app`): provides setup, start/stop, and log viewing on macOS hosts while enforcing **100% UI/CLI parity**. All state lives in files under `~/forge-native/` (`runner.toml`, `runner.plist`, `runner.log`); removing the app never interrupts the running service.

### iOS-on-Linux Cross-Build Route (Optional)
- Teams with Linux build fleets can offload both **x86_64 iOS Simulator** builds and **unsigned arm64 Device `.xcarchive`** builds into offline Linux toolchain containers (`tags = ["linux", "ios-linux"]`, `network = "none"`), reserving macOS Native Runners as fallback or verification hosts.
- Code signing keys **never** leave the developer's Mac: remote builds run with `CODE_SIGNING_ALLOWED=NO`, and the developer runs `forge pull --task export-ipa <job_id>` to sign and verify the `.ipa` locally using their macOS Keychain. See `examples/ios-demo` in `forge-workspace` for the complete dual-route template.

## Self-Hosted Iroh Relay (`1.0.3`) & macOS LNP Triage

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-network-topo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-network-topo-light.svg" />
    <img src="./assets/arch-network-topo-light.svg" alt="Iroh Cross-Subnet Engineering Network Topology — Direct QUIC P2P on Wired LAN and Dual-Homed Relay Bridge for Office Wi-Fi" width="100%" />
  </picture>
</div>

> *Same-subnet peers use direct QUIC P2P automatically; isolated Wi-Fi and wired subnets are bridged seamlessly by the central dual-homed Iroh Relay host.*

- **Why Deploy a Dual-Homed / Bridge Relay**: In offices where developer laptops sit on **Wi-Fi** and build servers sit on an isolated **wired LAN**, deploy `iroh-relay` on a host reachable from **both** subnets (such as a dual-homed Linux/macOS bridge node). Same-subnet clients still connect over direct P2P, while Wi-Fi clients automatically traverse the bridge relay without VPNs or overlay lock-in — making Wi-Fi ↔ Ethernet switching effortless.
- **Version Pin & RelayMap Distribution**: Deploy `iroh-relay` (pinned to **`1.0.3`** to match Forge's vendored `iroh` dependency) via Docker on Linux hosts or native binary on macOS hosts, then register its URL and auth token into Manager Web (`/relays`) so `RelayMap` is distributed automatically to all clients and runners without restarting clients.
- **macOS Local Network Privacy (`EHOSTUNREACH` / `os error 65`)**: On macOS 15+, background daemons can be silently blocked from reaching LAN IPs/relays even when `curl` works in a terminal. Use `forge debug network` to distinguish macOS Local Network Privacy blocks from genuine network routing failures, and grant Local Network permission to the terminal / daemon host when diagnosed.

## Manager Web Console & Backend Operations

| Console Route | Purpose & Operational Scope |
|---|---|
| `/` (**Dashboard**) | Cluster throughput, success rate, latency overview, and active runner summary (automatically excludes soft-hidden synthetic test builds) |
| `/jobs`, `/jobs/:id` (**Jobs**) | Filterable build feed, stage timing breakdown, proxied logs, delta-vs-full pull observations, and job cancellation. *Soft-hiding synthetic test jobs (`hidden_at`) is performed via Manager API (`POST /api/jobs/hide` & `/unhide`) / `forge-admin`; Web views automatically hide those records without affecting active-slot scheduling.* |
| `/runners`, `/runners/:id` (**Runners**) | Online/offline status, manager-controlled tags, enable/disable with `state_change_reason` audit trail, and safe 3-guard retirement (`DELETE /api/runners/:id`) |
| `/runner-telemetry` (**Resources**) | Pure-read live CPU, memory, and disk telemetry dashboard across the runner pool |
| `/relays`, `/relays/:id` (**Relays**) | Self-hosted Iroh Relay fleet health and RelayMap management |
| `/projects`, `/projects/:id` (**Projects**) | Project onboarding, scoped `fgp_*` project token issuance/revocation, and reversible archival |
| `/workspaces` (**Workspaces**) | Per-runner remote workspace visibility and on-demand disk cleanup |
| `/reports` (**Reports**) | Searchable client diagnostic bundles uploaded via `forge report` with cleanup controls |
| `/releases` (**CLI Releases**) | Multi-platform CLI binary staging, `SHA-256` verification, release activation gates, and scoped CI release tokens. *Forge's Plugin System artifacts (starting with the official `forge-plugin-git` plugin) are distributed via Manager's backend plugin hub (`/v1/plugins` for client downloads, `/v1/admin/plugins` & `/api/plugins` for management/publishing).* |
| `/webhooks` (**Webhooks**) | Proactive runner alerts (heartbeat offline/recovered, observed critical disk with hysteresis recovery, runner-side faults/soft-degradation, tunnel disconnects, protocol mismatches). Supports **Generic JSON**, **Slack**, **Feishu**, and **DingTalk** adapters with SQLite deduplication, async retries, and full delivery audit history. |
| `/settings` (**Settings**) | Hot-configurable load-aware scheduling toggle/threshold and runner alert thresholds (persisted in SQLite `settings`, projected in memory with zero restart) |

### Console Live Captures

<table>
  <tr>
    <th align="center">Dashboard (<code>/</code>)</th>
    <th align="center">Runner Telemetry (<code>/runner-telemetry</code>)</th>
  </tr>
  <tr>
    <td><img src="./assets/manager-dashboard-en.png" alt="Manager Web Dashboard" width="100%" /></td>
    <td><img src="./assets/manager-telemetry-en.png" alt="Manager Web Runner Telemetry" width="100%" /></td>
  </tr>
  <tr>
    <th align="center">Self-Hosted Iroh Relays (<code>/relays</code>)</th>
    <th align="center">Webhook Alerts (<code>/webhooks</code>)</th>
  </tr>
  <tr>
    <td><img src="./assets/manager-relays-en.png" alt="Manager Web Relays" width="100%" /></td>
    <td><img src="./assets/manager-webhooks-en.png" alt="Manager Web Webhooks" width="100%" /></td>
  </tr>
</table>

<div align="center">
  <img src="./assets/manager-job-detail-en.png" alt="Manager Web Job Detail — Stage Timings, Live Logs, and Delta Pull Observations" width="100%" />
</div>
