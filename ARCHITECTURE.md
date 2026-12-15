# How to find a lesson years later

**One home for each record, several ways to reach it.** A person should be able to browse without knowing an ID. Someone checking an old result should be able to go straight to the relevant version. Neither reader should have to learn the structure of a database.

## Follow one question

“Can we trust a shorter shift note?” belongs under workplace communication, memory and safety. Keep one versioned question, link it from each subject, and give it several names. Reading time and correct action are different outcomes. A paper may address one, both or neither.

Use **Origin → Stem → Branch → Node** as an optional teaching model, not a rule for placing files. The following meanings are our working interpretation.

| Level | What the reader wants | In the example |
|---|---|---|
| Origin | Why are we asking? | Help the next shift make the right decision. |
| Stem | What lasting subject connects the questions? | Handoffs and memory |
| Branch | What decision are we investigating? | Shorten the note without dropping corrections. |
| Node | What precise evidence could settle a point? | A corrected row in a particular edition of a table |

A reader with the table can start at the node. A person who remembers “shift change” can enter through an alias. Neither should be forced through four menus. A route is not an owner or a storage boundary.

## Compare the alternatives

| Organization | Where it works | What to test against it |
|---|---|---|
| Flat list and exact text | Known names, small collections, obvious quotations | Vocabulary change, a large near-duplicate set |
| One-parent hierarchy | Learning a subject and browsing near neighbors | A question that reasonably belongs in two fields |
| Labeled graph | Tracing corrections, provenance and competing explanations | Stale links, cycles, traversal choices, costly maintenance |
| Hybrid | Familiar entry points plus exact lookup and cross-links | Whether added paths improve decisions enough to justify upkeep |

Start with text and links. Make an index only when readers miss relevant material or scanning hurts response time. Don't choose a graph database merely because the knowledge has relationships.

## Make the relationships precise

Use a stable identity and revision independently of file path. Distinguish a concept's preferred label and aliases from **broader**, **narrower** and **related** concepts. Record a single directed relation with subject, verb, object, scope, effective date, author, evidence and review state. Derive the reverse view instead of maintaining two copies.

| Link | What it lets us ask | What it does not establish |
|---|---|---|
| `reports` / `uses-sample` | Which papers share an experiment or participants? | Independent corroboration |
| `supports` / `challenges` | Which observation bears on this exact claim? | That the observation is trustworthy |
| `depends-on` | What must be checked after a correction? | That all downstream conclusions are false |
| `supersedes` | Which version replaced the earlier one? | That the older claim was false at its date |
| `analogous-to` | Which method might work in a different field? | That its assumptions and consequences match |

Prohibit circular supersession. For other cycles track visited versions, stop at a stated depth or result limit and report incomplete coverage. A cycle cannot supply its own evidence. A corrected table puts dependent interpretations under review, not unrelated claims about the same subject. See [correction and recovery](RECORDS.md).

**Cross-disciplinary discovery:** search for the relationship as well as the noun. A handoff researcher might try “state transfer,” “shift change,” “prospective memory” or “version conflict.” Compare the actor, object, cause, unit, timing and consequence. A control can change a future recording but not an archived one. If the causal condition fails, keep the analogy as a lead, not a procedure.

## Three views, different lifetimes

1. **Evidence:** original permitted material, edition, exact location and provenance. Keep the license and retention policy with the owner.
2. **Understanding:** a dated, challengeable claim and its reasons. Only reviewed changes become current. Display dissent and unresolved gaps.
3. **Working context:** what one reader needs now. Refresh current requirements, access and corrections at use. A short answer points back to evidence and never grants permission.

The first two can outlive an agent. The third should be easy to reconstruct and safe to discard. On handoff preserve accepted work, remaining questions and who can decide. Don't make the next reader replay an entire conversation.

## Storage and growth

| Material | Home | When to change |
|---|---|---|
| Public methods, examples, small permitted data, corrections | Version-controlled public text | Split only for independent ownership, releases or review policy |
| Original ideas, personal accounts, licensed source files, working logs | Separately controlled private storage, outside the public checkout | Partition by audience, purpose, retention and withdrawal requirements |
| Large shareable datasets or reproducibility bundles | Versioned research archive with persistent identifier, license and checksum; link the exact edition | Deposit only after rights and disclosure review |
| Search results, similarity indexes and reverse links | Rebuildable per-audience local views | Incrementally refresh changed sources; discard stale views on revocation |
| Job ownership and receipts | One writer today | Use transactional coordination before competing writers; preserve portable exports |

Keep citations and compact manifests here rather than mirroring the internet. GitHub's [repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits) are ceilings, not a target. [Zenodo versions](https://help.zenodo.org/docs/deposit/manage-versions/) are one option for citable releases. Do not publish a private file and plan to remove it later. Copies can survive. Check that no path, title, count, embedding, or public summary reveals an excluded source.

## What to prove before adding infrastructure

Freeze the same authorized records and fresh questions for each comparison. Try 100, 1,000 and 10,000 records as illustrative test sizes. Increase irrelevant records, misleading near matches and genuinely necessary sources separately. Change one factor at a time: link density, update rate, concurrent readers or available context. Compare flat, tree, graph and hybrid with the same search tools, then test [retrieval methods](CONTEXT.md) independently.

Test known-item lookup, new terminology, multi-source synthesis, old revision, unavailable evidence, an exception and a reversed conclusion. Measure correct first result and final **decision**, wrong-version answers, missed dissent, coverage, p50/p95 time, human minutes, source reads, peak working input, rebuild time and number of edits per correction. Include keyboard and screen-reader readers with consent. A shorter menu that needs more trips may lose. Treat disclosure of restricted information as a failure even if the answer is correct.

Build a reverse index when manual correction tracing misses dependents; a semantic index when lexical and alias search miss real paraphrases; a database when measured retrieval or coordination needs it. Keep a flat fallback and rollback path. Do not force a constant context limit when the number of indispensable facts grows.

**Design basis:** [SKOS §§5 and 8](https://www.w3.org/TR/skos-reference/), [PROV-DM](https://www.w3.org/TR/prov-dm/), [WCAG multiple ways](https://www.w3.org/TR/WCAG22/#multiple-ways), [human re-finding studies](SOURCES.md#human-and-agent-continuity), [RAPTOR](https://arxiv.org/abs/2401.18059), [GraphRAG](https://arxiv.org/abs/2404.16130). These are vocabulary, design and task-specific precedents, not proof of a local winner.
