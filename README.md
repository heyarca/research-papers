# Arca Intelligence research

Three research preprints by **Minsung Park**, Arca Intelligence, published here on December 27, 2026. None has undergone peer review. Each paper describes the author's contributions and the use of AI in study design, experiments, analysis, verification and writing.

## [Scoring Models Against Answer Keys They Helped to Make](answer-keys.pdf)

When a model supplies the reference answer and then takes the test, repeating a mistake can earn it credit. How often do benchmark designers put a model in both roles, and what difference can that make to scores?

Language models classified 398 of 400 sampled benchmark papers. In 40, a model that helped make the key also received a score. A stricter review retained 26 cases and left 11 uncertain. The audit measures overlap. It cannot tell us how many published scores were inflated.

In a separate experiment with 12 models and 400 PubMedQA questions, showing the conclusion only during labelling reduced the estimated average advantage from 5.7 to 2.8 percentage points. The share remaining was 49%, with a 95% interval of 32% to 70%.

[Read the paper (PDF, 49 pages)](answer-keys.pdf) · [Download](https://raw.githubusercontent.com/heyarca/research-papers/main/answer-keys.pdf)

## [When Do Coding Agents Notice That a Shared Decision Has Changed?](coding-agents.pdf)

An agent builds six modules. After the third, a program silently reverses a decision in a shared file. Does the agent notice and repair the work it has already done?

Across two studies with six models, mentioning parallel work improved results for four models. An explicit instruction to read the file again before finishing exposed the update in all 144 runs with that instruction. In 141 of those runs, all six modules followed the new decision.

The tasks were short and the update came at a fixed point. These counts do not establish how the same instruction performs in long projects with multiple contributors and repeated changes.

[Read the paper (PDF, 9 pages)](coding-agents.pdf) · [Download](https://raw.githubusercontent.com/heyarca/research-papers/main/coding-agents.pdf)

## [Loudness Is Not Enough: What Worn Recorders Still Give Away When They Record Less](worn-recorders.pdf)

How much of a bystander's speech can a recorder still transcribe if it opens only when it detects the wearer's voice? Can loudness readings alone reveal who wore the microphone?

In excerpts from 18 dinner parties involving 10 groups of friends, a speech recogniser without a filter transcribed 74.3% of the words other people spoke when nobody else was talking. With a voice filter calibrated on meetings, that fell to 4.8%. The filter also blocked 9% of the wearer's words that the recogniser could otherwise capture. Tuning the filter on other dinner groups to limit that loss to 1% raised the bystander transcription rate to 26.4%.

In a separate test on 213 meeting recordings from one room, a classifier used loudness alone to identify the wearer among the people present. With labelled examples from the same type of microphone, its accuracy averaged 55% across 16 people, compared with 31% by chance.

The study used public recordings of meetings and dinners. The dinner guests wore in-ear microphones. The study did not test an Arca device, a ring or a pendant.

[Read the paper (PDF, 41 pages)](worn-recorders.pdf) · [Download](https://raw.githubusercontent.com/heyarca/research-papers/main/worn-recorders.pdf)

## Citations

Park, M. (2026). *Scoring Models Against Answer Keys They Helped to Make*. Arca Intelligence. [Preprint](https://github.com/heyarca/research-papers/blob/main/answer-keys.pdf).

Park, M. (2026). *When Do Coding Agents Notice That a Shared Decision Has Changed?* Arca Intelligence. [Preprint](https://github.com/heyarca/research-papers/blob/main/coding-agents.pdf).

Park, M. (2026). *Loudness Is Not Enough: What Worn Recorders Still Give Away When They Record Less*. Arca Intelligence. [Preprint](https://github.com/heyarca/research-papers/blob/main/worn-recorders.pdf).
