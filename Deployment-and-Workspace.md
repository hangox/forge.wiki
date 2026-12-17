**简体中文** | [English](Deployment-and-Workspace.en) · [← 返回 Wiki 首页](Home)

# 生产部署、运维工作区与管理控制台全指南

Forge 将通用开源引擎源码（`forge`）与团队私密基础设施台账（`forge-workspace`）清晰解耦。本文覆盖集群冷启动、异构构建节点部署、自建 Iroh Relay 排障以及 Manager Web 控制台与后端运维操作。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-workspace-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-workspace-zh-light.svg" />
    <img src="./assets/arch-workspace-zh-light.svg" alt="Forge Workspace 与生产集群架构图" width="100%" />
  </picture>
</div>

## 为什么必须搭配 `forge-workspace`

| 关注点 | `forge`（公开核心引擎子模块） | `forge-workspace`（团队私有运维仓） |
|---|---|---|
| **存放内容** | Manager、Rust Runner/Client、IDE 与 AI 插件、Schema、Dockerfiles、测试 | 真实机器台账（`machines/`）、验收纪实（`records/`）、4 个运维 AI Skills、`examples/` |
| **安全边界** | 绝不含真实 IP、主机名、SSH 路径或任何 Token | 存放非涉密拓扑台账，仍严守**凭据零明文原则**（通过密码库或 `0600` 临时文件注入） |
| **上游版本升级** | `cd forge && git fetch --tags && git checkout vX.Y.Z` | 外层提交子模块指针更新，与团队基础设施文件零冲突 |

## 基于 `forge-bootstrap` 的五步冷启动流程

