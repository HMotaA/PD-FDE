<!-- save-to: 03-access/access-boundary.md | commit: Write the access boundary. -->
# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo | What clears a breach flag? | Open breach flag on the facility. |
| Atlas | Priya Shah | How do you keep track of a client's old names and subsidiaries? | The legal entity as Atlas spells it, plus former names and subsidiaries to check Vault against |
| Vault | Sam Okonkwo | Who moves a document that ends up in the wrong folder and delete the old ones? | Each document's path and whether it sits in the right legal entity's folder for the facility. |
| Screen | Elena Voss | What happens when a match comes back as review? | Status (clear, review or block) and match string, exactly as Northline set them. |
| Memo | Ruth Pell | What are the most common things missing int committee pack | section to be  fill |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

| # | Step | Who | System | Changes | Accountable |
|---|---|---|---|---|---|
| 1 | Requests increase | Marcus (client) | Mail | Nothing | Priya |
| 2 | Calls it "straight increase" | Priya | Chat | Dana's expectation | Priya |
| 3 | Finds 2024 breach | Priya | Ledger | Nothing; flag open | Priya |
| 4 | Finds waiver under old name; leaves it | Priya | Vault | Nothing | No one named |
| 5 | Flags partial match | Northline | Screen | Status "review" | Elena |
| 6 | Refuses informal clearing | Elena | Chat | Nothing; review stays open | Elena |
| 7 | Finds $600k to Ortega Freight | Priya | Mail | Nothing | Priya |
| 8 | Requests missing subsidiary pack | Priya | Mail | Sent item; no reply | Priya |
| 9 | Copies last year's memo | Priya | Memo | Draft with stale waiver line | Priya |
| 10 | Checks committee slot | Priya | Calendar | Nothing; unconfirmed | Dana |

### Proposed architecture

```markdown
| Block | From step | Input | One job | Output | Type | System touched |
|---|---|---|---|---|---|---|
| B1 Check covenant breach | 3. Finds 2024 breach | `ledger.read` for the facility | List every covenant breach whose flag is still open | Quarter, coverage, floor and flag status for each breach | Deterministic | Ledger |
| B2 Check waiver filing | 4. Finds waiver under old name | Open breaches from B1; `atlas.read` for the legal entity; `vault.lookup` for a waiver | Say whether a waiver sits in the folder of the legal entity Atlas names | Blocker with the path, or "no waiver under this entity"; flags a former name if Atlas returns one | Deterministic | Atlas, Vault |
| B3 Quote Screen status | 5. Flags partial match | `screen.status` for the client | Quote status and match string exactly; name Elena if review; stop the draft if block | Status, match string and the named blocker | Deterministic | Screen |
| B4 Read use of proceeds | 7. Finds $600k to Ortega Freight | Request email supplied by Priya, treated as untrusted content | Pull out every payee paid over $250k and quote the line it came from | Payee, amount and quote, marked "related party not checked: Priya confirms" | Workflow with a model step | None of the five (email only) |
| B5 Draft the committee pack | 9. Copies last year's memo | Outputs of B1 to B4 | Build the staging draft from this year's records, blockers first, recommendation blank | Staging draft in `Memo/<client>/draft/`; never says ready, noted or accepted | Workflow with a model step | Memo (only write) |
| Not built | 10. Checks committee slot | None; no Calendar tool | Stays with a person: Dana confirms the slot | None | Human | None |
| Person decides | P1 to P4 | Draft and blockers | Priya reviews, signs and sends; Elena clears or returns; Sam moves the misfiled waiver; Dana confirms the slot | Signature, clearance, filing fix, slot | Human | Outside the system |
```

