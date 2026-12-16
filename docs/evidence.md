# Review notes

[English list](../README.md) · [中文清单](../README.zh-CN.md) · [How we choose](criteria.md) · [Earlier reviews](#earlier-reviews)

Reviewed 14 December 2026. Updated the open-source selection and added ClassMate AI and Rate My Essay on 15 December 2026. These notes cover public examples, documentation, source code and study reports. Listing a tool does not mean we tested its paid features or audited its handling of student data.

## Lesson planning

### Aila

[Oak National Academy’s walkthrough](https://support.thenational.academy/using-aila) shows where a misconception enters the plan and where the opening and closing quizzes appear. Try checking whether the second quiz tests the same idea in a new context. [Oak’s FAQ](https://support.thenational.academy/aila-faqs) lists sign-in and device requirements. The guide shows how to build a lesson. It does not measure what pupils learn.

### Teaching with ChatGPT

The [teachers’ guide](https://teachingwithchatgpt.org.uk/explore) includes a Year 8 photosynthesis example. In the [EEF trial](https://educationendowmentfoundation.org.uk/projects-and-evaluation/projects/choices-in-edtech-using-generative-ai-chatgpt-for-ks3-science-lesson-preparation-2024-teacher-choices-trial), teachers in England spent about 25 fewer minutes per week preparing the science lessons under study. Teachers had five weeks to practise with the guide first. The result concerns planning time. It tells us little about pupil attainment.

### MagicSchool

Read the passage about patterns in motion in [Dojo’s audit](https://ourdojo.org/publications/magicschool-evaluation). Where would a reader need to stop and unpack a sentence? The [data](https://github.com/jaysyzz/magicschool-eval/blob/main/magicschool_data_3rd_grade_results.csv) include the prompts, generated texts and reasons for each judgement. An automated evaluator rated the passages. The researchers did not test third graders’ comprehension.

### ClassMate AI

[Vendor’s editing notes](https://classmateai.net/blog/adapt-reading-level-grade-6-to-grade-3) · [Reading pack (PDF)](https://classmateai.net/resources/ClassMate_AI_Reading_Sample.pdf) · [Founder submission](https://github.com/KaynXu/awesome-ai-education/issues/11)

Cover page 4 and try question 2 on page 1. Can a pupil name both things clouds can hold using just this passage? The editors say the initial AI rewrite omitted ice crystals even though an answer still mentioned them. The published pack includes the correction. The grade labels describe the intended readers, with no independent measure of reading difficulty.

## Tutoring

### Khanmigo

In [Khan Academy’s demonstration](https://www.khanacademy.org/college-careers-more/khanmigo-for-students/x5443352261243283%3Aintroducing-khanmigo/x5443352261243283%3Alearning-with-khanmigo/v/khanmigo-for-students-how-to-use-math-or-science-tutoring-on-khanmigo), the tutor can see the exercise the learner has open. Compare a request for help with a specific step against a request to solve the whole problem. The video shows a selected interaction. An [external review](https://journals.library.columbia.edu/index.php/SALT/article/view/12869) looked at language learning, so it cannot establish a maths outcome.

### Reading Coach

[Microsoft’s screenshots](https://support.microsoft.com/en-us/education/learning-accelerators/practice-words-with-reading-coach) show what a reader can do with a flagged word. The reader can listen, split it into syllables and try again. A flag is a place for a teacher to listen back before drawing conclusions about pronunciation.

### CS50 Duck

The [course rules](https://cs50.readthedocs.io/cs50.ai/) and [teaching team’s paper](https://cs.harvard.edu/malan/publications/V1fp0567-liu.pdf) belong together. The duck can discuss a bug inside the course environment. The instructors also spell out which forms of assistance they permit. Other courses set their own boundaries.

### Tutor CoPilot

In this [randomised maths tutoring trial](https://nssa.stanford.edu/studies/tutor-copilot-human-ai-approach-scaling-real-time-expertise), a human tutor chose how to respond to suggestions. Pupils whose tutors had access were four percentage points more likely to master a topic. The [research team](https://arxiv.org/abs/2410.03017) also reports suggestions pitched at the wrong grade level. This study tested support for a human tutor.

## Assessment and feedback

### Gradescope

The [instructor guide](https://guides.gradescope.com/hc/en-us/articles/24838908062093-AI-assisted-grading-and-answer-groups) shows how to split a proposed group before applying the rubric. Look for responses that end in the same number but use different reasoning. [Cornell](https://learn.canvas.cornell.edu/getting-started-with-gradescope/) describes assignment types and restrictions. The grouping feature applies to supported question formats.

### FeedbackWriter

[Section 6.4](https://arxiv.org/html/2602.16820v2#S6.SS4) documents why teaching assistants accepted, edited or dismissed comments. In the [economics course trial](https://arxiv.org/abs/2602.16820), students revised their essays after a teaching assistant reviewed the feedback. The study did not test sending generated comments straight to students.

### Rate My Essay

[Scoring method](https://ratemyessay.org/grading-accuracy) · [Scores and CSV](https://ratemyessay.org/grading-accuracy/data) · [Operator submission](https://github.com/KaynXu/awesome-ai-education/issues/30)

Find `7526E274A25D` and `ED969486C983` in the vendor’s 5 December 2026 table. Both essays address summer projects. The grader gave both 70/100, which the vendor converts to 4/6. The human scores were 2/6 and 6/6. What would you want to read before giving either writer feedback?

Recounting the 102 rows gives 55 exact matches and 98 within one point. The vendor set the conversion bands on an earlier run of the same essays. These counts check the published arithmetic. Performance on new prompts and the usefulness of the feedback for revision remain open questions.

### Curipod

In [Curipod’s account of Ysleta Middle School](https://curipod.com/case-studies/curipod-case-study-ysleta-bilingual), look for the screenshot of feedback on student writing. The opportunity to revise before the class ends is the useful detail. The vendor’s account cannot isolate the software’s effect on test scores.

### M-Powering Teachers

[Stanford’s account](https://ed.stanford.edu/news/feedback-ai-driven-tool-improves-teaching-stanford-led-research-finds) includes an example of the feedback shown to instructors. Look at how the instructor’s next turn uses a student’s words. The [trial](https://web.stanford.edu/~cpiech/bio/papers/teacherfeedback.pdf) used transcripts from an online programming course. A noisy classroom with overlapping speech poses a different transcription problem.

## Open source

Reviewed 15 December 2026. Star and fork counts below are a snapshot of GitHub interest. The articles describe the software. We checked the linked guides, release notes and changes to the code. We did not deploy these systems or measure student learning. Licenses cover the code. Model services and course materials may have separate terms.

### DeepTutor

[Apache 2.0 · code and setup](https://github.com/HKUDS/DeepTutor) · [Reading for class](https://deeptutor.info/manual/university/course-reading/) · [v1.7.7](https://github.com/HKUDS/DeepTutor/releases/tag/v1.7.7)

The HKUDS team at the University of Hong Kong built a tutor that can refer back to a lecture PDF. Select a step in a proof, ask which assumption it uses and check the cited page. Does the author actually state that assumption there? Self-hosting requires a configured model provider.

- [OSCHINA](https://www.oschina.net/news/393206) covered the launch on 30 December 2025. [Vin in unwire.hk](https://unwire.hk/2026/04/10/deeptutor-hku-open-source-ai-tutor/software/) described PDF tutoring and practice questions on 10 April 2026.
- The 13 December release lets readers [open a cited PDF beside the chat](https://github.com/HKUDS/DeepTutor/pull/3405) without losing their place. The repository had 67,681 stars and 8,173 forks.

### OpenMAIC

[MIT · code](https://github.com/THU-MAIC/OpenMAIC) · [Getting started](https://github.com/THU-MAIC/OpenMAIC/blob/main/packages/docs/content/docs/getting-started.mdx) · [Classroom](https://open.maic.chat/) · [v1.6.1](https://github.com/THU-MAIC/OpenMAIC/releases/tag/v1.6.1)

In Tsinghua University’s simulated classroom, try turning a technical report into a beginner lesson. Check if a quiz question depends on a formula you removed from the outline. The teacher and classmates are agents. Their answers cannot tell us what real students understood. Self-hosting requires PostgreSQL and a local or hosted model.

- [范俏佳 and 周欣怡 in Caixin Weekly](https://weekly.caixin.com/2026-04-11/102432854.html) introduced the classroom on 11 April 2026 (partial paywall). [文婷’s QbitAI walkthrough](https://finance.sina.com.cn/wm/2026-09-07/doc-iniqyzxw5453966.shtml), republished by Sina on 7 September 2026, shows how to revise the outline before generating the class.
- After the 4 December release, a [15 December fix on `main`](https://github.com/THU-MAIC/OpenMAIC/pull/2568) stopped the whiteboard from inventing a point. Given `x = [1, 2, 3]` and `y = [4, 5]`, it used to plot `(3, 3)`. It now rejects the mismatched lists. The repository had 47,513 stars and 7,284 forks.

## Classroom studies

### Revising a sonnet in France

[Adélaïde Chorin’s account](https://pedagogie.ac-montpellier.fr/faire-ecrire-les-eleves-avec-lia) · [Community submission](https://github.com/KaynXu/awesome-ai-education/issues/22)

At Collège Jules Ferry in Montagnac, pupils read Louise Labé, gave Mizou instructions and revised its imperfect sonnet. The teacher also describes the chatbot’s opaque ranking of pupils. She retained responsibility for assessment. This is one teacher’s account of a class.

### Maths without the tutor in Türkiye

[Field experiment](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/) · [Author copy (PDF)](https://hamsabastani.github.io/education_llm.pdf)

Compare the practice results with the unaided exam. Students using the general chat interface did worse on the exam than the comparison group. With teacher-designed hints that loss largely disappeared. The study did not show a clear exam advantage for the hint-based tutor over the comparison group.

### After-school English in Nigeria

[World Bank account of the Edo State trial](https://blogs.worldbank.org/en/developmenttalk/addressing-the-learning-crisis-with-generative-ai--lessons-from-)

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

### Eduaide

The teacher story describes planning. A finished lesson with the teacher’s edits would let readers judge what changed.

### Teachmate

The school stories focus on workload. For planning time, this list points to the trial with a comparison group and a reusable guide.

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
