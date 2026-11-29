# Bioinformatics Collaboration · 生信协作

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/cover-dark.svg">
  <img src="docs/assets/cover-light.svg" alt="Bioinformatics Collaboration — Think together. Move research forward." width="1280">
</picture>

<p align="center">
  <a href="https://github.com/diediray/bioinformatics-collaboration/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/diediray/bioinformatics-collaboration?style=flat-square&amp;color=23665c"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-59696d?style=flat-square"></a>
  <a href="https://github.com/diediray/speak-plainly"><img alt="Works with Speak Plainly" src="https://img.shields.io/badge/with-Speak_Plainly-23665c?style=flat-square"></a>
</p>

<p align="center"><a href="README.zh-CN.md">简体中文</a> · <a href="#get-started">Get started</a> · <a href="EVALUATION.md">Evaluation</a> · <a href="https://github.com/diediray/speak-plainly">Speak Plainly</a></p>

**You set the scientific direction. Codex brings evidence, judgment, and execution.**

A research collaboration skill for understanding papers, discussing study design, interpreting results, writing, and doing bioinformatics. It helps the agent recognize what you need to judge, explain the evidence that changes that judgment, and complete the work you entrust to it.

Instructions and examples are currently in Chinese. Skill ID: **`bioinformatics-collaboration`**.

## A researcher and a capable collaborator

| You steer | Codex contributes |
|---|---|
| The scientific question and priorities | Finds the relevant material, develops a reasoned view, and proposes a useful comparison. |
| Consequential scientific choices | Brings actual results, complete figures, and the benefits and costs of the available options. |
| Interpretation and the next question | Carries out agreed work, checks the findings, and leaves results ready to use. |

The task determines the method, depth, and presentation. A conceptual discussion needs room to think; an analysis commission needs completed results; a review needs evidence you can inspect.

## From an observation to a better question

> A disease-associated population has increased. I want to understand where it comes from and what it does. How would you think about that?

A useful reply distinguishes cells changing state from cells being recruited, then connects the candidate population's own activity to changes in surrounding cells. Each distinction helps select the next comparison. An existing figure belongs in the explanation when you need it to judge the result.

[Read the collaboration example →](skills/bioinformatics-collaboration/references/shared-reasoning.md)

## Works with Speak Plainly

**[Speak Plainly](https://github.com/diediray/speak-plainly)** (`useful-judgment`) helps understand the request, reason from the material, choose what matters, and communicate clearly. **Bioinformatics Collaboration** applies that way of working to research decisions, scientific review, and analysis execution.

The connection works from either starting point:

- A biomedical research task invokes Bioinformatics Collaboration, which reads Speak Plainly and its accepted examples before continuing.
- When Speak Plainly is invoked first for a biomedical research task, it reads the installed Bioinformatics Collaboration skill and uses its research-specific guidance.

The two skills work on the same question and deliverable. Already-read instructions are reused. Speak Plainly also works independently for other kinds of work.

## Get started

### Install both together

**[Download the paired skill package](downloads/bioinformatics-collaboration-with-speak-plainly-nov9.zip)** · [Release history](https://github.com/diediray/bioinformatics-collaboration/releases)

Extract the package and copy its two skill folders, `bioinformatics-collaboration` and `useful-judgment`, into the skills directory already used by your host. Keep the existing installation location when updating. The current package includes Bioinformatics Collaboration **v0.2.0 (unchanged)**, Speak Plainly's **2026-11-09 core with the approved research connection**, and each project's license. Earlier tagged packages retain their original contents.

You can also give Codex this request:

```text
Use $skill-installer to install both skills. Update existing installations in their current directories:
1. https://github.com/diediray/speak-plainly/tree/main/skills/useful-judgment
2. https://github.com/diediray/bioinformatics-collaboration/tree/main/skills/bioinformatics-collaboration
```

Already have the current Speak Plainly with its research connection? [Download Bioinformatics Collaboration on its own](downloads/bioinformatics-collaboration-v0.2.0.zip).

### Start with your research question

```text
Use $bioinformatics-collaboration. Here are our results—help me understand what matters, what I should review, and what is worth doing next.
```

The host can also select the skill naturally from the purpose and context of the task. Short follow-ups inherit the ongoing research question; an independent change of topic follows the new task. Domain-specific skills provide the relevant methods alongside these collaboration skills.

## Explore

[Core instructions](skills/bioinformatics-collaboration/SKILL.md) · [Collaboration examples](skills/bioinformatics-collaboration/references/collaboration-examples.md) · [Optional navigation for long material](skills/bioinformatics-collaboration/references/sectioned-reading.md) · [Evaluation](EVALUATION.md) · [Changelog](CHANGELOG.md)

The method grew out of real research collaboration. Contributions are most useful when they include the request, the actual answer or result, and the judgment the researcher needed help making. The public examples retain the lessons; private conversations and research data stay in the development environment.

[MIT](LICENSE). Speak Plainly retains its own [license and upstream attribution](https://github.com/diediray/speak-plainly/blob/main/LICENSE).
