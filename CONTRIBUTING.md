# Contributing

Show us one thing you would put in front of a teacher or learner. A short submission in English or Chinese is enough.

- [Suggest a resource](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-project.yml) with a link to an exercise, recording, example, study or repository.
- [Share a classroom example](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-case-study.yml) with the original account and what the teacher or students did.
- [Report a broken link or correct a claim](https://github.com/KaynXu/awesome-ai-education/issues/new) with the entry name and a replacement source if you have one.

## A good submission

> In [DeepTutor’s reading guide](https://deeptutor.info/manual/university/course-reading/), select one step in a proof. Ask the tutor which assumption the author used, then follow the citation. Can you explain the step without looking at the tutor’s answer?

This tells the reader where to look and what to do there. Say who made the example, what requires a login or payment, and how you are connected to the project. Use public or fictional examples and leave out identifiable student work.

For an [open-source project](docs/criteria.md#open-source-projects), include a bylined independent article about it, a sign of community interest and a link to a recent fix or release. For example, [unwire.hk covered DeepTutor’s PDF lessons](https://unwire.hk/2026/04/10/deeptutor-hku-open-source-ai-tutor/software/), and [a later update](https://github.com/HKUDS/DeepTutor/pull/3405) made it easier to check a citation in chat.

推荐开源项目时，请附上独立媒体具体介绍该项目的署名报道、社区关注或实际使用的例子，以及近期版本或修复记录。[查看开源项目收录标准](docs/criteria.md#open-source-projects)。

## Review a submission

Anyone can help with an [open issue](https://github.com/KaynXu/awesome-ai-education/issues) or [pull request](https://github.com/KaynXu/awesome-ai-education/pulls). Pick one from someone else, try the example and leave a comment in the thread. Say where you looked, what you found and what you would change. Disclose any connection to the project.

> I checked [the essay scores](docs/evidence.md#rate-my-essay). Two essays on the same prompt got 70 from the grader, yet their human scores were four points apart. I’d link the table so teachers can check the disagreement before relying on the score.

Comments in either language are welcome. A maintainer handles the merge.

也欢迎直接参与评审。挑一条别人的投稿，试一遍例题或核对原文，在原帖写下你查了哪一处、发现了什么、建议怎样改。如果与项目有关，请说明关系。

## Pull requests

Read the [selection criteria](docs/criteria.md) and check the list for a similar entry. Choose the closest section. Link each tool’s name to the official product or repository. For studies and classroom accounts, link the original paper or lesson. Put media coverage in the review notes.

```md
- [**Name**](https://example.org/) - Describe one task and link to the [worked example](https://example.org/lesson).
```

Keep the explanation short. Put study details, access requirements and limitations in [review notes](docs/evidence.md). State when a case comes from the vendor. Preserve the other language’s links and order if you edit both files. Maintainers can complete the translation.

Run `npx --yes awesome-lint README.md` to check the English list. Reviewers also [check the links and both languages](docs/initial-curation-checklist.md).

欢迎用中文投稿。项目名链接官网、应用或代码仓库，媒体报道放在评审笔记里。请附上可以直接打开的例题、课堂记录、演示、代码或研究，指出具体看哪一处、能学到什么，并说明你与项目的关系。只提交中文也可以。
