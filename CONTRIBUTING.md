# Contributing to Awesome UMI

[All resources](README.md) · [Papers & Technical Blogs](PAPERS.md)

[Open an issue](https://github.com/LambdaHumanoid/Awesome-UMI/issues/new/choose) to suggest an entry or report a broken link. Include the original source and a sentence about how it relates to UMI.

To edit the collection directly, fork the repository, make your change on a branch, and open a pull request against `main`.

## Add a paper or technical blog

We welcome papers and first-hand technical posts from companies and research groups. A post can stand on its own when it documents a system, method, dataset, or experiment in enough detail to understand the contribution.

Add one row per work to [PAPERS.md](PAPERS.md), newest year first within its section.

```markdown
| **Work name** (YYYY) — Main contribution | ![Localization]<br>![Benchmarking] | [Paper](paper-url) · [Blog](blog-url)<br>[Project](project-url) · [Code](code-url) · [Data](data-url) |
```

- **Section** — Use Two-Finger Grippers or Dexterous Hands according to the end effector. Choose Whole-Body Manipulation when coordinating the hands with the torso, legs, or mobile base is central to the work. Use Pre-UMI Works for earlier handheld teaching tools that preceded UMI in February 2024.
- **Topics** — Choose one or two established terms from the work or the robotics literature, such as `Human-in-the-Loop`, `Behavior Cloning`, or `Motion Retargeting`. Reserve algorithm names such as `DAgger` for methods the work actually uses. Explain the specific contribution in the Work column.
- **Sources** — Link the original `Paper` or `Blog`. If the team releases both, keep both links in the same row. Use one paper link for preprint and published versions.
- **Resources** — Include available project, code, and data links. Omit unavailable links.

Reuse the [existing topic badges](PAPERS.md) for similar work. When you add a topic, include its badge in the list at the top and define its image link at the bottom of the file.

## Add a resource

Choose the closest [README section](README.md#contents) and link to the original project, documentation, or download page.

```markdown
- [Resource name](url) — What someone can build, download, or learn.
```

Before submitting, check for duplicates, open the links, and preview the rendered Markdown.
