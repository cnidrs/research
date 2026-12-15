# A queue that remembers what is waiting

**Capture is never a request to spend a research budget.** One person or coordinating agent can operate these rules manually. The durable records belong to the library; replacing a process must not erase accepted work. Automated enforcement and continuous workers are future work.

## Start manually

1. Use the [inbox](inbox/README.md) and reconcile every submitted position. Triage the oldest incomplete batch first. Split distinct questions without separating a statement from its exceptions.
2. Search the library. Link a true repeat to its question with the new wording preserved. A repeat of an unresolved question stays associated with that open obligation. Related questions stay separate. A paper may supply evidence for several questions without becoming several downloads.
3. Record all distinct demand, including unapproved and deferred work. Create one job per **question revision, depth and update window** selected for work. Check for an active or already covered scope before creating another. See [blank event and receipt shapes](templates/README.md).
4. With one designated writer, take **one** bounded job at a time until resources and authority are agreed. Record the claim before handing it out. Readers may work on different packets, but only the coordinator accepts their proposals.
5. At closure reconcile the run, update the current question card, link the next obligation and refresh the [desk](DESK.md). Never use an agent's final sentence as a completion receipt.

## What counts as progress

Keep three separate views. **Intake** counts submitted positions, received, missing, ambiguous and linked. **Demand** counts distinct questions still awaiting their requested depth. **Work** counts jobs, attempts and outcomes by stage. A link, a search hit and a retry are not completed investigations. A completed map doesn't pay off a promised deep review. An unresolved verdict with properly completed scope may finish a review.

### Capacity before promises

An illustrative day, not an observation: **120** recorded ideas, **20** confirmed repeat links accounting for no new demand, **100** distinct deep requests, **8** completed deep reviews, no other exits. The waiting population grows by **92 per day**, or **33,580 after 365 days** starting empty. With no duplicates the same capacity leaves **40,880**. See [simulation and assumptions](VERIFICATION.md).

Use `new backlog = previous + new distinct demand + reopened − finished − explicitly retired`. A deferred question stays in backlog. Track retirement as its own decision, never a research success. Break even in the example requires 100 completions/day. Clearing an existing backlog requires surplus service. Actual effort varies: measure analyst minutes, wall time, failures, searches, human review and resource cost by depth, not just jobs.

One combined search can serve several related questions **only** if its scope matches and each question receives its own coverage and disposition. Reuse verified study records and search deltas. When arrivals outrun completions, show the gap and oldest waiting date. Offer more capacity, broader shared maps, or explicit changes of depth to the owner. Never hide the gap by dropping old ideas, calling triage research or starting unbounded agents.

## State and selection

`waiting` means captured demand without current admission. A named budget, allowed sources, completion rule, owner and input revision make a job eligible for `ready`. `claimed` reserves one attempt. `review` means a durable proposal awaits checking. `done` means the declared scope passed and its evidence is linked.

- `delayed` waits for a dated retry. `blocked` needs a reason, accountable owner, next review and unblock condition. `retired` needs explicit rationale and authority. `superseded` points to the replacement; keep the original. Never silently expire an idea.
- Separate a **capture/triage budget** from deep work, review, updates and maintenance. Show the oldest waiting **and** oldest ready job; a selection rule cannot help items never admitted. Each weekly review examines the oldest unadmitted items and blocked dates. Alert on absent owners and growing review queues. A missed review remains overdue.
- Proposed starting rule **within a funded lane**: sort by explicit owner priority (urgent, ordinary), then ready sequence, then job ID. On every fourth committed dispatch take the oldest eligible by ready sequence regardless of priority. Keep the counter per lane across restarts. Include normal, low-interest and older work. At each service cycle give every funded nonempty lane a turn before giving a second turn to any. Unfunded lanes remain visible.
- Preserve original capture time for age reporting; a retry gets a fresh ready sequence at the tail. No later arrival jumps ahead in the reserved order. Under continuous eligibility, finite predecessors and continuing dispatch, an item with `k` ahead receives an attempt within `4 × (k + 1)` committed starts in that lane: each reserved turn consumes one predecessor or the item. This is not a wall-clock or completion guarantee.

## Recovery contract for future automation

These are required behaviors, **not features of files or Git**. Until exclusive coordination and durable conditional updates are demonstrated, do not run concurrent dispatchers.

| Event | Required behavior |
|---|---|
| Start | Enforce per-lane work-in-progress, cost, time, access and review limits. In one durable change check `ready`, allocate monotonic dispatch sequence and attempt generation, record job/version, input revision, actor, expiry and checkpoint, then release work. |
| Progress | Persist completed source IDs, failures, last query/cursor, remaining leads, budget left and next safe step. Renew only the active generation before expiry. If the coordinator cannot confirm ownership, pause. |
| Retry | Reconcile existing evidence and any external effects first. On transient failure use a bounded delayed retry with backoff and jitter. Proposed default: at most three attempts per job before visible human review. Never retry denial, withdrawn evidence or ambiguous authorization automatically. |
| Return | Accept once only if current question revision, input fingerprint, active job, unexpired generation and receipt key match. Same key plus identical content returns the original result. Same key plus different content is a conflict. Store late proposals as historical leads if permitted; they cannot close current work. |
| Review | Confirm scope, sources, contradictions, known omissions and method. Record a dated decision with the exact accepted artifact. A review backlog counts against admission. Partial coverage gets a resumable checkpoint, not a completed deep investigation. |
| Crash | Replay committed events in order; verify contiguous sequences, latest valid state and receipt keys. On duplicates with changed content, gaps or a partial last line stop that stream and recover the last verified prefix. Rebuild views. Reconcile expired claims before requeue. Do not rerun work merely because a reply was lost. |
| New evidence | Follow [correction rules](RECORDS.md). Issue a new scoped job, preserving the old attempt and its actual conclusion. |

**Stop dispatch**, not capture, if spending or access is unclear, ownership conflicts, records fail reconciliation, the downstream review limit is full, or the owner pauses. If storage itself is unsafe, do not acknowledge a save. A grant to research is not a grant to publish, purchase, enroll participants or deploy.

## How to decide whether to automate

Daily digest: received/missing, confirmed repeats, distinct waiting by depth, oldest age, accepted outputs, repeated failures, overdue checks and owner decisions. Weekly: compare inflow and completion, triage time, age distribution by topic, invalid merges, review burden and recovery errors. Show missing data as unknown. Prefer one digest to one interruption per capture.

Use a rebuildable local index when measured lookups miss the agreed target. Move the **coordination** layer to transactional storage before any competing writers, or when manual reconciliation is unreliable. Keep the portable export, record identities and independent restore checks. Compare against manual operation on the same workload first. [Research basis](SOURCES.md#queue-and-recovery).
