# 生信协作 · Bioinformatics Collaboration

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/cover-dark.svg">
  <img src="docs/assets/cover-light.svg" alt="Bioinformatics Collaboration — Think together. Move research forward." width="1280">
</picture>

<p align="center">
  <a href="https://github.com/diediray/bioinformatics-collaboration/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/diediray/bioinformatics-collaboration?style=flat-square&amp;color=23665c"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-59696d?style=flat-square"></a>
  <a href="https://github.com/diediray/speak-plainly"><img alt="Works with Speak Plainly" src="https://img.shields.io/badge/with-Speak_Plainly-23665c?style=flat-square"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="#开始使用">开始使用</a> · <a href="EVALUATION.md">实测记录</a> · <a href="https://github.com/diediray/speak-plainly">说人话</a></p>

**你把握科学方向，Codex 把证据、判断和执行接起来。**

一份面向生物医学研究与生信分析的协作技能，用于论文理解、研究设计、结果讨论、写作与分析执行。让 Codex 认清你眼前需要判断什么，消化材料、形成建议，并把受托的工作做到可用。

技能调用名为 **`bioinformatics-collaboration`**，指令和案例目前以中文编写。

## 和一个能一起思考、也能做事的研究搭档合作

| 你把握什么 | Codex 完成什么 |
|---|---|
| 科学问题与优先方向 | 找回相关材料，形成有依据的看法，提出合用的比较。 |
| 重要的科学选择 | 带来实际结果、完整科研图，以及不同选择的收益与代价。 |
| 结果解释与下一问 | 完成已确认的工作，核对发现，把成果整理到可以使用。 |

方法、深度和呈现跟着本轮问题走：讨论思路时一起推敲，委托分析时完成工作，审阅结果时提供可以直接判断的证据。

## 从一个观察，走向更值得追的问题

> 疾病里这群细胞增多了。我想知道它从哪里来，以及它做了什么。你会怎样想？

有用的回答会把“原有细胞换了状态”和“更多细胞被招来”分清，再把这群细胞自身的活动与周围细胞的变化接起来。每个区别都用来决定下一步怎样比较；需要看图判断时，把完整原图放进相应解释里。

[看看一次真实的共同推敲 →](skills/bioinformatics-collaboration/references/shared-reasoning.md)

## 与说人话一起生效

**[说人话](https://github.com/diediray/speak-plainly)**（`useful-judgment`）参与理解问题、依据材料作判断、选择重点和清楚表达；**生信协作**把这种方式用于研究分工、科学结果审阅与分析执行。

联动从两边接上：

- 进入相关研究任务，生信协作读取说人话及其交付示例，再接着处理问题。
- 先启用说人话时，遇到相关研究任务，也会读取已安装的生信协作，接上研究分工与审阅方式。

两份技能共同处理眼前的问题，形成同一轮答复和成果，已读过的内容继续沿用。说人话仍可独立用于其他任务。

## 开始使用

### 两份一起安装

**[下载双技能安装包](downloads/bioinformatics-collaboration-with-speak-plainly-nov9.zip)** · [查看历史发行记录](https://github.com/diediray/bioinformatics-collaboration/releases)

解压后，将 `bioinformatics-collaboration` 和 `useful-judgment` 两个文件夹放进宿主正在使用的 skills 目录；更新时沿用原来的安装位置。当前配套包包含生信协作 **v0.2.0（内容不变）**、说人话 **11月9日主体＋已批准的生信联用入口**，以及各自的许可。历史发行包中的旧配套版保留原内容。

也可以直接交给 Codex：

```text
使用 $skill-installer 安装以下两份技能；已有安装则在原目录更新：
1. https://github.com/diediray/speak-plainly/tree/main/skills/useful-judgment
2. https://github.com/diediray/bioinformatics-collaboration/tree/main/skills/bioinformatics-collaboration
```

已安装当前说人话并保留生信联用入口？也可[只下载生信协作](downloads/bioinformatics-collaboration-v0.2.0.zip)。

### 从你的研究问题开始

```text
使用 $bioinformatics-collaboration。结合这些结果，跟我讨论当前最值得关注什么、哪些需要我审阅，以及下一步值得做什么。
```

宿主也会根据任务目的与整段上下文自然选择技能。承接研究目标的简短追问继续沿用，独立换题后按新任务选择。论文精读和具体分析技能同时提供相应专业方法。

## 继续了解

[技能主体](skills/bioinformatics-collaboration/SKILL.md) · [协作案例](skills/bioinformatics-collaboration/references/collaboration-examples.md) · [特别长材料的可选阅读方式](skills/bioinformatics-collaboration/references/sectioned-reading.md) · [实测记录](EVALUATION.md) · [版本记录](CHANGELOG.md)

这份方法来自实际研究协作。反馈时可以带来原请求、实际回答或成果，以及当时需要判断什么；修正提炼为能用于不同研究问题的合作方式。公开案例保留经验，原始私人对话和科研数据留在开发环境。

[MIT 许可](LICENSE)。说人话保留其[独立许可与上游署名](https://github.com/diediray/speak-plainly/blob/main/LICENSE)。
