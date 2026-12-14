# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Decompose the Harbor workflow.`

## Discovery

### Process map

How Priya worked the file, 12 to 16 October 2026, in the order she did it. Source: `marlow/shadow/priya-shadow-transcript.md`, checked against the records.

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 1. Opens Marcus's request email (Mon) | Priya | Mail | Nothing | Priya |
| 2. Tells Dana "Straight increase." | Priya | Chat | Nothing in a record. It sets Dana's expectation. | Priya |
| 3. Reads the client record: owner, last meeting note, former name row | Priya | Atlas | Nothing | Priya, as relationship owner |
| 4. Re-reads the email, does not ask who the logistics company is | Priya | Mail | Nothing | Priya |
| 5. Reads the covenant table: 2024 Q3 breach flag still open (Tue) | Priya | Ledger | Nothing. The flag only clears when a waiver is attached to FAC-1844 in the Harbor & Co folder. | Priya reads. Sam's team owns Ledger bookings. |
| 6. Searches Vault for "Harbor & Co": agreement and parent financials, no waiver | Priya | Vault | Nothing | Priya |
| 7. Elena asks where the waiver is | Elena | Chat | Nothing | Elena, for returning a memo that breaks policy |
| 8. Searches Vault for "Harbor Logistics": finds the 12 November 2024 waiver | Priya | Vault | Nothing | Priya |
| 9. Points at "Move to…", does not click, says she is not sure she is allowed | Priya | Vault | Nothing. The letter stays in the wrong folder. | No owner named in the records. Open question. |
| 10. Reads case NS-4491: status `review`, match "L. Ortega Trading" (Wed) | Priya | Screen | Nothing | Northline owns the decision. Elena clears. |
| 11. Takes Lina's call: different Ortega, "note it and move on" | Priya, Lina | Phone | Nothing in a system | Elena owns the `review` |
| 12. Types into her own notes: Lina owns 30% of Ortega Freight, and "Screen NS-4491: different Ortega per Lina. Noted," | Priya | Notes, "Harbor memo · draft points" | Her private draft points only | Priya |
| 13. Asks Elena: OK to note that in the memo and move on? | Priya | Chat | Nothing | Priya asks. Elena decides. |
| 14. Elena replies: "You do not clear reviews. I do. And I do it in Northline's tool, not in your memo." | Elena | Chat | Nothing. Status stays `review`. | Elena |
| 15. Deletes the "Noted," line from her notes | Priya | Notes | Removes the unsupported line | Priya |
| 16. Reads the email properly: $600k of the increase to Ortega Freight. Unsure it belongs in the memo. | Priya | Mail | Nothing | Priya signs the memo. Related party disclosure is in credit policy item 3. |
| 17. Opens the parent financials attachment, finds footnote 7: Harbor Components Ltd is 34% of revenue (Thu) | Priya | Mail attachment (PDF) | Nothing | Priya |
| 18. Searches Vault for "Harbor Components": nothing | Priya | Vault | Nothing | Priya |
| 19. Emails Marcus for the subsidiary pack. No reply by 18:05. | Priya, Marcus | Mail | A request only | Priya to chase. Marcus to supply. |
| 20. Copies last year's annual review into a staging draft (Fri). Risk section still says "The waiver is on file." | Priya | Memo | Creates a draft that carries stale text | Priya signs |
| 21. Checks Screen again: still `review` | Priya | Screen | Nothing | Elena |
| 22. Searches Vault for "Harbor Components" again: still nothing | Priya | Vault | Nothing | Priya |
| 23. Checks the calendar: committee Thursday 22 October, Harbor slot requested, not confirmed | Priya | Calendar | Nothing | Dana gives the slot, per Priya |
| 24. Looks at the draft, about six hours in, expects a return from Elena | Priya | Memo | Nothing | Priya |

Of 24 steps, only step 20 changes a record. The waiver folder, the Screen status, the subsidiary pack and the related-party section are all unchanged at the end of the week.

### One gap I checked

File paths: `marlow/cases/harbor-request.md`, `marlow/policy/credit-policy.md`, `marlow/cast.md`.

Priya wrote "Straight increase." to Dana (step 2). The records disagree.

- `harbor-request.md` says: "About $600,000 of the new limit will pay Ortega Freight for the inbound season."
- `credit-policy.md`, item 3, says: "Use of proceeds paid to a related party above $250,000 is disclosed in its own section of the memo... A related party includes a director who owns 30% or more of the payee."
- `cast.md` says Lina Ortega is a "Director, Harbor & Co" and "Also owns 30% of Ortega Freight."

Verdict: real gap. $600,000 is above $250,000 and Lina is a director who owns 30% of the payee, so the memo needs a related party section. It is not a straight increase.

### What my sketch missed

- Moving the waiver letter into the right Vault folder is done by a person. The sketch gives the check to `vault.lookup`, which only reports the path. Priya stopped at "Move to…" because she did not know whether she was allowed.
- The related party was found by a person: she re-read the email and took a phone call from Lina. Atlas has nothing on Ortega Freight, so the sketch's related party check has no system to read.
- The 34% subsidiary is in a footnote of a PDF. A person read it. Atlas lists the subsidiary but holds none of its accounts.
- Waiting on Marcus for the subsidiary pack is a step with no owner of the delay. The sketch has no step for chasing the client.
- Marcus and Lina both push to treat the Screen match as clear. Elena stops it in chat while Priya is still drafting, not after the memo is sent.
- Priya starts the memo by copying last year's file, which carries "The waiver is on file" forward. The sketch has the system drafting from the check results.
- Priya keeps working notes outside every system (Notes, a phone call). The sketch does not show them.
- The committee slot depends on Dana, and the sketch's clock stops when Priya signs.

