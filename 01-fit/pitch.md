# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

A commercial onboarding file takes a median 11 days from request to committee pack, and compliance sends each file back 2.3 times, for four reasons: a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, and an undisclosed related-party use of proceeds. It happens across relationship managers, not one person.

First use case: check each file for those four reasons and draft the committee memo before it reaches Elena. The pilot makes no credit decision and clears nothing. First live file: Harbor & Co, board meets 23 October.

## 2. How the work is done today

1. Marcus Adeyemi (Harbor & Co) sends the request to Priya, the relationship manager.
2. Priya builds the file from Atlas, Vault and Screen (run by Northline), and drafts the memo in Memo.
3. Elena Voss reviews it and clears or escalates Screen. Priya signs what goes to committee.
4. Committee meets, and Ruth Pell writes the minute.
5. Sam Okonkwo books the facility in Ledger.

The 5-day target covers steps 1 to 3.

## 3. A rough system sketch

```mermaid
flowchart TD
    subgraph PILOT["PILOT SCOPE: request to committee pack, target median 5 days"]
        A["1. Marcus Adeyemi sends the request"] --> B["2. Priya, or an analyst, prepares the file"]
        B --> C["NEW: system checks the four return reasons, read only"]
        C --> C1["Missing source document<br/>vault.lookup"]
        C --> C2["Wrong legal entity<br/>atlas.read and vault.lookup"]
        C --> C3["Screen status<br/>screen.status, review or block flagged for Elena"]
        C --> C4["Related parties<br/>source unknown"]
        AT[("Atlas")] -.read.-> C
        V[("Vault")] -.read.-> C
        S[("Screen, run by Northline")] -.read.-> C
        C1 & C2 & C3 & C4 --> D{"Gaps found?"}
        D -- "Yes: deficiency list" --> B
        D -- "No" --> E["NEW: system drafts the memo,<br/>with every check result shown<br/>memo.draft, it does not send it"]
        E --> P{"Priya reviews the draft"}
        P -- "Changes needed" --> B
        P -- "Sends to Elena" --> F{"3. Elena Voss reviews,<br/>clears or escalates Screen"}
        F -- "Returned" --> B
        F -- "Cleared" --> K["Priya signs, committee pack ready<br/>CLOCK STOPS"]
    end
    K --> G["4. Committee meets, Ruth Pell writes the minute"]
    G --> H["5. Sam Okonkwo books the facility in Ledger"]
```

## 4. How we will know it works

On 15 consecutive files:

- the median cycle time, request to committee pack, is 5 days or under (11 today)
- returns for the four reasons fall to zero, on the checks the pilot is allowed to perform
- Sam can run a file from a four-page handover, with two analysts and without the person who built it

## 5. What we don't know yet

1. Which checks is the pilot allowed to perform, and where is related-party use of proceeds recorded?
2. Who defines the required documents for each facility type?
3. How should a Screen block be handled?
4. How much of the 11 days comes from returns, and how much from building the file?
5. Does one return reset the count of 15 consecutive files?

## 6. The ask

- **Dana (sponsor):** which slice of the desk the pilot covers, and which 15 files count.
- **Sam (owner):** the two analysts who will run files after handover, and who signs their files.
- **Elena (compliance):** the 30 returned files, the required-document list, which checks the pilot may perform, and how a Screen block should be handled.
