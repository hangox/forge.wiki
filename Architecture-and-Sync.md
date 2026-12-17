**简体中文** | [English](Architecture-and-Sync.en) · [← 返回 Wiki 首页](Home)

# 深度架构与同步原理

Forge 将轻量化编排与高吞吐数据传输彻底解耦：单台轻量的 TypeScript Manager 即可协调数十台开发机与多核 Linux / macOS 构建池，绝不成为网络或磁盘瓶颈。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-forge-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-forge-zh-light.svg" />
    <img src="./assets/arch-forge-zh-light.svg" alt="Forge 系统架构图" width="100%" />
  </picture>
</div>

## 控制面与数据面职责边界

| 维度 | 控制面（`manager/`，TypeScript） | 数据面（`forge-client` ↔ `forge-runner`，Rust） |
|---|---|---|
| **技术栈** | Hono + Drizzle ORM + SQLite + React Web | Rust `1.91+` + Iroh `1.0.3` QUIC / Relay（兼容可选直连 HTTP） |
| **流量特征** | 轻量 JSON 控制指令（鉴权、提交、租约、心跳、遥测、Webhook） | 高吞吐源码对象块、实时流式构建日志与百兆级 APK / IPA / 归档产物 |
| **源码与产物接触** | **绝不**经手源码文件或大体积产物字节流 | 端到端直连传输并全程执行流式 `SHA-256` 完整性校验 |
| **协议契约** | 单一真相源位于 `manager/schema/`（Zod → JSON Schema → `forge-proto`） | 按 Job 隔离的 `jobSecret` 与签名 Capability 令牌鉴权 |

## 端到端构建时序

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/seq-build-flow-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/seq-build-flow-zh-light.svg" />
    <img src="./assets/seq-build-flow-zh-light.svg" alt="Forge 端到端构建时序图 —— 后台静默预同步与五步构建闭环" width="100%" />
  </picture>
</div>

## 单文件 SHA-256 CAS 同步引擎

Runner 内置内容寻址对象池（`crates/forge-runner/src/cas/`）与按开发机隔离的工作区：

- **`0444` 只读不可变对象池**：同步文件按内容哈希存于 `<workspace_root>/cas/sha256/{h[0..2]}/{sha256}`。入库时（配合分批 `zstd` 压缩 `UploadBlobs`）单次流式计算校验 `SHA-256` 与字节数，先落 `cas/tmp/`、`chmod 0o444`、`sync_all()` 刷盘关句柄后原子 `rename` 入池。
- **独立 inode 物化（严禁可写硬链接）**：将对象物化至 `ws/<key>/src/` 时**绝不使用**指向全局 CAS 池的可写硬链接。构建工具常会原地修改工作区文件；独立 inode 配合流式 `SHA-256` 校验，从结构上杜绝构建期写穿污染共享 CAS 池。
- **毫秒级单文件损坏自愈**：物化阶段若检出磁盘静默位翻转或坏块，Runner 当场物理 `unlink` 坏 CAS 文件、输出 `WARN` 日志，并将对应 `sha256` 放入 `missingBlobs` 交由客户端在同轮补传修复。
- **无锁并发后台 GC**：自动回收孤儿 `cas/tmp/` 临时文件（`1h`）、淘汰冷对象（`14d` TTL），并按水位（默认 `25 GiB`）执行 LRU 空间治理。

## 为什么敲下编译几乎不用等同步？（后台偷偷传 + 两端记账）

传统 `rsync` 的痛点很直接：每次敲下编译，开发机和远端构建机都要把工程里几万个文件重新扫描一遍才能找出改了哪几个，光比对就要干等半天。

Forge 用两招彻底消除了这段等待：

1. **写完代码，后台就已经偷偷传完了（`forge daemon`）**：平时你在 IDE 里边改代码边保存，后台守护进程就会默默把刚刚变动的那几个文件提前推送给你的首选构建机。等你真正敲下编译命令时，绝大多数改动早就在构建机上就位了。
2. **两端各记一本账，不翻全盘**：开发机和构建机各自维护一份带版本号的文件账本。只要两头账本版本号对得上，就完全跳过全盘扫描，直接推增量；就算换了新构建机或进程重启导致两头对不上账，客户端也能把对端账本拉回来在内存里毫秒级算出差异。再加上每次 `forge run` 动工前都会在本机快速兜底核对一次文件状态，就算偶发漏掉一次文件监听事件，也**绝对不会**出现漏传改动的情况。

## 插件系统与项目定制化

