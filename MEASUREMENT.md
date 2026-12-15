# Are we learning, or collecting?

The primary outcome is **a correct, justified decision on an unfamiliar case**, not a bigger library. Count correct requests for help separately from unnecessary ones. An answer that breaks a binding constraint cannot pass because it was fast.

## Three claims, three tests

| Claim | What to measure first | What would fool us? |
|---|---|---|
| Accumulation: we have more useful material | Net new, current, independently identifiable evidence groups that a fresh reader can locate and verify. Also report coverage of the target questions. | Counting copies, citations, generated summaries or obsolete records as new knowledge |
| Compounding: earlier work makes later learning easier | How many fresh cases reach a fixed quality threshold per equal block of investigator time with the evolving library versus a frozen copy? Include upkeep. | A one-time speedup, easier new cases, a better base model, or more help |
| Acceleration: the gains themselves grow | Compare the **change in gain** between successive equal-investment rounds, relative to controls. | More staff, more compute, shifting denominators, a lucky round or a ceiling |

## A comparison that can fail

1. Before starting, fix outcomes, time per round, quality floor, tolerable error, minimum useful gain and stopping rule. Match case families by difficulty and consequences. Reserve unseen families for confirmation. Use a pilot to estimate variability and plan sample size; don't select thresholds from final results.
2. Compare **ordinary search**, a **frozen library**, and an **evolving library** starting from the same snapshot. Give each the same source access, time, model version, tools and assistance policy. Only the evolving arm retains new reviewed lessons between rounds. Keep new test cases out of the reusable material.
3. Balance order and assign different matched cases so nobody receives the same answer twice. Use independent keys and readers unaware of the condition when possible. Record contamination, unavailable evidence, timeouts and failed assignments. Report human and model results separately.
4. Test immediate assisted performance, later unaided performance and transfer to another field. Record the first attempt **before** intervention. Then allow a lookup, a hint or human correction, recording which one worked. Repeat on a new case. A better assistant is not necessarily a better unaided learner.
5. Count all human minutes: preparation, checking, repair, teaching and maintenance. Also track waiting, model calls, peak working information, retrievals, retries, model changes, and extra help. Do not optimize token price at the expense of the decision.

## Technical definition for the pilot

Let `Y(t)` be the number of independently verified, previously unseen cases solved in a fixed investment block at round `t`, subject to the same quality and safety gates. Record eligible case count and task mix too. An arm that fails a gate is reported as failed, not quietly removed or assigned a favorable rate. Here “compounding” means earlier work creates a growing advantage in later learning. It does not imply a constant percentage return or mathematical proof of multiplicative growth.

- `D(t) = Y_evolving(t) − Y_frozen(t)` is the incremental advantage. A constant positive gap is useful but does not establish compounding.
- `G(t) = D(t) − D(t−1)` measures growth in that advantage. For compounding, require sustained positive growth and evidence that earlier results helped acquire or apply later lessons. Confirm with a matched removal of a relevant prior lesson. Also check against ordinary search so a decaying frozen baseline cannot create an apparent win.
- `A(t) = G(t) − G(t−1)` measures acceleration of that advantage. Separately check the evolving arm's own gains. A flat system can appear to accelerate against a failing control.

**Worked example, invented numbers:** a frozen library yields 10 correct cases each round. An evolving one yields 11, 13, 16, 20. The advantage is 1, 3, 6, 10; its growth is 2, 3, 4; its acceleration is 1, 1. A sequence of 13, 13, 13, 13 is helpful without growth. Neither pattern establishes a law of intelligence.

Report paired differences and uncertainty by independent topic and participant, not by treating every repeated answer as a fresh experiment. Predefine how many rounds, comparisons and reversals count. Require held-out prediction against linear, saturating and other plausible alternatives before naming a growth curve. Accuracy has a ceiling; a task getting too easy can conceal real improvement.

## What did the system learn?

For each reusable lesson, record the **distinction learned**, a fresh case it improves, its nearest misleading analogy, the evidence that invalidates it, and what help was needed.

Track forward transfer on a new task before teaching it, backward change on older tasks since first mastery, and loss relative to peak performance. Track false reuse, missed exceptions, stale assumptions and decisions correctly deferred. A compact record that conceals uncertainty has failed even if its guesses score well.

These are proposed adaptations of [GEM, §2](https://arxiv.org/abs/1706.08840) and [Riemannian Walk, equation 3](https://openaccess.thecvf.com/content_ECCV_2018/papers/Arslan_Chaudhry__Riemannian_Walk_ECCV_2018_paper.pdf). They are not validated measures of human wisdom. [A classroom study](https://doi.org/10.1073/pnas.2422633122) illustrates why performance during assistance and performance after withdrawal deserve separate tests.
