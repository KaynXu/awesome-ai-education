# Review notes

[English list](../README.md) · [中文清单](../README.zh-CN.md) · [How we choose](criteria.md)

Updated 24 December 2026. These notes collect the sources behind the [project descriptions](../README.md). The comments on Feixiang Laoshi's ease of use and cost are the maintainer's own. We check [recent changes](criteria.md#recent-updates) for open-source projects.

[Lesson planning](#lesson-planning) | [Self-study and tutoring](#self-study-and-tutoring) | [Assignments and assessment](#assignments-and-assessment) | [Licences and releases](#licences-and-releases) | [Classroom studies](#classroom-studies) | [课堂实践与研究](#课堂实践与研究)

## Lesson planning

### Aila

Oak [fixed a bug on 5 November 2026](https://github.com/oaknational/oak-ai-lesson-assistant/pull/1192) that could stop Aila from generating a glossary or a quiz when the lesson plan used the wrong format.

[Oak's sample lesson (PDF)](https://cdn.sanity.io/files/cuvjke51/production/c6c0d622b6dad0bdc413dcab9721b3e41ad62921.pdf) illustrates the planning process. The downloadable materials are listed on the [Aila homepage](https://labs.thenational.academy/).

[Oak National Academy’s walkthrough](https://support.thenational.academy/using-aila) shows where a misconception enters the plan and where the opening and closing quizzes appear. Try checking whether the second quiz tests the same idea in a new context. [Oak’s FAQ](https://support.thenational.academy/aila-faqs) lists sign-in and device requirements. A free Oak account is required to create lessons.

In [NFER’s evaluation for the Education Endowment Foundation (PDF)](https://d2tic4wvo1iusb.cloudfront.net/production/documents/projects/aila-lesson-planning_teacher-choices_evaluation-report.pdf#page=5), 108 English primary schools were randomly assigned to encourage or avoid Aila for ten weeks. Teachers in both groups could use other AI tools. Weekly diaries from 416 teachers put preparation time at about 2.5 hours in the Aila group and 3.3 in the comparison group. The researchers estimated a difference of 48.6 minutes per week. The trial measured planning time and resource quality, with no test of pupil learning.

### Feixiang Laoshi

[飞象老师](https://www.feixianglaoshi.com/) lists teaching games, animations and interactive lessons. Its resource gallery was open without an account on 17 December 2026. The maintainer could not determine how token usage converts to credits.

[Duozhi](https://www.bianews.com/news/details?id=238672) described how teachers can turn a lesson plan into an interactive presentation. [阿槑 at Duojing](https://eu.36kr.com/zh/p/4065251980432517) covered editable classroom activities on 12 November 2026. Feixiang Laoshi also hosts a [workshop for teachers](https://www.feixianglaoshi.com/AIworkshop/2026-fall-opening-class/).

### AhaDuck

[IT Home](https://m.ithome.com/html/1016145.htm) reported the launch of Tencent's interactive lesson beta on 21 October 2026.

[懂了鸭](https://dongleya.qq.com/) | [赛车过弯 by 北京烤鸭](https://dongleya.qq.com/community/items/plaza_mxrcxudq_yhwh)

Which rear wheel needs to turn faster? Pick `看原理`, then `比胎迹` to straighten the two tracks. Pause before `开差速` and ask for a prediction. In this left turn the right wheel travels farther. It turns three times while the left wheel turns twice. With equal tyres and no slipping, the longer path takes more revolutions. Ask pupils to sketch a right turn. Would the same wheel travel farther? For a fixed wheel spacing, the ratio of the two distances gets closer to 1 on a wider bend.

[思珞 wrote about AI lesson creation for Duojing](https://www.36kr.com/p/4038398963733378). The article appeared on 36Kr on 23 October 2026. We tried this particular community simulation on 17 December 2026 without signing in. The site labels it AI-generated. We did not create a new card or observe a class.

### MagicSchool

[On 8 December 2026](https://www.magicschool.ai/blog-posts/whats-new-december-2026), MagicSchool added Student Profiles. Teachers in participating districts can see a student's quiz results and activity in Student Rooms together.

[MagicSchool](https://www.magicschool.ai/) lets teachers adapt reading material and [configure a chatbot](https://www.magicschool.ai/tools/custom-chatbot) with their own files and instructions. The [pricing table](https://www.magicschool.ai/pricing) lists Student Rooms under Plus and Enterprise. Teachers can use the basic planning tools for free.

[Leigh Paterson at KUNC](https://www.kunc.org/news/2026-05-11/most-colorado-teachers-use-ai-heres-what-that-looks-like-in-class) interviewed Stephen Kelly, a teacher at Broomfield High School in Colorado, on how he set up tutors to ask follow-up questions before giving answers. The report appeared on 11 May 2026. [思珞 at Duojing](https://www.36kr.com/p/3937907925040262) covered the shift from individual teacher accounts to district purchases on 14 August 2026.

[Dojo](https://ourdojo.org/publications/magicschool-evaluation) used an automated evaluator to assess the reading level of new passages from the Informational Texts tool. The [third-grade results](https://github.com/jaysyzz/magicschool-eval/blob/main/magicschool_data_3rd_grade_results.csv) include texts rated too hard for the intended readers. The study did not test the separate tool for adapting an existing text or measure children's comprehension.

<a name="tutoring"></a>

## Self-study and tutoring

[Comparing tutors with the same percentage problem](tutor-check.md) | [用一道百分数错题比较 AI 家教](tutor-check.md#中文版)

### DeepTutor

[Apache 2.0 · code and setup](https://github.com/HKUDS/DeepTutor) · [Reading for class](https://deeptutor.info/manual/university/course-reading/) · [v1.7.7](https://github.com/HKUDS/DeepTutor/releases/tag/v1.7.7)

DeepTutor can search a collection of course materials and show the cited PDF page beside the chat. The [resources guide](https://deeptutor.info/docs/learning-workspace/resources/) describes how to bring an earlier conversation into a new one. The [memory panel](https://deeptutor.info/docs/learning-workspace/memory/) shows which chats, notes and quizzes informed its summaries. Self-hosting requires a configured model provider.

- [OSCHINA](https://www.oschina.net/news/393206) covered the launch on 30 December 2025. [Vin in unwire.hk](https://unwire.hk/2026/04/10/deeptutor-hku-open-source-ai-tutor/software/) described PDF tutoring and practice questions on 10 April 2026.
- The [PDF preview contributed by lipeh1](https://github.com/HKUDS/DeepTutor/pull/3405) lets readers open a citation beside the chat in v1.7.7. The repository had 68,024 stars and 8,224 forks.

### OpenMAIC

[MIT · code](https://github.com/THU-MAIC/OpenMAIC) · [Getting started](https://github.com/THU-MAIC/OpenMAIC/blob/main/packages/docs/content/docs/getting-started.mdx) · [Classroom](https://open.maic.chat/)

In Tsinghua University’s simulated classroom, try turning a technical report into a beginner lesson. Check if a quiz question depends on a formula you removed from the outline. The teacher and classmates are agents. Their answers cannot tell us what real students understood. Self-hosting requires PostgreSQL and a local or hosted model.

- [范俏佳 and 周欣怡 in Caixin Weekly](https://weekly.caixin.com/2026-04-11/102432854.html) introduced the classroom on 11 April 2026 (partial paywall). [文婷’s QbitAI walkthrough](https://finance.sina.com.cn/wm/2026-09-07/doc-iniqyzxw5453966.shtml), republished by Sina on 7 September 2026, shows how to revise the outline before generating the class.
- After the 4 December release, a [15 December fix on `main`](https://github.com/THU-MAIC/OpenMAIC/pull/2568) stopped the whiteboard from inventing a point. Given `x = [1, 2, 3]` and `y = [4, 5]`, it used to plot `(3, 3)`. It now rejects the mismatched lists. The repository had 47,730 stars and 7,323 forks.
- A [17 December change to the Native teacher prompt](https://github.com/THU-MAIC/OpenMAIC/pull/2573) tells it to honour the last explicit language choice. Try requesting explanations in Spanish, then asking a follow-up in Chinese. Does the reply stay in Spanish?
- The [18 December 2026 release](https://github.com/THU-MAIC/OpenMAIC/releases/tag/v1.7.0) lets teachers generate Python or Java projects in Workbench. Before publication, the [project checker](https://github.com/THU-MAIC/OpenMAIC/blob/v1.7.0/lib/server/pbl-v3/generation/verify.ts#L139-L187) runs a reference solution and a deliberately flawed one. The reference must pass every test. The flawed solution must produce a wrong answer on a specific test. A crash blocks publication. Self-hosting this feature requires a [sandbox with a browser](https://github.com/THU-MAIC/OpenMAIC/blob/v1.7.0/lib/server/sandbox/README.md#verifying-generated-coding-projects).
- [Version 1.7.1](https://github.com/THU-MAIC/OpenMAIC/releases/tag/v1.7.1), released on 22 December, caps the size of responses from model and media providers. It keeps the same classroom features as v1.7.0.
- On 23 December, after v1.7.1, OpenMAIC added a [list of course issues](https://github.com/THU-MAIC/OpenMAIC/pull/2415) to the editor on `main`. In the [project's test course](https://github.com/THU-MAIC/OpenMAIC/blob/df947621c8fb958e856aeb0ba8c8088ce7f28ccc/e2e/tests/course-issues-list.spec.ts#L50-L131), a spotlight points to a deleted object and the summary slide has no narration. Teachers can jump to each affected slide. `Fix with AI` opens a draft request in the course chat.

### Open Notebook

[MIT · code](https://github.com/lfnovo/open-notebook) · [Docker setup](https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md) · [Built-in prompts](https://github.com/lfnovo/open-notebook/blob/main/docs/3-USER-GUIDE/transformations.md#built-in-transformations) · [v1.16.0](https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0)

Run **Reflection Questions** on one textbook chapter. Ask a classmate to mark a passage that answers each question. Which questions require another source? The prompt runs on one source at a time and needs a local or hosted model.

- [Andrew Grush at Android Authority](https://www.androidauthority.com/notebooklm-alternative-open-notebook-hands-on-3677932/) tested setup and audio summaries on 20 June 2026. The chapter exercise is our suggestion.
- The 29 November release added the option to save a generated insight as a note. A [12 December fix](https://github.com/lfnovo/open-notebook/pull/1689) restored access to sources on mobile when the same column was collapsed on desktop. The repository had 42,970 stars and 4,949 forks.
- The [right-to-left layout on the main branch](https://github.com/lfnovo/open-notebook/pull/1736) changed on 17 December. When a source column is collapsed, its label and tooltip now follow the reading direction.
- A [22 December fix on `main`](https://github.com/lfnovo/open-notebook/pull/1747) helps keep the connection open while a source chat reply is pending. `Cancel` stops the reply in the browser. The server still finishes and saves it, so the answer can appear when you reopen the conversation.

### Conspecto

In the [distance-time graph puzzle](https://conspecto.org/play/fool.html), two students get 4 m/s. One reads the height of the line and the other finds its slope. We moved the starting position forward by 10 metres. The first answer changed to 14 m/s while the second stayed at 4 m/s. In [the team's recorded example](https://conspecto.org/blog/conspecto-vs-remnote#speed), the first explanation earned 60/100. We could try the graph without signing in, but we did not test how the AI would mark a new answer.

We changed one answer in the [review schedule demo](https://conspecto.org/blog/ai-study-notes-with-fsrs). With one of five skills missed, the student got a separate question on that skill. With two missed, the whole lesson came back. A partly correct first attempt alone does not trigger a separate question.

[Founder Egor Mitin submitted Conspecto](https://github.com/KaynXu/awesome-ai-education/issues/53). On 23 December 2026, the [pricing page](https://conspecto.org/pricing) listed 150 credits for the 14-day trial, then 10 per month on the free plan. A graded question costs one credit.

### Khanmigo

[In October 2026](https://blog.khanacademy.org/five-ways-khan-academy-is-making-student-practice-more-motivating/), Khan Academy described new guided practice missions and rewards students can use to customise Khanmigo. The [16 December help page](https://support.khanacademy.org/hc/en-us/articles/42456050422157-How-can-my-students-customize-Khanmigo) describes the pilot. The diagram tool is a separate feature.

[Khan Academy's FAQ](https://khanmigo.ai/) distinguishes free tools for teachers from [individual tutoring subscriptions](https://www.khanmigo.ai/learners) in the US. The [teacher tools page](https://support.khanacademy.org/hc/en-us/articles/28467553186317-What-locales-are-Khanmigo-s-Free-Teacher-Tools-available-in) lists regional availability. [Schools and districts](https://support.khanacademy.org/hc/en-us/articles/14799155077261-Can-I-give-my-students-access-to-Khanmigo) can arrange classroom access separately.

On 27 August 2026, [Khan Academy](https://blog.khanacademy.org/new-ai-tools-bring-interactive-diagrams-and-targeted-practice-thanks-to-khan-academys-partnership-with-google-org/) described a change to maths and science tutoring. When a student moves a line segment on a graph, Khanmigo can respond to its new position.

In [Khan Academy’s demonstration](https://www.khanacademy.org/college-careers-more/khanmigo-for-students/x5443352261243283%3Aintroducing-khanmigo/x5443352261243283%3Alearning-with-khanmigo/v/khanmigo-for-students-how-to-use-math-or-science-tutoring-on-khanmigo), the tutor can see the exercise the learner has open. Compare a request for help with a specific step against a request to solve the whole problem. The video shows a selected interaction. An [external review](https://journals.library.columbia.edu/index.php/SALT/article/view/12869) looked at language learning, so it cannot establish a maths outcome.

### Adun

In [Adun's test lesson](https://adun.dev/method/#lesson-plan), the first mismatch left the plan unchanged. After the second, the software added a prepared branch. One path asked the learner to compare two groups and another to draw them. Both led back to the original problem. The developer simulated the answers and ran no model. This test shows how the plan can change. It does not measure how often a model chooses a useful branch or whether students learn more.

The [product owner submitted Adun](https://github.com/KaynXu/awesome-ai-education/pull/47) and describes it as [proprietary software](https://adun.dev/about/). On 30 December 2026, the [licence terms](https://adun.dev/terms/) allowed four free browser messages per account across all chats. The [monthly Focus plan](https://adun.dev/pricing/) includes DeepSeek with a weekly usage limit. Other paid plans require a separate AI connection.

### ChatGPT study mode

[OpenAI's study mode guide](https://help.openai.com/en/articles/11780217-using-study-mode-in-chatgpt) covers file uploads, follow-up questions and quizzes. [Interactive maths and science diagrams](https://openai.com/index/new-ways-to-learn-math-and-science-in-chatgpt/) arrived on 10 March 2026. Students can change a variable inside the conversation and see how the graph changes. [Interactive controls](https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt) also appear in ordinary chats. On [7 October 2026](https://openai.com/index/gpt-6-for-everyone/), OpenAI extended interactive replies to all plans. The controls depend on the question and the tools enabled in that chat.

[梦晨 at QbitAI](https://finance.sina.com.cn/stock/t/2025-07-30/doc-infifepa8547531.shtml) covered [OpenAI's study mode demonstration](https://openai.com/index/chatgpt-study-mode/) on 30 July 2025. The transcript predates the interactive diagrams.

<a name="doubao-qwen-and-lingguang"></a>

### Doubao

[Doubao](https://www.doubao.com/chat/) supports photo input and voice conversations in its [mobile app](https://apps.apple.com/cn/app/id6459478672). The version history for 1 December 2026 lists document and office tasks in version 16.0.0. This is an app update, not a measure of tutoring quality.

[思珞's comparison for Duojing](https://www.36kr.com/p/3592489796092160), published on 36Kr on 12 December 2025, took the same fraction error through diagnosis, practice and feedback. The prompt asked the assistants to assume the learner had improved. The replies tell us nothing about actual progress.

Our [two follow-up questions](fraction-check.md#english) have the same answer. Only one starts with unlike denominators. [中文版](fraction-check.md#中文版).

### Reading Coach

[Microsoft's getting started guide](https://support.microsoft.com/en-us/education/learning-accelerators/getting-started-with-reading-coach) explains account options, creating stories and bringing a passage from school.

[Microsoft's screenshots](https://support.microsoft.com/en-us/education/learning-accelerators/practice-words-with-reading-coach) show how to hear a word, split it into syllables and practise it again.

### Duolingo Video Call

[Duolingo reported on 3 November 2026](https://investors.duolingo.com/static-files/237bf3ed-3e73-40ea-a08b-aaea2e291266#page=9) that it was expanding unlimited Video Call access to new Super subscribers. The rollout was still in progress.

[Duolingo’s engineering team](https://blog.duolingo.com/ai-and-video-call/) describes a call in which a learner announced finishing a Spanish course and the AI character changed the subject. Try writing one reply that invites the learner to describe a memorable lesson. The team says it changed how the system decides who leads the conversation.

[思珞 at Duojing](https://eu.36kr.com/zh/p/3933662059281544) reported on subscription access on 11 August 2026. The [call walkthrough](https://blog.duolingo.com/video-call/) is public. Access to calls depends on the course and plan. Neither account measures speaking gains.

### CS50 Duck

[CS50's guide](https://cs50.readthedocs.io/cs50.ai/) explains how the duck uses ChatGPT to give hints in VS Code. [David Malan](https://news.harvard.edu/gazette/story/2026/09/taming-the-duck-for-starters/) described the design and its limits in a Harvard Gazette interview on 25 September 2026. The [teaching team's paper](https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf) covers the implementation. The enrolment figure comes from [edX](https://www.edx.org/learn/computer-science/harvard-university-cs50-s-introduction-to-computer-science) on 17 December 2026. It counts enrolments in the course across years. The number of people who used the duck is unknown.

On 30 September 2026 the course team fixed a delay when students asked the [duck extension](https://github.com/cs50/ddb50.vsix/pull/25) for help in a new workspace. A [companion fix in help50](https://github.com/cs50/help50.vsix/pull/3) stopped a second click from sending the same question twice.

<a name="assessment-and-feedback"></a><a name="assignments-assessment-and-feedback"></a>

## Assignments and assessment

### WeduBoard

Teachers can write on the board, [assemble a paper](https://github.com/wy51ai/weduboard/blob/v0.2.9/docs/EXAM-PAPER.md#L32-L48) and export it offline. [Generating questions](https://github.com/wy51ai/weduboard/blob/v0.2.9/README.md#L80-L86) requires a local or hosted model. Reading a sketch requires image input. The project offers [AGPL-3.0](https://github.com/wy51ai/weduboard/blob/v0.2.9/LICENSE) and commercial licensing.

[WY's release announcement](https://x.com/akokoi1/status/2133574659170062826) | [Whiteboard demo](https://weduboard.com/) | [Source code](https://github.com/wy51ai/weduboard)

The homepage shows how to complete the square for `y = x² - 4x + 3`. Our follow-up keeps the axis of symmetry at `x = 2` and moves the vertex up one unit at a time. The first graph crosses the x-axis at 1 and 3. The second touches it at 2. The third stays above it. Ask students to predict each change before calculating the roots.

For a geometry check, remove the right-angle condition from the [built-in triangle example](https://github.com/wy51ai/weduboard/blob/v0.2.9/web/src/ai/demo.ts#L20-L29). If two sides measure 3 and 4, must the third be 5? The [recognition prompt](https://github.com/wy51ai/weduboard/blob/v0.2.9/server/src/prompts.ts#L20) tells the model to flag an unmarked angle that appears to be 90 degrees. The [teacher decides](https://github.com/wy51ai/weduboard/blob/v0.2.9/web/src/ai/ConfirmStep.tsx#L140-L154) whether to accept it as a given. This is a built-in exercise. We checked the code without running a live model.

[Version 0.2.9](https://github.com/wy51ai/weduboard/releases/tag/v0.2.9), released on 22 December 2026, updated the question editor and the graph plotter.

- When composing a question, the [suggested topics follow the selected grade](https://github.com/wy51ai/weduboard/blob/v0.2.9/scripts/check-ux.mts#L935-L944). The maths list offers the Pythagorean theorem in Grade 8 and leaves it out of Grade 7.
- [HEOJUNFO's fix](https://github.com/wy51ai/weduboard/pull/1) restores the missing left half of the graph of `y = x^(2/3)`. The [regression test](https://github.com/wy51ai/weduboard/blob/v0.2.9/scripts/check-figures.mts#L120-L124) checks that the curve passes through `(-8, 4)`.

### Medly

Medly lists the June 2024 paper 9702/42 alongside its mark scheme in the [Cambridge International A-Level Physics archive](https://www.medlyai.com/uk/past-papers/a-level/cie/physics). Its [tutor guide](https://www.medlyai.com/uk/ai-tutor) describes handwriting, paper uploads and feedback by syllabus topic. On 18 December 2026, the [UK free plan](https://www.medlyai.com/uk/faq) covered one uploaded paper per day.

Medly funded [a four-week randomised trial of GCSE science revision](https://arxiv.org/html/2609.14789v1). Of 929 students who took the initial test, 644 completed the follow-up. The Medly group scored an adjusted 2.56 marks higher out of 35 than students revising on their own. Teachers checked the AI marks and could change them. The study did not measure how accurately Medly marks A-Level papers.

### Gradescope

[Dave Doty at UC Davis](https://wheel.ucdavis.edu/blog/uc-davis-faculty-testimonials-gradescope) describes adjusting a shared rubric with teaching assistants as they mark exams. A [rubric edit](https://guides.gradescope.com/hc/en-us/articles/22237994239885-Managing-Regrade-Requests) changes all submissions graded with that item. The [instructor guide](https://guides.gradescope.com/hc/en-us/articles/24838908062093-AI-assisted-grading-and-answer-groups) shows how to split a group before scoring. [Cornell](https://learn.canvas.cornell.edu/getting-started-with-gradescope/) describes the limits on automatic grouping.

The [28 September 2026 release](https://guides.gradescope.com/hc/en-us/articles/27893715730829-Gradescope-Release-Notes) upgraded the platform to handle peak grading loads. The release notes describe changes to web frameworks and operating systems. They do not mention a change to AI grouping.

### Curipod

On [3 November 2026](https://curipod.com/c/blog-posts/what-is-curipod-premade-curriculum-aligned-writing-practice) Curipod announced ready-made writing practice for grades 3 to 12 using published texts. Students can revise after seeing feedback and discussing selected responses as a class.

[Spanish teacher Maris Hawkins](https://marishawkins.wordpress.com/2023/11/19/dipping-your-toes-in-ai-aka-ai-for-the-busy-teacher-curipod-feedback/) tested how changing the teacher's instructions affected the language and focus of feedback. [Curipod's account of Ysleta Middle School](https://curipod.com/case-studies/curipod-case-study-ysleta-bilingual) includes a screenshot of feedback on student writing. The school account comes from the vendor.

<a name="open-source"></a>

## Licences and releases

The `Open source` tag links to the project's code. The licence applies to that code. Hosted services, models and teaching materials can have separate terms.

| Project | Code licence | Setup and maintenance notes |
| --- | --- | --- |
| [Aila](#aila) | [MIT](https://github.com/oaknational/oak-ai-lesson-assistant/blob/main/LICENSE) | [Oak](https://github.com/oaknational/oak-ai-lesson-assistant#readme) wrote the setup instructions for its own team. They may be incomplete for other users. |
| [DeepTutor](#deeptutor) | [Apache 2.0](https://github.com/HKUDS/DeepTutor/blob/main/LICENSE) | [Model setup and downloads](https://deeptutor.info/) |
| [OpenMAIC](#openmaic) | [MIT](https://github.com/THU-MAIC/OpenMAIC/blob/main/LICENSE) | [Getting started](https://github.com/THU-MAIC/OpenMAIC/blob/main/packages/docs/content/docs/getting-started.mdx) |
| [Open Notebook](#open-notebook) | [MIT](https://github.com/lfnovo/open-notebook/blob/main/LICENSE) | [Docker setup](https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md) |
| [CS50 Duck](#cs50-duck) | [GPL 3.0](https://github.com/cs50/ddb50.vsix/blob/ai-duck/LICENSE) | [VS Code extension](https://github.com/cs50/ddb50.vsix) for [CS50.ai](https://cs50.ai/). The licence covers the extension. |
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

<a name="tutor-copilot"></a><a name="quizquip"></a><a name="quill-reading-for-evidence"></a><a name="feedbackwriter"></a><a name="rate-my-essay"></a><a name="m-powering-teachers"></a>
<a name="earlier-reviews"></a><a name="classmate-ai"></a><a name="teaching-with-chatgpt"></a><a name="metaso"></a><a name="oatutor"></a>
<a name="ai-university"></a><a name="whiteboard-ai-tutor"></a><a name="learnnote"></a><a name="shiori"></a><a name="eduaide"></a>
<a name="teachmate"></a><a name="brisk-teaching"></a><a name="writable"></a><a name="century-tech"></a><a name="flint"></a>
<a name="diffit"></a><a name="schoolai"></a><a name="merlyn"></a><a name="edthena-ai-coach"></a><a name="chalkie"></a>
<a name="quizverse"></a><a name="kira-learning"></a><a name="cognii"></a><a name="nolej"></a><a name="mindsmith"></a>
<a name="google-learn-about"></a><a name="studyarena"></a><a name="corrigi"></a><a name="soclever"></a><a name="ai-code-detector"></a>

[Previous version with original sources and contributor credits](https://github.com/KaynXu/awesome-ai-education/blob/cf441c4f3dcc57916b57bae473d695b647375818/docs/evidence.md)