### 设计哲学：核心引擎通用，工程差异全部下沉至插件层

Forge 坚持**核心引擎“零业务硬编码”**原则：核心系统只负责通用的 CAS 源码同步、调度、传输与隔离执行；不同工程五花八门的特殊构建诉求——例如大型 Android 工程在编译期读取 Git 提交/分支元信息，或复杂 iOS / 多平台工程需要特定打包与环境定制流程——统一通过**按需开发与挂接插件**来兼容适配，而无需侵入修改 Forge 核心源码。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-plugin-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-plugin-zh-light.svg" />
    <img src="./assets/arch-plugin-zh-light.svg" alt="Forge 插件系统与容器内 forge-shim 命令虚拟化运行架构图" width="100%" />
  </picture>
</div>

### 当前已内置底座与首个官方插件（`forge-plugin-git`）

当前 Forge 已完整跑通端到端的插件分发、校验缓存与远端虚拟化执行底座，并内置了首个官方插件 **`forge-plugin-git`**：

- **Manager 远端插件分发中心**：Manager 提供 `/v1/plugins`（客户端公开下载）、`/v1/admin/plugins`（CI 发布令牌发布）与 `/api/plugins`（管理会话管理）三层插件托管接口。
- **Client 按需拉取与校验缓存**：`forge-client` 在需要时自动向 Manager 拉取对应版本插件，完成双层 `SHA-256` 校验并缓存在本机 `~/.forge/plugins/`。
- **Runner 零依赖静态执行底座（`forge-shim`）**：Runner 将静态 Go 二进制 `forge-shim` 安装至 `<workspace_root>/.forge-bin/forge-shim`，并以只读方式与槽位 `.runtime/bin` 一起挂至最小容器沙箱（仅挂 `ws/<key>/src:rw`）的 `/run/forge/bin` 且置于 `PATH` 最前。
- **首个官方插件实践 — `forge-plugin-git`（服务需 Git 信息的 Android 等工程）**：移动重型仓库同步 `.git/` 既慢又会破坏本地 `git worktree`（其 `.git` 只是指向本机 `.bare` 的指针文件）。在 `[sync].exclude` 默认排除 `".git"` 与 `".git/**"` 的前提下，`forge-plugin-git` 在本机采集只读 Git 查询结果（commit SHA、分支/detached 状态、rev-list 计数等）并按 `${FORGE_WORKSPACE}` 归一化，远端由 `forge-shim` 透明回放、写命令立即以 `exit 128` 拦停，实现**业务构建脚本 0 行改造**。

### 复杂 iOS / 多平台工程的项目专属插件扩展 *（演进方向）*

> [!NOTE]
> **诚实边界（当前已内置 vs. 演进方向）**：当前生产实测已落地的插件为基于 Manager 分发中心 + Client 校验缓存 + `forge-shim` 底座的官方 `forge-plugin-git`。依托这套已验证的插件分发与执行底座，Forge 正持续向**开放项目插件扩展体系**演进，支持团队针对复杂 iOS、Android 或其它多平台工程按需编写项目专属插件，灵活接管工程定制逻辑而无需改动核心引擎。

## Iroh P2P / Relay 传输（零覆盖网绑定）

### 为什么需要 Iroh + Relay（真实办公网络痛点）

在真实办公与实验室网络中，开发者笔记本通常连在 **Wi-Fi 网段**，而共享 Linux 构建机与 Mac mini 接在 **有线网段（Wired LAN）**，两个子网往往受安全策略划分而彼此隔离。如果沿用传统直连 IP 或 SSH 方案，开发者一旦拔掉网线切到 Wi-Fi，构建链路就会直接失联。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/arch-network-topo-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/arch-network-topo-zh-light.svg" />
    <img src="./assets/arch-network-topo-zh-light.svg" alt="Forge Iroh 跨网桥接工程网络拓扑图 —— 有线网段 QUIC P2P 直连与双网卡 Relay :3340 桥接办公 Wi-Fi" width="100%" />
  </picture>
</div>

> *同网段下开发机与构建机自动走高速 QUIC P2P 直连；当办公 Wi-Fi 与有线构建网段彼此隔离时，由中间双网 Iroh Relay 节点直接桥接两边，切换 Wi-Fi 与有线全程无感、零 VPN/覆盖网配置。*

Forge 数据面基于 **Iroh `1.0.3`**（使用经过 CI 逐字节校验的仓库内 multihome 补丁 `third_party/iroh-1.0.3-multihome/`），从根源上解决跨网隔离痛点：

