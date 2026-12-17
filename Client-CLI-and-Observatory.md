**简体中文** | [English](Client-CLI-and-Observatory.en) · [← 返回 Wiki 首页](Home)

# CLI、配置规范与本机构建观察台

`forge` 是单文件静态分发的 Rust 二进制（`crates/forge-client/`），同时承担命令行客户端、后台文件监听预同步 Daemon、本机 Web 构建观察台（`forge ui`）与远程排障工具箱四大职责。

## 安装与显式手动升级

直接从团队自建的 Forge Manager 实例安装（脚本自动拉取对应平台二进制并校验 `SHA-256`）：

```bash
# macOS (arm64) 与 Linux (x86_64)
curl -fsSL https://forge.example.com/install.sh | sh
```

```powershell
# Windows (x86_64 — 持续演进支持中)
irm https://forge.example.com/install.ps1 | iex
```

- **显式手动升级（`forge update`）**：向 Manager 获取已激活的最新版本清单，校验二进制哈希后原地替换本地可执行文件。当前升级严格为**显式手动触发**（`forge update`），未开启后台静默自动升级。
- **旧版本 CLI 清理（`forge prune`）**：回收本机安装根目录里已不再被任何路径解析到的**旧版本 CLI 二进制目录**（离线可用，支持 `--dry-run` 仅打印可释放空间而不实际删除）。
- **插件体系与按需拉取插件（`forge-plugin-git`）**：Forge 保持核心引擎通用，通过按需向 Manager（`/v1/plugins`）拉取插件并经双层 `SHA-256` 校验缓存至 `~/.forge/plugins/` 来适配工程特定需求。当前已内置的首个官方插件 `forge-plugin-git` 配合远端 `forge-shim` 命令虚拟化，使依赖 Git 元信息的工程在不传输 `.git/` 的情况下透明构建。

## 完整 `.forge/config.toml` 配置参考

每个业务工程在仓库根目录放置 `.forge/config.toml`。顶层 `manager_url` 为必填项（无隐式全局回退）。

