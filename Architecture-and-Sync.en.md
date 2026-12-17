[简体中文](Architecture-and-Sync.en) | **English** · [← Wiki Home](Home.en)

# Architecture & Sync Engine

Forge separates orchestration from bulk data transfer so a tiny single-node TypeScript Manager can coordinate dozens of developers and multi-core Linux/macOS runners without becoming a network or disk bottleneck.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-forge-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-forge-light.svg" />
    <img src="./assets/arch-forge-light.svg" alt="Forge System Architecture" width="100%" />
  </picture>
</div>

## Control Plane vs. Data Plane

| Dimension | Control Plane (`manager/`, TypeScript) | Data Plane (`forge-client` ↔ `forge-runner`, Rust) |
|---|---|---|
| **Stack** | Hono + Drizzle ORM + SQLite + React Web | Rust `1.91+` + Iroh `1.0.3` QUIC/Relay (+ optional direct HTTP) |
| **Traffic Profile** | Small JSON control messages (auth, submit, leases, heartbeats, telemetry, webhooks) | High-throughput source blobs, streamed build logs, and multi-hundred-MB APK/IPA/archive artifacts |
| **Source / Artifact Access** | **Never** touches source trees or build artifact bytes | Direct end-to-end transfer with streaming `SHA-256` integrity verification |
| **Protocol Contract** | Single source of truth in `manager/schema/` (Zod → JSON Schema → `forge-proto`) | Authenticated per-job `jobSecret` & signed capability tokens |

## End-to-End Build Lifecycle

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/seq-build-flow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/seq-build-flow-light.svg" />
    <img src="./assets/seq-build-flow-light.svg" alt="Forge End-to-End Build Sequence — Background Pre-Sync and 5-Step Build Lifecycle" width="100%" />
  </picture>
</div>

## Single-File SHA-256 CAS Sync Engine

Built into `crates/forge-runner/src/cas/`, the runner maintains a content-addressed blob pool alongside per-developer isolated workspaces:

- **Immutable `0444` Object Pool**: Synced files are stored under `<workspace_root>/cas/sha256/{h[0..2]}/{sha256}`. On ingest (`UploadBlobs` with batched `zstd` compression), bytes and lengths are streaming-verified against `SHA-256`, written to `cas/tmp/`, `chmod 0o444`, `sync_all()` flushed, closed, and atomically `rename`d into place.
- **Independent Inodes (Strict Ban on Writable Hard Links)**: When materializing blobs into `ws/<key>/src/`, Forge **never** uses writable hard links into the global CAS pool. Build tools frequently mutate files in place; independent inodes with streaming `SHA-256` verification ensure one build can never write through and poison shared objects.
- **Millisecond Single-File Self-Healing**: If disk bit-rot or corruption is detected while materializing a CAS object, the runner immediately `unlink`s the bad CAS file, logs a `WARN`, and returns that `sha256` in `missingBlobs` so the client re-uploads just that single object in the same sync round.
- **Lock-Free Background GC**: Automatically sweeps orphan `cas/tmp/` files (`1h`), evicts cold objects past TTL (`14d`), and enforces a watermark LRU cap (`25 GiB` default).

## Why Sync Feels Instant (Background Pre-Sync & Lightweight Tracking)

With traditional `rsync`, every time you hit build, both your laptop and the remote server have to scan tens of thousands of source files just to figure out what changed — burning seconds before compilation even starts.

Forge eliminates that waiting with two straightforward tricks:

1. **Silently uploads while you code (`forge daemon`)**: As you edit and save files, the background daemon quietly pushes just the handful of modified files to your sticky preferred runner ahead of time. By the moment you run a build command, almost everything is already waiting on the runner.
2. **Both sides keep a lightweight ledger (no full-disk rescans)**: Instead of walking the entire directory tree every time, both client and runner keep a versioned file ledger. When the version numbers match, Forge skips scanning and pushes only the latest delta. Even if you switch runners or restart the daemon and the ledgers diverge, the client pulls the remote ledger and diffs it in memory in milliseconds — plus every `forge run` runs a fast local `stat` safety check right before starting so a missed file-watch event can **never** leave stale code on the runner.

## Plugin System & Project Customization

