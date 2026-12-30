# Phase rules

Start signals, what the phase protects, weight, leaving notes, and exit rules.
Phase 1 also includes the 5 Whys tip for an incoming ask that names an artifact and not a decision.
Always-on problems and Manual inputs sit beside every phase. Confirm Manual inputs from the opening paragraphs in that section.
Use this file with `checklists.md` and `cards.md`. The book is not required.

## Phase 1 — Idea

Most analytics failures are already decided in the first conversation. Someone asks for a dashboard by Friday, for proof that churn is getting worse, or just to “pull a number.” The team is polite, and the work starts. Weeks later the chart exists, and nobody can say which decision it served.

The Idea phase stops that slide. It is cheap because it costs sentences, not warehouse time, yet teams skip it because questions feel slower than SQL. A bad frame that gets through is decorated with metrics in Design, “verified” in Testing, shipped, and eventually treated as a decision.

Open this phase when a request, question, or self-started hunt appears. Close it when the work names the decision it serves and what happens if the evidence disappoints, when you have returned the ask, or when you have parked an exploration with a stop rule.

### How to use this phase

The opening tells you what the phase is for. The checklist is the scan. The cards are the repairs.

If you are in the Idea phase, run the checklist before you open an extract. Tick a line when it is true. If a line fails, open the named card, confirm the hole, and repair it. Design waits until the Idea phase is complete.

If the incoming ask names a chart, a model, or a date, and not a decision, use the 5 Whys tip below before you treat a guess as a fact.

### Tip — 5 Whys on the incoming ask

5 Whys is a method of asking *why* in a chain. You start from the sentence that arrived. Each answer becomes the next question. You keep going until you reach the cause you can act on.

The method is usually used to find the root of a problem. In the Idea phase it has a practical job: a ticket often names a chart, a model, or a date. 5 Whys walks from that requested output to the decision the work is supposed to serve. When the decision, the if-true action, the if-false action, and the owner are written, the Idea phase has something to check.

Start from the sentence that arrived. After each answer, ask why that still needs analytics. Stop when you can write the decision, the if-true action, the if-false action, and the decision owner — or when the next why is only rank, urgency, or “they already know.”

Five is not a quota. Three honest answers beat five guesses. If the requester cannot answer, the Idea phase is not complete: that is **P02**, or a bounded exploration under **P03**. If the last why is a title or a meeting, open **P04** or **P07**. If the ask already contains a hallway number, keep asking until the figure is labeled as an unverified anchor (**P05**). The missing decision is not something to invent yourself.

**Example**

The ticket says: *Prove churn is up 20%. Dashboard by Friday.*

1. Why a dashboard? *So CS can see who is leaving.*
2. Why do they need to see that? *Because churn is getting worse.*
3. Why does that matter this month? *We may change the save-offer playbook.*
4. Why change it? *If voluntary cancel is really up, CS will pilot a save-offer on segment S.*
5. Why does Friday matter? *The board pack is Friday — that is a date, not a decision.*

The fifth answer is only a date. The real close of this phase is earlier:

- Decision: whether to change the save-offer playbook
- If-true: pilot save-offers on segment S within 30 days
- If-false: leave the playbook; open a payment-fail review
- Owner: VP CS (decision) / Analytics (evidence)
- “20%” stays an unverified anchor (**P05**)
- “Prove that” is rewritten (**P01**)

If why 3 had been “the VP wants it,” that would have been rank (**P04**), not a decision. If why 2 had been “we’ll see,” the ticket would return until someone names the Monday action. Then run the checklist on the rewritten ask.

### How heavy

The Idea question stays the same at every weight. What changes is how much of the answer you write down.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | One paragraph: decision, cost or risk, if-false, owner |
| Standard | Idea brief + Decision Record linked from the ticket |
| Heavy | Formal intake; rank challenged in writing; success signal named |

Risk bump does not change the Idea question. It pulls Compliance and Integration forward later.

---

### Leaving this phase

Leave the Idea phase when the exit rule below is true.

If the exit rule is not yet true, the work is still in the Idea phase, even if someone has already opened a notebook. Going forward now only makes the later repair more expensive.

### Exit rule

You may leave the Idea phase when:

- a decision (or a time-boxed exploration with a stop rule) is written,
- if-true and if-false actions are written,
- a decision owner is named,
- hallway numbers are labeled as anchors,
- the Decision Record stub exists.

**Next:** Phase 2 — Design. If personal data, money, or regulated fields are already in view, also open Phase 3 — Compliance before build starts.

