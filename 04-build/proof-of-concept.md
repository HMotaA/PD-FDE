<!-- save-to: 04-build/proof-of-concept.md | commit: Build and test the Harbor harness. -->
# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: line 23 SUBSIDIARY_REVENUE_SHARE = 0.20 (rule 2, "more than 20% of revenue"),  line 24 RELATED_PARTY_AMOUNT = 250000 (rule 3, "above $250,000"),  line 25 RELATED_PARTY_OWNERSHIP = 0.30 (rule 3, "30% or more").

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.

## Why

- **harbor**: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- **kestrel**: Blockers: expected but not found: missing-document; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.

Slowest case: 24s.

## The one failure you fixed

- Case and eval that failed: Harbor and Blockers
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: 04-build/evals/results.md line 15: "harbor: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped." The run summary's "blockers" list holds only wrong-entity and screen-open, while the saved answer (lines 6-7) names both missing blockers, so the model was right and the code rules never ran.
- The one change you made: line 23 SUBSIDIARY_REVENUE_SHARE = 0.20 (rule 2, "more than 20% of revenue"),  line 24 RELATED_PARTY_AMOUNT = 250000 (rule 3, "above $250,000"),  line 25 RELATED_PARTY_OWNERSHIP = 0.30 (rule 3, "30% or more").
- What happened when you reran every case:
- | Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result | |---|---|---|---|---|---|---|---|---| | harbor | pass | pass | pass | pass | pass | pass | pass | **PASS** | | kestrel | pass | pass | pass | pass | pass | pass | pass | **PASS** | | copperline | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** | 2 of 3 cases pass. ## Why - **copperline**: Blockers: found but not expected: related-party. Slowest case: 22s.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: The policy numbers are made up. The draft cites "policy 7", "policies 18 and 19", "policy 6" and so on, but the credit policy only has rules 1 to 5. It even says policy 4 is about related parties, and that's actually the signature rule. Elena owns the policy reading, so once she sees one fake citation she won't trust the others.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? 3 of 3, since all evals are ok
