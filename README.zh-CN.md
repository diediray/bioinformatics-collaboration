# 生信协作 · Bioinformatics Collaboration

[English](README.md)

一起想清研究问题，把有用的判断交给研究者，把受托的工作做到可用。

这是一份面向生物医学、生物学研究与生信分析的协作 skill，覆盖讨论、论文理解、研究设计、结果审阅、写作和分析执行。研究者掌握科学方向、审阅关键结果、决定重要取舍；Codex 负责专业思考、查证、分析、核对和交付。

技能 ID 为 **`bioinformatics-collaboration`**。指令与案例目前以中文编写，默认使用中文交流。

## 它怎样帮助合作

- 接续已有结果和共同决定。修正问题时，保留已经认可的用意。
- 把证据变成合用的建议：关键比较是什么，收益与代价如何，哪些结果需要研究者审阅。
- 自主完成常规技术工作。重要科学选择带着实际结果和理由交给研究者决定。
- 需要看图判断时，直接展示完整科研图并解释具体观察，保留原始分辨率、布局和图例。
- 核准关键比较里的数字、对象、跨条件对应关系及各项比例的分母。
- 按本轮问题安排详略和图文。需要讲透时讲透；已说明的关系用来推进讨论，减少重复总结。特别长且适合分开查阅的材料可采用分段导航。

## 什么时候启用

根据当前任务的实际目的和整段上下文判断：理解、设计、解释、撰写或推进生物医学研究、生信分析相关工作时默认使用。承接同一研究目标的简短追问继续沿用；独立换题后按新任务选择。具体术语或方法名不作为关键词开关。

也可以明确指定：

```text
使用 $bioinformatics-collaboration，结合已有结果跟我讨论这个问题，并执行我们确认的分析。
```

论文精读和具体分析技能提供专业方法，生信协作同时负责合作方式。实际加载由宿主根据技能描述与对话上下文选择。

## 安装

这份技能联动 **[说人话 · Speak Plainly](https://github.com/diediray/speak-plainly)**，其技能 ID 是 `useful-judgment`。两份技能一起安装。

可以直接让 Codex 安装：

```text
使用 $skill-installer 安装以下两份技能：
1. https://github.com/diediray/speak-plainly/tree/main/skills/useful-judgment
2. https://github.com/diediray/bioinformatics-collaboration/tree/main/skills/bioinformatics-collaboration
```

手动安装时，[下载 v0.1.0 技能包](downloads/bioinformatics-collaboration-v0.1.0.zip)，解压后将 `bioinformatics-collaboration` 文件夹放入宿主的 skills 目录；同时从“说人话”仓库安装 `useful-judgment`。更新时沿用原来的安装位置。

技能从已安装目录中查找依赖，公开包内不绑定某台电脑的绝对路径。

## 内容

- [技能主体](skills/bioinformatics-collaboration/SKILL.md)
- [共同推敲研究问题的案例](skills/bioinformatics-collaboration/references/shared-reasoning.md)
- [真实协作经验](skills/bioinformatics-collaboration/references/collaboration-examples.md)
- [特别长材料的可选分段阅读](skills/bioinformatics-collaboration/references/sectioned-reading.md)
- [实测记录](EVALUATION.md)
- [版本记录](CHANGELOG.md)

## 参与改进

这份技能来自实际研究协作。反馈时，可以给出原请求、实际回答或产物，以及研究者当时需要判断什么。修正应提炼合作方式，能用于不同研究问题。

公开案例保留合作经验，移除了内部对话编号与本机路径；原始私人聊天、科研数据和测试工作区留在本地。

## 许可

[MIT](LICENSE)。“说人话”为单独维护的依赖，遵循其自身许可。
