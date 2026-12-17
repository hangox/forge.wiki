**简体中文** | [English](IDE-and-AI-Integrations.en) · [← 返回 Wiki 首页](Home)

# IDE 与 AI Coding Agent 生态集成

Forge 直接融入开发者日常使用的 IDE 与 AI 编程工具——无论是在 Android Studio 里点击熟悉的 Run/Debug 按钮，还是交由 Antigravity、Claude Code、Codex 自动完成“修改 → 远端构建 → 查日志”闭环。

## Android Studio 原生插件

官方 Kotlin / IntelliJ Platform 插件位于 `android-studio-plugin/`（适配 **Android Studio 2025.3+ / 2026.x**），用 Forge 远程构建无缝接管本地 Gradle 编译，同时完整保留原生 Android 开发体验：

| 核心能力 | 当前已内置行为 |
|---|---|
| **零心智迁移 Run / Debug** | 直接复用原生 Android App Run/Debug 配置（工具栏原按钮即触发），无需额外维护平行配置。 |
| **自动跟随 Build Variant** | 实时跟随 Android Studio 当前选中的 Build Variant（flavor + buildType）自动合成对应 Gradle 任务。 |
| **多设备装机与离线 AVD 拉起** | 拉回 APK 后自动并行安装到所选多台真机，并能在目标模拟器未启动时自动冷启离线 AVD 后再装机。 |
| **真机 Java 断点调试** | 自动校验 APK `debuggable` 标记、以 `wait-for-debugger` 拉起应用，并无缝挂接原生 `ddmlib` + IntelliJ XDebug Java 调试器命中真机断点。 |
| **远端 / 本机分层状态展示** | 清晰区分远端构建五阶段（`Submit → Sync → Queue → Build → Artifacts`）与本机安装、挂接调试器进度。 |
| **崩溃自愈（`forge attach`）** | 持久化活跃任务句柄；若 IDE 在构建中途重启，可直接通过 `forge attach` 重新接管仍在运行的远端任务，避免从头重编。 |
| **版本化 NDJSON 协议** | 通过严格经 JSON Schema 校验的 NDJSON 事件流（`ide-protocol/schema/`）与 `forge capabilities` 握手协议同 CLI 通信。 |

## AI Coding Agent 原生集成

### Antigravity 原生插件（`forge-agy-plugin/`）

专为 Antigravity 打造（`plugin/.antigravity-plugin/plugin.json`），将结构化 MCP 工具与实时可视化面板融为一体：

- **`Forge Build` MCP App**：提供 `show_progress` 工具，直接在对话侧栏内嵌交互式构建进度卡片——实时呈现五阶段耗时、远端日志尾部与近期构建历史。
- **`Forge UI` Sidecar**：一键在 Antigravity 辅助侧栏打开完整的本机 `forge ui` 观察台，无需离开 IDE 即可深度排查多工作区历史与同步差异。

<div align="center">
  <img src="./assets/antigravity-forge-build-ui.png" alt="Antigravity Forge Build MCP 面板实拍，展示五阶段耗时、实时日志与历史构建" width="520" />
</div>

### Claude Code 插件（`forge-cc-plugin/.claude-plugin/`）

- 内置官方 `forge` 工程 Skill 与实时 **Status Band** 状态条钩子（`hooks/register.tsx`，需 **Claude Code `>= 2.1.290`**）。
- 在输入框上方 `AbovePrompt` 区域以紧凑方框展示五阶段实时状态、可点击 `jobId` 与动态同步摘要/远端日志，按会话隔离不串屏、不污染主对话上下文。

<table>
  <tr>
    <th align="center">构建阶段与实时远端日志</th>
    <th align="center">源码同步速率、剩余量与 ETA</th>
  </tr>
  <tr>
    <td><img src="./assets/claude-code-forge-band.png" alt="Claude Code AbovePrompt 状态条构建阶段实拍" width="100%" /></td>
    <td><img src="./assets/claude-code-forge-band-sync.png" alt="Claude Code AbovePrompt 状态条源码同步阶段实拍" width="100%" /></td>
  </tr>
</table>

### Codex 插件（`forge-cc-plugin/.codex-plugin/`）

- 共享同一套 `forge` Skill 工作流，并配合 `forge ui --no-open` URL 引导，让 Codex 发起构建、消费结构化 `--output ndjson` 状态流并给出本机观察台直达链接。

## 宿主规则（`AGENTS.md`）与工程配方（`.forge/recipe.md`）

Forge 采用清晰的两层指令模型，保证人类工程师与多种 AI Agent 始终遵循同一套构建契约：

| 层级 | 文件位置 | 职责与护栏 |
|---|---|---|
| **仓库级规则** | `AGENTS.md`（辅以 `CLAUDE.md` 内的 `@AGENTS.md` 入口壳） | Codex、Antigravity 与 Claude Code 的唯一规则真相源（`<= 24,000` 字节），由 `node forge/scripts/check-agent-configs.ts --root .` 自动校验双目录软链与规范。 |
| **业务工程配方** | `.forge/recipe.md` | 随业务工程入库，沉淀已验证的准确构建命令、Flavor/Scheme 名称、具名任务（`--task`）、签名要求与常见排坑说明。 |

### `.forge/recipe.md` 安全红线

1. **先读配方再构建**：AI Agent 在业务仓调用 `forge` 前，必须先读取 `.forge/recipe.md` 与 `.forge/config.toml`。
2. **严禁猜测签名凭据**：涉及真机 iOS `.ipa` 导出或 Android 正式签名时，严格执行 `.forge/recipe.md` 指定的本机签名任务（如 `forge pull --task export-ipa <job_id>`），Agent **严禁**自行猜测 Apple Team ID、描述文件、Bundle ID 或 Keystore 密码。
3. **凭据绝不入库**：签名证书、`.p12`、Keystore 与项目令牌必须托管于本机 Keychain / 凭据库或未跟踪的本地覆盖文件中，绝不写入 `.forge/recipe.md`。

## 端到端 Demo 验收工程（`examples/`）

官方配套模板仓 [`forge-workspace`](https://github.com/hangox/forge-workspace) 内置两套独立 Demo 工程，便于在接入生产业务仓前跑通完整集群闭环：

| Demo 工程 | 验证路线 | 关键验证点 |
|---|---|---|
| **`examples/android-demo`** | Linux Docker Runner（`tags = ["android-docker"]`） | 最小 Gradle APK 编译、持久化 `[[cache]]` 挂载权限验证、插件体系（`forge-plugin-git` + `forge-shim`）Git 元信息回放与 APK 差量拉取。 |
| **`examples/ios-demo`** | 双路线：macOS Native Runner **与**可选 iOS-on-Linux（`tags = ["linux", "ios-linux"]`） | 覆盖 Simulator 编译、无签名 arm64 `.xcarchive` 跨平台编译（`CODE_SIGNING_ALLOWED=NO`）及 `forge pull --task export-ipa <job_id>` 本机 Keychain 签名闭环。 |
