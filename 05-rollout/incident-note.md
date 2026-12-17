# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From 00:00 to 13:00 on go-live day, the system held every file at Screen review because Northline moved the Screen feed to v3 at midnight on Sunday, and the pilot was still calling the old feed with no alert when it stopped answering.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:50 Rolled back Sunday's update. Kestrel still timed out on Screen.
- 11:25 Found where it fails: the Screen call gets no answer, since midnight.
- 11:27 Triage call: Fix today.
- 11:30 Holding message to Priya.
- 12:07 Messaged Elena with the evidence.
- 12:22 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 12:52 Marlow IT points the pilot at the v3 feed.
- 12:54 Canary: Kestrel drafted once. Screen answered in 190 ms, clear.
- 12:57 Re-drafted Kestrel.
- 13:05 Re-drafted every file from the outage window (six files).
- 13:13 Re-drafted every file from the outage window (six files).
- 13:16 Re-drafted Kestrel.
- 13:24 Re-drafted every file from the outage window (six files).
- 13:37 Re-drafted every file from the outage window (six files).
- 13:43 Priya confirms the re-drafted queue.

## What we first thought

I first thought Sunday's update broke the Screen call, so I rolled it back at 10:50. Kestrel still timed out, which ruled the update out.

## Triage

Fix today. Why: It is Fix today because they will have to explain to the client why. It is not Stop because it broke after the change, and it cannot wait for the weekly fixes because client is waiting.

## Who it affected

All files, drafted between 00:00 and 13:00. What did not happen: did not clear.

## What we did and what happens next

At 12:00 I messaged Elena to understand where there could be an issue. Priya confirmed at 13:00 it was fixed. Next: set up alerts for this kinds of changes. Owner: me, for the next release.

## When you will hear from us again

I will update you by the end of the week.