1. **创建团队私有运维仓**：打开 [`https://github.com/hangox/forge-workspace`](https://github.com/hangox/forge-workspace)，点击 **`Use this template`** 建仓并带子模块克隆：
   ```bash
   git clone --recurse-submodules https://github.com/<your-team>/forge-workspace.git
   cd forge-workspace
   ```
2. **填写脱敏台账并执行只读体检（`machines/`）**：在工作区根目录打开 **Antigravity**、**Claude Code** 或 **Codex**，唤起 **`forge-bootstrap`** Skill。严格按 **主机名 + IP + 角色** 三要素填写 `machines/machine.md` 与 `machines/topology.md`，并对照 `machines/env-checklist.md` 做前置环境体检。
3. **部署服务端与构建节点**：按 **`forge-deploy`** 部署 `forge-manager` + `forge-web`、Linux Docker Runner 与 macOS Native Runner。
4. **（可选，按需）部署自建 Iroh Relay**：同网段 P2P 直连或可访问公网默认 Relay 时可直接跳过；仅当开发机与构建机处于隔离网段（如办公 Wi-Fi 与有线网段不通）或纯内网离线环境时，再按 **`iroh-relay-deploy`** 部署 `iroh-relay`（`v1.0.3`）并登记进 Manager 的 RelayMap。
5. **端到端验证闭环**：用 **`forge-admin`** 核验管理面与节点状态，先跑通 `examples/android-demo` 与 `examples/ios-demo`，确认全链路健康再接入业务仓库。

## 核心服务与执行节点部署

### 控制面：`forge-manager` 与 `forge-web`
- **`forge-manager`** 运行于 Node.js `22+` 并挂载持久 SQLite 数据卷（自动执行 Drizzle 迁移），对外提供控制面 API（`/v1/*`）、管理 API（`/api/*`）、CLI 自服务安装分发（`/install.sh`、`/install.ps1`、`/v1/client/latest`）以及插件分发管理接口（`/v1/plugins`、`/v1/admin/plugins`、`/api/plugins`）。
- **`forge-web`** 托管 React 静态构建产物并在 TLS 终结后反代 `/api/*` 与 `/v1/*`。
- 管理页密码与 CI 发布 Token 须经环境变量或团队密码库安全注入，严禁明文提交进 Compose 文件或 `machines/`。

### Linux Docker 执行节点（`executor_kind = "docker"`）
- 承接 **Android Gradle** 与可选 **iOS-on-Linux** 容器构建。
- 在 Docker-outside-of-Docker（DooD）模式下要求**工作空间宿主机路径与容器内路径一致**，确保 Runner 与用完即弃构建容器共享精确挂载点无路径歧义。
- 接入含 `[[cache]]` 的工程前，务必先在所有匹配标签的 Linux Runner 宿主机预建并赋权缓存目录（如 `mkdir -p /srv/forge/cache/<project> && chown -R 1000:1000 /srv/forge/cache/<project>`），避免 Docker 自动建出 root 属主目录导致非 root Gradle 容器写入失败。
- 在管理页为节点配置显式 `tags`（如 `["android-docker"]` 或 `["linux", "ios-linux"]`），谨记架构原则：**tag 表示归属与选路，不做系统自动能力探测**。
- 镜像来源支持：`source = "registry"`（生产推荐，必须带完整镜像仓前缀）、`source = "dockerfile"`（按内容 hash 自动构建缓存）与 `source = "archive"`。

### macOS 原生执行节点与 `ForgeRunnerAdmin.app`
- 直接部署于 macOS 构建机（`executor_kind = "macos-native"`），按开发机槽位隔离运行原生 `xcodebuild` 模拟器与真机任务。
- 通过 `launchd` 托管（会话域 `gui/$UID` 或开机自启系统域 `/Library/LaunchDaemons/com.forge.native-runner.plist`）。
- 可选伴随桌面面板 **[`macos-runner-admin/`](https://github.com/hangox/forge/tree/main/macos-runner-admin)**（`ForgeRunnerAdmin.app`）：提供初始化部署、启停与日志查看，严格遵守 **App 与命令行 100% 平权**——所有真相源落在 `~/forge-native/` 下的 `runner.toml`、`runner.plist` 与 `runner.log`，删掉 App 不影响 Runner 正常运行。

### iOS-on-Linux 交叉构建路线（可选）
- 拥有 Linux 算力池的团队可将 **x86_64 模拟器包** 与 **arm64 真机无签名 `.xcarchive`** 优先分流至离线 iOS 工具链容器（`tags = ["linux", "ios-linux"]`、`network = "none"`），将 macOS Native Runner 保留作兜底与对照验证。
- 签名私钥**绝不**上传服务器：远端全程 `CODE_SIGNING_ALLOWED=NO`，开发者本机通过 `forge pull --task export-ipa <job_id>` 调用本机 macOS 钥匙串完成签名与 `codesign` 验签。完整双路线模板见 `forge-workspace` 的 `examples/ios-demo`。

## 自建 Iroh Relay（`1.0.3`）与 macOS LNP 排查

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-network-topo-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-network-topo-zh-light.svg" />
    <img src="./assets/arch-network-topo-zh-light.svg" alt="Forge Iroh 跨网桥接工程网络拓扑图 —— 有线网段 QUIC P2P 直连与双网卡 Relay :3340 桥接办公 Wi-Fi" width="100%" />
  </picture>
</div>

> *同网段自动 P2P 直连；办公 Wi-Fi 与有线构建网段互相隔离时，由中间双网 Iroh Relay 节点直接桥接两边。*

- **为什么推荐部署在双网 / 跨网桥接节点**：在开发机连 **Wi-Fi 网段**、构建机插在独立 **有线网段（Wired LAN）** 且两网隔离的办公环境里，将 `iroh-relay` 部署在一台同时可达两边网段的双网/桥接节点上，即可把隔离的 Wi-Fi 与有线网段无缝桥接成一体；同网段自动高速 P2P 直连，切 Wi-Fi / 有线全程无感可用，无需全员部署 VPN 或覆盖网。
- **版本锁定与 RelayMap 自动下发**：在 Linux 节点（Docker）或 macOS 节点（原生二进制）部署冻结版本 **`1.0.3`** 的 `iroh-relay`（与仓库内 vendored `iroh` 版本严格对齐），将 Relay 地址与 Token 登记至管理页 `/relays`，Manager 通过 `RelayMap` 自动热下发给所有 Client 与 Runner，客户端无需重启。
- **macOS 本地网络隐私策略（LNP / `EHOSTUNREACH` / `os error 65`）**：macOS 15+ 上常出现终端 `curl` 正常但后台 Daemon 连局域网 Relay 报 65 错误的现象。运行 `forge debug network` 可直接区分为 LNP 权限拦截还是网络路由故障，并按提示放行本地网络权限。

## Manager Web 控制台与后端运维边界

| 管理台路由 | 功能说明与前后端边界 |
|---|---|
| `/`（**概览 Dashboard**） | 集群构建吞吐、成功率、耗时趋势与在线节点总览（自动排除已软隐藏的合成测试构建） |
| `/jobs`、`/jobs/:id`（**构建 Jobs**） | 可筛选构建流、阶段耗时时间轴、代理日志、差量/全量拉取观测明细与任务取消。*软隐藏合成测试构建（`hidden_at`）通过 Manager API（`POST /api/jobs/hide` 与 `/unhide`）或 `forge-admin` 执行；Web 列表与统计自动过滤隐藏项且不影响调度占槽不变量。* |
| `/runners`、`/runners/:id`（**构建节点**） | 在线/离线状态、Manager 单一真相源标签管理、禁用/启用及 `state_change_reason` 审计、三道守卫安全移除退役节点（`DELETE /api/runners/:id`） |
| `/runner-telemetry`（**资源遥测**） | 纯读实时 CPU、内存与磁盘压力视图 |
| `/relays`、`/relays/:id`（**中继节点**） | 自建 Iroh Relay 健康状态观测与 RelayMap 动态治理 |
| `/projects`、`/projects/:id`（**项目管理**） | 项目注册、作用域 `fgp_*` 项目 Token 签发/吊销与可逆归档 |
| `/workspaces`（**工作空间**） | 按 Runner 查看远端工作空间占用并执行按需清理 |
| `/reports`（**诊断报告**） | 集中检索与清理客户端经 `forge report` 上传的完整诊断包 |
| `/releases`（**CLI 发布管理**） | 多平台 CLI 二进制暂存、`SHA-256` 核验、激活闸门与 CI 发布凭据管理。*Forge 插件体系产物（以首个官方插件 `forge-plugin-git` 为代表）由 Manager 后端插件分发中心承载托管（客户端拉取 `/v1/plugins`，发布/管理 `/v1/admin/plugins` 与 `/api/plugins`）。* |
| `/webhooks`（**告警通知**） | 主动监测节点离线/恢复、真实观测磁盘危急（带滞回恢复）、Runner 侧故障/软降级、隧道断连与协议不兼容；内置 **Generic JSON**、**Slack**、**飞书（Feishu）**、**钉钉（DingTalk）** 适配器，具备 SQLite 状态化去重、异步重试与投递历史审计。 |
| `/settings`（**系统设置**） | 热配置负载感知调度开关/阈值与 Runner 告警阈值（持久化于 SQLite `settings` 并内存投影，免重启生效） |

### 管理台实景界面

<table>
  <tr>
    <th align="center">集群总览（<code>/</code>）</th>
    <th align="center">Runner 资源遥测（<code>/runner-telemetry</code>）</th>
  </tr>
  <tr>
    <td><img src="./assets/manager-dashboard-zh.png" alt="Manager Web 集群总览" width="100%" /></td>
    <td><img src="./assets/manager-telemetry-zh.png" alt="Manager Web Runner 资源遥测" width="100%" /></td>
  </tr>
  <tr>
    <th align="center">自建 Iroh Relay 治理（<code>/relays</code>）</th>
    <th align="center">告警通知与 Webhook（<code>/webhooks</code>）</th>
  </tr>
  <tr>
    <td><img src="./assets/manager-relays-zh.png" alt="Manager Web 自建 Iroh Relay 治理" width="100%" /></td>
    <td><img src="./assets/manager-webhooks-zh.png" alt="Manager Web 告警通知与 Webhook" width="100%" /></td>
  </tr>
</table>

<div align="center">
  <img src="./assets/manager-job-detail-zh.png" alt="Manager Web 构建详情 — 阶段耗时、实时日志与 94% 差量拉取观测" width="100%" />
</div>
