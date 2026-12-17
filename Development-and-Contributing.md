**简体中文** | [English](Development-and-Contributing.en) · [← 返回 Wiki 首页](Home)

# 本地开发、协议契约与贡献指南

本手册面向核心贡献者与维护者，涵盖源码编译、跨语言协议单一真相源校验、Docker Compose 环回集成测试以及双仓脱敏公开发版流程。

## 环境前置要求

| 工具链 | 版本要求 | 说明 |
|---|---|---|
| **Rust** | **`1.91+`**（Edition 2024） | 已通过 `rust-toolchain.toml` 锁定（`channel = "1.91"`），为 vendored Iroh `1.0.3` 的最低编译要求。 |
| **Node.js** | **`22+`**（LTS） | 用于 `manager/`、`manager/web/`、`forge-agy-plugin/` 及各类校验脚本。 |
| **Docker** | Engine + Compose v2 | 用于 Docker Runner 执行与 `tests/integration/` 环回集成测试。 |
| **Go** *(可选)* | `1.22+` | 仅重新编译静态 `forge-shim` 二进制时需要。 |
| **JDK 17 / Gradle** *(可选)* | JDK 17 | 仅编译 `android-studio-plugin/` 时需要。 |

## 本地编译与测试命令

在 `forge` 源码仓库根目录依次运行核心校验：

```bash
# 1. Rust workspace（forge-proto、forge-runner、forge-client、forge-plugin-git）
cargo build --workspace
cargo test --workspace

# 2. Forge Manager 控制面（TypeScript 类型检查 + 契约/模型/数据库/HTTP 单测）
cd manager
npm ci
npm run typecheck
npm test

# 3. Manager Web 前端生产构建
cd ../manager/web
npm ci
npm run build

# 4. Antigravity 插件（MCP App + Sidecar）
cd ../..
npm --prefix forge-agy-plugin run typecheck
npm --prefix forge-agy-plugin run build
npm --prefix forge-agy-plugin test

# 5. 仓库 Lint、Agent 配置与 Skill Flag 白名单门禁
bash scripts/lint.sh
bash scripts/check-skill-flags.sh
node scripts/check-agent-configs.ts --root ..
```

> [!TIP]
> **Rust 并发编译资源建议**：在同一开发机上并行执行多个构建或验证任务时，请合理复用统一的 `CARGO_TARGET_DIR` 并协调并发编译，避免为每次重试反复触发全量冷构建。

## 协议单一真相源（Single Source of Truth）

Forge 通过单一真相源自动生成 JSON Schema 与跨语言夹具，杜绝 TypeScript Manager 与 Rust Client/Runner 之间的协议漂移：

```text
manager/schema/（Zod 定义 — 唯一真相源）
       │
       ├──▶ schema/（自动生成的 JSON Schema 文件）
       ├──▶ fixtures/protocol/（合法与错误契约夹具 + manifest 清单）
       └──▶ crates/forge-proto/（Rust 协议类型，在 cargo test 中消费夹具校验）
```

### 修改任何协议字段后的必跑门禁

```bash
cd manager
npm run schema:check
npm run semantics:check
npm run error-fixtures:check
npm run fixture-manifest:check
npm run test:contract
```

若是有意更新了 Zod Schema，运行以下命令重新生成产物：

```bash
cd manager
npm run schema:generate
npm run error-fixtures:generate
npm run fixture-manifest:generate
```

### Vendored Iroh 完整性守卫

Forge 在 `third_party/` 下将 Iroh 锁定在 **`1.0.3`**。升级依赖或发版前执行校验：

```bash
bash scripts/verify-vendored-iroh.sh
```

## Docker Compose 环回集成测试规范

端到端 Manager + Runner + Client 环回套件位于 `tests/integration/`，执行时严格遵循四条资源卫生纪律：

1. **先查后启、按需复用**：启动前先检查是否已有现存的 Forge 环回 Compose 环境；无明确并行测试需求时直接复用，禁止盲目重复 `env.sh up`。
2. **显式传递 `RUN_ID`**：每次 `up` 保存生成的唯一 `RUN_ID`，后续 `status`、测试场景与 `down` 均显式传参（不依赖 `.last-run-id`）。
3. **强制回收与收尾验证**：无论测试成功、失败、超时或被中断，结束时必须执行 `down --run-id <RUN_ID>` 并通过 `verify-clean` 确认无残留容器或网络。
4. **并行环境独立收尾**：确需并行运行多套环回环境时，明确记录用途、分配独立 `RUN_ID`，并在结束后逐套回收。

## 双仓脱敏公开同步规范

同时维护私有运维仓 `forge-workspace`（含真实主机台账与部署 runbook）与开源引擎仓 `forge` 的团队，遵循严格的线性发版与脱敏边界：

| 原则 | 核心目的 |
|---|---|
| **引擎与基础设施彻底隔离** | 真实 IP、主机名、SSH 别名、凭据与真机排障纪实只存在于私有 `forge-workspace`；`forge` 仅包含占位域名（`forge.example.com`、`registry.example.com`）与脱敏示例地址。 |
| **线性 Tag 快照推进** | 面向开源仓的发布以已验收的稳定版本 Tag（如 `vX.Y.Z`）线性同步，不泄露内部临时分支或未验证草稿历史。 |
| **发布前自动化脱敏门禁** | 每次推送公开 Tag 或 Wiki 前，对文档、SVG、测试夹具与视觉素材执行大小写不敏感的敏感词与凭据正则扫描。 |
| **诚实边界披露** | 用户侧 README 与 Wiki 仅记录当前 Tag 已实测上线的能力，严格区分未落地的设计提案。 |
