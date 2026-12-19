# 创建第一个项目

目标不是一次学完所有功能，而是完成“写一段文字 → 加一张图 → 检查 → 运行 → 导出”。开始前先[运行 Sample](Quick-Start-Run-Sample)，确认本机环境可用。

## 1. 选择运行目标

如果只是制作剧情，先使用现有 Desktop Sample，不需要立刻创建自己的 App。要做独立产品，再阅读[项目模板与推荐流程](Quick-Start-Project-Template)。

Editor 新建项目时可以选择空目录、项目名称和目标 App。未指定时使用 Editor 默认契约；如果要交给 Sample 运行，应选择已构建的 Sample Desktop 或手动指定与播放器匹配的契约。契约来源和复制边界见[Editor 创作工作区](Manual-Editor-Projects-And-Workspace#%E9%A1%B9%E7%9B%AE%E5%A5%91%E7%BA%A6%E6%9D%A5%E6%BA%90)。

## 2. 写最小剧情

1. 启动 [Editor](Quick-Start-Build-From-Source#%E6%9E%84%E5%BB%BA%E5%B9%B6%E5%90%AF%E5%8A%A8-editor)，创建项目。
2. 在 Graph 中保留入口和 Opening Group；打开 Group，添加一条对白或文本条目。
3. 从资源面板导入一张图片，并在条目中选择资源 ID；不要写入开发机绝对路径。
4. 点击 **Save All**，再执行“检查当前内容”，先清空 Problems。

新建项目只提供作者骨架，不会自动生成一段完整剧情。界面操作见[Editor 创作工作区](Manual-Editor-Projects-And-Workspace)、[剧情编辑](Manual-Editor-Story-Editing)和[资源管理](Manual-Editor-Resources)。

## 3. 检查并运行

Headless 适合快速检查和运行逻辑，Desktop Sample 用来检查页面、输入、音视频和存档。具体命令见[使用 Headless](Quick-Start-Headless)。

Editor 的检查不是运行测试；实际运行通过外部玩家调试，详见[对接外部游戏调试](Manual-Editor-Preview-And-Debugging)。

## 4. 导出并验收

Editor 的“导出游戏”可以生成完整 `.galpak` 或内容目录。把内容与目标应用用匹配契约构建后，通过[游戏合包](Manual-Publishing-Game-Distribution)生成运行包。

首次成功标准：玩家能进入新写的剧情，图片和文字正确显示，保存后重新打开仍能恢复。确认这个闭环后，再加入音频、翻译、分支和复杂演出。

---

[文档首页](Home) · [上级：快速开始](Quick-Start)

由 [quick-start/first-project.md](https://github.com/StarryXYJ/Gal.Net/blob/c527224729014225fd7e4de8afb5d26c90459e65/docs/quick-start/first-project.md) 生成。来源提交 `c52722472901`；请在主仓库修改正文。