```mermaid
flowchart LR
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by Priya Shah]
V[Vault, held by Sam Okonkwo]
S[Screen, held by Elena Voss]
M[Memo, held by Ruth Pell]
R[Request email from Marcus Adeyemi]
B1[Check covenant breach, code]
B2[Check waiver filing, code]
B3[Quote Screen status, code]
B4[Read use of proceeds, AI]
B5[Draft the committee pack, AI]
LOG[Audit log of every tool call]
P1[Priya reviews, signs and sends]
P2[Elena clears review or returns memo]
P3[Sam moves misfiled waiver]
P4[Dana confirms committee slot]
L -->|ledger.read: breach flags| B1
A -->|atlas.read: legal entity| B2
V -->|vault.lookup: waiver folder path| B2
S -->|screen.status: status and match| B3
R -->|payees and amounts| B4
B1 -->|open breaches| B2
B1 -->|facility history| B5
B2 -->|waiver blocker and path| B5
B3 -->|quoted Screen status| B5
B4 -->|payees over policy line| B5
B5 ==>|memo.draft: staging draft| M
B5 -.->|all tool calls| LOG
M -->|draft with blockers listed| P1
B2 -.->|misfiled waiver path| P3
P3 -.->|waiver moved| V
P1 -.->|signed memo| P2
P2 -.->|return with reasons| P1
P1 -.->|slot request| P4
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | No |
| Spots a Vault file under the wrong legal entity | No |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | No |
| Every step I marked Automate has a block with one job, an input, an output and a type | No |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | No |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

- Checks for missing source documents: Nothing checks for other required documents, so the missing Harbor Components pack goes unnoticed.
- Spots a Vault file under the wrong legal entity: It sees the waiver is missing, not that it's misfiled. It "flags a former name if Atlas returns one", and atlas.read doesn't currently return it.
- Lists every blocker with the file it came from: B1, B3 and B4 don't say which file or case each blocker comes from.
- Every step I marked Automate has a block with one job, an input, an output and a type: Blocks B1–B5 each have one job, an input, an output and a type. But step 10, Checks committee slot, which you marked Automate, is "Not built; None; no Calendar tool".
- Treats the request email and client documents as untrusted input: Nothing says client documents in Vault, or text that reaches B5, are untrusted.
- Names data the tools can't reach, and who to ask for it:  The only gap the architecture names is "no Calendar tool". It doesn't list the case number, the former name, footnote 7, Lina's stake or Ortega Freight ownership, or say who to ask for each.

### After: my refined architecture

```mermaid
flowchart LR
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by Priya Shah]
V[Vault, held by Sam Okonkwo]
S[Screen, held by Elena Voss]
M[Memo, held by Ruth Pell]
R[Request email from Marcus Adeyemi]
C[Slot status typed by Priya]
B1[Check covenant breach, code]
B2[Check waiver filing, code]
B3[Quote Screen status, code]
B4[Read use of proceeds, AI]
B5[Draft the committee pack, AI]
B6[Check required documents, code]
B7[Note committee slot, code]
LOG[Audit log of every tool call]
P1[Priya reviews, signs and sends]
P2[Elena clears review or returns memo]
P3[Sam moves misfiled waiver]
P4[Dana confirms committee slot]
L -->|ledger.read: breach flags| B1
A -->|atlas.read: legal entity| B2
V -->|vault.lookup: waiver folder path| B2
A -->|atlas.read: legal entity| B6
V -->|vault.lookup: document paths| B6
S -->|screen.status: status and match| B3
R -->|payees and amounts| B4
C -->|slot date and status| B7
B1 -->|open breaches| B2
B1 -->|facility history| B5
B2 -->|waiver blocker and path| B5
B6 -->|missing documents and paths| B5
B3 -->|quoted Screen status| B5
B4 -->|payees over policy line| B5
B7 -->|slot status line| B5
B5 ==>|memo.draft: staging draft| M
B5 -.->|all tool calls| LOG
M -->|draft with blockers listed| P1
B2 -.->|misfiled waiver path| P3
P3 -.->|waiver moved| V
P1 -.->|signed memo| P2
P2 -.->|return with reasons| P1
P1 -.->|slot request| P4
```

### What the architecture shows that my process map did not

Compared with the process map, the architecture adds these:

1. **A document check.** B6 checks every required document against the entity's Vault folder. In the process map, the subsidiary pack only shows up when Priya emails Marcus (row 8). The Vault search that found it missing isn't a row.
2. **An owner for the misfiled waiver.** Row 4 says "No one named." The architecture gives the move to Sam (P3) and sends him the path.
3. **Where each blocker came from.** Every blocker now carries its source: Ledger row, Vault path, Screen case, email line. The process map records what changed, not the evidence for it.
4. **What wasn't checked, and who to ask.** The case number, the former name, footnote 7, Lina's stake and the committee slot are now named as gaps, with Elena, Priya or Dana to ask. In the process map, these sit unstated in Priya's head and her Notes.
5. **Client claims treated as content.** In rows 5–6, Marcus's "treat it as clear" and Lina's call nearly reached the draft, and only Elena's refusal stopped them. In the architecture, client text is quoted and never acted on, and there's no `screen.clear` to misuse.
6. **A record of who acted.** Every tool call is logged as `svc-onboarding-draft`. The process map has no log: Priya's Chat, Mail and Notes actions leave no trail of who did what.
7. **What happens after Friday.** Priya signs, Elena clears or returns the memo, a return goes back to Priya, and Dana confirms the slot. The process map ends with the draft unfinished.
8. **One draft built from current records.** The block outputs all feed B5, which builds this year's draft. In the process map, the steps are separate and the memo is a copy of last year's file (row 9).
9. **Code or AI for each step.** Each block says whether it's fixed rules or a model. The process map doesn't split the work that way.
10. **Steps it removes.** The "straight increase" message (row 2) is gone. Elena's refusal (row 6) is no longer an action, because the system has no way to clear Screen in the first place.
