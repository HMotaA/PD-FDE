# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan
> Marlow, commercial onboarding. Your first meeting with the sponsor.

You have chosen Marlow. Before anyone has mapped the desk, you pitch Dana Ruiz a first plan. You do not know enough yet, and that is normal: say what you know, what you would build, and what you still need to find out.

Talk it through with your group, then write your own. Each person commits their own copy with the message `Pitch Marlow to Dana.` In Module 6 you compare this pitch with your finished dossier.

Keep each part to a short paragraph, or one sketch. The whole pitch should take two minutes to present.

## 1. The problem or the use case

What is broken, and the use case you would focus on first. Cite `marlow/engagement.md`.

iles on the desk take too long to clear, mainly because compliance keeps sending them back. The median file takes 11 days and is returned an average of 2.3 times. The desk handles about 40 files a month (118 last quarter), so this rework adds up quickly. In a sample of 30 files, two causes account for about two-thirds of the return reasons: missing source documents (14 of 34) and filings under the wrong legal entity (9). The wrong-entity errors came from nine different relationship managers, which shows the problem is in the process, not in any one person.

I would start with missing source documents and wrong-entity filings, since together they cause most of the returns. That means fixing how files are put together and checked before they go to compliance, so they arrive complete and under the right entity the first time. Screen status and undisclosed proceeds come after that.
_____

## 2. How the work is done today

Who touches a file, and which systems hold what? One or two sentences. Cite `marlow/README.md` or `marlow/cast.md`.

Marlow's commercial onboarding desk builds each credit file across five systems. Atlas holds the client record and names the relationship manager who owns it, RM-220 for Priya Shah. Vault holds the client's documents and the legal entity each one is filed under. Screen holds each client's sanctions status, run by Northline, and Elena Voss clears or escalates it. Memo holds the committee minute, which Ruth Pell writes after the committee sits. Ledger holds facility bookings, and Sam Okonkwo books a facility only after the minute exists. The relationship manager builds the file and signs anything that goes to committee, and compliance returns any memo that breaks policy. The desk takes a median of 11 days from request to committee pack.
_____

## 3. A rough system sketch

Boxes and arrows: what the system reads, what it drafts, and where a person signs. Ask Claude Code for a Mermaid diagram and paste it below.

Read the client's record in Atlas and documents in Vault, with their legal entity → Check every required document is present and filed under the client's entity → Draft a flag list of missing or wrong-entity items → Relationship manager fixes the flags and drafts the memo → Check Screen status is clear or escalated → Relationship manager signs the memo for committee → Elena Voss clears or escalates Screen → Committee sits → Ruth Pell writes the minute in Memo → Sam Okonkwo books the facility in Ledger
_____

## 4. How we will know it works

What would you measure, on how many files, before Dana funds the pilot?
I would measure two things on every pilot file: the cycle time from opening to clearance, and each compliance return with its reason. The baseline is today's desk median of 11 days and a mean of 2.3 returns per file.

The test runs on 15 consecutive files, with no files picked out or skipped. The pilot works if those 15 files reach a median cycle time of 5 days or less, with the four return reasons (missing source documents, wrong legal entity, screen status and undisclosed proceeds) at zero [in full / on the checks the pilot may run: confirm with Dana]. The funding rule requires all 15 consecutive files, so a result on fewer files does not meet the test.
_____

## 5. What we don't know yet

At least three open questions you would chase in week one.

Which zero-returns test applies. The engagement letter limits it to the checks the pilot may run, but Marlow's request says zero with no limit. I need Dana's answer before the pilot starts, since it decides what counts as a pass.
Whether the baseline figures match. The desk mean is 2.3 returns per file, which would mean about 69 returns across 30 files, but the sample shows 34 return reasons. I need to find out whether the sample differs from the desk as a whole or whether one of the counts is wrong.
Where the wrong entity gets chosen. Nine relationship managers made the same error, so something in the process allows it. I need to find out at what step the entity is picked and why the wrong one gets through, starting with how Priya does the work.
How missing documents get caught. I need to see how Elena is flagged when a source document is missing and how late that happens, and whether Ruth already has a template for the minute that could include a document checklist.
Whether enough files will come in, and who closes the pilot. At about 40 a month, the 15 files barely fit before 18 December. I need to check December intake with Sam and agree who tracks the open files and confirms the result after I leave.

## 6. The ask

What you need from Dana, Sam and compliance in the first week.

From Dana

A decision on the zero-returns test: whether the four reasons must be at zero in full or only on the checks the pilot may run.
Agreement up front on how a partial result will be treated if the 15 files are not complete by 18 December.
Approval to start the pilot with the first file that comes in, with no warm-up period.

From Sam

Expected file intake for December, so I can check whether 15 files will come in before 18 December.
An agreed handover: who tracks the open pilot files and confirms the result after I leave.
Time with Priya, Elena and Ruth to review how files are prepared, how missing documents are flagged, and whether a template for the minute exists.

From compliance

The return records behind the baseline, so I can reconcile the mean of 2.3 returns per file with the 34 reasons in the 30-file sample.
Confirmation of which checks the pilot may run, so the zero-returns test is measured on the right scope.
Each return on a pilot file logged the same day, with its reason, so results can be tracked as they come in.
_____