- **同网段高速 P2P 直连，跨网段由双网 Relay 无缝桥接**：Client 与 Runner 优先尝试 QUIC P2P 直连；当 Wi-Fi 网段与有线网段互相隔离不通时，流量自动经由一台同时可达两边网络的自建 **Iroh Relay 中继/桥接节点**（由 Manager 经 `RelayMap` 动态下发）无缝衔接。开发者在 Wi-Fi 与有线环境之间任意切换全程无感，零手工改配置。
- **覆盖网架构红线（零 VPN / 覆盖网强依赖）**：无需强迫全员安装 Tailscale、ZeroTier 或企业 VPN。Iroh 可自动利用已有覆盖网接口提速，但拔掉任何覆盖网后系统仍须能通过直连内网或自建 Relay 正常工作；严禁在注册信息或配置默认值中写死覆盖网地址。

## 产物拉取与校验（Android APK 差量 + iOS 归档与安装包）

Forge 对 Android 与 iOS 两大移动平台的产物均提供端到端流式回传与完整性校验：

- **Android（APK 差量拉取）**：大型移动工程单次产出的 APK 常达 `150–250 MB`，而相邻两次编译间绝大多数 `.so` 与资源并未变化。`forge pull`（及构建结束自动回传）逐 ZIP 条目比对本地已有 APK 与远端产物的指纹，本地直接复用未变更条目，仅按字节范围拉取变动部分并执行全文件 `SHA-256` 校验，终端明示节省量（如 `delta 11.6 MiB / 184.0 MiB · saved 93.7%`）。
- **iOS（`.app` / `.xcarchive` / `.ipa` 产物拉取）**：针对模拟器 `.app` 或无签名 `.xcarchive` 这类目录型产物，远端将其打包为单文件归档（如用 `ditto` 打成 `.app.zip`）或直接产出 `.ipa`，随后通过并行哈希与流式传输拉回开发者 Mac 并完成全文件 `SHA-256` 校验。本地解压后即可直接执行 `xcrun simctl install` 装入模拟器，或衔接本机 macOS 钥匙串签名任务（`forge pull --task export-ipa <job_id>`）完成真机重签与安装。
- **拉取观测上报**：每次拉取均将模式（`delta` / `full`）、实际传输字节、吞吐速率与耗时上报给 Manager，展示于 `/jobs/:id`。

## 调度策略、隔离与双层超时保护

| 机制 | 为了什么目的（防什么事故/痛点） | 如何运作 |
|---|---|---|
| **粘性优先调度** | 防止“冷机抖动”——单纯按最闲分配会把同一开发者的构建不断丢到没缓存的机器上，越扩越慢。 | 优先把构建路由给上次服务的“熟机器”，直接复用上面已物化的工作区与热 CAS 缓存。 |
| **负载感知换机** | 防止热门熟机器负载打满后造成排队拥堵，拖垮团队整体构建速度。 | 结合构建机实时 CPU / 内存 / 磁盘遥测，达到管理页 `/settings` 热配阈值时自动平滑分流至空闲节点。 |
| **按开发机隔离工作目录** | 防止不同分支、不同开发者的构建互相覆盖源码或写脏彼此的中间产物。 | 远端工作空间按开发机身份物理隔离（`ws/<key>/src/`）；仅并发安全的依赖缓存通过独立卷共享。 |
| **同设备同工程互斥与租约** | 防止同一台电脑上连点两次构建或双开终端同时写坏同一个远端工作目录。 | Manager 在派发前抢占 `(device, project)` 互斥锁与短租约，冲突时按策略排队或显式替换前序任务。 |
| **非 root 用完即弃容器** | 防止本机环境漂移导致“我这能编过”，并杜绝容器写出 root 属主文件导致后续清不掉、写不进。 | Linux Docker 构建统一使用 `--rm` 与显式 `--user <uid>:<gid>`（如 `1000:1000`），挂载预先赋权的持久缓存卷（`HOME=/gradle-cache`）。 |
| **硬超时 + 无输出空闲双超时保护** | 防止死循环单测或卡死编译长期霸占整台构建机，也避免把超时误判成节点宕机或人工取消。 | Runner 同时强制硬运行上限（默认 `7200s` / 2 小时）与无输出空闲上限（默认 `1800s` / 30 分钟），由原子 `TerminationLatch` 精准锁存首个终止原因（`ManualCancel` / `ExecutionTimeout` / `IdleTimeout`）。 |
