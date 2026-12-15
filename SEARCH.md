# Find prior work before commissioning more

There are two searches. **Library search** finds what we already have. **Literature search** finds evidence outside it. A failed lookup in either is not proof of absence. Do the second only within the assigned scope.

## 1. Re-find an idea without a prior session

Use Find in Files on your permitted private collection, including uncommitted inbox files. Search `questions`, `subjects`, `inbox`, `works`, `claims` and `runs` as present. Exclude `examples` and `templates` for live results. To practice on the public guide, search for `agent handoff` in the subject guide and `shift note` in the fictional data. In a Git checkout:

```sh
git grep -inF -e 'agent handoff' -- subjects
git grep -nF -e 'shift note' -- examples/records.jsonl
```

| If you have… | Start with… | Then check… |
|---|---|---|
| A DOI, ID, quote or rare phrase | Exact raw match, then normalized spelling | Which report version and exact passage? |
| An approximate idea | Original words, spelling variants, former names and topic aliases | Domain, comparator, outcome and exclusions |
| A time, collaborator or project | Dated inbox, receipts and subject links | Neighboring items, corrections and effective dates |
| A remembered conclusion | Claim and contrary terms, not just the title | Source chain, contrary observations and superseding events |
| A vanished or inaccessible result | A known visible control, then alternate terms and dated records | Unsearched store, access loss, stale index or truly no match in the searched scope |

Return a short list with **why each matched**, question/version, last checked date, status and decisive difference. Offer `same`, `related`, `new` or `ambiguous`; explain the classification. An identical title is insufficient. If two meanings remain viable, preserve both until a reader resolves them. Answer historical questions at the requested date; show current corrections separately.

At scale, prefer an exact-ID lookup, then lexical search plus topic and date facets. Add semantic retrieval only as a candidate generator if a held-out comparison finds missed paraphrases. Keep exact identifiers searchable, show matching text, filter to permitted records **before** retrieval and never auto-merge from similarity. A derived index must say which source revision it covers; invalidate it on correction or access change and retain a direct text fallback. No index is required today.

## 2. Choose a depth and freeze the question

| Depth | Deliverable | Forbidden shortcut |
|---|---|---|
| Capture | Receipt and preserved wording | Calling intake a literature review |
| Local triage | Existing question, scoped new question or ambiguity | Losing an exception while merging |
| Map | Vocabulary, candidate works, evidence gaps and search plan | Declaring a hypothesis true from search hits |
| Deep investigation | Screened sources, study relationships, assessed claims and challenge | Counting votes or abstracts as independent verification |
| Update | Changes since a named version, newly searched interval and effect on standing | Silently replacing the old question |

For map or deeper work, write a [search plan](templates/search.md) **before** looking for results. Record verbatim input separately from the neutral question, the reason the answer matters, decision owner, population/system, intervention or mechanism, comparator, observable outcome, exclusions, cutoff, language and source constraints. For theory, replace treatment fields with assumptions, definitions and predicted counterexamples. For organizational studies include unit of analysis, incentives, environment and plausible confounders. Separate predictions from the discovery packet; date amendments.

## 3. Build a search that can find disagreement

1. Break the question into concepts. List synonyms, historical names, acronyms and alternate meanings. Write down which dimensions **not** to require at first because abstracts may omit them.
2. Choose complementary source families and name their gaps. For AI, consider the relevant conference proceedings, ACL Anthology, OpenReview, ACM or IEEE, plus preprints and citation indexes. For cognition and organizational work, consider PsycINFO, domain journals, institutional repositories and eligible disciplinary indexes. For formal arguments find the original theorem, assumptions and subsequent counterexamples. Record unavailable coverage rather than claiming access. University affiliation is provenance, not a quality grade.
3. Run a broad neutral query, then a focused synonym query, then a separate counter-search for failures, null results, replication, boundary conditions and simpler alternatives. Do not force negative words into the only query. Translate syntax per platform. For an update, rerun the preserved query as well as any amended one.
4. Test whether the strategy can retrieve a known relevant item when one is available. Use a misleading near match to test screening, not as a reason to exclude a whole field. For material conclusions have a second reader check the concepts, operators, subject headings, free text, syntax, filters and misses **before** locking the search. A retrieval control isn't proof of complete recall.
5. For poorly indexed or interdisciplinary subjects, check references and later citing papers of eligible seeds. Record direction, seed IDs, index, date, round, yield and why you stopped. Check missing seeds separately. Record reviews as maps to the underlying research, not additional replications. [Methods and limitations](SOURCES.md#search-and-evidence).

## 4. Keep the trail and read the evidence

Save each exact executed query, date/time, platform and collection, filters and reason, page/cursor or stopping rank, reported hits versus records actually fetched, stable result IDs, search failures and deduplication method. If a query is sensitive keep the original in permitted storage only, with a safe reference. An unavailable count is unknown, not zero. Expect search engine drift: keep the returned record list where permitted, not just the query.

Screen title and abstract, then eligible full text. Keep excluded IDs and reasons; record disagreements, unavailable full text and pending translations. A search hit is a lead. A paper's claim is a report. Read the relevant methods, results, limitations, supplements and corrections before asserting what a result demonstrates. Bind observations to figure/table cell, page or section, units, denominator, uncertainty, population and version. Check mathematical assumptions and derivation steps separately from empirical generalization.

Deduplicate identical retrieved records before grouping reports and underlying studies. Inspect shared datasets and judges. Reconcile counts at **each** level. A decision-changing claim gets a second check on the selection pool, then an explicit adverse reading. Use [record rules](RECORDS.md) and [Dovetail review boundaries](DOVETAIL.md).

## 5. Decide what can be said and when to stop

- Evaluate claims individually: `supported`, `partial`, `refuted` or `unresolved`, within scope. Before assessment use `not testable` if the observation or criterion is missing. An unanswered search or underpowered comparison does not establish refutation. A formal counterexample can defeat a universal without measuring prevalence.
- Distinguish author report, observed evidence, interpretation and decision. List the strongest contrary result, why it does or does not change the answer, what would change it next and the smallest discriminating follow-up. Do not initiate the experiment.
- A map stops at its declared limit. A deep search closes when the planned source families, counter-search and citation rounds have been reconciled, no material unanswered lead remains within scope, and a reader can audit the exclusions. If access, time or cost stops work first, mark it **partial coverage**, list missing work and the restart cursor. A completed run may leave an unresolved claim.
- Only selected questions become living watches. Record why new evidence matters, owner, interval based on field pace, last searched-through date, next due date and retirement criterion. Use overlapping update windows for delayed indexing and periodically rerun the full strategy. Check version and correction notices independently of publication date. Record no-change runs without rewriting the synthesis. Publish a new internal assessment when evidence, scope or confidence changes. Pause a watch without an owner or budget; retain its state.
