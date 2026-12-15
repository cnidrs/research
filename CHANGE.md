# When yesterday's lesson gives the wrong answer

A sound engineer hears a track that's too quiet. Moving the fader can change the next live sample. It cannot change a recording already made. The meter, the target and the control may look identical. The question that matters is **can this action still change this outcome?**

Before reusing a lesson, ask what had to be true for it to work. Check those conditions again. Don't try to copy the entire room.

## What to capture

| Question | What to record | What would stop reuse? |
|---|---|---|
| What is success here? | Goal, audience, acceptable outcomes, cost of a mistake | The goal or tradeoff changed |
| What is the target? | Exact object, edition, units, spatial relation and timing | Similar name, wrong object, changed units or order |
| How does the action work? | Causal link, prerequisites and exceptions | Live control versus archived result |
| What is current? | Issuing source, version, last observation, uncertainty and expiry | Stale data, conflicting reports, missing confirmation |
| What may we do? | Current authority, intended recipient and permitted evidence | Access withdrawn or effect unclear |
| How will we notice failure? | Expected observation, cheap test, fallback and human contact | Observable result diverges or the crucial test is impossible |

Keep the human description distinct from the assistant's inferred model of the scene. A model might correctly identify objects in a photograph while misunderstanding which must stay visible from a wheelchair. Ask about the specific difference before making a consequential choice.

## Break fixation before it becomes policy

1. Have a fresh reader describe the problem **without** seeing the old solution. Preserve the person’s constraints. Ask what they would try if the favorite approach were unavailable.
2. Compare that answer with the stored lesson. Name the condition they disagree about. Change just that fact and predict each answer before testing.
3. Seek evidence that could reverse the conclusion. Would the same method still look persuasive if the result favored the rival? Check a convincing source that agrees with you, not just the ones you doubt.
4. If the difference matters, inspect a current authoritative fact or perform a safe, reversible check. If no such check exists, withhold advice or ask the person. Never infer a changed rule from familiarity alone.
5. After feedback, preserve the old context and narrow the new lesson. Test both old and new settings and a third unfamiliar case. Do not turn one correction into a universal rule.

Familiar, adequate solutions can attract attention away from better ones in [chess experiments](https://doi.org/10.1371/journal.pone.0075796). [Considering the opposite](https://doi.org/10.1037/0022-3514.47.6.1231) is a concrete bias check. Neither establishes immunity for an AI. Treat “nearest attractor” as a useful analogy, not a demonstrated mechanism.

For people, matching a learning environment can help retrieval under some conditions. [Smith and Vela's review](https://doi.org/10.3758/BF03196157) and a [later diving replication](https://pubmed.ncbi.nlm.nih.gov/34760281/) do not support a guarantee of peak performance. A different room can change the cues while the right answer stays constant. A different rule can change the right answer while the room stays identical. Test those separately.

## An experiment you can repeat

**Synthetic illustration, December 15, 2026.** A learner sees four lights. Exactly one light tells it whether to say yes. It studies four labeled examples, then chooses the first light consistent with all four. In the earlier full enumeration it scored 84,032/87,360 with the same rule and 44,240/87,360 when the answer silently moved to the next light. Nothing about the inputs themselves announced that move.

Here we ask what would help. A trustworthy notice says the rule has changed. The learner can request fresh labels for two deliberately chosen patterns, `0011` and `0101`. The two answers uniquely identify any **one** of the four lights. We exclude both patterns from every scored arm, so the denominator differs from the earlier comparison.

| Condition | Correct | Wrong | Deferred |
|---|---:|---:|---:|
| Old lesson, stable world | 73,667 | 2,773 | 0 |
| Old lesson, silent change | 41,233 | 35,207 | 0 |
| Notice only, mandatory deferral | 0 | 0 | 76,440 |
| Notice and one new example | 38,220 | 0 | 38,220 |
| Notice and two new examples | 76,440 | 0 | 0 |
| Same two examples, but the rule now combines two lights | 32,760 | 43,680 | 0 |

The last rule is “exactly one of the two rightmost lights is on.” It imitates a single light on the two probes. **The learner can be certain and wrong because it never considered the right kind of explanation.** An additional check with all lights on would expose this particular error: every single-light rule says yes, but the combined rule says no.

The first two rows force guesses. The notice-only policy stops by design. After a notice, the probe arms discard old labels and use only fresh examples. The one-example row withholds when surviving rules disagree. A deferral is not a correct answer. The notice is supplied, not detected. Two labels work by construction within this tiny rule family. No measured effect on people, language models or real environments follows.

<details>
<summary>Reproduce the counts in a JavaScript console</summary>

The numbers 0 through 15 encode the four lights. Column 0 is rightmost. Enumerate all four-row training sets, four possible original target columns and all eligible test inputs. The same cases repeat across training sets; these are not independent observations.

```js
const totals = {};
function record(name, prediction, expected) {
  const row = totals[name] ??= { correct: 0, wrong: 0, deferred: 0 };
  row[prediction === null ? "deferred" : prediction === expected ? "correct" : "wrong"]++;
}
const bit = (x, j) => (x >> j) & 1;
const columns = [0, 1, 2, 3];
const probes = [3, 5];
function predict(rows, rule, input) {
  const candidates = columns.filter(j => rows.every(x => bit(x, j) === rule(x)));
  const answers = new Set(candidates.map(j => bit(input, j)));
  return answers.size === 1 ? [...answers][0] : null;
}
for (let a = 0; a < 13; a++)
for (let b = a + 1; b < 14; b++)
for (let c = b + 1; c < 15; c++)
for (let d = c + 1; d < 16; d++) {
  const training = [a, b, c, d];
  for (const j of columns) {
    const old = columns.find(h => training.every(x => bit(x, h) === bit(x, j)));
    const next = x => bit(x, (j + 1) % 4);
    const combined = x => bit(x, 0) ^ bit(x, 1);
    for (let x = 0; x < 16; x++) {
      if (training.includes(x)) continue;
      record("originalStable", bit(x, old), bit(x, j));
      record("originalShift", bit(x, old), next(x));
      if (probes.includes(x)) continue;
      record("stable", bit(x, old), bit(x, j));
      record("blind", bit(x, old), next(x));
      record("flag", null, next(x));
      record("one", predict([3], next, x), next(x));
      record("two", predict(probes, next, x), next(x));
      record("outside", predict(probes, combined, x), combined(x));
    }
  }
}
console.table(totals);
```
</details>

**Next test:** hide or delay the notice, add irrelevant changes and require the system to decide when to seek new evidence. Record missed changes, false alarms, decisions before detection, recovery time, reversals and human help. If the answer rule alone changes and no current feedback or distinguishing fact is available, input monitoring cannot reliably tell the worlds apart.