## Phase 2 — Design

Once the Idea phase has named a decision, the next mistake is quieter: the team starts counting. A handy field becomes the metric, a broad title suggests it covers everyone, and two teams share a word but not a definition. Later the chart looks official and its holes are invisible.

If Idea asks why the work exists, Design asks what will be counted, who will be left out, and who owns the formula. The second question is the one teams skip.

Open this phase when you are choosing definitions, grain, proxies, or a model objective. Close it when a second person can reproduce the number and name at least one thing it will miss.

### How heavy

Lite Design is shorter paper. It is not permission to leave blind spots unnamed.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Half page: formula, owner, what the metric misses |
| Standard | Metric contract + negative-space note |
| Heavy | Design review; blind spots signed; glossary links required |

---

### Leaving this phase

Leave Design when the exit rule below is true. If the contract still says the metric covers everyone, or if the only owner is “the dashboard,” Design is not finished.

Contested terms still need a dated, owned definition. The definition card in the sample forms is enough. If the team already keeps approved vocabulary in a governed catalog, link that catalog from the contract. The catalog can be a wiki or a warehouse table. Design still fails if the definition is undated or unowned.

Compliance may come next. If the path can touch personal data, money, access, or regulated fields, open that phase before Development hardens the joins.

### Exit rule

You may leave Design when:

- owner, formula, and grain are written,
- contested terms are linked,
- blind spots are named,
- proxies and survivor gaps are labeled,
- the Decision Record lists the metrics and the blind spots that could mislead it.

**Next:** Phase 3 — Compliance, if personal data, money, access control, or regulated fields are in scope. Otherwise Phase 4 — Development. On Heavy weight, run Compliance even when the first extract “looks internal.”

## Phase 3 — Compliance

Compliance is the phase people try to postpone with a reassuring sentence. “It is internal only.” “The email is hashed.” “Legal will handle it later.” Meanwhile a join pulls in customer text, a spreadsheet leaves the warehouse, or a prompt log keeps more than the dashboard shows.

This chapter is operational hygiene. It is not legal advice. Lawful basis, a Data Protection Impact Assessment (DPIA), and AI Act classification belong with your Data Protection Officer (DPO) or counsel. What the data team can do, and must do, is notice when people, money, access, or regulated decisions enter the path, and write down sensitivity, access, masking, and lineage before build makes those choices expensive to undo.

Open this phase when the path may touch personal data, payment data, confidential commercial data, access rights, cross-border transfer, or a regulated decision. This applies even to a three-person team. Skip it only when none of these are present, and write the skip down. Close it when sensitivity, access, masking or exclusion, and lineage are documented.

Speed and vendor badges must not hide a leak, a forbidden join, or an over-broad export. The phase protects the people in the data, and it protects the team from discovering the exposure after the datamart is already shared.

### How heavy

Weight changes the evidence. It does not change the duty to notice sensitive data.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Skip only if no sensitive fields and no export path; otherwise a short sensitivity note |
| Standard | Sensitivity + access + masking choices written |
| Heavy | Formal review; DPIA-class evidence when counsel requires it |

**Risk bump:** hard PII, money, or high-risk AI → run this phase now.

A process waiver **cannot** invent lawful basis.

---

### Leaving this phase

Leave Compliance when the exit rule below is true.

If the phase does not apply, the skip must be written: no PII, money, or regulated decision in scope, and a revisit if that changes. Development can then start without building a future incident into the first commit.

### Exit rule

You may leave Compliance when:

- sensitive fields are classified,
- access and export paths match the class,
- hashing and “internal” claims are honest,
- lineage for material joins exists,
- legal questions have a named owner.

If no trigger was present, write: *Compliance skip — no PII, money, or regulated decision in scope — revisit if that changes.*

**Next:** Phase 4 — Development.

## Phase 4 — Development

Development is where a good contract can still be lost. Someone writes the SQL, the notebook, the dbt model, or the pipeline. Filters look reasonable. A join drops a cohort the Design note had marked as a blind spot. The author reviews their own change, because the launch is close and the diff looks small.

Builders fall in love with what they build. That is ordinary, and it is why review exists. A second mind is there to look for the tests the author was motivated not to write, and to ask whether the change still serves the Decision Record. Style comments are useful. They are not the review this phase needs.

Open this phase when someone starts writing the logic that will produce the number or model output, while the change is still reversible. Close the phase when a review that could have failed the change has happened and the logic still matches the Design contract and the Decision Record.

