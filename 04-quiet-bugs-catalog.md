# 04 — Quiet Bugs Catalog

These are patterns I have found inside otherwise-clean Marketo instances. None of them throw an error. None of them get flagged in a standard health-check report. They cost the business a few thousand dollars per quarter each, every quarter, and they hide in plain sight.

For each pattern below: what it looks like, why it matters, how to detect it.

Treat this catalog as a parallel pass while running [`02-instance-health-checks.md`](./02-instance-health-checks.md).

---

## 1. Smart list filtering on a stale field

**What it looks like:** A "key segment" smart list filtering on a custom field that no integration or form has populated in the last 18+ months. The segment is silently shrinking each month as people change companies, churn, or get cleaned out.

**Why it matters:** Every campaign targeting this segment is reaching fewer people than reported. Pipeline attribution from "key segment" is shrinking too. Leadership thinks the segment is steady; it is not.

**How to detect:** Pull a list of all smart list filters that reference custom fields. For each field, check fill rate over the last 90 days. Fill rate near zero combined with a smart list reference is the signal.

---

## 2. Lifecycle program double-counting via lead + contact

**What it looks like:** A lifecycle trigger that fires on both Lead and Contact record updates for the same person. When a lead converts to a contact, both records' triggers fire, and the lifecycle stage update happens twice, producing two "MQL → SAL" entries for one person.

**Why it matters:** MQL counts are inflated, conversion rates from MQL to SAL look better than reality, and the SDR team experiences "duplicate alerts" they learn to ignore.

**How to detect:** Pull the change data feed for the lifecycle status field over the last 60 days. Group by person ID. Anyone with the same stage transition appearing twice within a few minutes is a candidate. Cross-reference with lead-to-contact conversion dates.

---

## 3. Scoring decay expiring the wrong behaviors

**What it looks like:** A scoring program with a global "decay 30-day-old behaviors" rule, but no exclusion for high-intent behaviors (product trial signup, pricing page visit, demo request). The decay quietly demotes these signals along with everything else.

**Why it matters:** High-intent leads stop hitting the MQL threshold because their core signals decayed before sales got to them. The team thinks the model is calibrated; it is over-aggressive on exactly the wrong behaviors.

**How to detect:** Pull a list of people who had a high-intent behavior (demo request, trial signup, pricing visit) more than 30 days ago and are no longer above MQL threshold. If the count is non-trivial, the decay rule is too aggressive on signals that should not decay on a 30-day cycle.

---

## 4. Alert nobody reads

**What it looks like:** A "send alert" smart campaign emailing a sales manager every time anyone in their territory hits the website. Volume: dozens per day. The sales manager stopped reading these alerts 14 months ago. The campaign is still firing, the manager is still officially "notified," and no one has corrected the false sense of coverage.

**Why it matters:** Leadership believes there is a hot-account alerting workflow. There is not. There is an email being auto-filed to a folder.

**How to detect:** Ask the recipient of each high-volume alert directly: "what do you do when you receive this?" If the answer is anything other than a specific action taken in the last week, the alert is theater. Decide whether to lower the volume, change the recipient, or kill the alert.

---

## 5. Suppression segment that conflicts with scoring

**What it looks like:** A "suppress unengaged" segment (criteria: no email open in 90 days) combined with a scoring program that adds points for website visits regardless of email engagement. The same person can be in the suppression segment AND have their score climbing, leading to MQL alerts on people whom marketing has decided to stop emailing.

**Why it matters:** The SDR team sees alerts on "hot" leads, reaches out, and gets ghosted — because the person has been telling you (via email behavior) that they do not want to engage.

**How to detect:** Pull the intersection of (suppressed for unengagement) and (score above MQL threshold). Any non-zero count is the bug. Reconcile: either remove from suppression because the behavior signal is real, or exclude the suppressed segment from scoring entirely.

---

## 6. Acquisition program reattributing on every touch

**What it looks like:** Acquisition program logic that updates the acquisition program field on every program touch instead of stamping the first one. The "source" of every customer becomes whatever the last marketing program they touched was.

**Why it matters:** Marketing-source attribution is wrong. Programs at the bottom of the funnel get credit for sourcing pipeline they did not source. Top-of-funnel programs look underperforming because their attribution gets overwritten.

**How to detect:** Pull the acquisition-program field history for any closed-won deal. If it changed more than once after creation, the stamping logic is wrong. (Marketo will not stamp a person whose Acquisition Program is already populated, *if* the logic is configured correctly. Many instances have it configured to always overwrite.)

---

## 7. Webinar program that never synced to its SFDC campaign

**What it looks like:** A webinar program in Marketo is supposed to sync to a Salesforce campaign. The campaign exists, but the two use different statuses, and a program and a campaign [do not sync unless the statuses match exactly](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/crm-sync/salesforce-sync/sfdc-sync-details/how-to-match-program-statuses-and-salesforce-campaign-statuses-prior-to-sync). If someone saw that error and moved on, the sync was never set up. Sales cannot tell from Salesforce who registered and who attended.

**Why it matters:** Post-webinar follow-up motions degrade because sales cannot differentiate "registered" from "attended" without going into Marketo. Most won't.

**How to detect:** List the webinar programs from the last quarter. For each one, check that it is synced to a Salesforce campaign. Then open that campaign and look for the people who attended.

---

## 8. Form fill that does not trigger lifecycle

**What it looks like:** A high-intent form (demo request, contact sales, pricing inquiry) that posts to a Marketo program — but the program's smart campaign for "set to MQL on form fill" was disabled six months ago during a cleanup and never re-enabled.

**Why it matters:** Inbound high-intent inquiries quietly stack up in nurture instead of getting routed to sales. The team thinks inbound is slow; it is actually being silently absorbed.

**How to detect:** Pull recent submissions of high-intent forms. Cross-reference with the people's current lifecycle status. If they are sitting in early-stage nurture after a demo request, the lifecycle trigger is broken.

---

## 9. Engagement program with stale stream

**What it looks like:** An engagement program whose stream cadence and content have not been reviewed in 12+ months. Members are still being enrolled. They are receiving content that is no longer aligned with current positioning, or content that references retired products.

**Why it matters:** Brand drift. Unsubscribes from people who would otherwise be re-engageable. Conflicts with the messaging current campaigns are running.

**How to detect:** Pull every active engagement program. For each, when was the last time content was added or updated? Anything older than 12 months needs a review.

---

## 10. Sync user with insufficient field-level security

**What it looks like:** The Marketo-to-Salesforce sync user is missing field-level security on a field that Marketo expects to read or write. The sync silently fails on that field; the rest of the record syncs. No error visible in Marketo Admin.

**Why it matters:** Lifecycle changes, scoring updates, or interesting moments fail to flow through. Reports look right on one side and wrong on the other.

**How to detect:** Pull Salesforce login history for the Marketo sync user, then pull every field Marketo reads/writes per the integration documentation. Compare against the sync user's field-level security in Salesforce. Any field marked "Read" or "Write" by Marketo but blocked in field-level security is a candidate.

---

## How to use this catalog

For each item, set a 30-minute timebox: detect, document, decide whether to fix this quarter or backlog. Most of these bugs are individually small. The point is that several of them stacked together create the "Marketo is broken" feeling without any single thing being broken.

Fixing three of them in one quarter measurably improves the trust between marketing, sales, and RevOps. That trust is what makes the next round of investment in the system worth doing.

## Contributing

This catalog is intentionally extensible. Pull requests welcome with the same structure: what it looks like, why it matters, how to detect it. Real anonymized cases preferred over hypotheticals.
