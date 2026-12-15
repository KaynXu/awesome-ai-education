<h1 align="center">
  <a href="#目录"><img src="media/awesome-ai-education.svg" width="100%" alt="Awesome AI for Education"></a>
</h1>

<p align="center">
  <strong>从老师备课到学生独立答题，看看 AI 在课堂里能帮上什么忙。</strong>
</p>
<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  &nbsp; <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="docs/evidence.md">评审笔记</a>
</p>

> **先涨价 25%，再降价 25%。** 这就回到原价了吗？[用一道错题试试 AI 家教。](docs/tutor-check.md#中文版)

## 目录

<a href="docs/tutor-check.md#中文版"><img align="right" width="30%" src="media/tutor-check.svg" alt="80 元先涨 25% 再降 25%，最后多少钱？"></a>

- [**备课**](#备课)
- [**学习辅导**](#学习辅导)
- [**评价与反馈**](#评价与反馈)
- [**开源项目**](#开源项目)
- [**课堂实践与研究**](#课堂实践与研究)

<a name="教学与备课"></a><a name="内容与课程"></a>

## 备课

- [**Aila**](https://support.thenational.academy/using-aila) - 围绕同一个易错点，设计一道课前题和一道课后题。[Oak 示例（PDF）](https://cdn.sanity.io/files/cuvjke51/production/c6c0d622b6dad0bdc413dcab9721b3e41ad62921.pdf)
- [**Teaching with ChatGPT**](https://teachingwithchatgpt.org.uk/explore) - 跟着教师指南编写练习题。在[英格兰的一项试验](https://educationendowmentfoundation.org.uk/projects-and-evaluation/projects/choices-in-edtech-using-generative-ai-chatgpt-for-ks3-science-lesson-preparation-2024-teacher-choices-trial)中，科学教师平均每周节省了约 25 分钟的备课时间。
- [**MagicSchool 阅读难度评测**](https://ourdojo.org/publications/magicschool-evaluation) - 对照[原始提示和生成的文章](https://github.com/jaysyzz/magicschool-eval/blob/main/magicschool_data_3rd_grade_results.csv)，看看两篇写给三年级学生的科普短文难在哪里。
- [**ClassMate AI**](https://classmateai.net/blog/adapt-reading-level-grade-6-to-grade-3) - 厂商用 AI 改写水循环课文时，初稿删掉了“冰晶”，答案里却还留着。对照[修订稿和答案（PDF）](https://classmateai.net/resources/ClassMate_AI_Reading_Sample.pdf)，看看现在能否从文中找到第 2 题的答案。

<a name="辅导与学习支持"></a>

## 学习辅导

- [**Khanmigo**](https://khanmigo.ai/) - 做[百分数应用题](https://www.khanacademy.org/college-careers-more/khanmigo-for-students/x5443352261243283%3Aintroducing-khanmigo/x5443352261243283%3Alearning-with-khanmigo/v/khanmigo-for-students-how-to-use-math-or-science-tutoring-on-khanmigo)卡住时，看看怎样就当前这一步向 AI 求助。
- [**Reading Coach**](https://coach.microsoft.com/) - 朗读一段文章，再把[读得不顺的单词](https://support.microsoft.com/en-us/education/learning-accelerators/practice-words-with-reading-coach)拆成音节，逐个练习。
- [**CS50 Duck**](https://cs50.readthedocs.io/cs50.ai/) - 跟着提示排查自己的程序。[CS50 团队（PDF）](https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf)解释了如何设计这种辅导方式。
- [**Tutor CoPilot**](https://edunlp.stanford.edu/projects/tutor-copilot) - 给辅导老师提供追问建议。在[数学辅导随机试验](https://nssa.stanford.edu/studies/tutor-copilot-human-ai-approach-scaling-real-time-expertise)中，学生的知识点掌握率提高了 4 个百分点。

<a name="教师发展与教练"></a>

## 评价与反馈

- [**Gradescope**](https://guides.gradescope.com/hc/en-us/articles/24838908062093-AI-assisted-grading-and-answer-groups) - 先核对系统归到一组的答案是否真的相似，再按同一标准评分。[康奈尔大学指南](https://learn.canvas.cornell.edu/getting-started-with-gradescope/)
- [**FeedbackWriter**](https://arxiv.org/abs/2602.16820) - 批改经济学论文时，助教如何决定哪些 AI 评语该[保留、修改或舍弃](https://arxiv.org/html/2602.16820v2#S6.SS4)？
- [**Rate My Essay**](https://ratemyessay.org/grading-accuracy) - 同题的两篇作文，AI 都打了 70/100，人工评分却分别是 2/6 和 6/6。[对照厂商公布的逐篇评分](https://ratemyessay.org/grading-accuracy/data)。
- [**Curipod**](https://curipod.com/) - 在[厂商记录的 Ysleta 中学案例](https://curipod.com/case-studies/curipod-case-study-ysleta-bilingual)中，双语学习者收到反馈后，当堂修改了初稿。
- [**M-Powering Teachers**](https://ed.stanford.edu/news/feedback-ai-driven-tool-improves-teaching-stanford-led-research-finds) - 回看课堂对话，找出老师如何顺着学生的想法继续追问。[研究全文（PDF）](https://web.stanford.edu/~cpiech/bio/papers/teacherfeedback.pdf)

## 开源项目

- [**OATutor**](https://github.com/CAHLR/OATutor) - 探索自适应数学练习，比较[AI 和真人导师编写的提示](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0304013)。
- [**AI University**](https://github.com/b1n9ui/ai-university) - 函数在某点没有定义，极限还存在吗？在 AI 编写的微积分课里[比较两幅图](https://b1n9ui.github.io/ai-university/en/#/lesson/limit-intuition?view=visual)，看看从两侧靠近时，函数值会不会趋向同一个数。
- [**Whiteboard AI Tutor**](https://github.com/molly554/whiteboard-ai-tutor) - 把同一道题的[两段白板讲解](https://molly554.github.io/whiteboard-ai-tutor/compare.html)并排回放，逐笔比较解题思路。
- [**LearnNote**](https://github.com/hurry060215-tech/learnnote-assistant) - 跳到[中文示例课的 01:05](https://hurry060215-tech.github.io/learnnote-assistant/#cue-air)，核对树荫下低了 8°C 的究竟是路面温度还是气温。
- [**OpenMAIC**](https://github.com/THU-MAIC/OpenMAIC) - 用一份材料生成带有课件和白板的[模拟课堂](https://open.maic.chat/)。
- [**Shiori**](https://github.com/kaorii-ako/Shiori-v1) - 把笔记变成记忆卡片，安排间隔复习。[直接试用演示版](https://shiori-v1.vercel.app/demo)

<a name="实践证据"></a>

## 课堂实践与研究

- [**法国学生改写十四行诗**](https://pedagogie.ac-montpellier.fr/faire-ecrire-les-eleves-avec-lia) - 学生先给聊天机器人讲清楚什么是对照手法，再动笔改写它生成的诗。原文是任课教师用法语写的课堂记录。
- [**土耳其高中的数学试验**](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/) - 使用通用聊天机器人的学生在练习时领先对照组，独立考试时却落后了。改用教师设计的提示后，这一下降基本消失。
- [**尼日利亚的课后英语课**](https://blogs.worldbank.org/en/developmenttalk/addressing-the-learning-crisis-with-generative-ai--lessons-from-) - 埃多州学生参加六周课程后，英语成绩有所提高。试验同时包含教师指导和 AI 练习，无法单独判断 AI 的作用。
- [**哈佛大学的物理课**](https://www.nature.com/articles/s41598-025-97652-6) - 在两次课的即时测验中，使用[定制 AI 家教](https://www.harvard.edu/ai/2024/02/04/introducing-concepts-at-students-pace/)的学生比参加课堂活动的学生得分更高。研究没有测量长期记忆。

<a name="策展方式"></a><a name="观察名单"></a><a name="学校运营与治理"></a>

## 参与共建

欢迎[推荐资源](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-project.yml)或[分享课堂案例](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-case-study.yml)。请附上你愿意拿给同事看的那道题、那段录像、那份代码或那项研究。[查看投稿指南](CONTRIBUTING.md)。

[参与评审](CONTRIBUTING.md#review-a-submission) · [往期评审](docs/evidence.md#earlier-reviews) · [收录标准](docs/criteria.md) · [MIT 许可](LICENSE) · [返回目录](#目录)
