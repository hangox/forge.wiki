**简体中文** | [English](Media-Capture-Guide.en) · [← 返回 Wiki 首页](Home)

# 截图、演示视频与视觉素材规范

本页汇总当前已实拍上线的全部视觉资产，并列出剩余 5 项待拍截图与演示视频的结构化拍摄规格，方便后续逐张替换。

## 已上线视觉资产清单

以下 46 项素材已完成脱敏与视觉验收，直接用于主 README 与 Wiki：

| 素材文件 | 类型 | 主题 / 语言 | 引用位置 |
|---|---|---|---|
| `hero-banner.png` / `hero-banner-zh.png` | 头图横幅 | 英文与中文 | `forge/README(.en).md` 顶部头图 |
| `forge-logo.svg` | 矢量 Logo | 通用 | `forge/README(.en).md` 与 `forge-workspace/README(.en).md` 页头 |
| `arch-forge-{light,dark}.svg` | 分层矢量架构图 | 英文浅色与暗色 | `forge/README.en.md` 与 `Architecture-and-Sync.en` |
| `arch-forge-zh-{light,dark}.svg` | 分层矢量架构图 | 中文浅色与暗色 | `forge/README.md` 与 `Architecture-and-Sync` |
| `arch-workspace-{light,dark}.svg` | 分层矢量拓扑图 | 英文浅色与暗色 | `forge-workspace/README.en.md` 与 `Deployment-and-Workspace.en` |
| `arch-workspace-zh-{light,dark}.svg` | 分层矢量拓扑图 | 中文浅色与暗色 | `forge-workspace/README.md` 与 `Deployment-and-Workspace` |
| `arch-plugin-{light,dark}.svg` / `arch-plugin-zh-{light,dark}.svg` | 插件运行架构矢量图（4 张） | 中英双语 × 浅暗 | `Architecture-and-Sync(.en)` 插件系统章节 |
| `arch-network-topo-{light,dark}.svg` / `arch-network-topo-zh-{light,dark}.svg` | 跨网桥接工程网络拓扑矢量图（4 张） | 中英双语 × 浅暗 | `Architecture-and-Sync(.en)` 与 `Deployment-and-Workspace(.en)` |
| `seq-build-flow-{light,dark}.svg` / `seq-build-flow-zh-{light,dark}.svg` | 端到端构建时序矢量图（4 张） | 中英双语 × 浅暗 | `Architecture-and-Sync(.en)` 端到端构建时序章节 |
| `client-ui-en-{light,dark}.png` | `forge ui` 真机实拍（`1440×900 @2x`） | 英文浅色与暗色 | `forge/README.en.md` 与 `Client-CLI-and-Observatory.en`（双主题并排对比） |
| `client-ui-zh-{light,dark}.png` | `forge ui` 真机实拍（`1440×900 @2x`） | 中文浅色与暗色 | `forge/README.md` 与 `Client-CLI-and-Observatory`（双主题并排对比） |
| `client-ui-en-{light,dark}-annotated.png` | `forge ui` ①–⑥ 功能标注全景图（`1440×900 @2x`） | 英文浅色与暗色 | `forge/README.en.md` 与 `Client-CLI-and-Observatory.en`（自适应 `<picture>`） |
| `client-ui-zh-{light,dark}-annotated.png` | `forge ui` ①–⑥ 功能标注全景图（`1440×900 @2x`） | 中文浅色与暗色 | `forge/README.md` 与 `Client-CLI-and-Observatory`（自适应 `<picture>`） |
| `client-ui-demo-{en,zh}.mp4` | `forge ui` 真实交互演示视频（H.264 `yuv420p`，`1440×900`） | 英文与中文 | `forge/README(.en).md` 与 `Client-CLI-and-Observatory(.en)` |
| `antigravity-forge-build-ui.png` | IDE 真实面板实拍 | 单版 | `forge/README(.en).md` 与 `IDE-and-AI-Integrations(.en)` |
| `claude-code-forge-band.png` | Claude Code Mod `AbovePrompt` 状态条实拍（构建阶段，`@2x`） | 单版 | `forge/README(.en).md` 与 `IDE-and-AI-Integrations(.en)` |
| `claude-code-forge-band-sync.png` | Claude Code Mod `AbovePrompt` 状态条实拍（同步阶段，`@2x`） | 单版 | `IDE-and-AI-Integrations(.en)` |
| `manager-dashboard-{en,zh}.png` | Manager Web `/` 集群总览实拍（`1440×900 @2x`） | 英文与中文 | `forge/README(.en).md` 与 `Deployment-and-Workspace(.en)` |
| `manager-telemetry-{en,zh}.png` | Manager Web `/runner-telemetry` 全页实拍（`@2x`） | 英文与中文 | `forge/README(.en).md` 与 `Deployment-and-Workspace(.en)` |
| `manager-job-detail-{en,zh}.png` | Manager Web `/jobs/:id` 全页实拍（`@2x`） | 英文与中文 | `forge/README(.en).md` 与 `Deployment-and-Workspace(.en)` |
| `manager-relays-{en,zh}.png` | Manager Web `/relays` 中继治理实拍（`1440×900 @2x`） | 英文与中文 | `forge/README(.en).md` 与 `Deployment-and-Workspace(.en)` |
| `manager-webhooks-{en,zh}.png` | Manager Web `/webhooks` 告警通道实拍（`1440×900 @2x`） | 英文与中文 | `forge/README(.en).md` 与 `Deployment-and-Workspace(.en)` |

