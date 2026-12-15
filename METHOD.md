# From an idea to a decision

Start with the [one-page worksheet](templates/start.md). Stop after the first line if all you want is to remember an idea. Come back here when you want to investigate it.

## Seven stages, with a way back

| Stage | Question to answer | What you leave behind |
|---|---|---|
| 1. Capture | What did the person actually see, imagine or ask? | Original wording or private reference; interpretation kept separate |
| 2. Triage | Do we already have an answer to **this** question? | A link, a new question, or a distinction still to settle |
| 3. Frame | What decision is at stake? What result would reverse it? | Agreed scope, alternatives, observable outcomes and a stopping rule |
| 4. Discover | Who has studied this, possibly under a different name? | Vocabulary, source map, search log, missing fields and contrary leads |
| 5. Investigate | What happened, compared with what, and to whom? | Study-level evidence, competing explanations and an initial assessment |
| 6. Verify | Could the evidence, inference or framing be wrong? | Independent checks, disagreements, exclusions and a scoped verdict |
| 7. Integrate | What can the next reader use, challenge or reject? | Dated answer, reasons, limits, advice, next check and revision history |

**Monitoring is a loop, not a universal eighth stop.** At integration choose a trigger and owner, or explicitly close without a watch. A corrected table returns to verification. A new population returns to framing. Record why a plan changed; never quietly change the test after seeing the result.

Seven is our design choice. A reporting checklist is not an experiment comparing stage counts. [PRISMA](https://doi.org/10.1371/journal.pmed.1003583) addresses reporting. [Cochrane chapter 4, §4.4.11](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-04) describes iterative search development. We separate framing because a flawless search for the wrong question is still a failure.

To test the choice, compare a short worksheet, this process and a separate monitoring stage on matched new cases. Keep evidence and time available equal. Score missed qualifications, incorrect conclusions, ability to resume, time to a checked answer and administrative work. Merge a step if removing its separate handoff preserves those protections. Split one only for a recurring failure.

## Who does the work?

**Six jobs, not six permanent agents.** For a substantial investigation, tell each researcher what to check, which sources they can use, what to bring back and when to stop. This is the assignment method we borrow from [subagent-composition](DOVETAIL.md#subagent-composition). People can use it too. Start independent searches in parallel; don't parallelize a chain of steps that each needs the previous answer. For one saved thought or a direct citation lookup, do it directly.

| Job | Deliverable | Keep separate from |
|---|---|---|
| Advocate | Strongest case for the idea, including its limits | Deciding whether its own case passes |
| Skeptic | Best rival account and a case that defeats the proposal | Treating lack of proof as disproof |
| Methodologist | Validity of comparison, measurements and independence | Designing a test and certifying its own results alone |
| Interdisciplinary researcher | Alternative vocabulary, relevant analogies and where each breaks | Equating structural similarity with causation |
| Experimentalist | Smallest test that distinguishes explanations | Moving the success criterion after the result |
| Synthesizer | Plain answer, dissent, missing evidence and advice | Voting on truth or making the reader's decision |

For a small team, combine affirmative search with adjacent-field discovery and let the coordinator synthesize after independent returns. Protect the opposing search and the independent review. Add an **information specialist** when coverage is hard to establish, a **domain expert or affected person** when the outcome or stakes are unclear, and a **statistician or replication lead** when a quantitative claim depends on sensitive choices. A real stakeholder's experience cannot be replaced by an invented persona.

Parallelism is a hypothesis about elapsed time and coverage. [Research on scaling agent systems](https://arxiv.org/abs/2512.08296) reports different results for divisible and sequential tasks. Compare wall time from request to **checked** answer, missed sources, duplicated work, correction effort and errors against a single skilled investigator. A fast incomplete search doesn't win.

## Run an investigation

1. Keep the original vision. Have the person check the smallest consequential uncertainty, ideally using a sketch, concrete scenario or wrong-but-plausible example. Agree on what success looks like. Preserve the initial idea even if the research question changes.
2. Before searching, fill the [search plan](templates/search.md). Lock eligibility, outcomes, comparator, disconfirming evidence and review rule. Date amendments. Review the query if a vocabulary error could exclude a whole field.
3. Give each investigator the same definitions, cutoff and source permissions using the [assignment](templates/assignment.md). First collect neutral observations without sharing the preferred answer. Then give the advocate and skeptic the exact claim to challenge. Distinguish these directed passes from blind discovery.
4. Use the [search protocol](SEARCH.md) to trace evidence. For important outcomes, have two readers extract the decisive quantities independently and resolve discrepancies against the source. This adapts [Cochrane §5.5](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-05); two AI responses are not two human reviewers or two experiments.
5. Apply the [review rules](REVIEW.md) before treating any substantive finding as settled. Return to the smallest disputed step. Report the best case against your recommendation, even if the answer stands.
6. Publish internally to the intended reader or save privately. A human may act, disagree or defer. Public release is a separate choice under [contribution rules](CONTRIBUTING.md).

**What is routine?** `project-docs` keeps sources, decisions, current guidance and dated history distinct. `project-dev` separates “we did the work” from “the checks passed.” `upsum` preserves the next handoff. `judge-composition` structures independent judgment. These are working practices; the [Dovetail mapping](DOVETAIL.md) describes the adaptations. No plugin or automatic job runner is required.