Load-bearing assumptions get challenged before they become “the way the datamart works.” Once a silent filter is in production, later teams inherit it as truth. Development is the last cheap moment to catch that inheritance.

### How heavy

A one-person team cannot invent a review board. It can still write down the challenge. The day a second human appears, a buddy check becomes the rule.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Written self-challenge against Design blind spots; buddy check the day a second person exists |
| Standard | Second person reviews before production; review note on the PR |
| Heavy | Mandatory review / CODEOWNERS; evidence retained |

---

### Leaving this phase

Leave Development when the exit rule below is true. If any of those conditions is missing, the change is still in Development, even if the pull request is already approved.

Testing comes next. CI green is an input to Testing. It is not Testing.

### Exit rule

You may leave Development when:

- a real review (or a solo self-challenge) is recorded,
- cohort drops match the Design contract,
- the change still serves the Decision Record,
- the logic is reproducible by a second person.

**Next:** Phase 5 — Testing.

## Phase 5 — Testing

Testing begins at the moment someone is about to trust the result. The chart looks clean. The happy path worked on the sample everyone already likes. Coverage is quoted as a percentage. None of that tells you whether a broken filter, a nudged time window, or a convenient slice can still make the story true.

Happy paths lie politely. They show the system on a good day, with good inputs, after the author already knows where to look. Falsification is ruder and more useful. You write the bad cases first, you freeze the stop rule before the results arrive, and you make silent failure loud.

Open this phase when the logic exists and someone is about to trust the number, model, or pipeline, before the stakeholder readout. Close the phase when written bad cases have been run, failures are loud, and the falsify band from the Idea phase has been applied to real inputs.

### How heavy

Lite Testing is the same honesty at human scale: two written bad cases, run and noted. After the first silent production failure, deepen automation even if Monitoring is still light.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Two written bad cases, run and noted |
| Standard | Bad cases + loud failure on a broken filter |
| Heavy | Tests in CI where feasible; evidence pack; p-hacking controls on analyses |

---

### Leaving this phase

Leave Testing when the exit rule below is true.

If a model, API, or event can advise or act, Integration is next. If the output is a static dashboard or datamart, you can go to Delivery.

### Exit rule

You may leave Testing when:

- bad cases ran and were noted,
- silent failure was tried and failed loudly,
- the narrative survived a window nudge or was labeled unstable,
- the falsify band was frozen (or marked late and deferred),
- leakage checks passed for any model.

**Next:** Phase 6 — Integration, if a model, API, or event can advise or act. Otherwise Phase 7 — Delivery.

## Phase 6 — Integration

Integration is the phase where fluency starts to look like permission. A model writes a calm paragraph. A demo works on chosen accounts. Someone says the system “only sets a flag,” or that a human can always override it later. Then the path writes to a customer relationship management system (CRM), sends an email, or changes access.

This phase asks a plain question: can the system advise a human, or can it act on a system? Those are different risks. Advice can be wrong and still be reviewed. Action changes the world. A good demo proves that a selected path can work. It does not prove that the production path is safe to leave unsupervised.

Open this phase when a model, LLM, API, webhook, or event path can advise a human or act on a system, or when a demo is offered as proof. Skip it only when nothing can do either, and write down what would reopen it. Close it when “advise or act” is stated, human approval matches the impact, evaluation is done on a pinned version, and the kill switch has been tried.

Fluency and a good demo never become permission. The phase keeps a confident sentence, or a vendor presentation, from becoming a write, a send, or a change of state.

### How heavy

| Weight | Pass looks like |
|--------|-----------------|
| Lite | No writes, no sends: skip with a written trigger. Any act path → HITL now |
| Standard | Trust boundary + human owner + basic eval/logging |
| Heavy | HITL + audit logging + version pins + kill-switch drill |

**Risk bump:** state change or high-impact decision → this phase is mandatory now.

### HITL by impact

The HITL table below matches the human step to the impact. Use it after you have classified the path.

| Action | Human step |
|--------|------------|
| Internal draft only | Spot-check is enough |
| Customer-visible suggestion | Human accept before send |
| State change (CRM, billing, access) | Human approve + log |
| Irreversible / high legal impact | Dual control as policy requires |

---

### Leaving this phase

Leave Integration when the exit rule below is true.

Delivery is next. A model that can act is not ready for users merely because the dashboard around it looks finished.

### Exit rule

You may leave Integration when:

- advise vs act is written,
- HITL matches impact,
- an evaluation and pinned versions exist,
- kill switch was drilled,
- egress is classified.

