# Would you rely on this answer?

Before you read a recommendation, write down your own provisional answer and the fact most likely to change it. Check one decisive passage and the strongest competing explanation **even when you agree**. A traceable AI mistake is easier to correct, but still a mistake.

## Decide what deserves closer inspection

Every substantive investigation gets the five checks below, including a conclusion of “we don't know.” Use a short written record for ordinary findings. A receipt, bookmark or search lead is not a conclusion.

Flag a claim **significant** if reversing it would change a decision, resource commitment, risk, public recommendation or another conclusion people rely on. Flag it **challenging** if evidence conflicts, causality or generalization is claimed, sources overlap or are missing, a key definition is contested, or the new situation differs from the one studied. These are separate tests. A trivial-looking unit conversion can be significant. Statistical significance is neither test.

**Either flag triggers separate reviewers.** Name which condition fired before seeing their answers. For a direction-changing finding, commission two distinct challenges before accepting it:

- **Evidence challenge:** try to overturn the result. Check the cited location, missing studies, denominator, strongest controls, alternative analyses and null results.
- **Framing challenge:** assume the proposed solution is unavailable. What problem remains? What simpler alternative, including doing nothing, would meet the goal? Which observation would separate the two accounts?

Each investigator records an initial view before seeing the other's. Give them a genuine way to conclude the claim survived. A reviewer may defend the claim and recommend action, but never sign off their own advocacy. Shared models, prior discussions, prompts and datasets must be disclosed. A second perspective is not independent replication.

## Five distinct checks

| Dovetail role | Question | Example of a finding |
|---|---|---|
| Grounding | Is that the right source, edition, passage and surrounding qualification? | The sentence exists, but in the control group. |
| Coherence | Does the inference follow? Are quantities defined consistently? | Faster reading was mistaken for better decisions. |
| Corroboration | What supports this outside the original citation chain? | Three reports share one sample. |
| Proportion | Is the strongest real position represented at its actual scope? | A result for one setting became a universal prescription. |
| Audit | What did the selection process, authors or reviewers omit? | A relevant negative study never reached the panel. |

Before disclosing the preferred conclusion, have someone inspect the eligible source inventory and sample exclusions. Compose the review criteria without tuning them to a favored answer. Then show the exact claim to reviewers. The auditor reads the process and reports omissions last; it is not a deciding vote.

For full panel work use the [pinned Dovetail procedure](DOVETAIL.md#judge-composition), including its calibration, separation and disclosure requirements. If only the five questions were used, call it **structured review**, not a calibrated panel. If a reviewer was unavailable, record the missing check. Do not certify your own review as independent.

## Return a useful verdict

Keep three fields separate:

1. **Evidence:** supported within scope, partially supported, refuted within scope, unresolved, or not yet testable. Split mixed claims. A missing paper is not refutation.
2. **Review:** checked, incomplete (state what was inaccessible), or disputed (preserve each reading and its deciding observation). A fabricated source, wrong attribution, invalid control or missing decisive check blocks endorsement until repaired. A serious disclosure issue stops release independently of scientific merit.
3. **Advice:** “I recommend ___ because ___. The strongest reason not to is ___. I would reconsider if ___.” Record the human decision separately, if one is made.

Resolve conflicts with source inspection or a new discriminating test, not majority vote. Verify repairs directly. Reopen only affected conclusions when material evidence changes. Keep a dissenting account even if the majority disagrees. The person reading the research remains free to reject all recommendations.

## What would make the panel trustworthy?

The [upstream validation](https://github.com/Lexideck-Technologies/lexideck-dovetail/blob/15dc4ef7245a5ec73fc4d5ac91fd97f5f35d9dbc/docs/judge-composition/VALIDATION.md#L124-L159) reports fewer reflexive objections for panels on one private record. Both panel variants reached zero on that outcome. The framed panel caught 119 of 120 planted factual defects versus 120 for the plain judge. This is encouraging for review burden, not a general scientific accuracy guarantee. We could not independently examine that private record.

**Proposed evaluation, not a result.** Compare a competent direct source reader with a checklist, a structured review using the same checks, and a full calibrated panel. Match evidence, available time, model access and difficulty. Include correct claims and subtle defects: dropped qualifier, wrong table, same-sample double counting, conflicting revisions, attractive but irrelevant analogy and a missing-source case. Keep expected answers in separate custody.

- Two independent subject readers label cases and precise source spans first. Adjudicate disagreements or retain ambiguity. Reserve entire topics for final testing; tune only on separate cases.
- Randomize order and mask authorship and condition where possible. Record initial judgments, overrides, abstention reasons and coverage. Swap answer order and include fluent wrong answers. Stop if controls cannot distinguish a real defect from a sound case.
- Measure incorrect endorsements, defects missed, false alarms, correct abstentions and total human checking time. Ask readers for a decision before and after advice. Count accepted wrong advice and rejected correct advice separately. Compare matched cases with uncertainty across topic families, not independent votes per model.
- Set minimum useful improvement, maximum harmful error, time limits, sample size and stopping criteria **before** the first scored run. Require better source-justified human decisions or lower burden at preserved quality. A panel that only sounds more authoritative fails.

**Self-play stays experimental.** Only after the review baseline works, test whether an isolated adversarial search finds independently confirmed defects that the direct and panel checks missed. Separate the person constructing cases from the adjudicator, hide the prediction, verify what each participant could see, and freeze new test families. Score the untouched test once. Count plausible objections as leads, not confirmed defects. Do not feed generated “wins” back into the evidence library. If isolation fails or benefits don't survive new topics, keep it out of normal work.

Related evidence: [AI reliance and cognitive forcing](https://arxiv.org/abs/2102.09692), [LLM judge biases](https://arxiv.org/abs/2306.05685), [diverse model panels](https://arxiv.org/abs/2404.18796). None validates this local protocol.
