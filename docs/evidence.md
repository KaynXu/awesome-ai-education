# Review notes

[English list](../README.md) · [中文清单](../README.zh-CN.md) · [How we choose](criteria.md) · [Earlier reviews](#earlier-reviews)

Updated 17 December 2026. These notes collect the sources behind the [project descriptions](../README.md). The comments on ease of use and price for Feixiang Laoshi are the maintainer's own. Each section identifies what we checked.

[Lesson planning](#lesson-planning) | [Self-study and tutoring](#self-study-and-tutoring) | [Assignments, assessment and feedback](#assignments-assessment-and-feedback) | [Licences and releases](#licences-and-releases) | [Classroom studies](#classroom-studies) | [课堂实践与研究](#课堂实践与研究)

## Lesson planning

### Aila

[Oak's sample lesson (PDF)](https://cdn.sanity.io/files/cuvjke51/production/c6c0d622b6dad0bdc413dcab9721b3e41ad62921.pdf) illustrates the planning process. The downloadable materials are listed on the [Aila homepage](https://labs.thenational.academy/).

[Oak National Academy’s walkthrough](https://support.thenational.academy/using-aila) shows where a misconception enters the plan and where the opening and closing quizzes appear. Try checking whether the second quiz tests the same idea in a new context. [Oak’s FAQ](https://support.thenational.academy/aila-faqs) lists sign-in and device requirements. A free Oak account is required to create lessons.

In [NFER’s evaluation for the Education Endowment Foundation (PDF)](https://d2tic4wvo1iusb.cloudfront.net/production/documents/projects/aila-lesson-planning_teacher-choices_evaluation-report.pdf#page=5), 108 English primary schools were randomly assigned to encourage or avoid Aila for ten weeks. Teachers in both groups could use other AI tools. Weekly diaries from 416 teachers put preparation time at about 2.5 hours in the Aila group and 3.3 in the comparison group. The researchers estimated a difference of 48.6 minutes per week. The trial measured planning time and resource quality, with no test of pupil learning.

### Feixiang Laoshi

[飞象老师](https://www.feixianglaoshi.com/) lists teaching games, animations and interactive lessons. Its resource gallery was open without an account on 17 December 2026. The maintainer could not determine how token usage converts to credits.

[Duozhi’s demonstration recap](https://www.bianews.com/news/details?id=238672) describes a cylinder that can be cut into pieces and rearranged. Before changing the dimensions, ask for two predictions. Doubling the height doubles the volume. Doubling the radius at fixed height quadruples it because the base area scales with the square of the radius.

[阿槑 in Duojing](https://eu.36kr.com/zh/p/4065251980432517) covered editable activities in the 12 November 2026 edition on 36Kr. The [teacher workshop](https://www.feixianglaoshi.com/AIworkshop/2026-fall-opening-class/) is hosted by the vendor. Neither account measures how well pupils can explain the formula.

### AhaDuck

[懂了鸭](https://dongleya.qq.com/) | [赛车过弯 by 北京烤鸭](https://dongleya.qq.com/community/items/plaza_mxrcxudq_yhwh)

Which rear wheel needs to turn faster? Pick `看原理`, then `比胎迹` to straighten the two tracks. Pause before `开差速` and ask for a prediction. In this left turn the right wheel travels farther. It turns three times while the left wheel turns twice. With equal tyres and no slipping, the longer path takes more revolutions. Ask pupils to sketch a right turn. Would the same wheel travel farther? For a fixed wheel spacing, the ratio of the two distances gets closer to 1 on a wider bend.

[思珞 wrote about AI lesson creation for Duojing](https://www.36kr.com/p/4038398963733378). The article appeared on 36Kr on 23 October 2026. We tried this particular community simulation on 17 December 2026 without signing in. The site labels it AI-generated. We did not create a new card or observe a class.

### MagicSchool

The [product page](https://www.magicschool.ai/) describes the teaching tools. [Plan details](https://www.magicschool.ai/pricing) list the free tier for teachers.

Read the passage about patterns in motion in [Dojo’s audit](https://ourdojo.org/publications/magicschool-evaluation). Where would a reader need to stop and unpack a sentence? The [data](https://github.com/jaysyzz/magicschool-eval/blob/main/magicschool_data_3rd_grade_results.csv) include the prompts, generated texts and reasons for each judgement. An automated evaluator rated the passages. The researchers did not test third graders’ comprehension.

### ClassMate AI

[ClassMate AI](https://classmateai.net/) lists the lesson kit, individual tools and a seven-day trial. Students do not need accounts.

[Vendor’s editing notes](https://classmateai.net/blog/adapt-reading-level-grade-6-to-grade-3) · [Reading pack (PDF)](https://classmateai.net/resources/ClassMate_AI_Reading_Sample.pdf) · [Founder submission](https://github.com/KaynXu/awesome-ai-education/issues/11)

Cover page 4 and try question 2 on page 1. Can a pupil name both things clouds can hold using just this passage? The editors say the initial AI rewrite omitted ice crystals even though an answer still mentioned them. The published pack includes the correction. The grade labels describe the intended readers, with no independent measure of reading difficulty.

<a name="tutoring"></a>

## Self-study and tutoring

[Comparing tutors with the same percentage problem](tutor-check.md) | [用一道百分数错题比较 AI 家教](tutor-check.md#中文版)

### DeepTutor

[Apache 2.0 · code and setup](https://github.com/HKUDS/DeepTutor) · [Reading for class](https://deeptutor.info/manual/university/course-reading/) · [v1.7.7](https://github.com/HKUDS/DeepTutor/releases/tag/v1.7.7)

DeepTutor can search a collection of course materials and show the cited PDF page beside the chat. The [resources guide](https://deeptutor.info/docs/learning-workspace/resources/) describes how to bring an earlier conversation into a new one. The [memory panel](https://deeptutor.info/docs/learning-workspace/memory/) shows which chats, notes and quizzes informed its summaries. Self-hosting requires a configured model provider.

- [OSCHINA](https://www.oschina.net/news/393206) covered the launch on 30 December 2025. [Vin in unwire.hk](https://unwire.hk/2026/04/10/deeptutor-hku-open-source-ai-tutor/software/) described PDF tutoring and practice questions on 10 April 2026.
- The [PDF preview contributed by lipeh1](https://github.com/HKUDS/DeepTutor/pull/3405) lets readers open a citation beside the chat in v1.7.7. The repository had 68,024 stars and 8,224 forks.

### OpenMAIC

[MIT · code](https://github.com/THU-MAIC/OpenMAIC) · [Getting started](https://github.com/THU-MAIC/OpenMAIC/blob/main/packages/docs/content/docs/getting-started.mdx) · [Classroom](https://open.maic.chat/) · [v1.6.1](https://github.com/THU-MAIC/OpenMAIC/releases/tag/v1.6.1)

In Tsinghua University’s simulated classroom, try turning a technical report into a beginner lesson. Check if a quiz question depends on a formula you removed from the outline. The teacher and classmates are agents. Their answers cannot tell us what real students understood. Self-hosting requires PostgreSQL and a local or hosted model.

- [范俏佳 and 周欣怡 in Caixin Weekly](https://weekly.caixin.com/2026-04-11/102432854.html) introduced the classroom on 11 April 2026 (partial paywall). [文婷’s QbitAI walkthrough](https://finance.sina.com.cn/wm/2026-09-07/doc-iniqyzxw5453966.shtml), republished by Sina on 7 September 2026, shows how to revise the outline before generating the class.
- After the 4 December release, a [15 December fix on `main`](https://github.com/THU-MAIC/OpenMAIC/pull/2568) stopped the whiteboard from inventing a point. Given `x = [1, 2, 3]` and `y = [4, 5]`, it used to plot `(3, 3)`. It now rejects the mismatched lists. The repository had 47,730 stars and 7,323 forks.
- A [17 December change to the Native teacher prompt](https://github.com/THU-MAIC/OpenMAIC/pull/2573) tells it to honour the last explicit language choice. Try requesting explanations in Spanish, then asking a follow-up in Chinese. Does the reply stay in Spanish?

### Open Notebook

[MIT · code](https://github.com/lfnovo/open-notebook) · [Docker setup](https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md) · [Built-in prompts](https://github.com/lfnovo/open-notebook/blob/main/docs/3-USER-GUIDE/transformations.md#built-in-transformations) · [v1.16.0](https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0)

Run **Reflection Questions** on one textbook chapter. Ask a classmate to mark a passage that answers each question. Which questions require another source? The prompt runs on one source at a time and needs a local or hosted model.

- [Andrew Grush at Android Authority](https://www.androidauthority.com/notebooklm-alternative-open-notebook-hands-on-3677932/) tested setup and audio summaries on 20 June 2026. The chapter exercise is our suggestion.
- The 29 November release added the option to save a generated insight as a note. A [12 December fix](https://github.com/lfnovo/open-notebook/pull/1689) restored access to sources on mobile when the same column was collapsed on desktop. The repository had 42,970 stars and 4,949 forks.
- The [right-to-left layout on the main branch](https://github.com/lfnovo/open-notebook/pull/1736) changed on 17 December. When a source column is collapsed, its label and tooltip now follow the reading direction.

### Khanmigo

[Khan Academy's FAQ](https://khanmigo.ai/) distinguishes free tools for teachers from [individual tutoring subscriptions](https://www.khanmigo.ai/learners) in the US. Schools and districts can arrange classroom access separately.

In [Khan Academy’s demonstration](https://www.khanacademy.org/college-careers-more/khanmigo-for-students/x5443352261243283%3Aintroducing-khanmigo/x5443352261243283%3Alearning-with-khanmigo/v/khanmigo-for-students-how-to-use-math-or-science-tutoring-on-khanmigo), the tutor can see the exercise the learner has open. Compare a request for help with a specific step against a request to solve the whole problem. The video shows a selected interaction. An [external review](https://journals.library.columbia.edu/index.php/SALT/article/view/12869) looked at language learning, so it cannot establish a maths outcome.

### ChatGPT study mode

In [OpenAI’s game theory transcript](https://openai.com/index/chatgpt-study-mode/), find Parker Jones and stop before the student replies. A die roll introduces chance. Deciding whether to cooperate also requires thinking about another person’s choice. Ask the learner to invent a game with both elements.

[梦晨 at QbitAI](https://finance.sina.com.cn/stock/t/2025-07-30/doc-infifepa8547531.shtml) covered the demonstration on 30 July 2025. It is a selected conversation. OpenAI’s [guide](https://help.openai.com/en/articles/11780217-using-study-mode-in-chatgpt) describes how to try the mode and warns that replies can contain errors.

### Reading Coach

[Microsoft's getting started guide](https://support.microsoft.com/en-us/education/learning-accelerators/getting-started-with-reading-coach) explains account options, creating stories and bringing a passage from school.

[Microsoft’s screenshots](https://support.microsoft.com/en-us/education/learning-accelerators/practice-words-with-reading-coach) show what a reader can do with a flagged word. The reader can listen, split it into syllables and try again. A flag is a place for a teacher to listen back before drawing conclusions about pronunciation.

### Duolingo Video Call

[Duolingo’s engineering team](https://blog.duolingo.com/ai-and-video-call/) describes a call in which a learner announced finishing a Spanish course and the AI character changed the subject. Try writing one reply that invites the learner to describe a memorable lesson. The team says it changed how the system decides who leads the conversation.

[思珞 at Duojing](https://eu.36kr.com/zh/p/3933662059281544) reported on subscription access on 11 August 2026. The [call walkthrough](https://blog.duolingo.com/video-call/) is public. Access to calls depends on the course and plan. Neither account measures speaking gains.

### CS50 Duck

The [course rules](https://cs50.readthedocs.io/cs50.ai/) and [teaching team’s paper](https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf) belong together. The duck can discuss a bug inside the course environment. The instructors also spell out which forms of assistance they permit. Other courses set their own boundaries.

### Tutor CoPilot

In this [randomised maths tutoring trial](https://nssa.stanford.edu/studies/tutor-copilot-human-ai-approach-scaling-real-time-expertise), a human tutor chose how to respond to suggestions. Pupils whose tutors had access were four percentage points more likely to master a topic. The [research team](https://arxiv.org/abs/2410.03017) also reports suggestions pitched at the wrong grade level. This study tested support for a human tutor. The [public repository](https://github.com/rosewang2008/tutor-copilot) contains a tutorial notebook. The full tutoring system is not included.

<a name="assessment-and-feedback"></a>

## Assignments, assessment and feedback

### WeduBoard

The [developer's setup and feature guide](https://github.com/wy51ai/weduboard#readme) separates the offline board and exam editor from the AI features. The latter can use a local model or an API provider.

[WY's release announcement](https://x.com/akokoi1/status/2133574659170062826) | [Whiteboard demo](https://weduboard.com/) | [Source code](https://github.com/wy51ai/weduboard)

The homepage shows how to complete the square for `y = x² - 4x + 3`. Our follow-up keeps the axis of symmetry at `x = 2` and moves the vertex up one unit at a time. The first graph crosses the x-axis at 1 and 3. The second touches it at 2. The third stays above it. Ask students to predict each change before calculating the roots.

For a geometry check, remove the right-angle condition from the [built-in triangle example](https://github.com/wy51ai/weduboard/blob/v0.2.8/web/src/ai/demo.ts#L20-L29). If two sides measure 3 and 4, must the third be 5? The [recognition prompt](https://github.com/wy51ai/weduboard/blob/v0.2.8/server/src/prompts.ts#L20) tells the model to flag an unmarked angle that appears to be 90 degrees. The [teacher decides](https://github.com/wy51ai/weduboard/blob/v0.2.8/web/src/ai/ConfirmStep.tsx#L140-L154) whether to accept it as a given. This is a built-in exercise. We checked the code without running a live model.

[Version 0.2.8](https://github.com/wy51ai/weduboard/releases/tag/v0.2.8), checked 17 December 2026, supports offline whiteboard work and [paper assembly](https://github.com/wy51ai/weduboard/blob/v0.2.8/docs/EXAM-PAPER.md#L32-L48). AI generation needs a local or hosted model. Reading a sketch requires image input. The project offers [AGPL-3.0](https://github.com/wy51ai/weduboard/blob/v0.2.8/LICENSE) and commercial licensing.

### Gradescope

The [instructor guide](https://guides.gradescope.com/hc/en-us/articles/24838908062093-AI-assisted-grading-and-answer-groups) shows how to split a proposed group before applying the rubric. Look for responses that end in the same number but use different reasoning. [Cornell](https://learn.canvas.cornell.edu/getting-started-with-gradescope/) describes assignment types and restrictions. AI grouping needs an institutional licence and supports multiple choice, maths and text blanks on fixed-template assignments.

### Doubao, Qwen and Lingguang

The three entries describe different features of the mobile apps. [Doubao's App Store listing](https://apps.apple.com/cn/app/id6459478672) covers voice and photo input. [Sina Tech](https://finance.sina.com.cn/tech/2026-03-17/doc-inhrhicw9568447.shtml) reported on Qwen's full-page marking and printable practice books on 17 March 2026. [Lingguang's Google Play listing](https://play.google.com/store/apps/details?hl=zh&id=com.antgroup.leopard.android) describes interactive mini-apps. Features can differ on the web.

[豆包 · Doubao](https://www.doubao.com/chat/) · [千问 · Qwen](https://www.qianwen.com/chat/) · [灵光 · Lingguang](https://www.lingguang.com/)

[思珞’s comparison for Duojing](https://www.36kr.com/p/3592489796092160), published on 36Kr on 12 December 2025, took the same fraction error through diagnosis, practice and feedback. The prompt asked the assistants to **assume** the learner had improved. Their encouraging replies therefore tell us nothing about actual progress.

Our [two follow-up questions](fraction-check.md#english) have the same answer. Only one starts with unlike denominators. [中文版](fraction-check.md#中文版).

### QuizQuip

[QuizQuip](https://quizquip.com/) lists the supported syllabuses and free account limits. The links below lead to one Singapore science chapter.

[Chapter 2 AI drills](https://quizquip.com/sg/sec-1/science/chapter-2-exploring-diversity-of-matter-by-physical-properties#ai-practice) · [Public density notes](https://quizquip.com/sg/sec-1/science/chapter-2-exploring-diversity-of-matter-by-physical-properties#density) · [Developer’s example](https://github.com/KaynXu/awesome-ai-education/pull/19#issuecomment-7762659067)

[SudoAI-DEV](https://github.com/KaynXu/awesome-ai-education/pull/19#issuecomment-7720665295) builds and runs QuizQuip and submitted this exercise. The clay has a mass of 45 g and a volume of 15 cm³. If a learner picks 0.33 g/cm³, ask them to carry the units through the division. Dividing 15 cm³ by 45 g gives about 0.33 cm³/g, the reciprocal of density. The feedback checks the correct answer by multiplying 3 g/cm³ by 15 cm³ to recover 45 g. Compare that with the block in the public notes, where 24 g ÷ 8 cm³ also gives 3 g/cm³.

On 16 December 2026 we checked the arithmetic, chapter links and [terms](https://quizquip.com/terms). The developer supplied the transcript. We did not run a signed-in drill. The chapter offers three free five-question drills per week with an account. The separate [test builder](https://quizquip.com/sg/ai-practice) draws from a question bank. One selected example cannot establish how consistently the system handles errors.

### Quill Reading for Evidence

[Quill's four drafts](https://www.quill.org/tools/evidence/) | [Student reading on eligibility for school sports](https://www.quill.org/evidence/#/play?anonymous=true&uid=498)

Open the reading and find the concern about pupils leaving school. In the demonstration, Quill asks the writer for a reason twice before pointing out the grammar error in `their worried`. Would you also change `will` to `could`? The words `they are worried` attribute a prediction to critics. The passage gives no measured increase in dropouts.

The explanation above draft three mentions a statistic, but the displayed sentence contains no number. Ask what the 2.7% in the reading measures. It concerns pupils failing courses. We checked the reading and the published feedback on 17 December 2026 without signing in. We did not submit a new answer.

[Stephen Rockwell, Sarah Kelley and Sarah Di Troia at Project Evident (PDF)](https://projectevident.org/wp-content/uploads/2025/10/FINAL-QUILL.ORG-CASE-STUDY-1.pdf#page=7) describe how Quill developed the feedback system in their September 2025 case study. The study of paragraph revision they cite tested a separate sentence-combining tool.

### FeedbackWriter

We could verify the study and its examples but could not confirm a public app for this research tool.

[Section 6.4](https://arxiv.org/html/2602.16820v2#S6.SS4) documents why teaching assistants accepted, edited or dismissed comments. In the [economics course trial](https://arxiv.org/abs/2602.16820), students revised their essays after a teaching assistant reviewed the feedback. The study did not test sending generated comments straight to students.

### Rate My Essay

The [submission page](https://ratemyessay.org/) offers one free essay per day without an account, with a score and three revision suggestions.

[Scoring method](https://ratemyessay.org/grading-accuracy) · [Scores and CSV](https://ratemyessay.org/grading-accuracy/data) · [Operator submission](https://github.com/KaynXu/awesome-ai-education/issues/30)

Find `7526E274A25D` and `ED969486C983` in the vendor’s 5 December 2026 table. Both essays address summer projects. The grader gave both 70/100, which the vendor converts to 4/6. The human scores were 2/6 and 6/6. What would you want to read before giving either writer feedback?

Recounting the 102 rows gives 55 exact matches and 98 within one point. The vendor set the conversion bands on an earlier run of the same essays. These counts check the published arithmetic. Performance on new prompts and the usefulness of the feedback for revision remain open questions.

### Curipod

In [Curipod’s account of Ysleta Middle School](https://curipod.com/case-studies/curipod-case-study-ysleta-bilingual), look for the screenshot of feedback on student writing. The opportunity to revise before the class ends is the useful detail. The vendor’s account cannot isolate the software’s effect on test scores.

### M-Powering Teachers

The [University of Maryland project page](https://edsi.umd.edu/projects/m-powering-teachers/app) has a public walkthrough and a waiting list. The [app](https://mpoweringteachers.stanford.edu/) requires sign-in. The [method guide](https://edsi.umd.edu/projects/m-powering-teachers/how-it-works) explains how the system checks for words a teacher repeats from a pupil. Try finding an exchange where the teacher repeats a phrase without developing the idea. Would you count it as a follow-up?

[Stanford’s account](https://ed.stanford.edu/news/feedback-ai-driven-tool-improves-teaching-stanford-led-research-finds) includes an example of the feedback shown to instructors. Look at how the instructor’s next turn uses a student’s words. The [trial](https://web.stanford.edu/~cpiech/bio/papers/teacherfeedback.pdf) used transcripts from an online programming course. A noisy classroom with overlapping speech poses a different transcription problem.

<a name="open-source"></a>

## Licences and releases

The `Open source` tag links to the project's code. The licence applies to that code. Hosted services, models and teaching materials can have separate terms.

| Project | Code licence | Setup and maintenance notes |
| --- | --- | --- |
| [Aila](#aila) | [MIT](https://github.com/oaknational/oak-ai-lesson-assistant/blob/main/LICENSE) | [Oak](https://github.com/oaknational/oak-ai-lesson-assistant#readme) wrote the setup instructions for its own team. They may be incomplete for other users. |
| [DeepTutor](#deeptutor) | [Apache 2.0](https://github.com/HKUDS/DeepTutor/blob/main/LICENSE) | [Model setup and downloads](https://deeptutor.info/) |
| [OpenMAIC](#openmaic) | [MIT](https://github.com/THU-MAIC/OpenMAIC/blob/main/LICENSE) | [Getting started](https://github.com/THU-MAIC/OpenMAIC/blob/main/packages/docs/content/docs/getting-started.mdx) |
| [Open Notebook](#open-notebook) | [MIT](https://github.com/lfnovo/open-notebook/blob/main/LICENSE) | [Docker setup](https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md) |
| [WeduBoard](#weduboard) | [AGPL 3.0](https://github.com/wy51ai/weduboard/blob/main/LICENSE) | [Offline features and model setup](https://github.com/wy51ai/weduboard#readme) |

We checked the licences on 17 December 2026. Star and fork counts for DeepTutor, OpenMAIC and Open Notebook are from 17 December 2026. We checked their guides, releases and code changes without deploying the systems or measuring learning outcomes.

## Classroom studies

[English notes](#revising-a-sonnet-in-france) | [中文版](#课堂实践与研究)

### 课堂实践与研究

- [法国中学生改写十四行诗](https://pedagogie.ac-montpellier.fr/faire-ecrire-les-eleves-avec-lia) - 法语老师 Adélaïde Chorin 记录了学生怎样教聊天机器人写诗, 再动手修改它写的诗. [英文摘要](https://github.com/KaynXu/awesome-ai-education/issues/22)
- [历史课上的 AI 肖像](https://openjournals.bsu.edu/teachinghistory/article/view/5546) - Megan VanGorder 用女儿的肖像推想母亲的相貌, 对照[史料](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=4)和[生成的肖像](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=7)说明哪些细节缺乏依据.
- [北京大学的课程助教](https://hdipp.pku.edu.cn/info/1277/2384.htm) - 北大问学以 AI 助教 Brainiac Buddy 为核心, 面向全校师生开放. [课程记录](https://bda.pku.edu.cn/info/1003/2581.htm)
- [秘鲁教师怎样审阅 AI 练习单](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099309210012625906) - 面对一张有错误的小数乘法练习单, 参加培训并获得 AI 账号和后续支持的教师给出好评的比例比对照组低 6.7 个百分点. [表 5 (PDF)](https://documents1.worldbank.org/curated/en/099309210012625906/pdf/IDU-c261aadb-6c32-48af-a07c-9cff5e86c716.pdf#page=20)
- [土耳其高中数学试验](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/) - 使用通用聊天机器人的学生平时练习得分更高, 独立考试时却落后于对照组. 采用教师设计的提示后, 这一差距基本消失.
- [尼日利亚的课后英语课](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099548105192529324) - 埃多州学生参加六周课程后英语成绩提高了. 课程同时增加了练习时间, 教师指导和 AI 辅导, 很难单独看出 AI 的作用.
- [哈佛大学物理课试验](https://www.nature.com/articles/s41598-025-97652-6) - 两节课的课后即时测验中, 使用定制 AI 家教的学生得分更高. 研究没有测试长期记忆.

### Revising a sonnet in France

[Adélaïde Chorin's account](https://pedagogie.ac-montpellier.fr/faire-ecrire-les-eleves-avec-lia) | [English summary by hrmonic](https://github.com/KaynXu/awesome-ai-education/issues/22)

At Collège Jules Ferry in Montagnac, pupils read Louise Labé, gave [Mizou](https://mizou.com/) instructions and revised its imperfect sonnet. The teacher also describes the chatbot's opaque ranking of pupils. She retained responsibility for assessment. The academy published this classroom account on 20 November 2024.

### Imagining the Past

[Megan VanGorder, Teaching History, 16 January 2025](https://openjournals.bsu.edu/teachinghistory/article/view/5546) | [Source B and Figure 1 (PDF)](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=4) | [Figure 5 (PDF)](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=7)

VanGorder reports that no photograph of Marie LeFevre Bailly survives. The written account of Odawa dress mentions silver brooches. The portrait shows her daughter Agatha Biddle wearing a shawl. Ask students to label each detail with its source before revealing the generated portrait of Marie. Would the daughter's shawl be enough evidence to say her mother wore one?

VanGorder combined the portrait of Agatha with an earlier AI image. In Figure 5 the shawl is gone and VanGorder notes the missing brooches. The paper shows the instructor's own example and prompts. Students can compare the figures without an account or image generator. The paper does not measure learning gains.

### Brainiac Buddy at Peking University

[北大问学](https://ask.pku.edu.cn/) is [restricted to Peking University teachers and students](https://hdipp.pku.edu.cn/sjzy/szpt/bdwxpt.htm). The university [built the platform around Brainiac Buddy](https://hdipp.pku.edu.cn/info/1277/2384.htm).

[Peking University’s account](https://bda.pku.edu.cn/info/1003/2581.htm) describes students using the assistant to prepare for a course on mathematical methods in image processing. In [衡宇’s QbitAI interview](https://bda.pku.edu.cn/info/1003/2483.htm), published on 25 October 2023 and republished by the university, Professor Bin Dong describes how he frames a question.

Try rewriting “Explain this slide” to include what you were trying to do, where you got stuck and what you tried. The interview gives the instructor’s advice. The university account documents use in one course without a comparison group.

### Checking an AI worksheet in Peru

[World Bank working paper](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099309210012625906) · [Survey task (PDF)](https://documents1.worldbank.org/curated/en/099309210012625906/pdf/IDU-c261aadb-6c32-48af-a07c-9cff5e86c716.pdf#page=12) · [Table 5 (PDF)](https://documents1.worldbank.org/curated/en/099309210012625906/pdf/IDU-c261aadb-6c32-48af-a07c-9cff5e86c716.pdf#page=20) · [Reproducibility package](https://reproducibility.worldbank.org/catalog/608)

Would you use an AI-generated worksheet on multiplying decimals as submitted, change the content or fix the formatting? Carla Z. Glave and colleagues asked sixth-grade teachers in Lima to make that decision. Schools were randomly assigned to a programme offering training, an AI licence and follow-up, or to a comparison group.

In the comparison group, 13.6% rated the flawed worksheet as good. For teachers in the programme, the estimated share was 6.7 percentage points lower (Table 5, column 3, 560 responses). [Table 3](https://documents1.worldbank.org/curated/en/099309210012625906/pdf/IDU-c261aadb-6c32-48af-a07c-9cff5e86c716.pdf#page=19) shows no clear time savings on the tasks surveyed. This exercise measured teachers’ judgement. It cannot show whether their pupils got better at multiplying decimals.

### Maths without the tutor in Türkiye

[Field experiment](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/) · [Author copy (PDF)](https://hamsabastani.github.io/education_llm.pdf)

Compare the practice results with the unaided exam. Students using the general chat interface did worse on the exam than the comparison group. With teacher-designed hints that loss largely disappeared. The study did not show a clear exam advantage for the hint-based tutor over the comparison group.

### After-school English in Nigeria

[World Bank working paper](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099548105192529324) · [Full text (PDF)](https://documents1.worldbank.org/curated/en/099548105192529324/pdf/IDU-c09f40d8-9ff8-42dc-b315-591157499be7.pdf) · [World Bank account of the Edo State trial](https://blogs.worldbank.org/en/developmenttalk/addressing-the-learning-crisis-with-generative-ai--lessons-from-)

Students attended two sessions a week for six weeks. Teachers introduced a curriculum topic, guided the conversation and helped pupils spot errors. The programme improved assessed performance, but the design cannot separate the contribution of the chatbot from the extra time, peer interaction and teaching.

### Physics at Harvard

[Instructor interview](https://www.harvard.edu/ai/2024/02/04/introducing-concepts-at-students-pace/) · [Randomised crossover study](https://www.nature.com/articles/s41598-025-97652-6)

The two topics were surface tension and fluid flow. Students tried different teaching conditions across the two lessons. The researchers tested students immediately after a tailored physics tutorial or an active class. A general chat window or a test months later would be a different experiment.

## Earlier reviews

The [previous evidence ledger](https://github.com/KaynXu/awesome-ai-education/blob/3044598b0f0356473350f57d08155bba82535bfe/docs/evidence.md) preserves the original sources, dates and disclosures. The list used to publish a watchlist. New proposals now stay in [Issues](https://github.com/KaynXu/awesome-ai-education/issues) until the public material justifies a recommendation.

On 15 December 2026 we moved five projects here after [reviewing their coverage, community interest and maintenance](criteria.md#open-source-projects). Their examples and contributor credits remain available below.

### OATutor

[MIT · code](https://github.com/CAHLR/OATutor) · [Study materials](https://github.com/CAHLR/OATutor-GPT-Study) · [Published experiment](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0304013)

The base system estimates mastery from a learner’s answers. The experiment compared different sources of hints. The authors report that many generated hints initially failed their quality checks. Check the authors’ method of sampling several responses to detect errors.

[UC Berkeley](https://ai.berkeley.edu/tools-training/ai-use-case-library/adaptive-tutoring-chemistry-education) documents a chemistry use case. The maths experiment recruited adults on Mechanical Turk. [Brooke Schultz in Education Week](https://www.edweek.org/technology/the-new-teachers-aides-ai-tutors/2025/02) mentions OATutor briefly in a wider story on AI tutors. The [November change to mastery scoring](https://github.com/CAHLR/OATutor/commit/376c67560c6f965d6be15a39f57de12a7ea35e89) shows continued work. We kept the research here because the article gives little detail on the project itself.

### AI University

[MIT · code](https://github.com/b1n9ui/ai-university) · [Interactive diagram](https://b1n9ui.github.io/ai-university/en/#/lesson/limit-intuition?view=visual) · [English text](https://b1n9ui.github.io/ai-university/en/books/calculus-1/limit-intuition/) · [中文课文](https://b1n9ui.github.io/ai-university/books/calculus-1/limit-intuition/) · [Owner submission](https://github.com/KaynXu/awesome-ai-education/issues/17)

In Calculus I, §2.1, set the distance from 1 to 0.01. The two readings are 1.99 and 2.01. Switch to the jump and set the distance again. The readings stay at 1 and 3. Ask why the readings approach the same number in only one graph, then check the algebra.

AI generated the text before publication. The diagrams calculate locally without a model or sign-in. The project separates the MIT site code from the CC0 original text and says the lessons have not had individual human review. We checked this example only.

The [27 October calculus update](https://github.com/b1n9ui/ai-university/commit/6777837dbd46ac8ee6476ea77ea6385dbc8d59f6) improved the lessons. We found little evidence of use beyond the project and no independent reporting on the lessons.

### Whiteboard AI Tutor

[MIT · code](https://github.com/molly554/whiteboard-ai-tutor) · [Side-by-side player](https://molly554.github.io/whiteboard-ai-tutor/compare.html) · [Community submission](https://github.com/KaynXu/awesome-ai-education/issues/25)

Replay the same question twice and pause where a model changes the drawing. The player uses recorded lessons. Generating new ones requires a model API key. The maintainers judged the boards, without measuring student learning.

The [14 December gallery fix](https://github.com/molly554/whiteboard-ai-tutor/commit/485b35f024f59acfc864dae867b792b946861e95) and 619 stars show maintenance and community interest. We found the team’s own comparisons and directory listings, but no independent report on the project.

### LearnNote

[Apache 2.0 · code](https://github.com/hurry060215-tech/learnnote-assistant) · [Sample lesson in Chinese](https://hurry060215-tech.github.io/learnnote-assistant/#cue-air) · [Developer submission](https://github.com/KaynXu/awesome-ai-education/issues/16)

The pavement temperatures differ by 8°C across two locations. The air temperatures differ by only 1°C. At 01:05 the speaker changes what is being measured. The fixed example illustrates how to check a summary against its source. Remote model use can send lesson content off the device.

[Version 0.2.24](https://github.com/hurry060215-tech/learnnote-assistant/commit/4b03b45c816d1b4b5ba27cb22ca8f1e49cf3a4e2) added practice linked to source material on 14 December. We could verify active development, but found little evidence of wider use or independent coverage.

### Shiori

[MIT · code](https://github.com/kaorii-ako/Shiori-v1) · [Demo](https://shiori-v1.vercel.app/demo) · [Original contribution](https://github.com/KaynXu/awesome-ai-education/pull/3)

The demo lets readers inspect the study planner without providing a key. For a self-hosted setup, the project documents Supabase and a model key for AI features. Review a generated flashcard against the source note before scheduling it for repetition.

The [last change on the default branch](https://github.com/kaorii-ako/Shiori-v1/commit/ccf7f3b7a1bfaec1c0102d24ac7174c762224283) was a due-date fix on 25 July. We could not verify more recent maintenance or independent coverage.

<details>
<summary>Other earlier reviews</summary>

We retired the ChatGPT planning guide and the Metaso slide walkthrough on 17 December 2026. The original sources remain here for reference.

### Teaching with ChatGPT

The [teachers’ guide](https://teachingwithchatgpt.org.uk/explore) includes a Year 8 photosynthesis example. In the [EEF trial](https://educationendowmentfoundation.org.uk/projects-and-evaluation/projects/choices-in-edtech-using-generative-ai-chatgpt-for-ks3-science-lesson-preparation-2024-teacher-choices-trial), teachers in England spent about 25 fewer minutes per week preparing the science lessons under study. Teachers had five weeks to practise with the guide first. The result concerns planning time. It tells us little about pupil attainment.

### Metaso

[克雷西 at QbitAI](https://www.woshipm.com/share/6304992.html) used Metaso to turn the EyeReal paper into narrated slides. The walkthrough was republished on 10 December 2025. The dinosaur on the cover suggests depth. In [Figure 3a of the paper](https://www.nature.com/articles/s41586-025-09752-y#Fig3), the enlarged city details labelled L and R show what changes between the two views. Ask students to point to a difference before explaining it.

The illustrated article is public. Generating new slides in [Metaso](https://metaso.cn/) uses [credits](https://metaso.cn/meta-user-policy). The paper evaluates a display, so it gives no evidence about teaching with the slides.

### Eduaide

The teacher story describes planning. A finished lesson with the teacher’s edits would let readers judge what changed.

### Teachmate

The school stories focus on workload. The [ChatGPT trial](#teaching-with-chatgpt) used a comparison group and a reusable guide to study planning time.

### Brisk Teaching

The district stories document rollout. The current feedback section prioritises examples of the comments that reached students and what they revised.

### Writable

The research summaries cover writing pedagogy more broadly than the current AI features.

### CENTURY Tech

The study is useful for a specific adoption question. [OATutor](#oatutor) gives readers a closer look at the adaptive model and the hint materials.

### Flint

A product overview and a review listing left too little of a complete exchange between a pupil and a teacher to inspect.

### Diffit

We could not reliably reopen the classroom study at the recorded address. A stable source paired with an original and adapted text would help.

### SchoolAI

The vendor’s study discusses student thinking. A sequence of student responses and teacher interventions would make that claim easier to examine.

### Merlyn

Voice control for classroom equipment is a different task from working on a learner’s understanding.

### Edthena AI Coach

The research index covers several coaching products. The transcript example in M-Powering Teachers connects a specific intervention to a study.

### Chalkie

A generated worksheet alongside a teacher’s corrected copy would add something distinct to the planning section.

### QuizVerse

The recorded URL now displays Curio branding. We could not verify the old entry against the same product.

### Kira Learning

The primary site did not respond reliably during this review.

### Cognii

The grant record documents development. It leaves the current learner experience unclear.

### Nolej

The old link redirected. A stable lesson with the original material and a finished activity would be more useful.

### Mindsmith

The product tour shows course authoring. An example of how learners respond to an activity would add a different perspective.

### Google Learn About

The recorded link led to a signup page. We could not inspect a public learning session there.

### StudyArena

Blind voting elicits preferences. We would also want a worked example of how learners check a preferred answer for correctness.

### Corrigi

The guide describes printing and scanning. An example of a teacher resolving an ambiguous mark would make the grading process easier to evaluate.

### soclever

The course preview shows several ways to present a topic. A complete practice exchange with a wrong answer and a retry would show how the tutor responds.

### AI Code Detector

The maker’s synthetic sample illustrates the report format. The vendor also documents false positives. We do not recommend inferring authorship or misconduct from detection scores.

</details>