If you narrowed v1 to draft-only, write the wake trigger: *any CRM write or customer send reopens this phase.*

**Next:** Phase 7 — Delivery.

## Phase 7 — Delivery

Delivery is where optimism becomes a calendar. Someone proposes Friday. The staging environment is “close enough.” Rollback is documented and untried. The person who can undo the change will be offline. Consumers hear about the cutover when the dashboard moves.

Delivery answers optimism with rehearsal. The question is not whether the team feels ready, but whether undo is real and the person who can perform it will be reachable when the change lands.

Open this phase when the work is about to face real users, a shared dashboard, a production datamart, or a customer-facing path, and someone proposes a cutover window. Use the checklist before the window is announced. Close it when the exit rule below is true.

### How heavy

Weight changes the rehearsal. It does not change the duty to make undo real.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Rollback note; avoid reckless Friday cuts on shared work |
| Standard | Staging dry-run + rollback owner |
| Heavy | Game-day / change-board evidence as your org requires |

**Risk bump:** cutover can hit customers, money, or PII → treat Delivery as mandatory now.

---

### Leaving this phase

Leave Delivery when the exit rule below is true.

Usage is next. The asset is in front of people. Usage asks whether they use the number for the decision it serves.

### Exit rule

You may leave Delivery when:

- the window matches reachable owners,
- rollback was rehearsed or impossibility was accepted in writing,
- dry-run gaps are listed,
- assumptions are written,
- consumers know how undo works.

**Next:** Phase 8 — Usage.

## Phase 8 — Usage

Delivery put the asset in front of people. Usage is the phase where someone actually reads the report, the dashboard, or the metric and acts. The number can be built correctly and still be used wrongly. A chart is treated as the decision. One vivid slice stands in for the population. An average hides the split. A precise page is trusted because it looks official.

This is where incomplete communication becomes a live decision. The consumer may never have received the story: why the metric exists, who it serves, what it will change, and what it does not see. Without that story, people fill the gaps with confirmation, anchoring, availability, and authority. The work can then fail even when the code and the architecture are sound.

Open this phase when a live report, dashboard, metric, or model output is being used to brief, decide, reward, or explain. Close it when the consumer can name the decision, the limits of the metric, its blind spots, and the action if the number disappoints.

Usage is not Monitoring. Monitoring asks whether the asset is still telling the truth. Usage asks whether the people reading it are using that truth for the decision it was built to serve.

### How heavy

The Usage question stays the same at every weight. What changes is how much of the decision trail you keep.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | The consumer can name the decision, the limit, and the if-false action |
| Standard | Meeting note quotes the contract, the split, and the action |
| Heavy | Decision Record updated from the live reading; dissent and exceptions written |

**Risk bump:** if the reading can move money, customers, PII, or an automated action, treat Usage as mandatory now and keep the note.

---

### Leaving this phase

Leave Usage when the exit rule below is true. The report can stay live. The use of it is no longer a private reading.

If those conditions are missing, the asset may be delivered and still unsafe to act on. Monitoring can tell you the page is fresh. It cannot tell you the meeting used it for the right decision.

### Exit rule

You may leave Usage when:

- the metric is tied to a named decision,
- the falsify-when result was looked at,
- vivid cases have a denominator,
- the contracted reading replaced the first number heard,
- the governing split was checked,
- freshness, owner, and allowed use are known,
- the use stayed inside the contract,
- the person acting can restate the story and the if-false action.

**Next:** Phase 9 — Monitoring, so someone notices when the live number stops telling the truth. Usage and Monitoring then run as habits for as long as the asset is used.

## Phase 9 — Monitoring

After go-live, the work changes tense. The question is no longer whether the number can be built. The question is whether anyone will notice when reality diverges, and whether that notice is worth waking up for.

Monitoring fails in two directions. Nobody watches, so a green dashboard becomes a comfort object. Or everybody is numb, because the alert list grew until every signal felt optional. Giant inventories look serious. The useful inventory is short, owned, and tied to a first response.

Open this phase when the asset is live, or when you are writing the first alert list before go-live. Use the checklist to cut the list down to what a human will actually do. Close the first pass when a short inventory of actionable alerts exists, each with an owner and a first-fifteen-minutes note.

Someone notices when reality diverges, and the notice is worth waking up for. Monitoring protects the decision after the team has gone home.

### How heavy

