# GalNet 文档

GalNet 是一个用 .NET 制作视觉小说的引擎、Editor 和跨平台玩家应用。内容项目、编辑器、运行时和应用宿主分层维护，文档也按相同边界组织。这里先给出能完成任务的入口，再提供操作手册和当前实现规范。

文档随源码版本维护。页面中的“已验证”只表示对应源码、平台和测试范围，不代表所有平台或旧发行包都具备同样能力。

## 先做哪件事？

| 目标 | 从这里开始 | 你会得到什么 |
| --- | --- | --- |
| 先运行一个现成游戏 | [运行 Sample](Quick-Start-Run-Sample) | 一条从源码到桌面窗口的最短路径 |
| 只在终端检查、编译或运行 | [使用 Headless](Quick-Start-Headless) | CLI 和终端玩家的区别、常用命令和自动化用法 |
| 写自己的第一段剧情 | [创建第一个项目](Quick-Start-First-Project) | 创建、写作、检查、运行和导出的完整闭环 |
| 做自己的跨平台游戏应用 | [项目模板与推荐流程](Quick-Start-Project-Template) | 选择 `GameApp` 模板、接入内容和逐步扩展应用 |
| 修改 GalNet 引擎或 Editor | [首次源码构建](Quick-Start-Build-From-Source) | 构建 Editor、CLI 和后续验证入口 |

## GalNet 的三个部分

GalNet 的“游戏内容”和“游戏应用”是两个可以独立迭代的项目：

- 内容项目保存 Graph、Group、资源、文本和项目契约；Editor 或 Headless CLI 加载契约 DLL 读取 Entry schema，再负责检查、编译和导出。
- 应用项目提供窗口、页面、媒体后端、玩家设置和平台入口；`Templates/GameApp` 是面向独立产品的起点。
- 引擎包提供运行时、Editor 服务和跨平台宿主。内容包不保存契约 DLL 身份；目标应用提供实际的 Entry 执行实现。

## 能力边界

| 方向 | 当前文档入口 | 说明 |
| --- | --- | --- |
| 剧情创作 | [Editor 使用](Manual-Editor) | 节点图、Group、资源、变量、角色、演出和本地化 |
| 无 GUI 自动化 | [使用 Headless](Quick-Start-Headless) | 检查、查询、编辑、编译和导出 |
| 默认玩家 | [Sample 使用](Manual-Sample) | 游戏页面、输入、设置、存档、历史和 Gallery |
| 自定义应用 | [Sample 与宿主扩展](Manual-Extensions) | 页面、主题、契约、媒体后端和平台入口 |
| 发布与验证 | [构建与发布](Manual-Publishing) | 内容合包、应用矩阵、ReadyToRun 和 NativeAOT |
| 当前实现事实 | [技术规范](Spec) | 文件格式、生命周期、运行时和 Editor 契约 |

平台能力以实际验证为准。Windows x64 和 Linux x64 已有独立运行证据，Android 已有打包、NativeAOT、媒体载荷和 ELF 对齐检查。macOS、iOS 和 Browser 的工程接入存在，但实机、签名、浏览器媒体能力和发行验收需要单独完成，集中记录在[平台支持与验证范围](Manual-Sample-Platform-Support)。

## 推荐路径

1. 先运行仓库自带的 `GameTestCase`，确认 SDK、契约和播放器都能工作。
2. 用 Editor 写一段只有文本和一张图的短剧情；需要自动化时用 Headless CLI 做同样的检查和编译。
3. 在 Headless 中验证逻辑，在 Desktop Sample 中验证页面、输入、音视频和存档。
4. 导出 `.galpak` 或内容目录，再与目标应用合包；不要把“能编译”当成“已完成平台验收”。
5. 只有在内容闭环稳定后，再从 `GameApp` 模板定制页面、平台入口和发布配置。

## 文档分层

- **快速开始**：面向第一次运行、第一次创作和第一次模板开发的可执行步骤。
- **操作手册**：按任务说明 Editor、Sample、扩展、发布和项目维护。
- **技术规范**：记录当前格式、模块边界、生命周期和运行时契约，适合查阅，不是入门教程。
- **Feature 记录**：保留一次改动的需求、取舍和验证历史，不替代当前规范。

## 仓库地图

```text
src/          引擎、Editor、Headless 和 CrossPlatform Sample
test/         按生产边界拆分的测试和 fixture
Templates/    独立 GameApp 模板
GameTestCase/ 可编辑的示例剧情和运行 smoke test 内容
docs/         快速开始、操作手册和技术规范
features/     feature 的需求、设计、阶段计划和验证总结
scripts/      构建、契约、示例、发布和维护脚本
```

## 维护者入口

从仓库根目录执行：

```powershell
pwsh -NoProfile -File scripts/ci/Invoke-CI.ps1 -Stage BuildTest
```

这个入口执行匹配配置的锁定还原、构建和串行测试。详细的本地 CI、格式检查、覆盖率和输出位置见[构建、测试与本地 CI](Manual-Development-Build-And-Test)。文档正文只在 `docs/` 维护，Wiki 由[同步工具](Manual-Development-Documentation)生成。

