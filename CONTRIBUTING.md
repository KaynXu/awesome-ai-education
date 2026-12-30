# Contributing

Tell us about an AI tool you would recommend to a teacher or student. English and Chinese are both welcome.

中英文投稿都欢迎. 先说清楚这是个什么项目, 再举一个老师或学生会用它的例子.

- [Suggest a resource](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-project.yml) with a link to its official site or repository.
- [Share a classroom example](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-case-study.yml) with the original account and what the teacher or students did.
- [Report a broken link or correct a claim](https://github.com/KaynXu/awesome-ai-education/issues/new) with the entry name and a replacement source if you have one.

## Why not just use ChatGPT? / 为什么不直接用 ChatGPT?

Pick one teaching or study task. What step does the tool save, or what can the learner do with the result? If you tried both, share the input and the difference you noticed. If you only tried one, show what you checked. For a lesson that uses ChatGPT itself, explain what the activity adds beyond asking for an answer.

选一个具体任务. 比起直接问 ChatGPT, 这个工具帮老师省了哪一步, 或者让学生能用结果做什么? 两边都试过就写出输入和差异, 只试过一边就说清楚实际验证了什么. 如果课堂用的就是 ChatGPT, 可以写教学设计比直接问答案多了哪一步.

For example, a teacher corrects 24 to 14 during a statistics lesson. Can a student click the revised mean in the notes and replay the correction? Link to a public example that lets a reviewer check that step.

比如统计课上老师把 24 口头更正为 14. 学生能不能点一下笔记里修正后的均值, 直接回听老师改数的那句话? 附上公开示例, 评审就能自己验证这一步.

## A good submission

> [**DeepTutor**](https://deeptutor.info/) [`Open source`](https://github.com/HKUDS/DeepTutor) - An AI tutor from the University of Hong Kong. Students can ask about a passage while reading lecture notes and open the cited page alongside the answer. Self-hosting requires a model.

Lead with what the project is, who uses it and what they need to get started. Separate your experience from the developer's claims.

Give reviewers a way to check the description. For DeepTutor, the [reading guide](https://deeptutor.info/manual/university/course-reading/) shows the PDF view. Put exercise instructions, classroom accounts, studies and press coverage in the [review notes](docs/evidence.md). Disclose your connection to the project and leave out identifiable student work.

For [open-source projects](docs/criteria.md#open-source-projects) only, link a release, feature or fix from the past three months and explain what changed. Include the official repository, a bylined independent article and a sign of community interest. For example, [unwire.hk covered DeepTutor's PDF lessons](https://unwire.hk/2026/04/10/deeptutor-hku-open-source-ai-tutor/software/), and [a later update](https://github.com/HKUDS/DeepTutor/pull/3405) made it easier to check a citation in chat.

只有开源项目需要附上近三个月的更新链接, 并说明具体改动. 推荐开源项目时, 也请附上官方代码仓库, 独立媒体的署名报道和社区使用情况. 其他产品无需提交更新日志. [查看开源项目收录标准](docs/criteria.md#open-source-projects).

## Review a submission

Anyone can help with an [open issue](https://github.com/KaynXu/awesome-ai-education/issues) or [pull request](https://github.com/KaynXu/awesome-ai-education/pulls). Pick one from someone else, try the example and leave a comment in the thread. Say where you looked, what you found and what you would change. Disclose any connection to the project.

> Could we spell out what works offline? The [WeduBoard setup guide](https://github.com/wy51ai/weduboard/blob/v0.2.8/README.md#L80-L86) says teachers can assemble a test and export it as a PDF without a model. They need a local or hosted model to generate new questions.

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

## Attribution and reuse

The original text and illustrations in this list are licensed under [CC BY 4.0](LICENSE). When sharing or adapting them, credit the [Awesome AI for Education contributors](https://github.com/KaynXu/awesome-ai-education), link to [the license](https://creativecommons.org/licenses/by/4.0/) and indicate any changes. Linked resources and third-party material retain their own terms.

Please submit original text and illustrations you can share under CC BY 4.0. If you are recommending someone else's work, link to the source.

本清单的原创文字和插图采用 [CC BY 4.0](LICENSE). 转载或改编时, 请注明来源为 [Awesome AI for Education 贡献者](https://github.com/KaynXu/awesome-ai-education), 附上[许可链接](https://creativecommons.org/licenses/by/4.0/)并标明改动. 引用的第三方内容和链接到的资源仍适用各自的许可.

请只提交你有权按 CC BY 4.0 共享的原创文字和插图. 推荐他人的作品时, 请附上原始链接.
