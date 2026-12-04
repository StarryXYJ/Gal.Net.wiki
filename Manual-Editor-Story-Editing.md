# 剧情、分支、变量与角色

项目只有一张主 Graph；Group 保存线性条目，分支节点表达玩家选择或条件转移。章节可以在同一图入口按变量选择，不需要为每章再建一张主图。

## 编辑流程

1. 在 Graph 添加 Group 和分支，连接入口及后续路径；使用节点搜索、适配全图与定位选择整理流程。
2. 打开 Group，用添加/追加按钮选择条目类型，可按名称搜索和批量插入。
3. 行内编辑常用字段，选择条目后在 Inspector 编辑完整参数与执行条件；Timeline 专属内容在对应面板编辑。
4. 在变量面板分别管理 save/player 声明，在角色面板管理角色及姓名。点击应用后声明才进入工作版，Save All 保存已应用内容。
5. 检查当前内容，通过 Problems 或引用列表定位实际条目；不要仅凭显示行号猜测稳定身份。

Group 条目行和 Inspector 的“预设”按钮打开当前条目类型的项目预设列表。点击“＋”立即保存当前有效参数，并可直接输入名称；点击已有名称改名，右键名称删除，点击“应用”将参数用于当前条目。预设创建、改名和删除立即保存到项目，应用进入项目内容历史；可以使用撤销恢复。预设不会随应用自动关联到条目，资源和场景目标仍需按当前剧情检查。

`save` 变量随存档恢复，`player` 变量用于跨存档的玩家状态。条件依赖项目声明和运行值；角色姓名属于本地化文本，不应把显示姓名作为角色唯一身份。

多选复制会按内容语义处理内部身份与引用。跨 Group/节点操作后重新检查资源、角色、变量与场景目标；未知自定义语义可能使静态分析不完整。无错误但“不完整”不等于所有运行路径都已证明有效。

参数草稿、Save All 和角色/变量应用的区别见[工作区](Manual-Editor-Projects-And-Workspace)。精确行为见 [Graph](Spec-Editor-Graph)、[Group](Spec-Editor-Groups)、[变量](Spec-Editor-Variables)和[本地化规范](Spec-Editor-Localization)。

---

[文档首页](Home) · [上级：Editor 使用](Manual-Editor)

由 [manual/editor/story-editing.md](https://github.com/StarryXYJ/Gal.Net/blob/44960dd9d4b9fc8e9a822869fd4e97168ea46a11/docs/manual/editor/story-editing.md) 生成。来源提交 `44960dd9d4b9`；请在主仓库修改正文。
