# Reusable forms

**[Start with the one-page worksheet](start.md).** You can leave the technical records below to a coordinator. Work in a separate private space, not a public issue or this checkout.

Use only the record needed for the current stage. Replace angle-bracket fields. These examples describe the manual format; no validator or background process is installed. Schema 1 uses UTC ISO 8601 timestamps, one-based ordinals, nonnegative counts, `null` for unknown values with a reason, and never a guessed zero.

| When | Form |
|---|---|
| Save a new submission | [Inbox](../inbox/README.md), then manifest and receipt below |
| Admit a question | [Question and current handoff](question.md) |
| Commission a search | [Search plan and log](search.md) · [Worker packet](assignment.md) |
| Record what was found | [Source, study and claim](evidence.md) |
| Pass work on | [Handoff section](question.md#current-card) and accepted event |

### Manifest

```json
{"schema":1,"batch":"<B>","key":"<sender-key>","captured_at":"<UTC>","expected":null,"unknown_reason":"<if no sender count>","split":"ordered nonblank lines","sha256":"<64 hex characters>","input":"input.txt"}
```

### Receipt and disposition

```jsonl
{"schema":1,"id":"<B>:event:1","type":"received","at":"<UTC>","actor":"<writer>","item":"<B>:1","basis":"input.txt:1"}
{"schema":1,"id":"<B>:event:2","type":"linked","at":"<UTC>","actor":"<writer>","item":"<B>:1","questions":["<Q>@v001"],"basis":"<identity check and reason>","previous":"<B>:event:1"}
```

Here `item` is an input coordinate, not an event. `id` is an event in the receipt stream. Never join them by their numeric suffix. Use events in stream order; only a disposition with a matching item and predecessor may replace its earlier state.

### Queue event

```json
{"schema":1,"id":"queue:<sequence>","type":"claimed","at":"<UTC>","actor":"<coordinator>","subject":"<Q>@v001","job":"<J>","stage":"<depth>","window":"<cutoff>","lane":"<lane>","dispatch":1,"attempt":1,"worker":"<assignee>","expires":"<UTC>","input":"<fingerprint>","basis":"<ready event>","run":"<R>"}
```

These numeric fields illustrate the first claim. On return, add the receipt key, output digest, checkpoint, coverage and active assignment reference. On hold, specify why, who resolves it and review time. A missing required field holds the transition. The queue event sequence is global; dispatch counts are per lane.

### Question event

```json
{"schema":1,"id":"<Q>:1","type":"<opened|assessed|corrected|reopened|superseded>","at":"<UTC>","actor":"<role>","subject":"<Q>@v001","basis":"<relative record or permitted reference>","change":"<what changed and why>","next":"<allowed action or stop>"}
```

For affected claims include exact version references, support and contrary links. Never infer an authorization from a finding. Record a decision with its owner, date, exact scope and permitted evidence separately.
