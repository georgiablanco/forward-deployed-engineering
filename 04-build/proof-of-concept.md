# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: SUBSIDIARY_REVENUE_SHARE = 20, from credit-policy.md rule 2: "more than 20% of revenue"  RELATED_PARTY_AMOUNT = 250000, from credit-policy.md rule 3: "above $250,000"  RELATED_PARTY_OWNERSHIP = 30, from credit-policy.md rule 3: "owns 30% or more"

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| kestrel | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

3 of 3 cases pass.

Slowest case: 66s.

## The one failure you fixed

- Case and eval that failed: harbor, Blockers
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: The Why list said "expected but not found: related-party". The trace showed find_blockers.py ran but did not add a related-party blocker. Line 25 of find_blockers.py had RELATED_PARTY_OWNERSHIP set to 31, but credit-policy.md rule 3 says "30% or more", which includes exactly 30%. Lina Ortega owns exactly 30% of Ortega Freight.
- The one change you made: Changed RELATED_PARTY_OWNERSHIP from 31 to 30 in 04-build/harness/find_blockers.py line 25.
- What happened when you reran every case: They all passed

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: Most likely: "Needs a person: the use of the remaining proceeds is not stated. No person is named to get this information." Why Elena would question it: The increase is $3.4 million ($4.2M minus $800K). Only $600K is explained. The memo flags the gap but says nobody is named to chase it. Elena would ask: why is Priya not assigned to get this from Marcus before committee? Also questionable: "Person: Lina Ortega, a director" Why: The memo calls Lina "a director" but does not say of which company. The Screen match says she is a director of Harbor & Co, and Atlas says she owns 30% of Ortega Freight. Elena might ask: director of what, exactly?

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? 3 of 3 pass. I would not fully trust Harbor yet because the memo does not assign anyone to clarify the remaining $2.8 million of proceeds, and "director" does not say which company Lina Ortega directs.