### Design Philosophy: Generic Core, Project Differences in Plugins

Forge deliberately keeps its core engine **100% business-agnostic**: the core handles only generic CAS source sync, scheduling, transport, and isolated execution. Project-specific build requirements — whether a large Android monorepo reading Git revision/branch metadata during Gradle evaluation, or a complex iOS / multi-platform project requiring custom environment preparation and packaging hooks — are accommodated by **developing and attaching on-demand plugins** rather than hardcoding repository-specific logic into Forge itself.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-plugin-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-plugin-light.svg" />
    <img src="./assets/arch-plugin-light.svg" alt="Forge Plugin System and In-Container forge-shim Virtualization Architecture" width="100%" />
  </picture>
</div>

### Shipped Today: Plugin Foundation & Official `forge-plugin-git`

Forge ships the complete end-to-end plugin distribution and execution foundation alongside its first official built-in plugin, **`forge-plugin-git`**:

- **Manager Plugin Distribution Hub**: Manager hosts versioned plugin binaries across `/v1/plugins` (public client download), `/v1/admin/plugins` (CI release token publishing), and `/api/plugins` (admin session management).
- **On-Demand Client Fetching & Verification**: `forge-client` pulls required plugins automatically on demand, verifies dual-layer `SHA-256` digests, and caches binaries locally under `~/.forge/plugins/`.
- **Zero-Dependency Runner Virtualization (`forge-shim`)**: The runner installs a static Go `forge-shim` binary into `<workspace_root>/.forge-bin/forge-shim` and mounts it read-only alongside the slot's `.runtime/bin` at `/run/forge/bin` ahead of `PATH` inside the minimal container sandbox (which mounts only `ws/<key>/src:rw`).
- **First Official Plugin — `forge-plugin-git` (Git-Aware Projects Without Syncing `.git`)**: Syncing `.git/` across heavy Android monorepos is slow and breaks local `git worktree` setups (where `.git` is a pointer file referencing a host-local `.bare` path). With `[sync].exclude` omitting both `".git"` and `".git/**"`, `forge-plugin-git` collects read-only Git query outputs on the client (commit hash, branch/detached semantics, rev-list counts, status metadata) normalized against `${FORGE_WORKSPACE}`, and `forge-shim` transparently replays them on the remote runner while failing fast (`exit 128`) on mutating/write Git invocations — **zero changes to business build scripts**.

### Project-Specific Plugins for Complex iOS & Multi-Platform Repos *(Roadmap Direction)*

> [!NOTE]
> **Honest Scope (Built-In Today vs. Evolution)**: Today, the production-verified plugin instance is the official `forge-plugin-git` + `forge-shim` workflow backed by Manager's plugin APIs. Building on this verified distribution, verification, and virtualization foundation, Forge is evolving toward an **open project-plugin extension architecture** so teams can author custom project plugins for complex iOS, Android, or other multi-platform builds without patching Forge core.

## Iroh P2P / Relay Transport (Zero Overlay Lock-In)

### Why Iroh + Relay? (Real Office Network Pain Points)

In real office and lab environments, developer laptops typically connect to a **Wi-Fi subnet**, while shared build servers (Linux boxes and Mac minis) sit on a separate **wired LAN subnet** — and the two networks are frequently routed separately or isolated by corporate firewall policy. With naive IP/SSH connections, developers immediately lose access to build machines the moment they unplug Ethernet and switch to Wi-Fi.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-network-topo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-network-topo-light.svg" />
    <img src="./assets/arch-network-topo-light.svg" alt="Iroh Cross-Subnet Engineering Network Topology — Direct QUIC P2P on Wired LAN and Dual-Homed Relay Bridge for Office Wi-Fi" width="100%" />
  </picture>
</div>

> *On the same subnet, client and runner automatically connect over direct QUIC P2P; when Office Wi-Fi and the Wired Build LAN are firewall-isolated, a dual-homed Iroh Relay host bridges both sides seamlessly with zero VPN or overlay configuration.*

Forge adopts **Iroh `1.0.3`** (with a CI-verified vendored multihome relay patch in `third_party/iroh-1.0.3-multihome/`) to bridge this gap transparently:

