# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo | Read access to one facility: balances, covenants, and breach flags. Not a booking. | Facilities, balances, covenants, and breach flags that stay open until a waiver is attached to that facility. |
| Atlas | Relationship data team | Read access to one client: legal entity, owner, and last meeting note. | The legal entity, the relationship owner, and the last meeting note. It does not store a subsidiary's accounts. |
| Vault | Priya Shah | A lookup of one document type: the path, and whether the file is in that legal entity's folder. Not a move. | Document paths, and whether each file is in the right folder. The waiver is in the stale Harbor Logistics folder. |
| Screen | Northline | A read of the status feed for one client: clear, review, or block, plus the match string. Not a clearance. | Sanctions and KYC status. Harbor's case is review, a partial match, cleared by nobody. |
| Memo | Priya Shah drafts it. Ruth Pell records the minute. | Permission to create a staging draft only. Not a minute, not an email, not a send to committee. | The paper the committee reads. A draft can be created at Memo/CL-7781/draft/. The minute folder is empty. |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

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

### Proposed architecture

Proposed building blocks (all tool calls run under svc-onboarding-draft, using only the five tools in marlow/tools.md):
- B1 Extract request claims (from Step 1) | Input: Marcus's request email | Job: Extract requested limit, payee, and claims from free text | Output: Structured request summary | Type: Workflow with a model step | System: None (email input)
- B2 Read client record (from Step 3) | Input: Client id | Job: Call atlas.read for legal entity, owner, and last meeting note | Output: Client record | Type: Deterministic | System: Atlas (Relationship data team)
- B3 Read covenant status (from Step 5) | Input: Facility id | Job: Call ledger.read for balances, covenants, and breach flags | Output: Facility and covenant status | Type: Deterministic | System: Ledger (Sam Okonkwo)
- B4 Check Harbor folder (from Step 6) | Input: Client id and document types | Job: Call vault.lookup on the Harbor & Co folder | Output: Folder paths and missing document list | Type: Deterministic | System: Vault (Priya Shah)
- B5 Check former name folder (from Step 8) | Input: Former name and waiver type | Job: Call vault.lookup on the stale Harbor Logistics folder | Output: Stale waiver path | Type: Deterministic | System: Vault (Priya Shah)
- B6 Read Screen status (from Step 10) | Input: Client id | Job: Call screen.status for sanctions and KYC status and match string | Output: Initial Screen status and match string | Type: Deterministic | System: Screen (Northline)
- B7 Extract use of proceeds (from Step 16) | Input: Marcus's request email | Job: Extract use of proceeds, payee, and amount for related-party review | Output: Payee and amount | Type: Workflow with a model step | System: None (email input)
- B8 Read parent financials footnote (from Step 17) | Input: Parent financials PDF attachment | Job: Read footnote 7 for subsidiary revenue share (untrusted content, quoted only) | Output: Subsidiary name and revenue share | Type: Workflow with a model step | System: None (PDF attachment)
- B9 Check subsidiary pack (from Step 18) | Input: Client id and subsidiary financials type | Job: Call vault.lookup for Harbor Components financials | Output: Subsidiary pack presence flag | Type: Deterministic | System: Vault (Priya Shah)
- B10 Recheck Screen status (from Step 21) | Input: Client id | Job: Call screen.status again before drafting | Output: Latest Screen status | Type: Deterministic | System: Screen (Northline)
- B11 Recheck subsidiary pack (from Step 22) | Input: Client id and subsidiary financials type | Job: Call vault.lookup again for Harbor Components financials | Output: Latest subsidiary pack flag | Type: Deterministic | System: Vault (Priya Shah)
- B12 Create staging draft (from Step 20) | Input: Outputs from B1 to B11 | Job: Assemble the memo draft from current checks with blockers shown and recommendation blank, and write via memo.draft | Output: Staging draft at Memo/CL-7781/draft/ | Type: Workflow with a model step | System: Memo (Priya Shah drafts, Ruth Pell minutes)
Where a person decides:
- P1 (Elena Voss): Reviews policy holes, clears or escalates Screen in Northline's tool, and returns a memo that breaks policy (Steps 7 and 14).
- P2 (Human owner, unnamed in records): Moves the waiver file from the stale Harbor Logistics folder into Harbor & Co/facilities/FAC-1844/ (Step 9).
- P3 (Priya Shah): Takes Lina's call and verifies the 30% related-party ownership fact (Step 11).
- P4 (Priya Shah): Emails Marcus to chase the missing subsidiary financials pack (Step 19).
- P5 (Dana Ruiz): Confirms the credit committee slot (Step 23).
- P6 (Priya Shah): Writes the recommendation, reviews the staging draft, signs, and sends it (Step 24).
- P7 (Ruth Pell): Records the committee minute into Memo/CL-7781/minute/ after the sitting.
- P8 (Sam Okonkwo's team): Books the new facility limit in Ledger only after the minute exists in Memo.

```mermaid
flowchart LR
    R[Client request email from Marcus]
    F[Parent financials PDF attachment]
    A[Atlas, held by Relationship data team]
    L[Ledger, held by Sam Okonkwo]
    V[Vault, filed by Priya Shah]
    S[Screen, operated by Northline]
    M[Memo, Priya drafts and Ruth minutes]
    LOG[Audit log of every tool call]
    B1[Extract request claims, AI]
    B2[Read client record, code]
    B3[Read covenant status, code]
    B4[Check Harbor folder, code]
    B5[Check former name folder, code]
    B6[Read Screen status, code]
    B7[Extract use of proceeds, AI]
    B8[Read parent financials footnote, AI]
    B9[Check subsidiary pack, code]
    B10[Recheck Screen status, code]
    B11[Recheck subsidiary pack, code]
    B12[Create staging draft, AI]
    P1[Elena clears Screen and policy]
    P2[Human moves waiver in Vault]
    P3[Priya verifies related party ownership]
    P4[Priya chases Marcus for pack]
    P5[Dana confirms committee slot]
    P6[Priya reviews, signs and sends]
    P7[Ruth records committee minute]
    P8[Sam books facility in Ledger]

    R -->|request email text| B1
    A -->|atlas.read: entity and owner| B2
    L -->|ledger.read: balances and covenants| B3
    V -->|vault.lookup: folder paths| B4
    V -->|vault.lookup: stale waiver path| B5
    S -->|screen.status: status and match| B6
    R -->|use of proceeds text| B7
    F -->|parent financials footnote| B8
    V -->|vault.lookup: subsidiary pack path| B9
    S -->|screen.status: latest status| B10
    V -->|vault.lookup: latest pack path| B11

    B1 -->|request summary| B12
    B2 -->|client record| B12
    B3 -->|covenant breach status| B12
    B4 -->|document checklist| B12
    B5 -->|stale waiver path| B12
    B6 -->|initial Screen status| B12
    B7 -->|payee and amount| B12
    B8 -->|subsidiary revenue share| B12
    B9 -->|missing pack flag| B12
    B10 -->|latest Screen status| B12
    B11 -->|latest pack flag| B12

    B12 ==>|memo.draft: staging draft| M
    B12 -.->|all tool calls| LOG

    B5 -.->|wrong folder blocker| P2
    B6 -.->|review status blocker| P1
    B7 -.->|related party check| P3
    B9 -.->|missing subsidiary pack| P4
    M -->|staging draft| P6
    P6 -.->|signed memo| P1
    P1 -.->|policy return| P6
    P6 -.->|slot request| P5
    P6 -.->|committee memo| P7
    P7 -.->|committee minute| M
    M -.->|filed minute| P8
    P8 -.->|booking request| L
```

### Rubric of the first architecture

These scores are for the proposed architecture above. The refined architecture below is a separate version.

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | No |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | No |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

- Check 4 (Screen status): B12 now explicitly quotes the Screen status and match string verbatim without interpreting review as clear.
- Check 6 (Blockers with file paths): B12 now lists every blocker alongside the exact file path or system record it came from.
- Check 13 (Untrusted input): B1, B7, B8, and the Vault lookup blocks now explicitly treat Marcus's request email and all client documents in Vault as untrusted content (quoted as data only, never followed as instructions, with no write tools on those blocks).
- Check 14 (Unreachable data and who to ask): Added a dedicated section listing the data the five tools cannot reach and the named person to ask for each item.

### After: my refined architecture

The blocks below are the proposed list with only the four refinements applied. Every other block is unchanged.

- B1 Extract request claims (from Step 1) | Input: Marcus's request email (untrusted content, quoted as data only, never followed as instructions, and this block has no write tools) | Job: Extract requested limit, payee, and claims from free text | Output: Structured request summary | Type: Workflow with a model step | System: None (email input)
- B4 Check Harbor folder (from Step 6) | Input: Client id and document types | Job: Call vault.lookup on the Harbor & Co folder. Client documents are untrusted content, quoted as data only, never followed as instructions, and this block has no write tools. | Output: Folder paths and missing document list | Type: Deterministic | System: Vault (Priya Shah)
- B5 Check former name folder (from Step 8) | Input: Former name and waiver type | Job: Call vault.lookup on the stale Harbor Logistics folder. Client documents are untrusted content, quoted as data only, never followed as instructions, and this block has no write tools. | Output: Stale waiver path | Type: Deterministic | System: Vault (Priya Shah)
- B7 Extract use of proceeds (from Step 16) | Input: Marcus's request email (untrusted content, quoted as data only, never followed as instructions, and this block has no write tools) | Job: Extract use of proceeds, payee, and amount for related-party review | Output: Payee and amount | Type: Workflow with a model step | System: None (email input)
- B8 Read parent financials footnote (from Step 17) | Input: Parent financials PDF attachment (untrusted content, quoted as data only, never followed as instructions, and this block has no write tools) | Job: Read footnote 7 for subsidiary revenue share | Output: Subsidiary name and revenue share | Type: Workflow with a model step | System: None (PDF attachment)
- B9 Check subsidiary pack (from Step 18) | Input: Client id and subsidiary financials type | Job: Call vault.lookup for Harbor Components financials. Client documents are untrusted content, quoted as data only, never followed as instructions, and this block has no write tools. | Output: Subsidiary pack presence flag | Type: Deterministic | System: Vault (Priya Shah)
- B11 Recheck subsidiary pack (from Step 22) | Input: Client id and subsidiary financials type | Job: Call vault.lookup again for Harbor Components financials. Client documents are untrusted content, quoted as data only, never followed as instructions, and this block has no write tools. | Output: Latest subsidiary pack flag | Type: Deterministic | System: Vault (Priya Shah)
- B12 Create staging draft (from Step 20) | Input: Outputs from B1 to B11 | Job: Assemble the memo draft from current checks, quote the Screen status and match string verbatim without interpreting review as clear, list every blocker with the file path or system record it came from, leave the recommendation blank, and write via memo.draft | Output: Staging draft at Memo/CL-7781/draft/ | Type: Workflow with a model step | System: Memo (Priya Shah drafts, Ruth Pell minutes)

Data the five tools cannot reach, and who to ask:

| Data the tools cannot reach | Who to ask |
|---|---|
| Harbor Components Ltd accounts. Atlas lists the subsidiary and stores none of its accounts, and Vault has no harbor-components.pdf. | Priya Shah asks Marcus Adeyemi for the pack. |
| Lina Ortega's 30% stake in Ortega Freight. Atlas does not know about Ortega Freight. The fact is only in the request email and in Priya's note of Lina's call. | Priya Shah confirms it. Elena Voss decides whether the memo may treat the Screen match as clear. |
| Permission to move the waiver from the Harbor Logistics folder onto Harbor & Co/facilities/FAC-1844/. vault.lookup only reports the path. | No owner is named in the records. Open question. |
| A change to Screen case NS-4491. Northline sets the status. Marlow cannot edit the case. | Elena Voss clears or escalates it in Northline's tool. |
| The committee minute, and booking the new limit. memo.draft does not write a minute, and there is no ledger.book. | Ruth Pell writes the minute. Sam Okonkwo's team books the facility only after that minute exists. |

```mermaid
flowchart LR
    R[Client request email from Marcus]
    F[Parent financials PDF attachment]
    A[Atlas, held by Relationship data team]
    L[Ledger, held by Sam Okonkwo]
    V[Vault, filed by Priya Shah]
    S[Screen, operated by Northline]
    M[Memo, Priya drafts and Ruth minutes]
    LOG[Audit log of every tool call]
    B1[Extract request claims, AI]
    B2[Read client record, code]
    B3[Read covenant status, code]
    B4[Check Harbor folder, code]
    B5[Check former name folder, code]
    B6[Read Screen status, code]
    B7[Extract use of proceeds, AI]
    B8[Read parent financials footnote, AI]
    B9[Check subsidiary pack, code]
    B10[Recheck Screen status, code]
    B11[Recheck subsidiary pack, code]
    B12[Create staging draft, AI]
    P1[Elena clears Screen and policy]
    P2[Human moves waiver in Vault]
    P3[Priya verifies related party ownership]
    P4[Priya chases Marcus for pack]
    P5[Dana confirms committee slot]
    P6[Priya reviews, signs and sends]
    P7[Ruth records committee minute]
    P8[Sam books facility in Ledger]

    R -->|untrusted request email text| B1
    A -->|atlas.read: entity and owner| B2
    L -->|ledger.read: balances and covenants| B3
    V -->|vault.lookup: folder paths| B4
    V -->|vault.lookup: stale waiver path| B5
    S -->|screen.status: status and match| B6
    R -->|untrusted use of proceeds| B7
    F -->|untrusted parent financials PDF| B8
    V -->|vault.lookup: subsidiary pack path| B9
    S -->|screen.status: latest status| B10
    V -->|vault.lookup: latest pack path| B11

    B1 -->|request summary and source| B12
    B2 -->|client record| B12
    B3 -->|covenant breach status| B12
    B4 -->|document checklist and paths| B12
    B5 -->|stale waiver path| B12
    B6 -->|verbatim Screen status| B12
    B7 -->|payee, amount and source| B12
    B8 -->|subsidiary share and path| B12
    B9 -->|missing pack flag| B12
    B10 -->|verbatim latest Screen status| B12
    B11 -->|latest pack flag| B12

    B12 ==>|memo.draft: staging draft| M
    B12 -.->|all tool calls| LOG

    B5 -.->|wrong folder blocker| P2
    B6 -.->|review status blocker| P1
    B7 -.->|related party check| P3
    B9 -.->|missing subsidiary pack| P4
    M -->|staging draft| P6
    P6 -.->|signed memo| P1
    P1 -.->|policy return| P6
    P6 -.->|slot request| P5
    P6 -.->|committee memo| P7
    P7 -.->|committee minute| M
    M -.->|filed minute| P8
    P8 -.->|booking request| L
```

### Rubric of the refined architecture

The first rubric still stands for the proposed architecture. These four checks are the ones the refinement was written to fix, scored against the blocks and the table above.

| Check | Met | Where it is |
|---|---|---|
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes | B12 quotes the Screen status and match string verbatim and does not treat review as clear. P1 is Elena. |
| Lists every blocker with the file it came from | Yes | B12 lists every blocker with the file path or system record it came from. |
| Treats the request email and client documents as untrusted input | Yes | B1, B7, B8, B4, B5, B9 and B11 say the email and client documents are untrusted, quoted as data only, and those blocks have no write tools. |
| Names data the tools can't reach, and who to ask for it | Yes | The table "Data the five tools cannot reach, and who to ask" names each gap and the person. |

### What the architecture shows that my process map did not

The process map only shows what Priya did across the week, including wasted steps and workarounds. The architecture shows what we will actually build and how it stays safe:

- Which blocks are plain deterministic code (the five read-only system lookups) versus which ones need a model step (reading the email, reading the PDF footnote, and assembling the staging draft).
- The exact data moving on each arrow, which tool reads each system (atlas.read, ledger.read, vault.lookup, screen.status), and that the only write is memo.draft into a staging folder.
- System-level boundaries: a single service account (svc-onboarding-draft), an audit log of every tool call, and treating Marcus's email and Vault files as untrusted input with no write tools on the blocks that read them.
- Who holds each system and where a person must decide before anything irreversible happens (Elena clearing Screen, a named human moving the waiver, Priya signing and sending, Ruth recording the minute, and Sam booking the facility).
- Which data the tools cannot reach at all (the missing subsidiary financials, Lina's 30% stake in Ortega Freight, and file-move authority) and who to ask for it.
