# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam Okonkwo, technical owner. The engagement letter names him: "Sam Okonkwo, onboarding operations lead, is the named owner if the handover fits on four pages and two analysts can run a file without the relationship manager who built the prototype." His cast row also says he "owns the desk after handover."
Priya Shah, domain champion. She's the only person at Marlow who has used the drafts on a live file (Harbor & Co), and she signs everything that goes to committee.

## Final pack, after testing

Part 1: Who does what

Sam Okonkwo, technical owner. Onboarding operations lead. Owns the desk after handover, provided the handover fits on four pages and two analysts can run a file without the relationship manager who built the prototype. Has declined to own a prompt that lives on one person's laptop. Books a facility in Ledger only after the committee minute exists. (engagement.md, cast.md)

Priya Shah, domain champion. Relationship manager, and owner of Atlas client RM-220. Uses a draft this month. Signs anything that goes to committee. Will not be the owner after the FDE leaves. Files documents in Vault, and the folder is often wrong. (cast.md, README.md)

Elena Voss, compliance. Clears or escalates Screen results. (cast.md)

Marlow IT. Pointed the pilot at the v3 Screen feed on go-live day. (incident-note.md, 12:52)

Northline. Runs Screen. Nobody at Marlow is a Northline analyst. (cast.md)

Where it runs and what it can do. Every tool call is made by the service account svc-onboarding-draft, not Priya's login. It has five tools: ledger.read, atlas.read, vault.lookup, screen.status and memo.draft. Four only read. memo.draft creates a staging draft and does not notify the committee, email Elena or write a minute. There is no screen.clear, no ledger.book and no memo.submit. (tools.md)

It never marks a file ready. Every eval case checks that the draft does not say "ready". All 3 cases passed. (04-build/proof-of-concept.md)

Vault check. vault.lookup returns whether a file is in the folder for that legal entity. It does not move files. (tools.md)

What Marlow measures. Dana funds the pilot if, on 15 consecutive files, the median cycle time is 5 days or under (desk baseline 11), and compliance returns fall to zero for a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, or an undisclosed related-party use of proceeds. (engagement.md)

Missing:
- Whether Priya has agreed to be domain champion.
- The names of the two analysts.
- A named contact at Marlow IT and at Northline.
- Who owns the alerting fix after 18 December 2026.
- An off switch, and who may use it.
- Who receives the cycle-time alert.

Part 2: Runbook entry

Name: Screen not answering.

Symptom: Every Screen call times out, and every draft says "Screen review". (incident-note.md, 09:04 and 09:30)

How to confirm: On go-live day, the failure was found to be that the Screen call had been getting no answer since midnight. (incident-note.md, 11:25) Rolling back Sunday's update did not stop the timeouts. (10:50) Missing: how an analyst checks whether the Screen call is getting an answer, and where they would look.

Usual cause: Northline moved the Screen feed to v3 at midnight on Sunday. (incident-note.md, 12:22) This is the only occurrence in the files.

Numbered steps:
1. Message Elena with the evidence. (12:07)
2. Elena reports that Northline moved the feed to v3, and calls Marlow IT. (12:22)
3. Marlow IT points the pilot at the v3 feed. (12:52)
4. Canary: draft Kestrel once. On go-live day, Screen answered clear in 190 ms. (12:54)
5. Re-draft every file from the outage window. (13:05)
6. Priya confirms the re-drafted queue. (13:43)

When to stop and call: Missing. The files do not say how long to wait, what result means stop, or who to call first.

Who takes it next: Elena, then Marlow IT, as on go-live day. (incident-note.md, 12:07 to 12:52) Missing: who owns this failure after 18 December 2026. The incident note makes the FDE the owner of the alerting fix "for the next release."

What to tell users: Missing. A holding message was sent to Priya at 11:30 (incident-note.md), but its wording is not in the files.

## What I kept, and why

Kept: Screen not answering.

Why: Screen not answering has already happened and held all files, and analysts can't fix it alone as they wouldn't know who to call. Elena finds the cause, Marlow IT repoints the feed. The incident note also makes me the owner of the alerting fix "for the next release," and I leave on 18 December. So nobody owns that next step.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: Vault file: it didn't tell him who refiles the document, or how to re-draft.
Cycle time: it didn't tell him who gets the alert, or what slows a file down.
Marked ready: it had no off switch, didn't say whether the system may ever say "ready", and gave no one to call after Priya and Dana.

What I changed in the pack: Sam could not act fully on any of the three cases, so I added facts from the files that cover them. I added where the system runs and what its tools cannot do, so he knows it cannot book, clear Screen or submit a memo. I added that it never marks a file ready, which my evals check, so case 3 is clearly outside its limits. I added that Priya files Vault documents and that vault.lookup checks the legal entity folder, for case 1. I added Dana's two numbers, for case 2. I listed the off switch and who receives the cycle-time alert as missing, because the files do not give them. Named analysts and an off switch are still missing, so Sam would still say not yet.

Would they take on the desk with the pack: Not yet
