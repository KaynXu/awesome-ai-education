<h1 align="center">
  <a href="#contents"><img src="media/awesome-ai-education.svg" width="100%" alt="Awesome AI for Education"></a>
</h1>

<p align="center">
  <strong>AI in education, from planning a lesson to checking what students can do on their own.</strong>
</p>
<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  &nbsp; <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="docs/evidence.md">Review notes</a>
</p>

> **Up 25%, then down 25%.** Back to the original price? [Try this mistake with an AI tutor.](docs/tutor-check.md)

## Contents

<a href="docs/tutor-check.md"><img align="right" width="30%" src="media/tutor-check.svg" alt="Start at 80, add 25%, then take off 25%. What is the final price?"></a>

- [**Lesson Planning**](#lesson-planning)
- [**Tutoring**](#tutoring)
- [**Assessment and Feedback**](#assessment-and-feedback)
- [**Open Source**](#open-source)
- [**Classroom Studies**](#classroom-studies)

<a name="teaching-and-lesson-design"></a><a name="content-and-curriculum"></a>

## Lesson Planning

- [**Aila**](https://labs.thenational.academy/) - Follow [Oak’s examples (PDF)](https://cdn.sanity.io/files/cuvjke51/production/c6c0d622b6dad0bdc413dcab9721b3e41ad62921.pdf) to turn a misconception into a starter question and an exit quiz. Planning requires a free Oak account. In a [ten-week trial (PDF)](https://d2tic4wvo1iusb.cloudfront.net/production/documents/projects/aila-lesson-planning_teacher-choices_evaluation-report.pdf#page=5), primary teachers in the Aila group logged about 49 minutes less preparation time per week than the comparison group.
- [**Feixiang Laoshi**](https://www.feixianglaoshi.com/) - Create an animation that lets pupils change a cylinder’s radius. Ask them to predict the volume when the radius doubles and the height stays fixed.
- [**WeduBoard**](https://weduboard.com/) - Circle a problem on the whiteboard to draft variations with AI. In the homepage example, change the constant in `y = x² - 4x + 3` to 4, then 5. How many x-intercepts does each graph have? [Source code](https://github.com/wy51ai/weduboard).
- [**AhaDuck**](https://dongleya.qq.com/) - Which rear wheel makes more turns on a bend? Open [赛车过弯](https://dongleya.qq.com/community/items/plaza_mxrcxudq_yhwh) and select `看原理`, then `比胎迹` to compare the tyre tracks. The Chinese simulation needs no login.
- [**Teaching with ChatGPT**](https://teachingwithchatgpt.org.uk/explore) - Draft practice questions with a teacher’s guide. In a [trial in England](https://educationendowmentfoundation.org.uk/projects-and-evaluation/projects/choices-in-edtech-using-generative-ai-chatgpt-for-ks3-science-lesson-preparation-2024-teacher-choices-trial), science teachers saved about 25 minutes of planning a week.
- [**Metaso**](https://metaso.cn/) - Turn a paper into narrated slides. For a lesson on 3D displays, use [Figure 3a in the EyeReal paper](https://www.nature.com/articles/s41586-025-09752-y#Fig3) to compare the left and right views.
- [**MagicSchool**](https://www.magicschool.ai/) - Draft a reading passage, then check the vocabulary against [two passages flagged as too hard for third graders](https://github.com/jaysyzz/magicschool-eval/blob/main/magicschool_data_3rd_grade_results.csv).
- [**ClassMate AI**](https://classmateai.net/) - The vendor’s AI draft dropped ice crystals from a water cycle passage but kept them in the answer key. Check question 2 against the [revised passage and key (PDF)](https://classmateai.net/resources/ClassMate_AI_Reading_Sample.pdf).

<a name="tutoring-and-learner-support"></a>

## Tutoring

- [**Khanmigo**](https://khanmigo.ai/) - Ask for a hint partway through a [percentage problem](https://www.khanacademy.org/college-careers-more/khanmigo-for-students/x5443352261243283%3Aintroducing-khanmigo/x5443352261243283%3Alearning-with-khanmigo/v/khanmigo-for-students-how-to-use-math-or-science-tutoring-on-khanmigo).
- [**ChatGPT study mode**](https://chatgpt.com/?hints=study) - Ask for one question at a time. In a game theory lesson, how does rolling a die differ from choosing whether to cooperate with someone?
- [**Reading Coach**](https://coach.microsoft.com/) - Read a passage aloud, then [practise difficult words](https://support.microsoft.com/en-us/education/learning-accelerators/practice-words-with-reading-coach) one syllable at a time.
- [**Duolingo Video Call**](https://www.duolingo.com/learn) - Practise keeping a conversation going with Lily. Ask her to slow down, then follow up on something she said. Availability varies by course and plan.
- [**CS50 Duck**](https://cs50.ai/) - Debug your code with hints. The [CS50 team (PDF)](https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf) explains the design.
- [**Tutor CoPilot**](https://edunlp.stanford.edu/projects/tutor-copilot) - Offers a human tutor a follow-up question. In a [maths trial](https://nssa.stanford.edu/studies/tutor-copilot-human-ai-approach-scaling-real-time-expertise), topic mastery rose by four percentage points.

<a name="teacher-development-and-coaching"></a>

## Assessment and Feedback

- [**Gradescope**](https://www.gradescope.com/) - Review groups of similar answers before grading them together. [Cornell guide](https://learn.canvas.cornell.edu/getting-started-with-gradescope/).
- [**Doubao**](https://www.doubao.com/chat/), [**Qwen**](https://www.qianwen.com/chat/) and [**Lingguang**](https://www.lingguang.com/) - Give each assistant the same error, `5/6 − 1/4 = 4/10`. Which [follow-up question](docs/fraction-check.md#english) tests whether a learner can find a common denominator?
- [**QuizQuip**](https://quizquip.com/sg/sec-1/science/chapter-2-exploring-diversity-of-matter-by-physical-properties#ai-practice) - Compare the clay in the [developer’s AI drill](https://github.com/KaynXu/awesome-ai-education/pull/19#issuecomment-7762659067) (45 g, 15 cm³) with the block in the [chapter notes](https://quizquip.com/sg/sec-1/science/chapter-2-exploring-diversity-of-matter-by-physical-properties#density) (24 g, 8 cm³). Why do they have the same density? New drills require a free account.
- [**Quill Reading for Evidence**](https://www.quill.org/tools/evidence/) - The [passage](https://www.quill.org/evidence/#/play?anonymous=true&uid=498) says a sports ban `could` raise dropout rates. In Quill's demo, the AI accepts `will`. Does the phrase `they are worried` keep the meaning intact? No login needed.
- [**FeedbackWriter study**](https://arxiv.org/abs/2602.16820) - See which AI comments teaching assistants [kept, edited or rejected](https://arxiv.org/html/2602.16820v2#S6.SS4) on economics essays.
- [**Rate My Essay**](https://ratemyessay.org/) - Two essays on the same prompt both got 70/100 from the AI. Human raters gave one 2/6 and the other 6/6. [Compare the vendor’s scores](https://ratemyessay.org/grading-accuracy/data).
- [**Curipod**](https://curipod.com/) - Bilingual pupils revise a draft before class ends in this [vendor case study from Ysleta](https://curipod.com/case-studies/curipod-case-study-ysleta-bilingual).
- [**M-Powering Teachers**](https://edsi.umd.edu/projects/m-powering-teachers/app) - Watch the public walkthrough, then look for a moment when a teacher builds on a pupil's idea. The app requires sign-in. [Study (PDF)](https://web.stanford.edu/~cpiech/bio/papers/teacherfeedback.pdf).

## Open Source

- [**DeepTutor**](https://github.com/HKUDS/DeepTutor) - Select a line in a proof and ask HKU’s AI tutor which assumption it uses. [Check the cited page](https://deeptutor.info/manual/university/course-reading/), hide the answer and explain the step yourself.
- [**OpenMAIC**](https://github.com/THU-MAIC/OpenMAIC) - Turn a technical report into a beginner lesson in [Tsinghua’s simulated classroom](https://open.maic.chat/). Simplify the outline before generating slides and a quiz.
- [**Open Notebook**](https://github.com/lfnovo/open-notebook) - Generate [reflection questions](https://github.com/lfnovo/open-notebook/blob/main/docs/3-USER-GUIDE/transformations.md#built-in-transformations) from a chapter. Which can you answer from the text alone?

[Release history and review notes](docs/evidence.md#open-source)

<a name="field-evidence"></a>

## Classroom Studies

- [**Revising a sonnet in France**](https://pedagogie.ac-montpellier.fr/faire-ecrire-les-eleves-avec-lia) - Pupils taught [Mizou](https://mizou.com/) how antithesis works, then rewrote its poem. The teacher's account is in French. [English summary](https://github.com/KaynXu/awesome-ai-education/issues/22).
- [**Imagining the Past**](https://openjournals.bsu.edu/teachinghistory/article/view/5546) - In this worked example, a history instructor used a daughter's portrait to depict her mother. Compare the [sources on page 4 (PDF)](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=4) with the [AI portrait in Figure 5](https://openjournals.bsu.edu/teachinghistory/article/download/5546/3188/12989#page=7). What happened to the shawl?
- [**Brainiac Buddy at Peking University**](https://ask.pku.edu.cn/) - Students used this assistant to prepare for an image processing course. It now powers the university’s teaching platform, which requires a campus account.
- [**Checking an AI worksheet in Peru**](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099309210012625906) - In a [survey task (PDF)](https://documents1.worldbank.org/curated/en/099309210012625906/pdf/IDU-c261aadb-6c32-48af-a07c-9cff5e86c716.pdf#page=20), teachers offered training, an AI licence and follow-up support were 6.7 percentage points less likely to rate a flawed decimal multiplication worksheet as good.
- [**Maths without the tutor in Türkiye**](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/) - Students using a general chatbot outscored their peers in practice but fell behind on an unaided test. Teacher-designed hints largely prevented that drop.
- [**After-school English in Nigeria**](https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099548105192529324) - English scores improved in a six-week programme in Edo State. The trial tested teacher guidance and AI practice together.
- [**Physics at Harvard**](https://www.nature.com/articles/s41598-025-97652-6) - In two lessons, students scored higher on immediate tests after guided AI tutoring than after in-class activities. The study did not measure long-term retention.

<a name="how-curation-works"></a><a name="watchlist"></a><a name="school-operations-and-governance"></a>

## Contributing

[Suggest a resource](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-project.yml) or [share a classroom example](https://github.com/KaynXu/awesome-ai-education/issues/new?template=suggest-case-study.yml). Link to the exact exercise, recording, code or study you would show a colleague. [Contribution guide](CONTRIBUTING.md).

[Review a submission](CONTRIBUTING.md#review-a-submission) · [Earlier reviews](docs/evidence.md#earlier-reviews) · [Selection criteria](docs/criteria.md) · [MIT License](LICENSE) · [Back to contents](#contents)