- **Direct P2P on Same Subnet, Seamless Relay Bridge Across Isolated Subnets**: Client and runner attempt high-speed direct QUIC hole-punching first; whenever the Wi-Fi and wired subnets cannot reach each other directly, traffic automatically routes through a self-hosted **Iroh Relay bridge node** reachable from both networks (distributed dynamically via Manager's `RelayMap`). Switching between Wi-Fi and Ethernet stays completely seamless with zero manual reconfiguration.
- **Strict Overlay-Free Architecture Rule**: Overlay networks and VPNs (Tailscale, ZeroTier, etc.) are **never a prerequisite** for every engineer. Iroh may opportunistically pick an existing overlay interface when faster, but unplugging any overlay network leaves Forge fully functional via direct LAN or self-hosted Relay. Hardcoding overlay IPs into registration or config defaults is forbidden.

## Artifact Pull & Verification (Android Delta APK + iOS Archives & Bundles)

Forge handles both Android and iOS build outputs cleanly with end-to-end streaming integrity verification:

- **Android (ZIP-Entry Delta APK Pull)**: Large mobile builds often produce `150–250 MB` APKs where most native libraries (`.so`) and assets remain unchanged between edits. `forge pull` (and automatic post-build pull) inspects the previous local APK, compares ZIP entry fingerprints against the remote artifact, reuses unchanged entries locally, and fetches only changed ranges/entries — followed by full-file `SHA-256` verification and clear bandwidth-savings output (`delta 11.6 MiB / 184.0 MiB · saved 93.7%`).
- **iOS (`.app` / `.xcarchive` / `.ipa` Archive & Bundle Pull)**: For directory-shaped iOS outputs such as Simulator `.app` bundles or unsigned `.xcarchive` trees, the remote build packages them into a single archive (e.g., `.app.zip` via `ditto`) or produces an `.ipa` directly, then streams the file back to the developer's Mac with parallel hashing and full `SHA-256` verification. Once unpacked locally, it drops straight into `xcrun simctl install` for Simulator runs or hands off to local macOS Keychain signing (`forge pull --task export-ipa <job_id>`) for real-device installation.
- **Structured Pull Telemetry**: Every pull reports mode (`delta` vs. `full`), transferred bytes, throughput, and duration to Manager for `/jobs/:id` visibility.

## Scheduling, Isolation & Timeout Protection

| Mechanism | Purpose (What It Prevents) | How It Works |
|---|---|---|
| **Sticky-First Runner Selection** | Prevents cold-machine cache thrashing — naive "least-busy" routing scatters a developer's builds onto cold hosts and slows everyone down. | Prefers the developer's sticky warm runner that already holds their materialized workspace and pre-synced CAS blobs. |
| **Load-Aware Spillover** | Prevents a popular warm runner from getting overloaded and causing long queues when CPU/memory/disk spikes. | Combines sticky preference with live runner CPU/memory/disk telemetry and hot-configurable spillover thresholds in Manager `/settings`. |
| **Per-Developer Workspace Isolation** | Prevents engineers working on different branches from overwriting each other's source trees or intermediate caches. | Workspaces are physically keyed per developer identity (`ws/<key>/src/`); shared caches mount separately only for concurrency-safe stores. |
| **`(device, project)` Mutex & Leases** | Prevents rapid double-triggers or two tabs from the same workstation from clobbering the same remote workspace mid-compile. | Manager acquires a scoped `(device, project)` mutual-exclusion lock and short-lived lease before dispatch, queueing or explicitly replacing conflicts. |
| **Non-Root Disposable Containers** | Prevents environment drift between builds and stops containers from leaving root-owned files that break cleanup or cache writes. | Linux Docker builds run with `--rm`, explicit `--user <uid>:<gid>` (e.g., `1000:1000`), and pre-owned writable cache mounts (`HOME=/gradle-cache`). |
| **Hard + Idle Dual Timeout Guards** | Prevents runaway builds or hung unit tests from occupying a runner slot indefinitely or being misclassified as runner crashes. | Enforces a hard execution ceiling (`7200s` / 2h) and zero-output idle ceiling (`1800s` / 30m) backed by an atomic `TerminationLatch` (`ManualCancel`, `ExecutionTimeout`, `IdleTimeout`). |