## Steps

| Step | Mark | Why |
|---|---|---|
| 1. Opens Marcus's request email | Automate | AI agent. The email is free text and has to be turned into amount, payee and claims. |
| 2. Tells Dana "Straight increase." | Delete | Nothing in the file changes without it. It only set Dana's expectation. |
| 3. Reads the client record | Automate | Plain code. It is a fixed read, `atlas.read`. |
| 4. Re-reads the email | Delete | It repeats step 1. It only existed because the first read missed the Ortega Freight line. |
| 5. Reads the covenant table | Automate | Plain code. It is a fixed read, `ledger.read`. |
| 6. Searches Vault for "Harbor & Co" | Automate | Plain code. It is a fixed lookup, `vault.lookup`. |
| 7. Elena asks where the waiver is | Human | It is Elena's review and her decision. |
| 8. Searches Vault for "Harbor Logistics" | Automate | Plain code. It is the same lookup under the old name. |
| 9. Considers moving the waiver letter | Human | A move changes a record and is hard to undo. No tool moves files, and no record names who may do it. |
| 10. Reads Screen case NS-4491 | Automate | Plain code. It is a fixed read, `screen.status`. |
| 11. Takes Lina's call | Human | It is the only source of the 30% fact, and the caller is an interested party. |
| 12. Types Lina's account into her own notes | Delete | These are scratch notes, and the memo is unaffected. |
| 13. Asks Elena if she can note it in the memo | Delete | `screen-rules.md` already answers it: "Do not write 'noted' or 'accepted'." |
| 14. Elena replies | Delete | It only exists because of step 13. Clearing a review is Elena's real step, and it never happened in this week. |
| 15. Deletes the "Noted," line | Delete | It only undoes step 12. |
| 16. Reads the email properly for use of proceeds | Automate | AI agent. It needs judgment to spot payee and amount. Priya's sign-off stays at step 24. |
| 17. Reads footnote 7 of the parent financials | Automate | AI agent. PDF layout varies and it has to read the 34% from the footnote. |
| 18. Searches Vault for "Harbor Components" | Automate | Plain code. It is a fixed lookup. |
| 19. Emails Marcus for the subsidiary pack | Human | Sent email can't be unsent. The pilot has no email tool. |
| 20. Copies last year's file into a draft | Automate | AI agent for the narrative, with the check results shown. It builds from current checks, not last year's text. Priya still writes the recommendation. |
| 21. Re-checks Screen on Friday | Automate | Plain code. It is the same read as step 10, rerun before sending. |
| 22. Re-searches Vault for "Harbor Components" | Automate | Plain code. It is the same lookup as step 18, rerun before sending. |
| 23. Checks the calendar for the committee slot | Human | Dana decides the slot. |
| 24. Reviews the draft and signs | Human | Policy item 4: "A draft is not a signature." Priya is accountable. |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| 1. Opens Marcus's request email | | | | | | _____ |
| 3. Reads the client record | | | | | | _____ |
| 5. Reads the covenant table | | | | | | _____ |
| 6. Searches Vault for "Harbor & Co" | | | | | | _____ |
| 8. Searches Vault for "Harbor Logistics" | | | | | | _____ |
| 10. Reads Screen case NS-4491 | | | | | | _____ |
| 16. Reads the email properly for use of proceeds | | | | | | _____ |
| 17. Reads footnote 7 of the parent financials | | | | | | _____ |
| 18. Searches Vault for "Harbor Components" | | | | | | _____ |
| 20. Copies last year's file into a draft | | | | | | _____ |
| 21. Re-checks Screen on Friday | | | | | | _____ |
| 22. Re-searches Vault for "Harbor Components" | | | | | | _____ |

## The step to build first

Step 6: Searches Vault for "Harbor & Co".

Why: it covers the two largest return reasons in the desk sample, a missing source document (14 of 30 returned files) and a Vault document under the wrong legal entity (9 of 30). `vault.lookup` already exists, and it is plain code. The answer is checkable, so Elena can label past files. It does not depend on the other steps. Open question for Elena: whether `vault.lookup` can reach a folder filed under a former name, because that is not in the files.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

**Step: search Vault for the documents a file needs (step 6)**

1. **Inputs.** The client id, and the legal entity as Atlas names it, for one facility file. It reads Vault with `vault.lookup` only, for one client and one document type at a time.
2. **Output.** A list of the documents the file needs, each marked as in the right folder, missing, or could not check, with the folder path where it was found. It never moves a file, says the file is ready, sends anything, clears a Screen status, or books anything.
3. **What counts as correct.** The list names every document blocker on the file and says where each one is. If the tool cannot see a folder, for example one filed under a former name, the draft says it could not check there, and does not say "missing" or "fine". A fluent draft that hides one hole is a fail.
4. **The golden set.** About 20 to 30 real past files from the returns sample, covering all four return reasons, plus some files that went through with no return and at least one with a `block` status. Elena labels the expected blockers on each file herself and decides where policy is unclear. The files used to build the draft are never the files it is tested on, and every failure is shown file by file, not only as a pass rate.
5. **The data request.** I need those past files from the returns sample, and Elena pulls and labels them herself. It takes about two weeks around her other reviews, so the request goes to her now, 3 December 2026, which makes it due around 17 December 2026.
6. **What passing unlocks.** The Vault check can move to the next stage of the pilot, and nothing more. Anything new, such as drafting the recommendation, needs a new agreement.