Lite Monitoring can start as a manual check habit. Promote it after the first scare. Heavier work can use service-level objectives (SLOs), and it still deletes alerts nobody will action.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Manual check habit; promote after the first scare |
| Standard | Three actionable alerts + owners |
| Heavy | SLO-style alert list as appropriate; still delete non-actionable alerts |

---

### Leaving this phase

Leave the first Monitoring pass when the exit rule below is true.

Once that inventory exists, some teams add an automated watch. The watch still needs a named owner. A detector without a first response is another vanity signal. Named tools for that job are listed in Tools & companions.

### Exit rule

You may leave the first Monitoring pass when:

- a short actionable inventory exists,
- owners and first responses are named,
- a forced failure has notified someone,
- vanity pages are gone,
- forbidden columns are watched if they were ever in scope.

Monitoring then becomes a run habit: trim quarterly, and whenever columns, consumers, or AI paths change.

**Next:** Phase 10 — Handover, when ownership or on-call leaves the author. Until then, still write the one-pager: where the Decision Record lives, how to refresh, how to roll back.

## Phase 10 — Handover

Handover is the phase that admits a fact teams postpone: the author will not always be in the room. Leave, rotation, a second operator, or a simple holiday is enough. Future-you is also a non-author. The log that lives in one person’s head is not documentation.

What makes handover urgent is people, not perfectionism. Postponing is honest while the author is the only operator, if the one-pager already exists. When on-call leaves the author, postponing is no longer honest.

Open this phase when ownership, on-call, or day-to-day operation will leave the author — leave, rotation, team change, or a second operator — and also while the author is still the only operator. Use the checklist to see whether a stranger can run, undo, and find the decision. Close it when a non-author has cold-run the critical path, or when you postponed handover and wrote the one-pager anyway.

Someone who did not build this can still run it, undo it, and find the decision it serves. Handover protects the asset from becoming folklore.

### How heavy

Postponing is honest while the author is the only operator. “The log is in my head” is not honest.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | One-pager while author = operator; cold-run when that changes |
| Standard | Cold-run at first ownership transfer |
| Heavy | Cold-run evidence + on-call pack |

---

### Leaving this phase

Close Handover when the exit rule below is true.

If the author is still the operator, write when postponing must end and keep the one-pager. Expand comes when a shared asset changes. Sunset comes when the asset may no longer earn its keep.

### Exit rule

You may close Handover when:

- a non-author cold-ran the critical path from the docs,
- decision context traveled with the pack,
- owner fields were updated,
- open waivers and definition fights were listed.

If author still equals operator, write: *Handover postponed — trigger: on-call leaves author.* Keep the one-pager anyway.

**Next:** Phase 11 — Expand, when a shared asset changes. Phase 12 — Sunset, when it may no longer earn its keep.

## Phase 11 — Expand

Shared assets rarely break in a dramatic rewrite. They break in an hour. A column is added. A grain changes. A metric is “cleaned up.” Finance connects to a datamart that used to serve only Customer Success. The author retests their own model. The consumers discover the new meaning in a reconciliation fight.

The second consumer is the warning bell. Until then, a private asset can stay lighter. After that, untracked change is how trust dies quietly. Expansion is allowed. Untracked expansion is the failure.

Open this phase when a shared datamart, metric, model, pipeline, or dashboard is about to change — new columns, grain, definition, join, or consumer — and also when someone says “only an hour.” Use the checklist before merge. Close it when an impact note exists, consumers were notified before merge, touched contracts were retested, and the Decision Record is still true or was amended.

Shared things change on purpose, with consumers in view. Expand protects the second team from learning about a definition change through a broken pack.

### How heavy

Lite Expand can wait until a second consumer exists. After that, even a small change needs a short impact note.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Can wait until a second consumer exists; then a short impact note |
| Standard | Impact note when shared; notify + retest |
| Heavy | Formal change record |

---

### Leaving this phase

Leave Expand when the exit rule below is true.

Then stay in run, or open Sunset when usage and cost say the asset may be done.

### Exit rule

You may leave Expand when:

- impact note exists for shared changes,
- consumers were notified before merge,
- compatibility or grain claims were tested,
- definition changes updated the card,
- Decision Record is still true or was amended.

**Next:** stay in run, or open Phase 12 when usage and cost say the asset may be done.

## Phase 12 — Sunset

Every warehouse collects assets that still look official after they have stopped earning their keep. An unused dashboard. A zombie Excel tracker. A duplicate datamart. An expired model. An “archive” folder that still decides meetings. The healthy start is a quarterly unused list. The unhealthy start is outrage.

