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

- [**Aila**](https://labs.thenational.academy/) - 参照 [Oak 示例（PDF）](https://cdn.sanity.io/files/cuvjke51/production/c6c0d622b6dad0bdc413dcab9721b3e41ad62921.pdf) 设计一道课前题和一道课后题，考查同一个易错点。创建教案需要免费的 Oak 账户。在[为期十周的试验（PDF）](https://d2tic4wvo1iusb.cloudfront.net/production/documents/projects/aila-lesson-planning_teacher-choices_evaluation-report.pdf#page=5)中，Aila 组小学教师每周记录的备课时间比对照组少约 49 分钟。
- [**飞象老师**](https://www.feixianglaoshi.com/) - 生成一个能调整圆柱半径的互动课件。高度不变，半径变成两倍，体积会变成几倍？先让学生猜，再动手验证。
- [**WeduBoard 出题白板**](https://weduboard.com/) - 圈选板书, 让 AI 出变式题. 把官网例题 `y = x² - 4x + 3` 的常数项改成 4, 再改成 5. 三条抛物线分别和 x 轴有几个交点? [开源代码](https://github.com/wy51ai/weduboard)
- [**懂了鸭**](https://dongleya.qq.com/) - 汽车转弯时, 哪个后轮转的圈数更多? 打开[赛车过弯](https://dongleya.qq.com/community/items/plaza_mxrcxudq_yhwh), 点 `看原理`, 再点 `比胎迹`, 看看哪条路更长. 免登录.
- [**Teaching with ChatGPT**](https://teachingwithchatgpt.org.uk/explore) - 跟着教师指南编写练习题。在[英格兰的一项试验](https://educationendowmentfoundation.org.uk/projects-and-evaluation/projects/choices-in-edtech-using-generative-ai-chatgpt-for-ks3-science-lesson-preparation-2024-teacher-choices-trial)中，科学教师平均每周节省了约 25 分钟的备课时间。
- [**秘塔 AI 搜索**](https://metaso.cn/) - 用“学点啥”把论文做成带讲解的课件。讲裸眼 3D 时，可以对照[论文图 3a](https://www.nature.com/articles/s41586-025-09752-y#Fig3)，找出左右眼看到的画面有哪些不同。
- [**MagicSchool**](https://www.magicschool.ai/) - 生成分级阅读材料，再对照[两篇被评为偏难的三年级课文](https://github.com/jaysyzz/magicschool-eval/blob/main/magicschool_data_3rd_grade_results.csv)，看看哪些词需要先讲清楚。
- [**ClassMate AI**](https://classmateai.net/) - 厂商用 AI 改写水循环课文时，初稿删掉了“冰晶”，答案里却还留着。对照[修订稿和答案（PDF）](https://classmateai.net/resources/ClassMate_AI_Reading_Sample.pdf)，看看现在能否从文中找到第 2 题的答案。

<a name="辅导与学习支持"></a>

## 学习辅导

- [**Khanmigo**](https://khanmigo.ai/) - 做[百分数应用题](https://www.khanacademy.org/college-careers-more/khanmigo-for-students/x5443352261243283%3Aintroducing-khanmigo/x5443352261243283%3Alearning-with-khanmigo/v/khanmigo-for-students-how-to-use-math-or-science-tutoring-on-khanmigo)卡住时，看看怎样就当前这一步向 AI 求助。
- [**ChatGPT 学习模式**](https://chatgpt.com/?hints=study) - 让 AI 每次只问一个问题。比如学博弈论时，掷骰子和决定要不要合作，哪一种情境需要考虑对方会怎么选？
- [**Reading Coach**](https://coach.microsoft.com/) - 朗读一段文章，再把[读得不顺的单词](https://support.microsoft.com/en-us/education/learning-accelerators/practice-words-with-reading-coach)拆成音节，逐个练习。
- [**多邻国视频通话**](https://www.duolingo.com/learn) - 和 AI 陪练 Lily 练口语。没听清时请她说慢一点，再顺着她的话追问一句。能否使用取决于课程和订阅方案。
- [**CS50 Duck**](https://cs50.ai/) - 跟着提示排查自己的程序。[CS50 团队（PDF）](https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf)解释了如何设计这种辅导方式。
- [**Tutor CoPilot**](https://edunlp.stanford.edu/projects/tutor-copilot) - 给辅导老师提供追问建议。在[数学辅导随机试验](https://nssa.stanford.edu/studies/tutor-copilot-human-ai-approach-scaling-real-time-expertise)中，学生的知识点掌握率提高了 4 个百分点。

<a name="教师发展与教练"></a>

## 评价与反馈

- [**Gradescope**](https://www.gradescope.com/) - 先核对系统归到一组的答案是否真的相似，再按同一标准评分。[康奈尔大学指南](https://learn.canvas.cornell.edu/getting-started-with-gradescope/)
- [**豆包**](https://www.doubao.com/chat/)、[**千问**](https://www.qianwen.com/chat/)、[**灵光**](https://www.lingguang.com/) - 把同一道错题 `5/6 − 1/4 = 4/10` 分别交给三个助手。[这两道练习](docs/fraction-check.md#中文版)中，哪一道能看出学生会不会自己通分？
- [**QuizQuip**](https://quizquip.com/sg/sec-1/science/chapter-2-exploring-diversity-of-matter-by-physical-properties#ai-practice) - [开发者提供的 AI 练习](https://github.com/KaynXu/awesome-ai-education/pull/19#issuecomment-7762659067)里有一块黏土（45 克，15 立方厘米），[章节讲义](https://quizquip.com/sg/sec-1/science/chapter-2-exploring-diversity-of-matter-by-physical-properties#density)里有一个方块（24 克，8 立方厘米）。为什么两者密度相同？生成新题需要免费账户。
- [**Quill Reading for Evidence**](https://www.quill.org/tools/evidence/) - [原文](https://www.quill.org/evidence/#/play?anonymous=true&uid=498)说禁赛可能让更多学生辍学. Quill 认可的示范答案把 `could` 换成了 `will`. 读到前面的 `they are worried`, 你觉得原意变了吗? 两页均可免登录查看.
- [**FeedbackWriter 研究**](https://arxiv.org/abs/2602.16820) - 批改经济学论文时，助教如何决定哪些 AI 评语该[保留、修改或舍弃](https://arxiv.org/html/2602.16820v2#S6.SS4)？
- [**Rate My Essay**](https://ratemyessay.org/) - 同题的两篇作文，AI 都打了 70/100，人工评分却分别是 2/6 和 6/6。[对照厂商公布的逐篇评分](https://ratemyessay.org/grading-accuracy/data)。
- [**Curipod**](https://curipod.com/) - 在[厂商记录的 Ysleta 中学案例](https://curipod.com/case-studies/curipod-case-study-ysleta-bilingual)中，双语学习者收到反馈后，当堂修改了初稿。
- [**M-Powering Teachers**](https://edsi.umd.edu/projects/m-powering-teachers/app) - 看公开演示, 找出老师顺着学生的思路追问的那句话. 使用工具需要登录. [研究全文 (PDF)](https://web.stanford.edu/~cpiech/bio/papers/teacherfeedback.pdf)

## 开源项目

- [**DeepTutor**](https://github.com/HKUDS/DeepTutor) - 在香港大学 HKUDS 的 AI 家教里选中一行推导，问它用到了哪个假设。[翻到它引用的那一页](https://deeptutor.info/manual/university/course-reading/)，遮住回答，自己推一遍。
- [**OpenMAIC**](https://github.com/THU-MAIC/OpenMAIC) - 用清华大学的[模拟课堂](https://open.maic.chat/)把技术报告讲给初学者听。先精简大纲，再生成课件和测验。
- [**Open Notebook**](https://github.com/lfnovo/open-notebook) - 选一章教材，生成一组[思考题](https://github.com/lfnovo/open-notebook/blob/main/docs/3-USER-GUIDE/transformations.md#built-in-transformations)。哪些只读这一章就能回答？

[查看版本和评审记录](docs/evidence.md#open-source)

<a name="实践证据"></a>

## 课堂实践与研究

- [**法国学生改写十四行诗**](https://pedagogie.ac-montpellier.fr/faire-ecrire-les-eleves-avec-lia) - 学生先给聊天机器人 [Mizou](https://mizou.com/) 讲清楚什么是对照手法, 再动笔改写它生成的诗. 教师用法语记录了这堂课, 另有[英文摘要](https://github.com/KaynXu/awesome-ai-education/issues/22).
- [**从史料到 AI 肖像**](https://openjournals.bsu.edu/teachinghistory/article/view/5546) - 历史课示范中, 教师用女儿的肖像作参考, 让 AI 画出母亲的样子. 对照[第 4 页的史料 (PDF)](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=4)和[图 5 的生成结果](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=7), 原画里的披肩去哪了?
- [**北大问学（Brainiac Buddy）**](https://ask.pku.edu.cn/) - 学生用 Brainiac Buddy 预习《图像处理中的数学方法》。这款助教后来成为北大问学的核心，平台限北京大学师生使用。
- [**秘鲁教师审阅 AI 练习单**](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099309210012625906) - 一份小数乘法练习单有错，教师能看出来吗？在[问卷任务（PDF）](https://documents1.worldbank.org/curated/en/099309210012625906/pdf/IDU-c261aadb-6c32-48af-a07c-9cff5e86c716.pdf#page=20)中，获得培训、AI 工具和后续支持的教师把练习单评为“好”的比例比对照组低 6.7 个百分点。
- [**土耳其高中的数学试验**](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/) - 使用通用聊天机器人的学生在练习时领先对照组，独立考试时却落后了。改用教师设计的提示后，这一下降基本消失。
- [**尼日利亚的课后英语课**](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099548105192529324) - 埃多州学生参加六周课程后，英语成绩有所提高。试验同时包含教师指导和 AI 练习，无法单独判断 AI 的作用。
- [**哈佛大学的物理课**](https://www.nature.com/articles/s41598-025-97652-6) - 在两次课的即时测验中，使用定制 AI 家教的学生比参加课堂活动的学生得分更高。研究没有测量长期记忆。

<a name="策展方式"></a><a name="观察名单"></a><a name="学校运营与治理"></a>

## 参与共建

欢迎[推荐资源](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-project.yml)或[分享课堂案例](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-case-study.yml)。请附上你愿意拿给同事看的那道题、那段录像、那份代码或那项研究。[查看投稿指南](CONTRIBUTING.md)。

[参与评审](CONTRIBUTING.md#review-a-submission) · [往期评审](docs/evidence.md#earlier-reviews) · [收录标准](docs/criteria.md) · [MIT 许可](LICENSE) · [返回目录](#目录)
