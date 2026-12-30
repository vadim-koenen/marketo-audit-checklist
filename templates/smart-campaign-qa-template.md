# Smart Campaign QA Template

Use one copy of this per smart campaign you are reviewing during an audit. Or adapt it as a standing template for new campaigns going forward.

Copy this file, rename it `<campaign-name>-qa.md`, and fill in each section.

---

## Campaign identification

- **Name:**
- **Program:**
- **Owner (current):**
- **Owner (when last reviewed):**
- **Type:** Triggered / Batch / Both
- **Status:** Active / Inactive / Draft

## Purpose

- **One-sentence purpose:**
- **Who is the intended audience:**
- **What is the intended outcome:** (behavior change, score change, lifecycle transition, alert, data update, etc.)

## Smart list

- **Filters used** (list each one, brief):
- **Filters referencing fields with under ten percent fill rate** (list):
- **Filters referencing soft-deprecated or legacy fields** (list):
- **Estimated member count today:**
- **Estimated member count 90 days ago:**
- **Change pattern:** steady / growing / shrinking / spiky

## Flow

- **Step-by-step flow steps** (numbered list):
- **Any Wait step over 30 days:** (yes/no, and which step)
- **Any step that updates a field used in another smart list** (cross-campaign dependency)**:**
- **Any step that sends communications:** yes / no
  - If yes — is the email marked operational? Operational emails ignore unsubscribes, so use them only for receipts, confirmations and auto-responders.
  - If yes — is there an explicit suppression block for any audience that should not receive this?

## Salesforce interaction

- **Does this campaign sync to a SFDC campaign?** yes / no
  - If yes — name of the SFDC campaign:
  - If yes — do the program statuses match the campaign statuses exactly? They do not sync otherwise. yes / no
- **Does this campaign create or modify SFDC tasks?** yes / no
- **Does this campaign create or modify SFDC records** (lead, contact, opportunity)**?** yes / no

## Triggered-only checks (if Triggered)

- **Trigger fires on:** Lead / Contact / Both
  - If Both: is there a check that prevents double-firing on a single person across the two records?
- **Average fires per day** (last 30 days)**:**
- **Any "wait until" smart list step that could starve the trigger:** yes / no

## Batch-only checks (if Batch)

- **Schedule:**
- **Approximate runtime:**
- **Idempotency:** would re-running on the same audience produce the same result? yes / no
- **Concurrency:** are there any other batch campaigns that overlap in audience and runtime?

## Findings

- **Open issues** (list things found during QA that need follow-up):

## Decision

- **Reviewed by:** ______________________________
- **Date:** ______________________________
- **Decision:**
  - [ ] Keep as-is
  - [ ] Modify (note required changes above)
  - [ ] Deprecate
  - [ ] Re-platform (move to a different program structure)

## Notes for future reviews

- (Anything the next reviewer should know — context, history, prior decisions.)