Sunset is emotional because every asset carries a history. Past spend is part of that history, not a reason to keep it. The useful question is whether the asset still votes in today’s decisions, and whether anyone would start it tomorrow if it did not already exist.

Open this phase when usage, cost, or duplication says an asset may be done, and close it when a keep, migrate, or kill decision is written, consumers are notified, and the Decision Record is closed or redirected.

Unused or duplicate assets should stop voting in today’s decisions. Sunset protects the next Idea from starting as archaeology.

### How heavy

The acid test in the room is simple: if we had not already built this, would we start tomorrow? If the room says no, you are looking at sunk cost in pure form.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Occasional cleanup; write the decision |
| Standard | Quarterly unused list; owner decides |
| Heavy | Policy + records |

---

### Leaving this phase

Close Sunset when the exit rule below is true.

The asset is then in run, replaced, or gone. New asks start again at Idea.

### Exit rule

You may close Sunset when:

- usage and cost were seen,
- keep / migrate / kill is written,
- keep has an owner and a review date,
- kill or migrate notified consumers and closed or redirected the Decision Record,
- archive cannot quietly remain production.

**Next:** the asset is either in run, replaced, or gone. New asks start again at Phase 1 — Idea.

## Always-on problems

You notice always-on problems, repair the condition that made the other checklist fake, and go back to the work. If the room still cannot agree what a word means, if the layers still cannot point to that word, or if a title can still waive a control without paper, the phase checklist is not yet real.

### Exit rule

You return to this chapter when language, rank, blame, or self-grading shows up. After a repair, go back to the phase checklist you were running.

## Manual inputs

A mapping lives in a spreadsheet. A threshold is changed in an admin screen. Finance uploads last month’s hierarchy. Someone types an adjustment into the warehouse. The pipeline then treats that value as truth. These are manual inputs. They can appear in Design, in Testing, or in a Monday pack six months later.

They are not a phase of their own. They are values a person can write, upload, or edit, and that a number then depends on. This chapter covers three kinds of values that fail in different ways: configuration, master data, and keyed entries. **Configuration** is a threshold, a flag, a mapping rule, or a semantic-model parameter. **Master data** is a catalog, a hierarchy, a product list, or an organisation chart that humans maintain. **Keyed entries** are keyed adjustments, uploaded files, overrides, and planning numbers. The shared hole is the same: the value becomes an official input without the owner, review, lineage, and test that SQL already has.

A perfect Design contract does not help if “active” depends on a lookup nobody owns. A green Testing pack does not help if unmatched keys drop in silence. A rehearsed Delivery does not help if production still uses yesterday’s mapping. Until those values have an owner, a dated change, and a loud failure, every later phase inherits a second, unofficial source of truth.

When a phase card and a manual-input card both fire, fix the manual-input card first if an unowned value is blocking the repair. Then return to the phase you were in.

Open this chapter when a report, metric, model, or pipeline depends on a value a person can write, upload, or edit: a mapping table, a seed file, a threshold, a master-data catalog, a monthly upload, or an override. Also open it when someone says the spreadsheet is “just a helper,” or that the lookup “has always been there.” Use the checklist the same way as in a phase: tick or open the card.

If no such value is on the path, write the skip and the trigger that would reopen the chapter, for example *any mapping, upload, override, or master-data change*. A shrug is not a skip.

A value should not become production truth without an owner, a reviewed change, and a loud failure when it is wrong, stale, or unmatched. The chapter protects the decision from a second source of truth that governance never sees.

### How heavy

The question stays the same at every weight. What changes is how much of the path you write down.

| Weight | Pass looks like |
|--------|-----------------|
| Lite | Named owner, the file or table, and one bad-case: empty upload or unmatched key |
| Standard | Ticketed changes, a second reviewer, and a loud fail on a bad mapping |
| Heavy | Retained history, staging-to-prod compare, and a named watcher for drift |

**Risk bump:** if the typed value can move money, customers, PII, or an automated action, treat this chapter as mandatory now.

A green pipeline is not proof that the mapping is still the one Design named.

---

### Leaving this chapter

You notice manual inputs, repair the value that the number depends on, and go back to the work. If a mapping still has no owner, if a spreadsheet still wins over the warehouse, or if unmatched keys can still vanish in silence, the phase checklist is not yet real.

### Exit rule

You return to this chapter when a typed, uploaded, or edited value can enter the path. After a repair, go back to the phase checklist you were running. If you skipped the chapter, the skip and the wake trigger stay on the ticket.
