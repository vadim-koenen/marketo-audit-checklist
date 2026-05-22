# 03 — Lifecycle Definitions Canvas

Fill this out *collaboratively* with marketing leadership, sales leadership, and (if separate) the RevOps lead. Use a working session, not async. Print it if you have to.

The goal is for every stage in your lifecycle to have a one-sentence definition, a named owner, clear entry criteria, clear exit criteria, and agreed-upon downstream actions — written down and signed off on by the people whose budgets and OKRs depend on the definitions.

Most "Marketo problems" are really problems with this document not existing.

---

## Stage: Lead (pre-MQL state, however your team names it)

- **One-sentence definition:**
- **Who owns this stage:**
- **Entry criteria (specific):**
- **Exit criteria (to MQL):**
- **What marketing is actively doing to people in this stage:**
- **What sales is doing to people in this stage (if anything):**

---

## Stage: MQL (Marketing-Qualified Lead)

- **One-sentence definition:**
- **Who owns deciding "this is an MQL":**
- **Entry criteria** (be specific: behavior + score + any explicit signals like form fill, requested demo, etc.)**:**
- **Exit criteria** (to SAL or back to nurture)**:**
- **SLA for sales follow-up after MQL:**
- **What marketing stops doing once a person hits MQL** (suppression rules)**:**

---

## Stage: SAL (Sales-Accepted Lead)

- **One-sentence definition:**
- **Who owns the accept/reject decision:**
- **Entry criteria:**
- **Exit criteria** (to SQL or rejection)**:**
- **Action sales is committed to** (first touch within how many hours, how many touch attempts, sequence enrollment)**:**
- **What happens to rejected leads:**
  - [ ] Back to nurture
  - [ ] Hard-suppressed
  - [ ] Recycled after N days (specify N: ___)
  - [ ] Score reset and re-eligible for MQL
  - [ ] Other: ___

---

## Stage: SQL / Opportunity Created

- **One-sentence definition:**
- **Who owns this stage:**
- **Entry criteria** (specific)**:**
- **Exit criteria** (won / lost / stalled)**:**
- **What marketing is doing to the account while opportunity is open** (suppression? influence campaigns? targeted ABM?)**:**

---

## Stage: Customer / Closed-Won

- **One-sentence definition:**
- **Who owns the customer marketing motion:**
- **Entry criteria:**
- **What marketing is doing for the account post-close** (onboarding, advocacy, upsell, etc.)**:**

---

## Stage: Lost / Recycle

- **One-sentence definition:**
- **Who owns this stage:**
- **What happens to the account after lost** (cooldown period, re-eligibility criteria, suppression rules)**:**
- **Conditions under which a lost account can be re-MQL'd:**

---

## Stage: Stalled (if your team tracks this)

- **One-sentence definition:**
- **Who notices a deal has stalled, and how:**
- **What fires automatically when stall criteria are met:**
- **What marketing is permitted to do to a stalled-deal account:**

---

## Cross-stage agreements

- **The single metric the leadership team will use to judge whether a quarter went well:**
- **Who is allowed to change any of the definitions above:**
- **How definition changes get communicated to the systems team:**
- **Cadence for re-reviewing this document:** (quarterly recommended)

---

## Sign-off

Once filled in, this should be signed (or at minimum acknowledged in writing — Slack thread, email confirmation) by:

- [ ] VP of marketing: ______________________________
- [ ] VP of sales: ______________________________
- [ ] RevOps lead: ______________________________
- [ ] Marketo admin: ______________________________
- [ ] (If applicable) head of customer success: ______________________________

Date signed: ______________________________

Next scheduled review: ______________________________

---

## Why this matters

Definitions drift. Drift is the source of most of the "quiet" Marketo problems documented in [`04-quiet-bugs-catalog.md`](./04-quiet-bugs-catalog.md). A team that re-reviews this document quarterly catches drift before it produces broken reports. A team that does not, watches three different versions of "MQL" appear in three different dashboards by Q3.

This document is the foundation the tooling audit ([`02-instance-health-checks.md`](./02-instance-health-checks.md)) is supposed to be enforcing. Without it, the tooling audit is guessing.
