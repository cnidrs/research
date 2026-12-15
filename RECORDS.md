# Records that survive a change of reader

Separate **what arrived**, **what we asked**, **what a source reported**, **what we concluded**, and **what we decided to do**. A correction to one of these is not permission to rewrite the others. The design adapts [FAIR, PROV, Cochrane and Crossref](SOURCES.md) to a local library.

## Smallest useful record

The paths below describe a **private working library**, not a checklist of directories to add to a public repository. Publish only deliberately prepared, reviewed examples. See [storage boundaries](ARCHITECTURE.md#storage-and-growth).

Capture the original wording or an authorized pointer, receipt key and date first. No abstract, taxonomy or hypothesis required. Add detail at triage, not at the moment an idea occurs. A hundred lines need not become a hundred directories.

The one coordinator allocates permanent IDs at acceptance. Format `TYPE-YYYY-NNNNNN` uses the UTC creation year and a never-reused serial per type and year. Check the existing maximum under exclusive ownership; never fill holes. Split input is `B-YYYY-NNNNNN:ordinal`, independent of any later task. Store the sender's stable retry key separately. Use fixed-width lowercase `v001`, `v002` for revisions, assigned in order. External workers propose local labels only. IDs do not change when a title, topic or owner changes.

| Home (create only when needed) | Identity and purpose |
|---|---|
| `inbox/YYYY/MM/B-…/` | Batch `B`, original authorized lines or references, manifest, ordinal receipts. Keep input separate from interpretations. |
| `questions/YYYY/Q-…/` | `Q` is a question or hypothesis. Keep `v001.md`, subsequent immutable revisions, `events.jsonl` and one derived `current.md`. Include original language, aliases, neighboring topics and discriminating outcome. |
| `works/YYYY/W-…/` | `W` groups related reports of a work. `P` identifies a report; `P@v…` a specific retrieved version. Store title, authors, venue, review status, DOI or other locator, date, digest if possible, access and update checks. |
| `studies/YYYY/S-…/` | `S` is an underlying study, not an article. `D` identifies a dataset, cohort, benchmark or sample version in `datasets/YYYY/D-…/`. Link subsets and overlap. |
| `claims/YYYY/C-…/` | `C` is a scoped proposition. Each assessment names exact source versions and locations, contrary findings, dependencies, alternatives and uncertainty. `C@v…` binds a particular assessment. |
| `runs/YYYY/MM/R-…/` | `R` is one investigation or update of a question revision. Preserve the brief, query log, returned IDs, exclusions, coverage, decisions, handoff and permitted evidence references. |
| `queue/YYYY/MM/` | Job `J` refers to an explicit scope and stage. Dated event shards in coordinator order. Attempts are `J:attempt`. See [queue](QUEUE.md). |
| `subjects/`, `DESK.md`, `current.md` | Rebuildable navigation, not new evidence. Use link text that states the question and revision, and words for status, not color alone. |

Use one UTF-8 JSON object per line in event logs; one final newline; no multiline objects. Markdown is for human explanations and stable links. Paths are relative to the library. Record schema number, UTC recorded time, effective date if different, actor, unique event ID, subject revision, event type and basis. Unknown dates stay unknown. See [record shapes](templates/README.md). Event IDs are scoped to a stream, such as `Q-2026-000001:1`. Never compare stream-local numbers globally.

## Identity rules

1. **One idea can yield several questions.** Link every resulting question to the original ordinal, including qualifications. Several captures may point to one identical question. `related` is not `duplicate`. If in doubt keep both. Record who made a link, basis, date and how to undo it.
2. **A wording clarification** keeps the question ID and adds a revision. A different population, comparator, outcome or meaning needs a new question linked by `refines` or `contrasts` if it can stand alongside the old one. For a replacement, state `supersedes` explicitly. Preserve original search scope and aliases per version.
3. **A DOI is not a study ID.** Preserve raw identifiers and source-specific spellings. Trim known resolver prefixes for comparison, use DOI case-insensitive matching, retain original version suffixes. Title, author or embedding similarity only generates candidates. Check edition, methods, identifiers and links before grouping preprint and publication. One report can contain several studies; one study can have multiple reports. An analysis of the same data is not fresh sampling.
4. **Independence depends on the claim.** Track shared data, authors, methods, judge, benchmark split and citation chain. Record `independent`, `overlap`, `dependent` or `unknown` with basis and dimension. Report separate counts for reports, studies and verified independent groups. Unknown overlap never improves corroboration.
5. **Historical labels need namespaces.** Keep `(origin, run, local label)` for each old `C4` or `S1`, plus exact statement and source pointer. Link to global IDs after verification. Keep both citation occurrences even if the URL matches. Never silently backdate a snapshot or import previous conclusions as decisions.

## A correction is an event

Keep the old state readable as of its date. Record the notice, identity, exact affected version, effective date, discovery date and issuer. Check the publisher and correction notices; missing metadata is not a clean bill of health. Distinguish a new edition, correction, expression of concern, withdrawal and retraction.

1. Mark the affected evidence under review immediately. A retracted result is not positive support for a current claim. A notice does not prove the opposite.
2. Follow **reverse links** from that version through observations, claims, derived claims, syntheses and handoffs. Mark every reachable dependent `needs review` once, tracking visited IDs. If links are incomplete, hold the affected topic and search for unlinked citations. Do not display a stale verdict as current.
3. Reassess from independent surviving evidence outward. A loop of mutual citation cannot restore support. Record the replacement verdict and reasons even if unchanged. Restore only the covered scope. Notify the responsible reader via the desk, not an unsolicited outbound message.
4. Keep historical views dated and clearly distinguish corrected knowledge from what was known then. Evidence never changes product authority by itself.

## Handoff and preservation

- A short card answers: **What is being asked? What stands now? What changed? Which exception matters? What is the next permitted action, for whom?** Include exact revision, last applied event, last source check and links. Regenerate from eligible records, not repeated summaries. Prioritize binding constraints over recency. Overflow links must be explicit.
- Keep Git limited to material safe to retain throughout its history. If an item might require erasure, store it outside Git with the appropriate controls, or do not collect it. Metadata and queries can also be sensitive. No public queries containing private text. Evidence storage must respect license and access; a digest proves neither availability nor permission. A public identifier can remain useful when the text is unavailable.
- On revoked access, stop serving affected material, including quotes in indexes, summaries, exports and caches. Restrict the affected copy, record a non-sensitive tombstone where allowed and escalate remediation to its owner. A no-match is **not** proof of deletion. Do not rewrite shared history on your own.
- **Proposed preservation schedule, not configured:** responsible curator checks daily changes against a protected inventory, keeps separate encrypted copies including one independently recoverable off-site, and verifies transfer hashes. Monthly, check integrity, links, unreadable formats and unexplained inventory gaps. Quarterly, restore an isolated copy without the original agent or search provider; compare file list, sizes and SHA-256 against a separately kept manifest. Open text, parse records, rebuild views and follow a sample question to its exact evidence and dissent. Log failures, elapsed time and repair. Inject a missing and an altered test file to prove detection.
- Restore offline. Recheck **current** rights, expiry, withdrawals and deletion duties independently of the backup before releasing anything. If uncertain, deny access. Preserve format definitions, allowed source files, identifiers, migrations and relations in portable exports. Test a migration on a copy with counts and representative lookups before adoption. Git history on one disk is not a backup.