```toml
name = "demo-android-app"
manager_url = "https://forge.example.com"
token = "fgp_replace_with_project_token"
tags = ["android-docker"]

[images.build]
source = "registry"
image = "registry.example.com/android-build:jdk17-sdk35"

[sync]
# 默认排除列表：[".git", ".git/**", "**/build/**", ".gradle/**", ".kotlin/**", ".xcode.env.local"]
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

### 配置字段详解

| 配置段 / 字段 | 是否必填 | 当前行为说明 |
|---|---|---|
| `name`、`manager_url`、`token` | 必填 | 工程名、Manager 基础地址与作用域项目令牌（`fgp_*` 前缀）。 |
| `tags` | 推荐 | 默认 Runner 路由标签，严格匹配 Manager 管理台为各构建机分配的标签。 |
| `[images.<key>]` | Docker 必填 | 定义具名构建镜像（`deny_unknown_fields`）：`source = "registry"` 配带完整镜像库域名的 `image = "..."`；`source = "dockerfile"` 配 `dockerfile` + 可选 `context`；或 `source = "archive"` 配 `archive`。 |
| `[sync].exclude` | 可选 | 从 CAS 同步中排除的 Glob 模式。Globset 需同时写 `".git"`（覆盖 worktree 指针文件）与 `".git/**"`（覆盖目录内容）。 |
| `[sync].max_materialized_bytes` | 可选 | 远端物化工作区体积上限（默认 `8GiB`；大型 iOS Pods 仓库可上调如 `"12GiB"`）。 |
| `[[cache]]` | 可选 | 将宿主机 `volume` 挂载到容器 `mount`。运维须预先在宿主机建好目录并 `chown` 为 `[run].user` 对应 UID:GID。 |
| `[run]` | 可选 | `forge run <cmd>` 使用的默认执行上下文（`image`、`user`、`network`、`env`、`artifacts`）。 |
| `[relay]` | 可选 | `enabled = true \| false`（`deny_unknown_fields`）。保持放在文件尾部，避免将顶层字段误写在表头之后。 |

> [!IMPORTANT]
> **强制 `.forge/*/**` 排除规则**：`forge-client` 会强制将 `.forge/` 下的子目录（例如 `.forge/hooks/`）排除在远端同步之外。本机执行的 `on = "client"` 钩子脚本应放在 `.forge/hooks/`；任何需要在**远端构建机执行**的辅助脚本必须直接放在 `.forge/` 根目录（例如 `.forge/build-ios-linux.sh`）。

## 具名任务与四槽统一钩子

具名任务（`[tasks.<name>]`）提供可复用的显式构建配方——**不会**隐式继承 `[run]` 字段，确保每个任务配置清晰自洽。

### 四槽钩子（`[[tasks.<name>.hooks]]`）与当前执行边界

| 槽位（`on` + `phase`） | 执行位置 | 当前实际执行状态 | 典型用途 |
|---|---|---|---|
| `client` + `before` | 同步前在开发者本机执行 | **顶层 `[[hooks]]` 已内置**（`forge run`）；任务级声明仅 `--dry-run` 预览 | 本机前置体检、生成版本元信息、环境断言 |
| `runner` + `before` | 主 `script` 前在远端构建机执行 | **仅配置校验与 `--dry-run` 预览**（`forge run` 真跑拒收 `EXIT=2`） | 远端工具检查或工作区预处理 |
| `runner` + `after` | 主 `script` 后在远端构建机执行 | **仅配置校验与 `--dry-run` 预览**（`forge run` 真跑拒收 `EXIT=2`） | 远端产物复检或打包摘要输出 |
| `client` + `after` | 产物拉回后在开发者本机执行 | **已内置，经 `forge pull --task <name> <job_id>` 执行** | 本机 macOS Keychain IPA 重签名（`examples/ios-demo` `[tasks.export-ipa]`） |

### 任务执行与命令行覆写

```bash
# 预演解析后的最终命令、钩子、镜像与标签，不触发远端构建
forge run --task debug-apk --dry-run

# 真跑单步、无 before_script、无任务级钩子的具名任务
forge run --task debug-apk

# 以 JSON argv 数组形式预演 --append-before 与钩子覆写（--dry-run 预览）
forge run --task debug-apk --append-before '["echo","Starting build"]' --dry-run
forge run --task debug-apk --no-hook client.before --dry-run

# 远端无签名构建 + 本机 client.after 签名两步标准范式
forge run --task ios-linux-archive --no-pull
forge pull --task export-ipa <job_id>
```

> [!NOTE]
> **任务运行期显式拒收边界（杜绝静默忽略）**：当前 `forge run --task <name>` 仅真跑**单步 `script`、无 `before_script`、无任务级钩子**的 task；声明了 `before_script`、多步 `script` 或任务级钩子的 task 可通过 `--dry-run` 解析预览，但真跑会被显式拒绝并返回 `EXIT=2`，绝不会静默跳过步骤。当前真实钩子执行入口仅两处：① 顶层 `[[hooks]]`（`client.before`，`forge run` 提交前执行）；② 任务级 `client.after`（通过 `forge pull --task <name> <job_id>` 触发并注入 `FORGE_CONTEXT_FILE` 与 `FORGE_RESULT_DIR`）。若 `client.after` 钩子失败，`forge` 返回退出码 **`6`（`LocalActionFailed`）**，同时保持远端任务状态为 `succeeded`，修正本机环境后直接重跑 `forge pull --task` 即可，无需重编。

支持的任务覆写参数：`--task <name>`、`--dry-run`、`--hook <json>`、`--append-hook <json>`、`--no-hook <on.phase>`、`--before <json-argv>`、`--append-before <json-argv>` 与 `--no-before`。

## CLI 子命令全集与退出码规范

> **必须显式使用 `run`**：旧版隐式调用（`forge <cmd>` / `forge -- <cmd>`）已退场。发起远程构建请统一使用 `forge run <cmd>` 或 `forge run --task <name>`。全局结构化输出支持 `--output json` 与 `--output ndjson`。

| 子命令 | 功能说明 |
|---|---|
| `forge run [opts] <cmd...>` | 提交远程构建、实时流式输出进度与日志，并自动拉取命中产物（除非指定 `--no-pull`）。 |
| `forge ui [--no-open]` | 启动或唤起 Daemon 内嵌的本机 Web 构建观察台（`127.0.0.1`）。 |
| `forge status` | 校验 `.forge/config.toml`、Manager 连通性、项目令牌与可用 Runner。 |
| `forge jobs` | 列出当前工程 / 工作区的近期构建记录。 |
| `forge runners` | 查看对当前项目可见的构建机、标签与在线状态。 |
| `forge logs <job_id> [--client] \| --report <report_id>` | 通过 Manager 代理拉取远端构建日志；加 `--client`（或 `--report <report_id>`）远程拉取经 `forge report` 上传的客户端诊断日志 `client.log`（`GET /v1/jobs/:jobId/reports` + `GET /v1/reports/:id`）。 |
| `forge inspect <job_id>` | 查看构建详情、五阶段耗时、传输链路与产物清单。 |
| `forge attach <job_id>` | 重新附着至运行中的远端任务（Android Studio 崩溃自愈同样复用此命令）。 |
| `forge pull [--task <name>] <job_id>` | 拉取（或差量拉取）构建产物，并可选执行指定任务的 `client.after` 钩子。 |
| `forge cancel <job_id>` | 优雅取消排队中或运行中的远端任务。 |
| `forge history <rm\|restore\|gc\|trash>` | 管理 `forge ui` 展示的本机构建历史（支持软删除与恢复）。 |
| `forge daemon <run\|start\|stop\|status>` | 控制后台预同步与本机 UI Daemon 进程。 |
| `forge debug <state\|network\|connect\|info\|exec>` | 执行本机诊断或发起基于配对码的远程排障会话。 |
| `forge report [job_id]` | 采集脱敏客户端日志、网络探测结果与任务状态并上报至 Manager `/reports`。 |
| `forge update` | 显式向 Manager 检查并安装新版 CLI。 |
| `forge prune [--dry-run]` | 回收本机安装根目录里已不再被解析到的旧版本 CLI 二进制目录（离线可用）。 |
| `forge capabilities` | 输出客户端协议与能力声明，供 IDE / 插件握手协商。 |

### 退出码语义

| 退出码 | 枚举名 | 含义说明 |
|---|---|---|
| `0` | `Success` | 命令或远程构建执行成功。 |
| `1` | `RemoteFailure` | 远端构建命令返回非零退出码。 |
| `2` | `Usage` | 参数错误、`.forge/config.toml` 非法或确定性策略拒绝。 |
| `3` | `Infra` | 网络、Manager、Runner 或传输层基础设施异常。 |
| `4` | `NotReady` | 瞬态可重试状态（如暂无就绪 Runner 或租约忙碌）。 |
| `6` | `LocalActionFailed` | 远端构建成功后，本机 `client.after` 钩子执行失败（远端仍为 `succeeded`）。 |
| `130` | `Canceled` | 本机主动中断（`Ctrl+C` / `SIGINT`）。 |

*`forge debug exec` 特殊约定*：采用 `CommandExit::Passthrough`——原样透传远端命令退出码；远端执行超时返回 `124`，Forge 传输/会话异常返回 `125`，本机取消返回 `130`。

## 本机构建观察台（`forge ui`）

执行 `forge ui` 会在 `127.0.0.1:<port>` 暴露由本机 Daemon 内嵌的 React 构建观察台并自动打开浏览器，提供：

- **多工作区历史记录**：快速检索、状态标签及软删除/恢复（`forge history`）。
- **五阶段耗时分解**（`Submit → Sync → Queue → Build → Artifacts`）与实时构建日志流。
- **APK 差量拉取节省与同步文件变更**：清晰展示复用 ZIP 条目与实际传输字节，以及每次同步变更的文件列表。
- **Iroh 传输遥测**：区分直连 QUIC 与 Relay 中继链路，实时观察节点延迟。
- **浅色/暗色自适应界面**：并支持通过 `forge ui --no-open` + SSH 端口转发（`ssh -L <port>:127.0.0.1:<port> <host>`）在手机或另一台设备随时查看。

<div align="center">
  <video src="./assets/client-ui-demo-zh.mp4" controls autoplay muted loop playsinline width="100%"></video>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/client-ui-zh-dark-annotated.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/client-ui-zh-light-annotated.png" />
    <img src="./assets/client-ui-zh-light-annotated.png" alt="Forge 本机构建观察台（forge ui）①–⑥ 功能区标注全景图" width="100%" />
  </picture>
</div>

| 编号与区域 | 核心功能注解 |
|---|---|
| **① 顶栏控制区** | 本机身份与 daemon 运行态、浅/暗色一键切换、中/英双语切换、排障抽屉、总览与发起构建入口、进行中/排队任务计数。 |
| **② 左侧多工程与历史构建流** | 按工程/工作区自动分组、状态筛选、微缩构建健康条、快速重用/发起新构建，以及历史占用清理与回收站恢复。 |
| **③ 顶部任务头与五阶段耗时卡** | 完整命令、Iroh 直连/路由与执行 Runner、一键重跑/改命令重跑，以及 `提交 → 同步 → 排队 → 构建 → 产物` 五阶段拆解。 |
| **④ 实时彩色日志流** | SSE 实时彩色日志流、跟随/换行开关、关键词高亮过滤、`build.log` 路径复制与全屏查看。 |
| **⑤ 右侧产物与差量拉取卡片** | 包体大小、APK 差量拉取节省字节与比例（`11.6MB` / 省 `172MB`）、`SHA-256` 摘要，以及复制路径/打开目录/一键安装/下载。 |
| **⑥ 耗时对比、同步清单与事件时间线** | 同目录历史均值对比、增量同步文件列表（`A`/`M`/`D` 计数与体积）、Runner 运行环境与完整状态流转时间线。 |

<table>
  <tr>
    <th align="center">☀️ 浅色主题（Light）</th>
    <th align="center">🌙 暗色主题（Dark）</th>
  </tr>
  <tr>
    <td><img src="./assets/client-ui-zh-light.png" alt="Forge 本机构建观察台 — 浅色主题" width="100%" /></td>
    <td><img src="./assets/client-ui-zh-dark.png" alt="Forge 本机构建观察台 — 暗色主题" width="100%" /></td>
  </tr>
</table>

## 诊断工具、远程求助与报告上报

### 本机状态与 macOS LNP 检测

```bash
# 查看本机 Daemon 状态、连接端点与本地清单缓存
forge debug state

# 逐项探测 Manager、Runner 与 Iroh Relay 连通性（可明确识别 macOS 本地网络隐私拦截）
forge debug network
```

### 零信任配对码远程求助

开发者遇到本机网络或环境异常、需要运维或另一台机器上的 AI 协助排障时，无需开放入站端口或共享 SSH 密钥：

```bash
# 1. 开发者发起限时求助会话，并将生成的配对码发给协作者
forge debug connect --ttl 1h --symptom "Gradle 构建在同步阶段卡住"

# 2. 协作者凭配对码查看开发者本机环境摘要
forge debug info <PAIR_CODE>

# 3. 协作者经由反向隧道执行受限超时诊断命令
forge debug exec <PAIR_CODE> --timeout 60s -- 'forge debug network'
```

### 一键诊断报告上报

```bash
# 打包近期客户端日志、网络探测与任务上下文，一键上传至 Manager /reports
forge report <job_id>

# 通过 Manager 远程拉取已上传的客户端诊断日志（按 jobId 或 reportId）
forge logs <job_id> --client
forge logs --report <report_id>
```
