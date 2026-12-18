# Contributing

Tell us about an AI tool you would recommend to a teacher or student. English and Chinese are both welcome.

中英文投稿都欢迎. 先说清楚这是个什么项目, 再说你为什么会推荐它.

- [Suggest a resource](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-project.yml) with a link to its official site or repository.
- [Share a classroom example](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-case-study.yml) with the original account and what the teacher or students did.
- [Report a broken link or correct a claim](https://github.com/KaynXu/awesome-ai-education/issues/new) with the entry name and a replacement source if you have one.

## A good submission

> [**DeepTutor**](https://deeptutor.info/) [`Open source`](https://github.com/HKUDS/DeepTutor) - An AI tutor from the University of Hong Kong. Students can ask about a passage while reading lecture notes and open the cited page alongside the answer. Self-hosting requires a model.

Lead with what the project is and who uses it. Tell readers what would make them choose it and what they need to get started. If you tried it, tell us what went well or got in the way. Separate your experience from the developer's claims.

Include a dated link to a release, feature or fix from the past three months. Say what changed for users. We prioritise changes from the past month.

请附上最近三个月内的更新链接和日期, 说清新增了什么功能或修好了什么问题. 近一个月有更新的项目优先.

Give reviewers a way to check the description. For DeepTutor, the [reading guide](https://deeptutor.info/manual/university/course-reading/) shows the PDF view. Put exercise instructions, classroom accounts, studies and press coverage in the [review notes](docs/evidence.md). Disclose your connection to the project and leave out identifiable student work.

For an [open-source project](docs/criteria.md#open-source-projects), include a bylined independent article about it, a sign of community interest and the official repository. For example, [unwire.hk covered DeepTutor's PDF lessons](https://unwire.hk/2026/04/10/deeptutor-hku-open-source-ai-tutor/software/), and [a later update](https://github.com/HKUDS/DeepTutor/pull/3405) made it easier to check a citation in chat.

推荐开源项目时, 请附上独立媒体具体介绍该项目的署名报道, 社区关注或实际使用的例子, 以及官方代码仓库. [查看开源项目收录标准](docs/criteria.md#open-source-projects).

## Review a submission

Anyone can help with an [open issue](https://github.com/KaynXu/awesome-ai-education/issues) or [pull request](https://github.com/KaynXu/awesome-ai-education/pulls). Pick one from someone else, try the example and leave a comment in the thread. Say where you looked, what you found and what you would change. Disclose any connection to the project.

> I checked [the essay scores](docs/evidence.md#rate-my-essay). Two essays on the same prompt got 70 from the grader, yet their human scores were four points apart. I'd link the table so teachers can check the disagreement before relying on the score.

Comments in either language are welcome. A maintainer handles the merge.

也欢迎直接参与评审. 试用项目或核对原文后, 可以在原帖补充体验或指出需要更正的地方. 如果与项目有关, 请说明关系.

## Pull requests

Read the [selection criteria](docs/criteria.md) and check the list for a similar entry. List the tool once under its main use. Link its name to the official site or app. If the project is open source, link the `Open source` tag to the official repository, as in the DeepTutor entry above. Use `Open-source extension` when only the plugin is open source. Link studies and classroom accounts to their original sources in the review notes.

```md
- [**Name**](https://example.org/) - Introduce the tool, who it helps and what sets it apart.
```

Mention access restrictions that affect the choice of tool. Identify vendor accounts in the notes. Preserve the other language's links and order if you edit both files. Maintainers can complete the translation.

Run `npx --yes awesome-lint README.md` to check the English list. Reviewers also [check the links and both languages](docs/initial-curation-checklist.md).

只提交中文也可以. 按主要用途选一个分类. 项目名链接官网或应用, 开源项目在名称后加一个链接到官方代码仓库的 `开源` 标签. 只有插件开源就标 `开源插件`. 介绍适合谁用, 用来做什么, 有哪些值得提前了解的收费或使用限制. 亲自用过的地方可以写自己的感受, 并说明你和项目的关系. 例题, 演示, 课堂记录和媒体报道放在评审笔记中.
