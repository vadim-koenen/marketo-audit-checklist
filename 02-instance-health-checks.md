# 02 — Instance Health Checks

Once the operating layer is reconciled (see [`01-operating-layer-interview.md`](./01-operating-layer-interview.md) and [`03-lifecycle-definitions-canvas.md`](./03-lifecycle-definitions-canvas.md)), the tooling audit becomes much sharper because you know what the system is supposed to be enforcing.

This is the audit most consultants start with. It is deliberately placed second in this checklist.

For each section, work item-by-item, document findings, and decide whether to fix this quarter or backlog.

---

## Section 1: Smart campaigns

- [ ] List all smart campaigns that have not fired in the last 90 days. For each: is it dormant by design, or quietly broken?
- [ ] List all smart campaigns where the smart list references a field that has not been populated in the last 90 days. Each is a silently shrinking segment.
- [ ] List all triggered campaigns that fire on both Lead and Contact records for the same person. Each is a likely double-count.
- [ ] List all smart campaigns with a Wait step over 30 days. Verify each is intentional, not a leftover from a one-time campaign.
- [ ] List all smart campaigns that send an [operational email](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational). Verify each one is a receipt, a confirmation or an auto-responder. Operational emails ignore unsubscribes.

## Section 2: Programs

- [ ] List all programs in default status that have members. Programs without status flow are tracking, not progressing leads.
- [ ] List all programs whose acquisition program logic relies on a non-stamped field. (Stamped acquisition tracks the first program; un-stamped re-attributes on every program touch.)
- [ ] List engagement programs whose stream cadence has not been reviewed in six or more months.
- [ ] Verify lifecycle and operational programs have explicit owner tokens.
- [ ] Verify program-level tags are populated and consistent across the last six months of new programs.

## Section 3: Fields

- [ ] List custom fields not referenced in any smart list, smart campaign, or program. Each is overhead.
- [ ] List fields with fill rate below ten percent that are referenced in any smart list. The smart list is filtering on a near-empty field.
- [ ] List fields used in scoring whose values can be set by sales (vs. behavior-derived). Score inputs that humans can manipulate are tactical risks.
- [ ] List fields where Marketo and Salesforce have conflicting field-level history (last-updated source mismatch).
- [ ] Verify all fields used in lifecycle logic are sync-blocked from being overwritten by the wrong source.

## Section 4: Tokens and folders

- [ ] List all tokens at the root program level that are overridden in two or more child programs. Overrides in child programs are intentional; tokens that are *only* ever overridden are smell.
- [ ] List programs not in the agreed folder structure.
- [ ] Verify naming conventions are consistent in the last six months of new programs.
- [ ] Verify any tokens used in subject lines or preview text have fallback values for empty cases.

## Section 5: Suppression and unsubscribes

- [ ] List all suppression segments. Verify each is mutually consistent with scoring — you should not be suppressing a person while simultaneously scoring them up.
- [ ] List any marketing email that is marked operational. Marketo [stops marketing emails to unsubscribed people](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/email-marketing/deliverability/understanding-unsubscribe) without an extra filter, but an operational email still goes to them.
- [ ] Verify suppression for "unengaged" leads has a consistent definition across teams (and is not contradicted by an active nurture program).

## Section 6: Integration with Salesforce

- [ ] Export the [Salesforce sync errors](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/crm-sync/salesforce-sync/salesforce-sync-errors) once a week for a month, because Marketo only shows the last five days. Group by error type. Address the top three.
- [ ] Verify lifecycle status changes flow Marketo → Salesforce cleanly and do not fight Salesforce-side automation (validation rules, workflows, flows).
- [ ] List the Marketo programs that should sync to a Salesforce campaign. Verify each one actually does. They [do not sync unless the statuses match exactly](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/crm-sync/salesforce-sync/sfdc-sync-details/how-to-match-program-statuses-and-salesforce-campaign-statuses-prior-to-sync).
- [ ] Verify lead-to-contact conversion preserves the necessary Marketo behavior history (interesting moments, score, program history).
- [ ] Verify Marketo's sync user has the correct field-level security on every field Marketo reads or writes.

## Section 7: Email and deliverability

- [ ] Verify SPF, DKIM, and DMARC are aligned for every sending domain.
- [ ] Verify list-unsubscribe headers are present on all email sends.
- [ ] Verify CAN-SPAM postal address is current.
- [ ] Pull bounce rates by sending domain for the last 30 days. Investigate any domain above two percent.

---

## After the audit

Group findings by:

1. **Quick wins** — fixable in under an hour, no cross-team dependency. Do these first.
2. **This quarter** — requires coordination with sales/RevOps but valuable.
3. **Backlog** — requires a strategic decision (re-platforming, re-modeling lifecycle, etc.) and should not be addressed without explicit leadership scope.

Pair this with [`04-quiet-bugs-catalog.md`](./04-quiet-bugs-catalog.md) — many findings here will surface the patterns documented there.
