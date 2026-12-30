---
name: data-work-diagnostic
description: >-
  Runs the diagnostic checklist from Where Data Work Goes Wrong: pick the work
  phase, scan the checklist, open matching problem cards, confirm the hole, and
  propose a repair. Use when reviewing analytics or AI tickets, dashboards,
  metrics, go-lives, PII, model integrations, “prove that” requests, config,
  master data, mappings, uploads, overrides, or when the user asks what can
  go wrong in a data-work step.
---

# Data work diagnostic

Self-contained skill for *Where Data Work Goes Wrong*. Everything needed to run the method lives in this folder. Do not ask the user to share the book.

## When to use

Use this skill when the user:

- shares a ticket, Slack request, metric, dashboard, model, go-live, or incident
- asks what can go wrong in a data / BI / AI step
- asks to review work for cognitive or delivery bias
- wants a Decision Record, return reason, or fix
- asks to comment on a Jira issue, an Azure DevOps work item, or any tracker task
- shares work whose number depends on config, master data, a mapping, a lookup, an upload, a spreadsheet source, or an override

Do **not** dump the bias encyclopedia. Do **not** invent legal advice. Do **not** pitch products unless the user asks for tools.

## Work-item mode

Use this mode when the input is a Jira issue, an Azure DevOps work item, or any tracker task.

- Read the key, title, description, acceptance criteria, comments, Decision Record, and launch or rollback note.
- Do not ask for secrets, raw PII, or production credentials.
- Return one short diagnostic comment in the default output template below.
- Propose Pass / Return / Hold. Do not treat the proposal as the human verdict.
- Do not change status, merge, approve a pull request, or accept residual risk.
- If a confirm answer is missing, mark the line unknown, ask the card’s confirm question, and propose Return or Hold.
- If rank wants a control skipped, open A02 or A05 and ask for a written waiver.
- If a spreadsheet, mapping, config, master data, upload, or override is on the path, run the Manual inputs checklist.
- If Manual inputs is skipped, the skip and the wake trigger must be on the ticket.

## Source of truth

This folder is complete. Read only what you need, in this order:

1. [phases.md](phases.md) — start signals, weight, leaving notes, exit rules; Idea also has the 5 Whys tip; Manual inputs has its opening paragraphs
2. [checklists.md](checklists.md) — phase scan lists, always-on, and manual inputs
3. [cards.md](cards.md) — full problem cards (`P01`–`P76`, `A01`–`A08`, `M01`–`M08`). Search for the card heading (`### P01`) and read that card. Do not load the whole file.
4. [symptom-index.md](symptom-index.md) if the user only quotes a sentence
5. [card-index.md](card-index.md) if you need the card name or phase
6. [forms.md](forms.md) when drafting a Decision Record, waiver, contract, or cold-run
7. [crosswalk.md](crosswalk.md) only when a Book 1 ID needs a pointer
8. [example.md](example.md) when the user wants one ticket walked card by card

Never send the user back to a missing book for card text, a confirm test, or a fix. If two files disagree, `cards.md` wins.

## Workflow

Copy and track:

```
- [ ] 1. Identify phase (or always-on / manual inputs)
- [ ] 2. Set weight: Lite / Standard / Heavy (+ risk bump?)
- [ ] 3. Run that phase checklist; also Always-on or Manual inputs when they apply
- [ ] 4. Open cards for failed or unknown boxes
- [ ] 5. Confirm each hole with the card test, or ask the confirm question
- [ ] 6. Propose repair, verdict, next step
```

### 1. Identify phase

| If the work is about… | Phase |
|------------------------|-------|
| A new ask, “prove that”, exploration | 1 Idea |
| What to count, define, or model | 2 Design |
| PII, money, access, “internal only” | 3 Compliance |
| SQL, notebook, PR, model build | 4 Development |
| Trusting the result, tests, slices | 5 Testing |
| LLM / API that advises or writes | 6 Integration |
| Cutover, rollback, Friday ship | 7 Delivery |
| Live report, dashboard, or metric used to decide | 8 Usage |
| Alerts, freshness, silent failure | 9 Monitoring |
| Someone else must run it | 10 Handover |
| Shared datamart / metric change | 11 Expand |
| Unused or duplicate asset | 12 Sunset |
| Language, rank, blame, self-grade | Always-on |
| Config, master data, mapping, upload, override | Manual inputs |

Confirm the phase from the opening paragraphs in `phases.md`. Confirm Manual inputs from the opening paragraphs in that section. If the user only quotes a sentence, open the symptom index first.

If a phase checklist line names an `M` card, run the Manual inputs checklist before you leave that phase. If no typed, uploaded, or edited value is on the path, write the skip and the wake trigger.

If you are in the Idea phase and the ask names a chart, a model, or a date, and not a decision, use the 5 Whys tip in `phases.md`. Ask why until you can write the decision, the if-true action, the if-false action, and the decision owner — or until the next why is only rank, urgency, or “they already know.” Do not invent the missing decision. Five is not a quota.