GalNet 采用 [MIT License](https://github.com/StarryXYJ/Gal.Net/blob/c527224729014225fd7e4de8afb5d26c90459e65/LICENSE) 发布。平台支持、已验证范围和未完成项见[平台支持](Manual-Sample-Platform-Support)。

<!-- navigation:start -->
- [快速开始](Quick-Start)
  - [环境要求](Quick-Start-Requirements)
  - [运行 Sample](Quick-Start-Run-Sample)
  - [创建第一个项目](Quick-Start-First-Project)
  - [使用 Headless](Quick-Start-Headless)
  - [项目模板与推荐流程](Quick-Start-Project-Template)
  - [首次源码构建](Quick-Start-Build-From-Source)
- [操作手册](Manual)
  - [Editor 使用](Manual-Editor)
    - [Editor 创作工作区](Manual-Editor-Projects-And-Workspace)
    - [剧情、分支、变量与角色](Manual-Editor-Story-Editing)
    - [导入与管理资源](Manual-Editor-Resources)
    - [创建和使用图片差分图集](Manual-Editor-Image-Variants)
    - [音频创作与播放](Manual-Editor-Audio)
    - [默认视觉资源与演出预设](Manual-Editor-Default-Visuals)
    - [编辑游戏文本与翻译](Manual-Editor-Localization)
    - [对接外部游戏调试](Manual-Editor-Preview-And-Debugging)
    - [游戏内容分包与资源补丁](Manual-Editor-Content-Packaging)
    - [外部工具创作与热重载](Manual-Editor-External-Tools)
  - [Sample 使用](Manual-Sample)
    - [Sample 启动与内容路径](Manual-Sample-Startup-And-Content)
    - [游戏操作与玩家设置](Manual-Sample-Gameplay-And-Settings)
    - [存档、对白历史与 Gallery](Manual-Sample-Saves-History-And-Gallery)
    - [平台支持与验证范围](Manual-Sample-Platform-Support)
  - [Sample 与宿主扩展](Manual-Extensions)
    - [定制跨平台 Sample](Manual-Extensions-Customize-Sample)
    - [页面与主题扩展](Manual-Extensions-Pages-And-Themes)
    - [用通用原语调用项目逻辑](Manual-Extensions-Actions-And-Contracts)
    - [设置、变量与会话扩展](Manual-Extensions-Settings-And-Variables)
    - [DTO 字段提示与参数控件](Manual-Extensions-Parameter-Editors)
    - [游戏宿主接入外部调试](Manual-Extensions-External-Debugging)
    - [接入新的表现层](Manual-Extensions-New-Presentation-Layer)
    - [跨平台后端接入](Manual-Extensions-Media-And-Platform-Backends)
    - [扩展 Editor 面板](Manual-Extensions-Editor-Panels)
  - [构建与发布](Manual-Publishing)
    - [组合内容与应用，分发游戏](Manual-Publishing-Game-Distribution)
    - [本地 CI 与发布](Manual-Publishing-Engine-Release)
    - [使用 Windows ReadyToRun 发布](Manual-Publishing-Ready-To-Run)
    - [NativeAOT 发布与扩展契约](Manual-Publishing-Native-Aot)
  - [项目开发](Manual-Development)
    - [构建、测试与本地 CI](Manual-Development-Build-And-Test)
    - [项目工具 CLI](Manual-Development-Cli)
    - [测量 CPU 启动](Manual-Development-Cpu-Benchmark)
    - [文档维护与 Wiki 同步](Manual-Development-Documentation)
- [技术规范](Spec)
  - [架构设计](Spec-Architecture)
    - [GalNet 架构](Spec-Architecture-Modules)
    - [组合、生命周期与所有权](Spec-Architecture-Lifecycles)
    - [CPU 性能事件](Spec-Architecture-Diagnostics)
  - [运行时规范](Spec-Runtime)
    - [条目类型与 target profile](Spec-Runtime-Entries)
    - [运行时参考](Spec-Runtime-Execution)
    - [运行状态、快照与存档](Spec-Runtime-State-And-Save)
  - [内容与资源规范](Spec-Content)
    - [资源文件管理](Spec-Content-Assets)
    - [项目与发布格式](Spec-Content-File-Formats)
    - [国际化](Spec-Content-Localization)
  - [呈现与宿主规范](Spec-Presentation)
    - [游戏宿主与玩家会话](Spec-Presentation-Game-Host)
    - [Avalonia 游戏页面](Spec-Presentation-Game-View)
    - [媒体后端契约](Spec-Presentation-Media)
  - [Editor 技术规范](Spec-Editor)
    - [Editor 项目文件操作](Spec-Editor-Project-And-Files)
    - [Editor Graph 编辑](Spec-Editor-Graph)
    - [Editor Group 编辑交互](Spec-Editor-Groups)
    - [Editor 变量面板](Spec-Editor-Variables)
    - [Editor 项目历史与保存](Spec-Editor-History-And-Save)
    - [Editor 游戏本地化基础](Spec-Editor-Localization)
    - [Editor 场景目标查询](Spec-Editor-Scene-Targets)
    - [Dock 面板与布局契约](Spec-Editor-Dock)
    - [外部调试状态与缓存契约](Spec-Editor-Debugging)
- [设计理念与架构概览](Philosophy)
- [GalNet 术语表](Glossary)
<!-- navigation:end -->

---

[文档首页](Home)

由 [README.md](https://github.com/StarryXYJ/Gal.Net/blob/c527224729014225fd7e4de8afb5d26c90459e65/docs/README.md) 生成。来源提交 `c52722472901`；请在主仓库修改正文。
