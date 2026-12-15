# Why the library is organized this way

Reviewed 2026-12-15. This is a targeted design review, not an exhaustive systematic review. These sources justify particular distinctions. They do not establish that a folder layout, review interval or dispatch ratio is optimal. [How we review](REVIEW.md) · [What we checked](VERIFICATION.md)

## Search and evidence

1. [Rethlefsen et al., PRISMA-S checklist, items 1–16](https://equator-network.org/reporting-guidelines/prisma-s/PRISMA-S-checklist.pdf). Capture actual strategies, source and platform, limits, dates, updates, counts and deduplication. This is a reporting guideline, not a certificate of high recall.
2. [McGowan et al., PRESS 2015, abstract and Results](https://pubmed.ncbi.nlm.nih.gov/27005575/). A second reader can challenge question translation, subject terms, operators, syntax and filters. Reviewing a query is different from recording it.
3. [Hirt et al., TARCiS, recommendations](https://doi.org/10.1136/bmj-2023-078384) and [correction](https://doi.org/10.1136/bmj.q2458). Use backward and forward citation searches to supplement difficult topic searches. Preserve seeds and iterations. Consult the corrected record; do not rely on an invented universal stopping round.
4. [Cochrane Handbook, chapter 5, §§5.2.1 and 5.5.4](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-05). Link reports of a study and resolve conflicting information deliberately. Here we extend that principle to shared benchmarks and evaluator dependence.
5. [Cochrane Handbook, chapter 21, §§21.2–21.3](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-21). Living surveillance, synthesis updates and retirement are distinct decisions. We do not apply a clinical review cadence to every AI question.
6. [Crossref, version control, sections 1–3](https://www.crossref.org/documentation/principles-practices/best-practices/versioning/) and [Crossmark limits](https://www.crossref.org/services/crossmark/). Record formal relationships and substantive notices separately; check the publisher too. Absence of a registered notice is not proof of currency.

## Human and agent continuity

7. [Teevan et al., The Perfect Search Engine Is Not Enough, CHI 2004](https://people.csail.mit.edu/teevan/work/publications/papers/chi04.pdf). Context and incremental navigation helped explain how this small group found information. [Whittaker et al., Am I wasting my time organizing email?, CHI 2011, abstract](https://research.ibm.com/publications/am-i-wasting-my-time-organizing-email-a-study-of-email-refinding) challenges elaborate filing as a default. Different populations and tasks. Offer both direct search and recognizable routes; measure effort here.
8. [Wu et al., LongMemEval, ICLR 2025, task definitions](https://arxiv.org/abs/2410.10813). Evaluate extraction, cross-session reasoning, temporal order, updates and abstention separately. [MemoryArena, abstract](https://arxiv.org/abs/2602.16313) motivates checking subsequent action as distinct from recall. Neither validates this archive.
9. [Liu et al., Lost in the Middle, abstract and experiments](https://arxiv.org/abs/2307.03172). Relevant information's position affected performance on the tested tasks. This motivates a small task packet with explicit lookup, not a universal word limit.
10. [Wilkinson et al., FAIR Guiding Principles, Box 2](https://doi.org/10.1038/sdata.2016.18) and [W3C PROV-DM, §§2 and 5](https://www.w3.org/TR/prov-dm/). Persistent identification, metadata, qualified relationships and provenance motivate keeping entities, actions and responsibility distinct. Local IDs are not globally resolvable identifiers; these files do not claim formal conformance.
11. [NDSA Levels of Digital Preservation](https://www.ndsa.org/activities/levels-of-digital-preservation/) and [RFC 8493, §3, complete versus valid](https://www.rfc-editor.org/rfc/rfc8493.html#section-3). Check inventory completeness and file integrity separately, then open and use the restored records. The library is not a packaged BagIt archive.

## Queue and recovery

12. [Amazon Builders' Library, Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/) and [Google SRE, Handling Overload](https://sre.google/sre-book/handling-overload/). Limit admitted processing and observe backlog. For research, defer costly work rather than discard ideas. These are operational engineering references, not evidence of human benefit.
13. [Amazon Builders' Library, Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/). Preserve request identity, distinguish late arrivals and changed intent. The batch manifest, coordinator and reserved-slot policy are our proposed adaptations.
14. [Lexideck Dovetail, pinned review and direct references](DOVETAIL.md). Source-level workflow review. Original scripts were not installed or run; a method description is not a performance result.

## How this edition was prepared

AI assistants helped draft the text, search public sources, challenge recommendations and run synthetic calculations. The methods and scores reported by authors are not independent replications. Some sources were accessible only at abstract level. The library has not undergone an independent human effectiveness study.

We compared staged and iterative review, direct reading and retrieval, individual and team investigation, matching and changing environments, and fixed versus evolving knowledge. Search terms included “context dependent memory replication,” “retrieval augmented generation or long context,” “considering the opposite,” “scaling agent systems” and “forward transfer backward transfer.” We favored original research, official specifications and contradictory findings. We do not have an exhaustive record of excluded search results.

Each new guide links the evidence closest to its recommendations: [team design](METHOD.md), [panel limitations](REVIEW.md), [retrieval comparisons](CONTEXT.md), [fixation](CHANGE.md), [knowledge organization](ARCHITECTURE.md), [measurement](MEASUREMENT.md) and [transmission](TRANSFER.md). Report a wrong citation or omitted condition through [the correction process](CONTRIBUTING.md).
