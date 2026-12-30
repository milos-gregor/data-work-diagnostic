# Worked example — one ticket, card by card

This example shows the method in motion. The company is fictional. Copy the moves, not the nouns. Read it once as a story: a polite ticket arrives, the frame is repaired, later phases catch what Idea alone cannot catch, and the if-false line finally matters when the VP’s story fails.

You do not need this example in order to run a phase. You need it when you want to see how the phases connect on one ticket.

**Company:** mid-stage SaaS. Eight people touch data.  
**Weight:** Standard.  
**Ticket as it arrived:**

> Build a churn dashboard so CS can see who’s leaving. Prove that churn is getting worse. Prefer Friday.

**Sponsor:** VP Customer Success.  
**Team:** one analytics engineer, one BI analyst.

What follows is the same ticket, handled with this book.

---

## Minute 0 — Find the phase

The ask has not been accepted. You are in **Phase 1 — Idea**.

Walk the ask with 5 Whys before you treat the ticket as work. Why a dashboard? So CS can see who is leaving. Why does that matter? Churn may be worse. Why this month? They may change the save-offer playbook. Why Friday? The board pack — a date, not a decision. The 20% stays an unverified anchor.

Open the Idea checklist. Failed boxes:

- Decision: no decision is named.  
- “Prove that”: the ticket asks to prove that churn is getting worse.  
- If-false: the if-false action is missing.  
- Decision owner: no decision owner is named.  
- Friday: a delivery question, not an Idea decision.  

Open **P01**. Confirm: *If churn is flat, what do we do Monday?* The VP has no written answer. Hole confirmed.

**Repair:** Do not just return the ticket if you can draft the five lines yourself. The analyst drafts:

- Decision: whether to change the save-offer playbook  
- If-true: pilot save-offers on segment S within 30 days  
- If-false: do not change the playbook; open a payment-fail / onboarding review  
- Owner: VP CS (decision) / Analytics (evidence)  
- Anchor: “churn is up 20%” — unverified (**P05**)

Decision Record stub goes on the ticket the same day. Idea checklist passes. Friday is noted, not accepted.

---

## Design — the metric admits holes

Phase 2 checklist. The analyst writes a contract:

- Metric: voluntary cancels / paid logos  
- Owner: Analytics  
- Definition link: `churn` card (**A01**, **P13**)  
- Blind spots: payment-failed logos excluded; paused subscriptions excluded from “active”; survivor risk on the CRM extract (**P08**, **P11**)  
- Guardrail: payment-failed logos / paid logos, watched separately from voluntary cancel  
- Proxy watch: support-ticket volume is not churn (**P10**)

Finance and CS define “churn” in one sentence each. The sentences differ. **A01** fires. The card is written before SQL hardens.

CS also keeps save-offer eligibility in a SharePoint list. The dashboard will join it. Nobody owns the list. **M01** fires. The mapping gets an owner, a dated definition, and a named file. Design does not pass while that lookup is “just a helper” (**M04**).

Design passes.

---

## Compliance — PII appears mid-build

Someone joins marketing events and finds emails, fragments of ticket text, and card-last-four from an old export.

Phase 3 wakes up. Risk bump: hard PII + payment-adjacent.

Cards:

- **P19:** hashed email is still personal data  
- **P20:** “we’ll clean PII after launch — sales wants Friday”  
- **P15:** Legal is not a named owner yet  

Repair: classify High. Drop email, PAN, and last-four from the dashboard and from the datamart columns CS does not need (**P17**). A hashed email would still be personal data (**P19**), and this dashboard does not need an identifier. Access: CS managers only. No Sheets export (**P18**).

Waiver temptation refused. A process waiver cannot invent lawful basis. Control Record: sensitivity High; dashboard may not show raw email.

---

## Development — the paused subscription

Second engineer reviews. Not the author (**P21**).

Review script (**P22**) asks: which cohort can this drop?

The join drops paused subscriptions (**P23**). Design had already excluded paused from “active.” The contract said so; the pipeline note did not. Repair: declare the exclusion on the pipeline note and the test. Do not restore paused into active. Decision Record still serves the save-offer pilot (**P24**).

---

## Testing — break it before CS believes it

Happy-path screenshot is rejected (**P27**).

Bad cases:

1. Feed only survivors → metric must warn (**P11**, **P27**)  
2. Break payment-fail filter → pipeline fails loud (**P28**)  
3. Window ±7 days → must not flip up/down in silence (**P29**)  
4. Eligibility file with a missing logo → unmatched keys fail loud (**M03**)

