# Bioinformatics Collaboration · 生信协作

[简体中文](README.zh-CN.md)

Think through the research together. Give the researcher useful decisions to make, and carry out the work entrusted to the agent.

An agent skill for biomedical and biological research: interpreting evidence, discussing study design, explaining papers, reviewing figures, writing, and executing bioinformatics work. It selects how to collaborate from the purpose and context of the current task. The researcher sets the scientific direction and reviews consequential choices; the agent investigates, analyzes, checks, and delivers usable results.

The skill ID is **`bioinformatics-collaboration`**. Its instructions and examples are currently in Chinese, and its default response language is Chinese.

## What it changes

- Continue from existing results and agreed decisions. Preserve what the researcher has accepted while resolving the remaining question.
- Turn evidence into a recommendation: explain the comparison that matters, the expected benefit and cost, and what needs scientific review.
- Complete routine technical work independently. Bring consequential scientific choices to the researcher with actual results and a reasoned recommendation.
- Show complete scientific figures when the researcher needs them to judge a result. Explain the relevant observations beside the figure and keep its original resolution, layout, and legends.
- Verify the objects and numbers used in a comparison, including correspondences across conditions and the denominator of each proportion.
- Let the question determine the depth and format. Use prose, tables, figures, or optional section navigation where they help the reader; explain a point once and use the following text to advance it.

## Activation

Use it when the task's purpose is to understand, design, explain, write about, or advance biomedical research or bioinformatics analysis. A short follow-up can inherit that purpose from the conversation. Method names and isolated words do not determine activation; an independent change of topic follows the new task.

Explicit selection is also available:

```text
Use $bioinformatics-collaboration to discuss this result with me and carry out the analysis we agree on.
```

Domain-specific skills provide the relevant methods alongside this collaboration skill. The host chooses skills from their descriptions and conversation context.

## Install

This skill uses **[Speak Plainly · 说人话](https://github.com/diediray/speak-plainly)**, whose skill ID is `useful-judgment`. Install both.

With Codex, provide these instructions:

```text
Use $skill-installer to install these two skills:
1. https://github.com/diediray/speak-plainly/tree/main/skills/useful-judgment
2. https://github.com/diediray/bioinformatics-collaboration/tree/main/skills/bioinformatics-collaboration
```

For manual installation, download the [v0.1.0 skill package](downloads/bioinformatics-collaboration-v0.1.0.zip), extract it, and place the `bioinformatics-collaboration` folder in your host's skills directory. Install `useful-judgment` from its repository as well. When updating, retain the installation location already used by your host.

The dependency is resolved through the installed skill catalog. The package contains no machine-specific installation paths.

## Contents

- [Core instructions](skills/bioinformatics-collaboration/SKILL.md)
- [Working through a research question together](skills/bioinformatics-collaboration/references/shared-reasoning.md)
- [Collaboration examples](skills/bioinformatics-collaboration/references/collaboration-examples.md)
- [Optional navigation for particularly long material](skills/bioinformatics-collaboration/references/sectioned-reading.md)
- [Evaluation](EVALUATION.md)
- [Changelog](CHANGELOG.md)

## Development

The skill grew out of real research collaboration. Useful feedback includes the request, the actual answer or artifact, and the decision the researcher needed help making. Improvements belong in the collaboration method and should remain useful across research questions.

The public examples retain the collaboration lessons. Private conversation identifiers, local paths, original chat exports, and research datasets remain outside this repository.

## License

[MIT](LICENSE). Speak Plainly is a separately maintained dependency with its own license.
