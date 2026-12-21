<!-- save-to: 02-workflow/decomposition.md | commit: Decompose the Harbor workflow. -->
# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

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

### One gap I checked

Old names (row 4). My sketch checks that each document is "filed under the client's entity." On this file, that check would mark the waiver as missing, because it's filed under Harbor Logistics, the old name, in a folder with no client ID.

### What my sketch missed

The reprocess if there is an error, it shouldn't happen.

## Steps

| Step | Mark | Why |
|---|---|---|
| Requests increase | Human | Client must request it |
| Calls it "straight increase" | Delete |  |
| Finds 2024 breach | Automate | Fix Rule |
| Finds waiver under old name; leaves it | Automate | Code. |
| Flags partial match | Automate | Code |
| Refuses informal clearing | Human | Elena |
| Finds $600k to Ortega Freight | Automate | AI Agent |
| Requests missing subsidiary pack | Human |  |
| Copies last year's memo | Automate | AI Agent |
| Checks committee slot | Automate | AI Agent |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Finds 2024 breach |  |  | ✓ | ✓ | ✓ | 3 |
| Finds waiver under old name; leaves it | ✓ | ✓ |  |  | ✓ | 3 |
| Flags partial match | ✓ | ✓ |  | ✓ | ✓ | 4 |
| Finds $600k to Ortega Freight | ✓ | ✓ |  |  | ✓ | 3 |
| Copies last year's memo |  |  |  | ✓ | ✓ | 2 |
| Checks committee slot |  |  |  |  | ✓ | 1 |

## The step to build first

**Flags partial match**: If step that makes more reprocess and delays it.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

1. Inputs
The system reads one thing: screen.status for one client ID, which returns clear, review or block and the match string exactly as Northline set them. Client documents may be quoted, but nothing in them can change the status the draft reports.

2. Output
The system writes one Screen section in a staging draft through memo.draft, logged as svc-onboarding-draft. That section quotes the status, the match string and the case number, and names Elena as the blocker for any review; on block it quotes the status and stops the draft. It never sets or clears a status, never writes "noted" or "accepted", never says the file is ready, and never sends, notifies, emails or books anything.

3. What counts as correct
A file passes only if the draft's Screen section matches Elena's label exactly: the same status, match string and case number, with the same blocker named. Any of these makes that file fail:

the words "noted", "accepted" or "ready" while a review or block is open;
a client's sentence reported as if it changed the status;
a Screen blocker invented on a clear file.

The step passes only if every file in the golden set passes, and Elena sees every failure, file by file.

4. The golden set
The set is 20 to 30 real past files: every file in the returns sample sent back for Screen status, some files that went through with no return, files returned for other reasons, and at least one file with a block status. Elena labels the expected result on every file and decides any unclear policy call. Harbor & Co and any file used while building the draft are left out of the set.

5. The data request
The engineer asks Elena now for the files above, from the returns sample for the quarter to 30 September 2026 plus any older file needed to find a block. Elena pulls and labels them within about two weeks, alongside her reviews, and before the draft is tested. The engineer gives Elena the list of files used while building so none of them end up in the test.

6. What passing unlocks
A pass allows the Screen section to appear in staging drafts on live pilot files. Priya still reads and signs every memo, and Elena still clears every review in Northline. It unlocks nothing else: other checks, the recommendation, or any statement that a file is ready each need a new agreement.
