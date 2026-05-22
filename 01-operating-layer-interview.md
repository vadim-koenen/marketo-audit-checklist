# 01 — Operating Layer Interview

The first week of any Marketo audit should not happen inside Marketo. It should happen in conversation with the people who own the decisions Marketo is supposed to enforce.

Ask these five questions *separately* to each of:

- Marketing leadership (VP or director of marketing)
- Sales leadership (VP of sales or head of sales)
- The SDR or BDR lead
- (Optional) the RevOps lead, if separate from marketing

Do **not** do this as a group session. The point is to surface where the answers diverge. Group meetings produce consensus that does not exist on Monday morning.

Take notes verbatim. Do not summarize. The exact phrasing tells you whether the team is using shared language or surface-level agreement.

---

## The five questions

### 1. What counts as a qualified opportunity this quarter, and who decides?

What you are listening for: do marketing and sales describe the same threshold? Do they describe the same decision-maker? "The MQL definition" is not the same answer as "a behavior + score + a stage transition + a human review." If anyone says "I'll have to check," that is your answer — there is no current consensus.

### 2. When marketing hands an account to sales, what is sales actually supposed to do in the first 48 hours?

What you are listening for: a specific, named workflow. "Reach out" is not a workflow. "Sequence enrolled, three touches over 48 hours, exit when reply received, ownership transferred to AE on reply" is a workflow. If the answer is vague from the sales side, the marketing handoff is being treated as a lead-list dump, not a transition.

### 3. When sales rejects an account, what should happen to that person, and who decides?

What you are listening for: a named state machine. Back to nurture? Hard-suppressed? Recycled in 90 days with new criteria? Score reset? Each is a different downstream automation. If the team does not have a clear answer, the rejection flow in Marketo is doing whatever the last admin guessed.

### 4. When an opportunity stalls, who notices and what fires?

What you are listening for: whether anyone owns the word "stalled." Most teams have an "opportunity created" automation and a "closed" automation, and nothing in between. Stalled opportunities are where marketing influence and re-engagement attribution gets lost — and where the SDR team thinks it owns nothing.

### 5. How does the team agree that a quarter went well?

What you are listening for: the metric leadership actually celebrates vs. the metric Marketo is reporting on. If they are not the same metric, every Marketo report is producing political tension nobody wants to name.

---

## After the interviews

Write down every answer. Highlight where any two stakeholders gave materially different answers to the same question. That list of divergences is your actual audit scope.

Do not try to fix any Marketo plumbing until those divergences are reconciled *in writing*, with names attached. The plumbing changes you would have made before the reconciliation almost certainly enforce the wrong agreement.

When you have the reconciled answers, move to [`03-lifecycle-definitions-canvas.md`](./03-lifecycle-definitions-canvas.md) to capture them in a single document everyone signs.
