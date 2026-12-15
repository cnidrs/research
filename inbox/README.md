# Save first, organize later

**Your notebook belongs outside a public checkout.** Save one thought in your own words or use [the short worksheet](../templates/start.md). Keep rough sketches, voice recordings, locations, private correspondence and restricted sources in approved private storage. Do not submit them to a public issue, pull request or Git history.

For batch intake, use a separate private workspace. Create a UTF-8 `.txt` file named `YYYY-MM-DD-your-batch-key.txt`. Use a new key for each batch. Add one thought or reference per nonblank line, including any conditions. A title without a URL is fine. A local copy of a public project is not a private archive.

Record the original before paraphrasing. Keep an assistant's interpretation and its assumptions in a separate field. If a spatial relation, physical constraint, deadline or exception is uncertain, show the proposed interpretation and ask the author to correct the consequential difference. Do not infer consent to publish from a corrected summary.

**Before submitting**, save the file, note the expected nonblank count, and keep it unchanged until acknowledged. An agent can do the filing below. For multiline items use a separate permitted artifact plus one reference per line. Reuse the same key when asking about the same submission. If you can't tell whether a submission succeeded, look for the receipt first.

## Coordinator procedure

1. Check batch key against existing manifests. Preserve the exact approved file under `YYYY/MM/B-…/input.txt` and write `manifest.json` with schema, batch ID, key, capture time, expected count, ordered split rule and SHA-256 of the original **bytes**. Retain the submitted original; never silently modify input or publish it. Use byte-preserving storage for hashed files. If permission is unclear, stop before retaining sensitive data.
2. Assign ordinals starting at one, counting only nonblank lines in order. Preserve repeated lines as separate occurrences. For each position record `received` in `receipts.jsonl` once with ID and locator. Same key and same bytes: reuse the batch, resume only missing positions. Same key and different bytes: stop and request a new key or explicit correction. Never infer identity solely from content.
3. Compare the sender count, parsed positions and unique receipts. Report `incomplete` with missing/extra positions on disagreement. If no sender count exists, say **received file only; upstream completeness unknown**. Reconcile ambiguous splits with the submitter. Only acknowledge the positions actually stored. Send the batch ID, status, count, exceptions and path back in the conversation.
4. During triage append a disposition per position: `new`, `linked`, `ambiguous`, `deferred` or `out of scope`, with reason, question IDs where available and owner/review date for open exceptions. A changed disposition points to its predecessor, never erases it. Check sibling positions and all clauses before closing the batch. No unattended processing is enabled.

[Blank record shapes](../templates/README.md) · [Queue](../QUEUE.md) · [Synthetic example](../examples/README.md)