> [!TIP]
> **公开仓路径映射**：本地预览包内的 Markdown 统一引用 `./assets/<文件名>`。正式同步到 GitHub 主仓 `forge` 与 `<repo>.wiki.git` 时，将素材复制到 `docs/assets/<文件名>`（或 Wiki 独立 `assets/` 目录）并对应替换相对路径即可。

## 双语拍摄与录制约定

补充新截图或演示视频时统一遵守两条约定：

1. **支持双语切换的界面（中英文各拍一套）**：对于 `forge ui`、Manager Web 等支持语言切换的界面，须成对拍摄**英文版与简体中文版**；若同时支持浅色/暗色主题，建议同步成对出图并用 `<picture>` 自动切换。
2. **单版本演示视频或截图（默认使用中文界面）**：对于 `.mp4` / `.gif` 操作演示或不便维护双版本的 IDE 录屏，统一默认采用**简体中文界面**拍摄，并在周围文档中提供对应的中英文说明。

## 待拍素材清单（2 项）

`MEDIA-01`、`MEDIA-02` 与 `MEDIA-06` 已全部完成脱敏实拍并上线；后续仅剩以下 2 项操作演示视频待录屏替换：

> [!NOTE]
> **[MEDIA-04 · Demo Video] Android Studio 原生插件 — Run/Debug 与真机断点命中**
> - **目标页面**：Android Studio `2025.3+` 点击原生工具栏 Run/Debug → 远端 Gradle 构建进度 → 多设备装机 → XDebug 真机 Java 断点命中
> - **推荐规格**：MP4（H.264、`1920 × 1080`、`30 fps`、`15–30s`，单版本默认中文界面）
> - **替换目标路径**：`docs/assets/demo-android-studio-debug.mp4`
> - **拍摄建议**：工程名统一使用 `demo-android-app`（`com.example.demoapp`），突出 Build Variant 自动跟随、远端/本机分层进度与断点变量查看。

> [!NOTE]
> **[MEDIA-05 · Demo Video] CLI 与 AI Agent 闭环 — `forge run`、Antigravity 与 Claude Code Band**
> - **目标页面**：分屏录屏展示 `forge run` / Antigravity `Forge Build` 面板或 Claude Code 底部 Status Band 驱动远程构建并自动拉回 APK
> - **推荐规格**：MP4（H.264、`1920 × 1080`、`30 fps`、`15–30s`，单版本默认中文界面）
> - **替换目标路径**：`docs/assets/demo-ai-agent-workflow.mp4`
> - **拍摄建议**：重点呈现读取 `.forge/recipe.md` 与侧栏/底部无刷屏实时进度（独立的 `forge ui` 交互演示已实拍交付为 `client-ui-demo-{en,zh}.mp4`）。

## 脱敏演示数据标准

拍摄前逐项核对画面中所有可见字符串，确保全部使用公开占位标识：

| 实体类别 | 推荐公开占位名 | 严禁出现 |
|---|---|---|
| **开发者主机名** | `dev-mbp-01`、`dev-laptop-02` | 个人真实姓名或公司资产编号 |
| **构建机节点名** | `runner-linux-01`、`runner-linux-02`、`runner-macos-01` | 内部业务线前缀或真实机房主机名 |
| **项目与包名** | `demo-android-app`、`demo-ios-app`、`mobile-sdk`、`com.example.demoapp` | 内部真实业务工程或闭源 SDK 名称 |
| **产物与域名** | `demo-app-1.8.0-debug.apk`、`forge.example.com`、`registry.example.com` | 内网 Git 域名、真实内外网 IP 或有效 `fgp_*` 令牌 |

## GitHub `<picture>` 浅暗主题适配模板

推荐统一使用 GitHub 原生 `<picture>` 语法嵌入架构图与界面截图，实现随读者主题无缝切换：

```html
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/example-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/example-light.png" />
    <img src="docs/assets/example-light.png" alt="描述性替代文案" width="100%" />
  </picture>
</div>
```