Falsify band frozen **before** the stakeholder readout (**P31**):

> If the voluntary-cancel rate does not rise by at least 2 percentage points month over month after the definition freeze, treat the VP story as unsupported and do not start save-offers.

---

## Integration — the LLM wants to write to the CRM

Side request: *Add an LLM that explains churn and auto-drafts emails.*

Phase 6 checklist. Trace the path. Auto-draft **and send** is act (**P36**). Demo is not eval (**P35**).

Repair for v1: in-app draft only, human accept, no CRM write, no send. Wake trigger written: *any CRM write or customer send reopens Phase 6.*

Kill switch is irrelevant while act is off. Gold set can wait until drafts become customer-visible.

---

## Delivery — not Friday

Phase 7. Friday fails **P41** and **P43**: there would be no reliable rollback owner over the weekend.

Repair: staging dry-run with masked data (**P45**). Rollback rehearsed once: previous datamart + dashboard version under 30 minutes (**P42**). Cutover Tuesday morning. Assumptions written (**P46**). Control Record: rollback owner = analytics engineer.

---

## Usage — the live meeting

Phase 8. The dashboard is live. CS opens it on Monday and treats the churn rate as the action (**P47**, **P54**).

Repair: the meeting note quotes the decision, the contract limits, the split, and the if-false path. The screenshot is not forwarded alone.

---

## Monitoring — four watches

Phase 9. Short list (**P58**):

1. Refresh failure (**P55**)  
2. Row-count drop > 30% (**P28**, **P59**)  
3. PII column reappears (**P60**)  
4. Payment-fail rate moves beyond its own band  

The fourth line is the guardrail named in Design. It is not part of the churn metric.

Each alert has an owner and a first-fifteen-minutes line (**P57**). No “dashboard viewed” page.

---

## Handover — light on purpose

Authors still on-call. **P65** does not fire. Cold-run stays later. One-pager still written: where the Decision Record lives; how CS requests a definition change (**P64**). Trigger: when CS ops takes on-call, run **P62**.

---

## Two weeks later — Usage again, when the story fails

Phase 8. Voluntary cancel is flat, so the falsify rule blocks save-offers. The payment-fail guardrail is up.

Decision Record: if false → payment / onboarding review, **not** save-offers.

VP: *We built the dashboard. Start save-offers.*

Cards: **P48** (the chart is asked to confirm the save-offer story), **A02** (rank vs evidence), a pattern close to **P72** (sunk cost on the build), **A05** if anyone wants a verbal waiver.

Repair: trade-off table in writing. Save-offer pilot does **not** start. Payment-fix project opens. Outcome written on the Decision Record.

Post-mortem lite (**A04**): the if-false line, written before the first commit, prevented sunk-cost theater.

---

## What comes next

Finance asks for the datamart → Phase 11, **P66**, **P67**.  
Old Excel churn tracker hits 90 days of zero use → Phase 12, **P72**, **P73**.

---

## What to steal

1. “Prove that X” opens **P01**. It is a rewrite, then a return if needed.  
2. Decision Record before charts.  
3. PII opens Phase 3 even on a small team.  
4. AI auto-email is Phase 6, not a dashboard widget.  
5. Friday is a **P41** check, not a personality test.  
6. The if-false line closes the loop when the VP story fails.  
7. Second consumer opens Phase 11.

The ticket started as a request to prove a story. It ended as a decision with an owner, a repaired metric, a PII stop, a refused Friday cutover, and an if-false line that survived pressure. That is the shape of the book: not a ceremony, a sequence of repairs that a stranger can follow.

Monday’s move: take the next real ticket, open Phase 1 in `phases.md`, and run the checklist.

---

## When the checklist is not enough

These three cases are teaching cases, not field reports. They show where a checklist stops helping.

**The list arrives after the pack.** A team builds the Friday board chart first and opens Idea on Monday. The checklist names the missing decision. The pack has already gone out. The repair is still useful for the next ticket. It cannot unsend Friday.

**The hole is confirmed and ignored.** Testing freezes the stop rule. The number comes back flat. The sponsor starts the playbook anyway, and no one writes a waiver. The checklist did its job. The decision owner did not. A card cannot replace the person who owns the verdict.

**The repair stays on paper.** Development declares the paused exclusion. Nobody adds the test. Two months later a new engineer “fixes” the filter and the rate jumps. The checklist caught the hole once. Without the test, the hole returns.

The book is a diagnostic tool. It does not force a room to wait for evidence.