### 2. Weight

Use the weight table for that phase in `phases.md`.

- **Lite:** 1–3 people, personal/team dashboard
- **Standard:** shared warehouse or more than one consumer
- **Heavy:** audit, regulated data, money, customer-facing acting AI
- **Risk bump:** If the work touches hard personal data, money, or an AI/API that writes to a system of record or acts on a customer, jump one weight **now** — even if the team is small. Size does not cancel blast radius.

The question stays the same. Only the evidence gets thicker.

For Integration, also use the HITL-by-impact table in `phases.md`.

### 3–5. Checklist and cards

Run the phase checklist from `checklists.md`. When Always-on or Manual inputs applies, run that checklist too. Mark each line **pass**, **fail**, or **unknown**. For every failed or unknown line, search `cards.md` for the card heading and open that card.

On each card follow: **spot → confirm → fix → close**.

A hunch is not a confirmed hole. If the ticket text cannot confirm the line, mark it unknown and ask the card’s confirm question. Do not treat unknown as pass, and do not list it as a confirmed problem.

- **Return** when an unknown or missing line is required to leave the current phase, and the requester can answer now: the decision, the if-false action, the decision owner, a mapping owner, a rollback owner.
- **Hold** when the work must pause until a later date, a missing rehearsal, or a person who is not available yet. Name the date, the owner, and the trigger.

If rank, two meanings of one word, sponsor self-grading, or blame is blocking the repair, open the always-on card first (`A01`–`A08`).

If an unowned mapping, upload, override, or master-data value is blocking the repair, open the manual-input card first (`M01`–`M08`).

### 6. Verdict

| Verdict | Meaning |
|---------|---------|
| **Pass** | Evidence is there. Continue. |
| **Return** | Something essential is missing, or an essential confirm question is still unanswered. Give the exact question. |
| **Hold** | Pause until a later date, rehearsal, or person. Name date, owner, and trigger. |

A verbal “looks fine” is not a verdict. Leave the phase only when the exit rule in `phases.md` is true.

## Output template

Default answer, including a ticket comment. Keep it short enough to paste:

```markdown
**Phase and weight:** [number + name, Always-on, or Manual inputs], [Lite / Standard / Heavy] — why this phase
**Failed cards:** [card IDs and one phrase each; list unknown lines separately]
**Confirm question:** [the one open question, or none]
**Proposed verdict:** Pass / Return / Hold — one sentence
**Question back:** [the one sentence the assignee or sponsor should write next]
```

Use the long template only when the user asks for a full diagnosis, the complete checklist, or a Decision Record stub:

```markdown
## Phase
[number + name, Always-on, or Manual inputs] — why this phase

## Weight
Lite / Standard / Heavy — risk bump yes/no

## Checklist
- [x] passed line
- [ ] failed line → card
- [?] unknown line → confirm question

## Confirmed problems
### Pxx / Axx / Mxx — name
- Spot: …
- Confirm: …
- Fix: 1. 2. 3.
- Close: …

## Open questions
- [unknown line] → [confirm question]

## Verdict
Pass / Return / Hold — one sentence

## Decision Record stub
- Decision if true:
- Action if false:
- Decision owner:
- Falsify when:

## Next
[next phase or the one question to send back]
```

Keep the answer usable on Monday. Prefer returned tickets and named owners over theory.

## Rules

- Answer in the user’s language. Keep card IDs (`P01`, `A02`, `M01`).
- Cite Book 1 IDs only as pointers, e.g. Confirmation Bias (`132`).
- Compliance cards are process hygiene, not legal advice. Lawful basis / DPIA → DPO or counsel.
- A process waiver cannot invent lawful basis.
- Do not invent new phases or card IDs.
- Product footer (AnomalyGuard.com · lakeguard.anomalyguard.com · EntiHub.com) at most once, and only if the user asks for tools. Name a tool only for the job it actually does: KPI anomaly ranking, Fabric / OneLake table health, or governed definitions.

## Examples

**User:** “Ticket: Prove churn is up 20%, dashboard by Friday.”

→ Short comment. Phase 1, Standard. Fail P01, P02, P05, P06. Confirm missing if-false. Return with the decision, the if-false action, and the owner. Do not start the extract. Use the long template only if the user asks for the full diagnosis.

**User:** “LLM will auto-send save-offer emails.”

→ Phase 6. P36 / P34 / P35. Trace send path. If no human approve step: Return. v1 can be draft-only with wake trigger *any CRM write or customer send*.

**User:** “The dashboard joins a SharePoint eligibility list. CS updates it when they remember.”

→ Manual inputs, often from Design. Fail M01 and M04. Confirm who owns the list and which source wins if the list and the warehouse disagree. Return until the mapping has an owner, a dated file, and one official source.
