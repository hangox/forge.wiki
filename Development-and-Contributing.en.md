[简体中文](Development-and-Contributing.en) | **English** · [← Wiki Home](Home.en)

# Development, Protocol Contracts & Contributing

This guide covers building Forge from source, verifying cross-language protocol contracts, running Docker Compose loopback integration tests, and syncing sanitized public releases.

## Prerequisites

| Toolchain | Required Version | Notes |
|---|---|---|
| **Rust** | **`1.91+`** (Edition 2024) | Pinned in `rust-toolchain.toml` (`channel = "1.91"`). Required by vendored Iroh `1.0.3`. |
| **Node.js** | **`22+`** (LTS) | Used by `manager/`, `manager/web/`, `forge-agy-plugin/`, and verification scripts. |
| **Docker** | Engine + Compose v2 | Required for Docker Runner execution and `tests/integration/` loopback suites. |
| **Go** *(optional)* | `1.22+` | Needed only when rebuilding the static `forge-shim` binary. |
| **JDK 17 / Gradle** *(optional)* | JDK 17 | Needed only when building `android-studio-plugin/`. |

## Local Build & Test Commands

Run the core test suites from the `forge` repository root:

```bash
# 1. Rust workspace (forge-proto, forge-runner, forge-client, forge-plugin-git)
cargo build --workspace
cargo test --workspace

# 2. Forge Manager control plane (TypeScript typecheck + contract/model/db/http tests)
cd manager
npm ci
npm run typecheck
npm test

# 3. Manager Web frontend production build
cd ../manager/web
npm ci
npm run build

# 4. Antigravity plugin (MCP App + Sidecar)
cd ../..
npm --prefix forge-agy-plugin run typecheck
npm --prefix forge-agy-plugin run build
npm --prefix forge-agy-plugin test

# 5. Repository lint, agent config & skill flag guards
bash scripts/lint.sh
bash scripts/check-skill-flags.sh
node scripts/check-agent-configs.ts --root ..
```

> [!TIP]
> **Concurrent Rust Compilation**: When running multiple local tasks or parallel checks on one workstation, share a consistent `CARGO_TARGET_DIR` (or coordinate per workspace) instead of triggering cold workspace rebuilds in separate scratch target folders.

## Protocol Single Source of Truth

Forge eliminates cross-language drift between the TypeScript Manager and Rust Client/Runner by generating schemas and test fixtures from one canonical source:

```text
manager/schema/ (Zod definitions — Single Source of Truth)
       │
       ├──▶ schema/ (Generated JSON Schema files)
       ├──▶ fixtures/protocol/ (Valid & error contract fixtures + manifest)
       └──▶ crates/forge-proto/ (Rust types validated against fixtures in cargo test)
```

### Mandatory Verification Commands After Any Protocol Change

```bash
cd manager
npm run schema:check
npm run semantics:check
npm run error-fixtures:check
npm run fixture-manifest:check
npm run test:contract
```

To regenerate artifacts after intentional schema updates:

```bash
cd manager
npm run schema:generate
npm run error-fixtures:generate
npm run fixture-manifest:generate
```

### Vendored Iroh Integrity Guard

Forge pins Iroh to **`1.0.3`** under `third_party/`. Verify vendored integrity before cutting a release or changing Cargo workspace lockfiles:

```bash
bash scripts/verify-vendored-iroh.sh
```

## Docker Compose Loopback Integration Testing

End-to-end Manager + Runner + Client loopback suites live in `tests/integration/`. Follow four strict resource-hygiene rules whenever running them:

1. **Inspect & Reuse First**: Check for an already-running Forge loopback Compose stack before launching a new one; avoid blind repeated `env.sh up` invocations unless testing isolated parallelism.
2. **Always Pass Explicit `RUN_ID`**: Save the unique `RUN_ID` created by `up` and pass it explicitly to every `status`, test scenario, and `down` command (do not rely on `.last-run-id`).
3. **Mandatory Teardown & Verification**: Whether a test succeeds, fails, times out, or is interrupted, always execute `down --run-id <RUN_ID>` followed by `verify-clean`. Background containers do not reclaim resources on their own.
4. **Clean Multi-Stack Parallelism**: When intentionally running multiple stacks in parallel, document the purpose, assign distinct `RUN_ID`s, and tear down each stack individually.

## Dual-Repo Sanitized Public Release Workflow

Teams maintaining both a private `forge-workspace` (containing real host inventories and deployment runbooks) and a public `forge` engine repository follow a strict linear release-promotion boundary:

| Rule | Why It Matters |
|---|---|
| **Engine vs. Infra Separation** | All real IPs, hostnames, SSH aliases, tokens, and operational incident logs stay strictly inside private `forge-workspace`; `forge` contains only placeholder hostnames (`forge.example.com`, `registry.example.com`) and synthetic RFC 5737 / private demo addresses. |
| **Linear Tag Snapshots** | Public open-source releases are promoted cleanly at verified release tags (e.g., `vX.Y.Z`) rather than leaking internal commit history or unverified scratch branches. |
| **Pre-Publish Sanitization Gate** | Run automated case-insensitive secret/identifier scans across docs, SVGs, fixtures, and assets before pushing any public tag or wiki update. |
| **Honest Scope Disclosure** | Document only verified, shipped capabilities for the current tag; keep unshipped proposals strictly separated from user-facing README and Wiki pages. |
