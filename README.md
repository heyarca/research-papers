# Arca Intelligence research

Two research preprints by **Minsung Park**, Arca Intelligence. Published here on December 27, 2026. Neither paper has undergone peer review. Both describe the author's contributions and the use of AI in study design, experiments, analysis, verification and writing.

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

## Citation

Park, M. (2026). *Scoring Models Against Answer Keys They Helped to Make*. Arca Intelligence. [Preprint](https://github.com/heyarca/research-papers/blob/main/answer-keys.pdf).

Park, M. (2026). *When Do Coding Agents Notice That a Shared Decision Has Changed?* Arca Intelligence. [Preprint](https://github.com/heyarca/research-papers/blob/main/coding-agents.pdf).
