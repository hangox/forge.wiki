**简体中文** | [English](Home.en) · [← 返回 Forge README](https://github.com/hangox/forge)

# 欢迎来到 Forge Wiki

本 Wiki 是 **Forge** 的完整工程、使用与生产运维参考手册。Forge 是一套自托管远程构建卸载系统，帮助团队把普通日常开发本与共享的 Linux / macOS 构建机直连成池，显著降低研发硬件采购与云 CI 成本。

> [!NOTE]
> **文档事实基线**：本 Wiki 中的每一条命令、配置字段、Web 路由与架构边界均严格对应当前已落地的源码（`Rust 1.91+` Edition 2024、`Node.js 22+`、`Iroh 1.0.3`、Android Studio 原生插件）。尚未实施的演进方向均显式标注区分。

## 按角色阅读路线图

### 应用开发者
如果团队已部署好 Forge 集群，希望从本机终端、Android Studio 或 AI Agent 发起 Android Gradle / iOS Xcode 远程构建：

1. 阅读 **[CLI、观察台与排障手册](Client-CLI-and-Observatory)**，安装 `forge` CLI、配置 `.forge/config.toml`、发起首次构建并用 `forge ui` 观察实时进度。
2. 阅读 **[IDE 与 AI Agent 生态](IDE-and-AI-Integrations)**，接入 Android Studio 原生 Run/Debug、Antigravity `Forge Build`、Claude Code Status Band、Codex 与 `.forge/recipe.md`。
3. 收藏 **[CLI、观察台与排障手册](Client-CLI-and-Observatory#诊断工具远程求助与报告上报)** 中的 `forge debug network`、配对码 `forge debug connect` 与 `forge report` 排障流程。

### 平台与基础设施运维
如果准备为团队从零搭建私有化 Forge 生产集群：

1. 从官方配套模板仓 **[`forge-workspace`](https://github.com/hangox/forge-workspace)** 起步，按 **[生产部署与运维工作区](Deployment-and-Workspace)** 推进五步冷启动。
2. 阅读 **[深度架构与同步原理](Architecture-and-Sync)** 理解控制面/数据面解耦与零覆盖网依赖的 Iroh Relay 网络模型。
3. 查看 **[生产部署与运维工作区](Deployment-and-Workspace#manager-web-控制台与后端运维边界)** 掌握控制台全页面治理、标签调度、遥测与 Slack/飞书/钉钉/通用 Webhook 告警配置。

### 核心贡献者与维护者
如需修改 Rust Crates、Manager 控制面 Schema、IDE/AI 插件或执行双仓脱敏发版：

1. 阅读 **[本地开发与协议契约](Development-and-Contributing)** 搭建 Rust `1.91+` / Node `22+` 环境，掌握 Zod → JSON Schema → `forge-proto` 契约校验与 Docker 环回集成测试。
2. 更新宣传图、架构 SVG 或演示视频前，请先查阅 **[截图与演示素材规范](Media-Capture-Guide)**。

## 系统组件基线

| 组件 | 仓库路径 | 技术栈 | 核心职责 |
|---|---|---|---|
| **Forge Manager** | `manager/` | TypeScript · Hono · Drizzle · SQLite | 轻量控制面：鉴权、调度、租约、互斥、遥测、告警及 CLI/插件分发托管 |
| **Manager Web** | `manager/web/` | React · TypeScript · Tailwind · shadcn/ui | 团队管理控制台：总览、Jobs、Runners & Telemetry、Relays、Projects、Workspaces、CLI Releases、Reports、Webhooks、Settings |
| **Forge Runner** | `crates/forge-runner/` | Rust `1.91+` · Iroh `1.0.3` · Go 静态 `forge-shim` | 异构构建执行器（Linux Docker + macOS Native）、`SHA-256` CAS 对象池、实时日志与产物服务、双超时保护 |
| **Forge Client** | `crates/forge-client/` | Rust `1.91+` · 内嵌 React `ui-app/` | 单文件 CLI、后台文件监听预同步 Daemon、APK 差量拉取器、本机 `forge ui` 观察台、`forge debug` 与 `forge report` |
| **插件体系与官方 `forge-plugin-git`** | `crates/forge-plugin-git/`、`forge-shim` | Rust `1.91+` · Go 静态二进制 | 可扩展插件底座保持核心引擎零业务硬编码：Manager 分发中心（`/v1/plugins`）、客户端双层 `SHA-256` 校验缓存、`forge-shim` 命令虚拟化与首个官方插件 `forge-plugin-git` |
| **协议 Crate 与 Schema** | `manager/schema/`, `crates/forge-proto/` | Zod → JSON Schema → Rust | 跨语言控制面协议单一真相源与契约测试夹具（`fixtures/protocol/`） |
| **Android Studio 插件** | `android-studio-plugin/` | Kotlin · IntelliJ Platform（原生插件） | 原生 Run/Debug、跟随 Build Variant、多设备与离线 AVD、真机 Java 断点调试、版本化 NDJSON（`ide-protocol/`） |
| **AI Coding Agent 插件** | `forge-agy-plugin/`, `forge-cc-plugin/` | TypeScript · MCP App · Hooks | Antigravity（`Forge Build` MCP + `Forge UI` Sidecar）、Claude Code（Status Band + Skill）、Codex（`.codex-plugin/` + Skill） |
| **macOS Runner 助手** | `macos-runner-admin/` | SwiftUI（`ForgeRunnerAdmin.app`） | macOS 构建机可选本机运维面板，严格遵守与命令行 100% 配置文件平权 |

## Wiki 全部专题索引

| 页面 | 内容概要 |
|---|---|
| **[深度架构与同步原理](Architecture-and-Sync)** | 控制/数据面分工、端到端时序图、SHA-256 CAS、后台预同步与轻量账本、**插件系统（`forge-shim` + `forge-plugin-git`）**、Iroh 跨网拓扑、Android/iOS 产物拉取、调度与超时保护 |
| **[生产部署与运维工作区](Deployment-and-Workspace)** | `forge-workspace` 模板、`forge-bootstrap`、Manager/Web、Linux Docker、macOS Native、iOS-on-Linux、Relay & LNP 排障、管理台与 Webhooks |
| **[CLI、观察台与排障手册](Client-CLI-and-Observatory)** | 安装与 `forge update`、`.forge/config.toml` 全量字段、具名任务与钩子、全部子命令与退出码、`forge ui`、`forge debug` 与 `forge report` |
| **[IDE 与 AI Agent 生态](IDE-and-AI-Integrations)** | Android Studio 原生插件、Antigravity、Claude Code、Codex、`.forge/recipe.md` 与 `examples/android-demo` / `ios-demo` |
| **[本地开发与协议契约](Development-and-Contributing)** | 本地编译测试命令、协议 Schema 校验、Docker Compose 环回测试与双仓脱敏发版同步流程 |
| **[截图与演示素材规范](Media-Capture-Guide)** | 已实拍资产清单、剩余 `MEDIA` 待拍规格、双语拍摄规范、脱敏演示数据模板与 `<picture>` 浅暗适配 |
