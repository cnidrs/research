# Should the AI read everything or search first?

**Search to find the right material. Read enough of it together to understand the argument. Go back for what doesn't fit.** One model can use all three strategies during the same investigation.

## Think of a library and a desk

- **Long context** is a large desk. The model can consider a substantial amount of text at once. If the task is to compare a paper's assumptions, exceptions and conclusion, put the whole paper and its correction on the desk when they fit.
- **Retrieval-augmented generation (RAG)** is a librarian selecting material for the desk. Search may use literal words, semantic similarity, structured filters or a combination. The model answers using the retrieved material. A missing exception can make a fluent answer wrong.
- **Agentic search** means the reader can search again. A search for a result finds a table. Its footnote points to an exclusion, so the reader searches for the exclusion and the revised analysis. `grep` is a literal text-search tool the agent can use. It's not a rival kind of model.

**“Sufficiently resourced” is not a model class.** In a full-context comparison the system needs a suitable model, space for the evidence plus instructions and answer, and enough processing time and memory to read it. A large advertised window does not guarantee that the right fact is noticed. None of this means uploading an unrestricted archive.

## Why both approaches exist

The [2020 RAG paper](https://arxiv.org/abs/2005.11401) combined a generator with a searchable external collection. It addressed updating knowledge and tracing answers as well as access to large collections. Later models made it practical to read much larger bodies of material directly. [Gemini 1.5 Pro](https://arxiv.org/abs/2403.05530), GPT-4o and GPT-3.5 Turbo were examples in [Li et al., 2024](https://arxiv.org/abs/2407.16833). Those are historical study examples, not recommendations to buy a particular model.

That comparison favored full context **on average** under its settings. In [§§3.2–3.3 and Table 1](https://arxiv.org/pdf/2407.16833#page=3), the default retrieval comparison used five chunks of 300 words each. On two particularly long tasks the smaller-window model did better with retrieval. The paper also proposed a hybrid. It did not prove that reading everything beats every retrieval system or a searching agent.

## Same model, different winner

[Guo et al., ACL Findings 2026, Table 1](https://aclanthology.org/2026.findings-acl.2097.pdf#page=4) compared full context with a basic retrieval strategy using GPT-4o mini. Higher F1 means better answer overlap with the reference in these tasks, not necessarily better reasoning.

| Task | Full context | Retrieval | What to investigate |
|---|---:|---:|---|
| NarrativeQA, long stories | **33.62** | 29.68 | Splitting the story can separate cause and consequence. |
| 2WikiMQA, linked facts | 55.37 | **61.45** | Selecting a few passages can remove distractions. |

These are published scores, not local replications. Changing retrieval quality, evidence order or the model can change the comparison. [Lost in the Middle](https://arxiv.org/abs/2307.03172) tests placement effects. [Stronger Baselines for Retrieval-Augmented Generation with Long-Context Language Models](https://aclanthology.org/2025.emnlp-main.1656/) tests reading retrieved passages in their original order. Compare strong alternatives, not a weak search system against an ideal reader.

## How to choose

| What you're doing | Start with | Escalate when |
|---|---|---|
| Check an exact ID, quotation or revision | Direct lookup or text search | A neighboring qualifier or correction changes the meaning |
| Understand a connected argument | Whole permitted document, figures and relevant supplement | The argument relies on another paper or omitted method |
| Find unfamiliar language across thousands of papers | Lexical and semantic candidates, citation links | A known relevant control is missing or evidence conflicts |
| Trace a claim with several dependencies | Iterative search plus explicit source links | The scope or versions don't match; stop if unresolved |
| Compare competing theories | Separate evidence searches, then read the strongest complete cases together | The joint packet cannot fit; split by claim with shared definitions |

Before relying on the result, check whether the decisive evidence was **available**, **retrieved**, **interpreted correctly** and **applied**. These are different failure points. Record gaps, not just successful searches.

For a local comparison, freeze questions and source versions. Give each approach the same permitted corpus, model, answer space and deadline. Compare direct text search, ranked retrieval, source-ordered retrieval, full context where feasible, and iterative search. Record truncation, inaccessible sources, unsupported answers, correct abstentions, final decisions, working space, transfers between agents, time and repair effort. Full context that didn't fit is **infeasible**, not an accurate full-context trial. Do not select by token price.
