<!-- save-to: 05-rollout/incident-note.md | commit: Write the go-live incident note. -->
# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From 00:02 to 11:42 on go-live day, the system held six files with a wrong Screen status because Northline switched off its v2 feed at midnight on Sunday and the pilot was still calling it. Every Screen call timed out with no answer, and the harness wrote "review, case: none" instead of saying it got no answer. The Screen connection is Marlow's, and the outage lasted about 11 hours 40 minutes.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:55 Found where it fails: the Screen call gets no answer, since midnight.
- 10:57 Triage call: Fix today.
- 11:00 Holding message to Priya.
- 11:07 Messaged Elena with the evidence.
- 11:12 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:42 Marlow IT points the pilot at the v3 feed.
- 11:44 Canary: Kestrel drafted once. Screen answered in 190 ms, clear.
- 11:47 Re-drafted Kestrel.
- 12:15 Re-drafted every file from the outage window (six files).
- 12:22 Priya confirms the re-drafted queue.

## What we first thought

I think the Screen call to Northline is failing, since the overnight batch, after my update had already passed its check run with "Screen answered: clear, 180 ms", because every Screen call since then has timed out after 30,000 ms with no answer, right after Marlow IT reloaded the firewall rules. The harness turns that missing answer into "review, case: none", so all six drafts show a status Northline never set. Kestrel was clear on Friday, and my update only changed the memo layout ("Prompt unchanged").

## Triage

Fix today. Why: It is Fix today because Screen is returning nothing: every call to Northline has timed out since the firewall reload. It is not Stop because no wrong figure reached anyone and the drafts show review, never clear, with nothing sent or cleared. And it cannot wait for the weekly fixes because every draft today shows a status Northline never set, and Kestrel goes to committee at 14:00.

## Who it affected

Six files, drafted between 00:02 and 09:04: Albury Tooling, Fenmore Dairy, Kestrel Tools, Harbor & Co, Copperline Foods and Ridgeway Print. What did not happen: no draft said clear when it wasn't, nothing was sent, cleared or booked, and Priya held Kestrel's 09:04 draft, so no wrong status reached the committee.

## What we did and what happens next

At 11:44 I tested Kestrel on its own, then re-drafted all six files with fresh Screen data. Priya confirmed at 12:20. Next: when Screen gives no answer, the draft will say "no answer from Northline, needs a person" instead of "review", so an outage can never look like a real status. Owner: me (FDE), by Friday, tested on the Harbor, Kestrel and Copperline files before it goes live.

## When you will hear from us again

I will update you by 17:00 today, once all six re-drafted files are checked against Northline.
