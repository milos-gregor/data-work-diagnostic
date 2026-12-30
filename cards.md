# Problem cards

Full diagnostic cards for the skill. Search for the card heading (`### P01`, `### A02`) and read that card. Do not load the whole file.
Each card opens with the problem, then how to spot and confirm it, how to fix it, and a closing note on when it is done and what to do if it cannot be fixed now.
Search for `### M01` when a typed, uploaded, or edited value can enter the path.

## Phase 1 — Idea

### P01 — “Prove that X”

Confirmation Bias (`132`) · Framing Effect (`142`) · Halo Effect (`052`)

The ticket asks the team to confirm a story that already won in someone’s head. The desired direction is already in the title: prove that churn is worse, show that the campaign worked, validate the board slide. The analysis is then treated as a job of illustrating the story. People look for cuts that keep the story intact, and a flat or opposite result has nowhere to go.

The damage goes beyond a biased chart. Capacity is spent on a number that cannot change a decision, because the decision was never allowed to wait for evidence. When the dashboard later contradicts the original story, the room argues about the chart instead of revisiting the action. Trust in analytics drops, and the next “prove that” ticket arrives with even less room to fail honestly.

**How to spot and confirm it**

- [ ] The title or first sentence uses *prove, confirm, validate, show that, demonstrate*
- [ ] The desired direction is already in the ask (“churn is getting worse”)
- [ ] No sentence says what you will do if the number is flat or reversed
- [ ] Success is defined as “a dashboard exists by Friday”

Ask, in writing: *If the evidence comes out the other way, what do we do on Monday?*  
If the requester cannot answer, or answers “we’ll see,” the frame is still confirmation. The hole is confirmed.

**How to fix it**

1. Rewrite the ask as a decision: *Decide whether to change the save-offer playbook.*
2. Write the success signal in business language: *voluntary-cancel month-over-month after the definition freeze.*
3. Write the if-false action: *If voluntary cancel stays flat, we do not change save-offers; we open a payment-fail review.*
4. Put both actions on the Decision Record before any extract starts.
5. If the requester refuses the rewrite, **return** the ticket. Rank is not a Decision Record.

The repair is done when a reviewer can read the ticket and name the decision, the if-true action, the if-false action, and the owner. If those lines are still missing, send the ticket back with one sentence: *Please name the decision and what we do if this stays flat.*

---

### P02 — No decision named

Action Bias (`069`) · Confirmation Bias (`132`)

The team is asked for a chart, a model, or a “view,” with no statement of what will change if the chart is interesting. The deliverable is named. The choice is not. Analysts fill the gap with extra cuts, extra filters, and a polished pack, because an artifact is easier to finish than an unnamed decision.

Wasted capacity and orphaned work. The dashboard ships, the meeting admires it, and Monday looks the same as last Monday. Later, when someone asks why the work was done, the only honest answer is visibility. Visibility without a decision does not repay the warehouse time, and it trains the organization to request more charts instead of naming choices.

**How to spot and confirm it**

- [ ] The deliverable is a dashboard, report, or model — and nothing else
- [ ] Nobody can say which meeting or process will use the number
- [ ] “Visibility” or “insights” is the whole business case
- [ ] There is no cost of being wrong

Ask: *What decision does this change, and who makes it?*  
If the answer is another analysis, a recurring pack, or “leadership wants to see it,” the Idea phase is not complete.

**How to fix it**

1. Force a decision sentence: *If X, we will do Y; if not X, we will do Z.*
2. Name the process that Y or Z touches (playbook, budget, staffing, roadmap).
3. If the honest answer is “no decision yet,” convert the work into a **time-boxed exploration** (see P03) or park it.
4. Open the Decision Record with if-true / if-false / owner.

The repair is done when the first line of the ticket is a decision and the dashboard is listed as evidence for it. Until the requester returns with that sentence, hold the work and set a date.

---

### P03 — Endless exploration

Inertia (`090`) · Confirmation Bias (`132`)

Self-driven or sponsor-blessed exploration has nobody prepared to hear a disappointing answer. The ticket says explore, investigate, or deep-dive, and never declares what finding would end the hunt. New questions appear whenever the first cut is inconclusive. Months of warehouse time pass because exploration has no deadline for a null result.

Infinite curiosity becomes a leak. The team’s best people disappear into a search that cannot fail and cannot finish. Other tickets with named decisions wait. When the exploration finally stops, there is often no action, no owner, and no record of what was learned. The organization paid for motion and received no decision.

**How to spot and confirm it**

- [ ] The ticket says explore, investigate, look into, deep-dive — with no end condition
- [ ] No sponsor will act on a finding
- [ ] The work has been “in progress” across more than one planning cycle
- [ ] New questions are added whenever the first cut is inconclusive

Ask: *What finding would make us stop, and on what date do we stop even if we are still curious?*  
If both answers are missing, the exploration is unbounded.

**How to fix it**

1. Write a stop rule: *If mobile checkout completion is flat after the definition freeze, we stop.*
2. Write a date or sprint bound.
3. Write the one action a positive finding would trigger.
4. Cap follow-on questions: new questions become new Idea tickets.
5. Put the stop rule on the Decision Record.

The repair is done when the exploration ticket shows a stop rule, a date, and the action a real finding would trigger. If those bounds are still missing, park the work.

---

### P04 — Rank as priority

Halo Effect (`052`) · HiPPO Bias (`020`) · Authority Bias (`004`)

The request jumps the queue because of who asked, past wins, or title. Value, risk, and cost of delay were never compared with other work. The team treats rank as a requirements document. A VP’s “quick look” outruns a ticket that already names a decision, an owner, and a cost of being wrong.

A distorted backlog: high-value work waits in silence. The team learns that seniority is the real prioritization method. Later, when the urgent chart fails to change anything, nobody can explain why it beat clearer work. Resentment grows, and the next titled request arrives with even less scrutiny.

**How to spot and confirm it**

- [ ] The justification is a name, a meeting, or “the VP wants this”
- [ ] Other tickets with clearer decisions wait without a written trade-off
- [ ] The requester’s last successful project is cited as proof this one matters
- [ ] Nobody wrote why this beats the current top ticket

Hide the requester’s name and re-read the ask. If the remaining text does not justify the priority, rank is doing the work.

**How to fix it**

1. Score the ask on decision, value, risk, and cost — the same way as any other ticket.
2. If it still wins, write why in one line on the ticket.
3. If it does not win, return it to the queue with that line visible.
4. Thank the requester for the ask. Returning a ticket is a service.

The repair is done when priority is explained without using the requester’s title. If a sponsor still insists, open **A02** (HiPPO) and require a written trade-off.

---

### P05 — First number as fact

Anchoring Bias (`071`) · Primacy Effect (`210`)

The ask already contains a figure: “churn is up 20%,” “we lose €2M,” “conversion dropped overnight.” The source is a hallway, a board slide, or memory. The team repeats the figure in kickoff slides before measuring. The metric definition is then chosen because it can reproduce the first number.

A fake baseline: later disagreements orbit the hallway figure instead of a frozen definition. If the measured number is different, stakeholders treat the analysis as wrong rather than the original claim as unverified. Decisions get anchored to a number nobody can source. The analysis becomes a hunt for 20%, not a measurement.

**How to spot and confirm it**

- [ ] A percentage, euro amount, or rank appears in the ask with no source
- [ ] The team repeats the figure in kickoff slides before measuring
- [ ] The metric definition is chosen because it can reproduce the figure
- [ ] Stakeholders treat the figure as the baseline for “success”

Ask: *Where did this number come from, on which definition, and on which window?*  
If the source is a hallway, a board slide, or memory, treat the figure as an untested anchor.

**How to fix it**

1. Copy the figure onto the Decision Record as **anchor — unverified**.
2. Freeze the definition and window **before** measuring (this continues in Design).
3. Forbid success criteria of the form “show the 20%.”
4. Report the measured figure next to the anchor, with both definitions visible.

The repair is done when the ticket shows the hallway figure labeled as an unverified anchor, plus the definition that will replace it.

---

### P06 — No decision owner

Bystander Effect (`005`) · HiPPO Bias (`020`)

Analytics is asked to “own the insight.” Nobody who can change a playbook, budget, or process is named. The only owner on the ticket is the analyst or “the data team.” If-true and if-false actions have no human attached.

The number arrives, the room admires it, and then disperses. No process changes. The chart becomes another unread artifact. The analyst is later blamed for “not driving impact,” even though the person who could act was never named. Without a decision owner, the Idea phase cannot close, and every later phase inherits an orphan.

**How to spot and confirm it**

- [ ] The only owner on the ticket is the analyst or “the data team”
- [ ] The sponsor wants the chart and has not named who acts on it
- [ ] If-true and if-false actions have no human attached
- [ ] On a tiny team, author and decision owner are the same person and nobody wrote that down

Ask: *Who will change a process on Monday if this number is true? Who will stop a pet project if it is false?*  
If both names are empty, the Idea phase is not complete.

**How to fix it**

1. Name the **decision owner** (often the sponsor, not the analyst).
2. Name the **evidence owner** (usually analytics).
3. If one human holds both roles, write: *Author = decision owner this month.*
4. Put both names on the Decision Record.

The repair is done when a stranger can see who acts, and who produces the evidence. If no decision owner is named yet, return the ticket: *We can start when a decision owner is named.*

---

### P07 — “Leadership already knows — just build it”

Authority Bias (`004`) · HiPPO Bias (`020`) · Courtesy Bias (`007`)

The ask skips framing because seniority is offered as a substitute for a decision, a definition, or an if-false line. The ticket says just build it, they already know, don’t overthink. Clarifying questions are treated as delay or disloyalty. No written brief exists beyond a slide title.

An untestable brief: the analyst invents the missing decision in private, then builds to that invention. If the sponsor later disagrees, the work is “wrong” even though the brief was never written. Courtesy keeps the ticket moving and quietly makes the analyst the secret decision owner.

**How to spot and confirm it**

- [ ] The ticket or meeting uses *just build, they already know, don’t overthink, skip the questions*
- [ ] Clarifying questions are treated as delay or disloyalty
- [ ] No written brief exists beyond a slide title
- [ ] The team is asked to “use judgment” on the decision the sponsor will not write

List the Idea checklist. If any of P01, P02, or P06 is still open, “already knows” has not produced a usable brief.

**How to fix it**

1. Send a five-line rewrite for the sponsor to accept or edit: decision, if-true action, if-false action, owner, success signal.
2. Offer to draft the lines yourself. Make agreement cheap.
3. If the sponsor will not accept a written brief, return the ticket and escalate via **A02**.
4. Judgment is not a license to invent the sponsor’s decision.

The repair is done when the five lines exist in writing, even if they are short. If the brief is still unwritten, hold.

---


## Phase 2 — Design

### P08 — “The metric covers everything”

Overconfidence Effect (`062`) · Illusion of Validity (`145`)

The contract or mockup claims completeness. No excluded cohort, no missing field, no known lie. Reviewers treat the empty blind-spot line as confidence. The dashboard title is broader than the SQL filter. Edge states — paused, failed payment, trial, internal accounts — are not mentioned.

The impact arrives later, when Finance or Customer Success discovers a population the metric never saw. The number looked official, so people used it for a decision it could not support. Trust breaks, reconciliation starts, and the team spends days explaining a hole that Design refused to name. An unnamed exclusion is not completeness. It is a delayed incident.

**How to spot and confirm it**

- [ ] Blind-spot / exclusions line is empty or says *N/A* or *covers all customers*
- [ ] The sponsor cannot name one customer the metric will not see
- [ ] Dashboard title is broader than the filter in the SQL
- [ ] Edge states (paused, failed payment, trial, internal accounts) are unmentioned

Ask the sponsor and the analyst, separately: *Name one person or account this metric will miss.*  
If either cannot, you are still overconfident. Also compare the chart title with the `WHERE` clause.

**How to fix it**

1. Write exclusions as a list: paused subscriptions, payment-failed logos, employees, test accounts — whatever is true.
2. Narrow the title to match: *Voluntary-cancel rate among paid logos*, not *Churn*.
3. Attach the list to the metric contract and the Decision Record.
4. If a hole would change the Idea decision, either close the hole or mark the decision as limited to the visible population.

The contract names at least one real exclusion, or a reviewer has tried and failed to find one and wrote that attempt down. A blank blind-spot line is an incomplete contract, so return the work to Design.

---

### P09 — Handy field, wrong question

Availability Heuristic (`123`) · Streetlight Effect (`172`) · McNamara Fallacy (`152`)

The team measures what is already in the warehouse, easy to chart, or recently in the news. The Idea decision needed a harder measure: retention quality, failed-payment recovery, or a cohort the current extract does not hold. The handy number becomes the strategy because it is available by Thursday.

A decision steered by convenience: the organization optimizes the field that exists, not the outcome that matters. Later work inherits the handy metric as “how we measure this.” Changing it then looks like moving the goalposts, even though the original goal was never measured.

**How to spot and confirm it**

- [ ] The chosen field was picked in the first hour because it already existed
- [ ] The Idea decision talks about outcomes; the metric talks about logins, clicks, or tickets
- [ ] Someone said *we can ship this one now; the real one later*
- [ ] A vivid recent incident selected the metric

Write the Idea decision on one line and the metric on the next. Ask: *If this metric moves and the decision outcome does not, will we notice?*  
If the two lines can diverge without an alarm, you are measuring only what is easy to see.

**How to fix it**

1. Restate the decision outcome in one sentence.
2. List candidate measures, including the hard one.
3. If you must ship the handy measure, label it **interim proxy** and set a date for the real measure.
4. Do not put the handy measure in the Decision Record as if it were the outcome.

The contract says either “this is the outcome measure” or “this is an interim proxy because…, revisit on [date].” Until that sentence exists, hold the decision use of the metric. You may still explore with a clearly labeled interim chart.

---

### P10 — Proxy standing in for the goal

Proxy Failure (`254`) · Surrogation (`263`) · Goodhart’s Law (`243`)

A stand-in measure is treated as the goal. Support-ticket volume becomes “churn.” Thumbs-up rate becomes “the AI helped.” Activity becomes “engagement.” The proxy is easier to move than the real outcome, so it gets the target.

People optimize the proxy once it is targeted. Ticket volume can fall because customers gave up, not because churn improved. The original goal leaves the room. Leadership celebrates a better proxy while the decision the work was meant to serve gets worse. A false success story is hard to unwind.

**How to spot and confirm it**

- [ ] The metric is a cousin of the goal (activity, sentiment, volume)
- [ ] Targets or OKRs already point at the proxy
- [ ] Nobody wrote how the proxy can be gamed
- [ ] An AI feature’s only success metric is engagement with the AI

Ask: *How could we improve this number while making the real outcome worse?*  
If you can invent a plausible path in two minutes, the proxy is unsafe as a sole success metric.

**How to fix it**

1. Name the true goal next to the proxy.
2. Add at least one outcome check or a guardrail metric.
3. Write the gaming path on the contract.
4. If the Idea decision uses the proxy, amend the Decision Record: *decision is limited to [proxy]; outcome check is [Y].*

Goal, proxy, gaming path, and guardrail are all on the contract. If the guardrail is still missing, forbid target-setting on the proxy.

---

### P11 — Survivors only

Survivor Bias (`264`) · Selection Bias (`169`)

The extract starts from customers, models, or campaigns that still exist. Churned logos, failed jobs, abandoned checkouts, or killed experiments never enter the table. The remaining population looks healthy because the failures were never loaded.

Survivorship dressed as performance: retention looks strong because people who left are invisible. Model quality looks high because failed cases were dropped. Decisions about “our customers” are actually decisions about the customers who remained. The team cannot see the leak it was asked to explain.

**How to spot and confirm it**

- [ ] Source table is “current customers,” “active models,” or “completed orders”
- [ ] History of leavers lives in another system and was skipped
- [ ] Training data is successful cases only
- [ ] The chart of “customer health” has leavers missing from the denominator

Ask: *Where are the people or events that did not survive to this table?*  
If the answer is “they are not in the warehouse,” Design is incomplete.

**How to fix it**

1. Name the missing population on the contract.
2. Either bring them in, or narrow the claim: *among currently active logos*.
3. For models, write whether training data includes failures and rejects.
4. Add a Testing case: feed only survivors; the metric or model must warn (see P27 / P28).

The missing population is either included or explicitly out of scope, and the claim is narrowed to match. Do not publish a health or success claim before that. A survivor table can support an operations list, not a rate about everyone who started.

---

### P12 — Metric with no owner or unreproducible formula

Bystander Effect (`005`) · Illusion of Transparency (`293`)

“The dashboard” is treated as the owner. The formula lives in a workbook, a notebook, or one person’s head. Two analysts can produce two official numbers for the same question. When the number is challenged, nobody can change the contract because the contract was never written.

Operational fragility: leave, rotation, or a simple disagreement stops the metric. Finance and CS quote different “official” figures. Repairs take days because the formula has to be rediscovered.

**How to spot and confirm it**

- [ ] Owner field is a team, a tool, or blank
- [ ] Formula is “see the Looker explore” or “standard churn”
- [ ] Grain (user, logo, subscription, invoice) is unstated
- [ ] Numerator and denominator windows differ and nobody wrote it

Hand the contract to a second person and ask them to restate formula, grain, and window without opening the BI tool. If they cannot, the formula is not yet written.

**How to fix it**

1. Name a human owner.
2. Write formula, grain, window, and inclusion rules in plain language.
3. Link the warehouse model or query that implements it.
4. Put the owner on the Control Record.

A second person can reproduce the number from the contract plus the linked implementation. If they cannot, return the work to Design. Do not start Development on a formula nobody has written down.

---

### P13 — Contested term, private dialect

Curse of Knowledge (`134`) · Illusion of Transparency (`293`)

“Active,” “churn,” “revenue,” or “conversion” means one thing in the SQL and another in Finance or Sales. The same split often starts earlier: the source system, the data engineer, the report layer, and the analyst each named the concept differently. Design proceeds because the analyst finds the term obvious. No dated definition is linked. The fight arrives after the dashboard is loved.

A week lost to reconciliation and a delayed decision. Both teams are sincere. Both quote the “same” metric. Trust falls because the warehouse appeared to contradict itself. Until the word is defined, and the layers can point to that definition, every later review argues language instead of evidence.

**How to spot and confirm it**

- [ ] Two teams already use the same word for different events
- [ ] Source system, pipeline, report, and business use different names for the same concept
- [ ] The ticket uses the word and links no definition
- [ ] Someone said *everyone knows what churn means*
- [ ] The analyst’s filter is narrower than the business word

Ask Finance and the requesting team to define the term in one sentence each, without looking at the dashboard. If the layers use different names, ask each layer for the same sentence. If the sentences differ, or do not point to the same concept, the term is contested.

**How to fix it**

1. Open or create a definition card (see **A01**), with the name map across layers.
2. Link it from the metric contract.
3. If this decision needs a specialization, write the specialization as a child of the card, with a date.
4. Fail Design review if the link is missing on a contested term.

The contract links a dated definition, and the chart title matches that definition. Hold the dashboard title until then. You may build a privately labeled prototype: *voluntary cancels / paid logos (draft definition)*.

---

### P14 — Grain or population mismatch

Measurement Bias (`247`) · Sampling Bias (`259`)

The decision is about logos; the metric counts users. The decision is about this quarter’s pipeline; the extract is a convenience sample from one region. Joins silently change grain. The number can be precise and still answer a different question.

A false sense of accuracy: stakeholders act on a clean percentage that never matched the decision unit. A logo-level playbook is judged with user-level churn. A national forecast is built from one market. The error is hard to see because the SQL is correct for the wrong population.

**How to spot and confirm it**

- [ ] Decision owner talks in logos, euros, or accounts; SQL counts events or users
- [ ] A join multiplies rows and the metric never re-aggregates
- [ ] Sample is “what marketing exported last week”
- [ ] Time grain (day vs month) differs between numerator and denominator

Write three lines: decision unit, metric unit, source unit. If they differ, write the mapping. If you cannot write the mapping, the mismatch is confirmed.

**How to fix it**

1. Align grain to the decision, or rewrite the decision to the grain you can honestly measure.
2. Document join rules that protect grain (distinct keys, bridge tables).
3. If you use a sample, write the sampling rule and what it cannot support.
4. Add a Testing check for row-count inflation after the critical join.

Decision unit and metric unit match, or the Decision Record states the limitation. Do not attach the metric to the Idea decision while that mismatch remains. Park it as a diagnostic slice.

---


## Phase 3 — Compliance

### P15 — “Legal will handle it”

Bystander Effect (`005`) · Omission Bias (`158`)

Everyone sees a sensitive field. Each person assumes another function owns it. “Legal will handle it” has no name and no date. The pipeline continues because responsibility has no owner. Speed looks like teamwork.

A delayed discovery of a real exposure: personal data, payment fields, or regulated decisions move into a datamart while everyone waits for an unnamed later. When the issue surfaces, the team has consumers, screenshots, and exports to unwind. A missing owner is not a small process gap. It is how sensitive work ships by default.

**How to spot and confirm it**

- [ ] Sensitive fields are visible in the extract or the ticket
- [ ] Comments say *Legal, security, or DPO will look later*
- [ ] No named steward classified the data
- [ ] The go-live date is already promised

Ask: *Who classified this field, and where is the note?*  
If the answer is a function rather than a person and a link, nobody has taken responsibility.

**How to fix it**

1. Name a steward for classification (can be the analytics lead on a small team).
2. Write the class and the open legal questions.
3. If a legal question is real, send it now with the field list — do not wait for launch week.
4. Keep the ticket in Compliance until the class exists.

A named person has classified the data, and open legal questions have an owner and a date. Hold the work until then. Do not ship “pending Legal” without a name.

---

### P16 — Cloud badge as safety

Illusion of Control (`089`) · Techno-Optimism Bias (`323`)

The warehouse, BI tool, or model vendor has certifications, encryption, or a trust page. The team treats the badge as proof that *this* datamart, *this* export, and *this* prompt path are safe. Nobody lists which fields leave the governed store, or which role can export them.

False comfort: vendor controls do not classify your join or your Slack export. A certified platform can still hold an over-broad datamart. When a leak happens, the first defense is the vendor page, which never described your path. The team then discovers that compliance was borrowed, not performed.

**How to spot and confirm it**

- [ ] The safety argument is a vendor name or a SOC report
- [ ] Nobody listed which fields leave the governed store
- [ ] Prompts or logs containing customer text go to a vendor with no egress note
- [ ] “It’s in the EU region” ends the conversation

Ask: *Which of our fields, in which system, can which role see or export?*  
If the answer is the vendor’s homepage, the control is missing.

**How to fix it**

1. Write the data path: source → transform → datamart → BI → export / prompt.
2. Mark each hop with who can read and who can extract.
3. For vendors, write what leaves your tenancy.
4. Keep certifications as vendor facts. Keep your path as your control.

The path note exists, and at least one hop that previously relied on a badge now has an access or egress rule. Disable the export or prompt hop until the path is written.

---

### P17 — “Internal only” with a wide door

Normalcy Bias (`156`) · Illusion of Control (`089`)

The datamart “only CS uses.” Access includes a large group, a shared login, or a default BI folder. Internal feels small. The file still holds emails, transcripts, or salary-adjacent fields. The access list was never compared with the claim.

Quiet over-sharing: people who do not need the data can open it. A shared login removes accountability. A default folder turns a team datamart into a company extract. When an incident happens, “internal only” is not a control. It is a sentence that hid a wide door.

**How to spot and confirm it**

- [ ] The audience claim is a team nickname
- [ ] Access review has never been run
- [ ] Raw identifiers sit in a datamart “because CS might need them”
- [ ] The same datamart feeds a second team that was never in the original claim

Export the current access list. Compare it with the written audience. Any extra principal is a failed claim.

**How to fix it**

1. Write the audience as roles, not nicknames.
2. Drop raw identifiers the use case does not need.
3. Restrict the folder or row-level access.
4. If a second team needs the datamart, send the change through Phase 11 — Expand.

Everyone on the access list belongs to the written audience, and unused raw identifiers are gone or justified. Remove broad access first. Tightening access is cheaper than explaining a leak.

---

### P18 — Nightly spreadsheet leak

Inertia (`090`) · Normalcy Bias (`156`)

A governed datamart exists. The real workflow is a nightly export to a personal spreadsheet, a shared drive, or email. Governance covers the warehouse. The decision happens in the file that governance never sees. Masking, access, and lineage stop at the extract.

A second, ungoverned production path: personal data leaves the controlled store. Versions diverge. A spreadsheet becomes the number leadership quotes. When someone asks who can see the data, the honest answer is “whoever received the file.” Warehouse controls then protect a copy nobody uses.

**How to spot and confirm it**

- [ ] Someone says *we just dump it to Sheets for the team*
- [ ] Email attachments of customer lists are normal
- [ ] The BI tool has an export button with no policy
- [ ] A “temporary” CSV has lived on a laptop for months

Ask the consumers where they actually work the list. If the answer is a file outside the governed store, the leak path is live.

**How to fix it**

1. Give consumers a governed view that matches the job.
2. Turn off or restrict export where the data class requires it.
3. Delete or vault existing stray files; write who did it.
4. If a file must exist, classify it, limit recipients, and set an expiry.

The working copy of sensitive data lives in a governed place, or a classified exception exists with expiry. Stop the nightly dump until then. An ungoverned copy is an incident waiting to happen.

---

### P19 — Hashing treated as anonymity

Illusion of Control (`089`) · Techno-Optimism Bias (`323`)

Email or another identifier is hashed, and the team calls the table anonymous. Under GDPR, hashed email is usually still personal data — pseudonymized, not anonymous. Joins can still single people out. Payment-card last-four is still sensitive; full PAN does not belong in analytics datamarts.

A legal and trust failure hiding behind a technical word: access is granted as if the table were harmless. Exports go to vendors or folders that would never receive raw email. If a regulator, customer, or DPO asks, the team cannot defend “anonymous.” The hash reduced casual exposure. It did not remove the duty.

**How to spot and confirm it**

- [ ] Docs say *anonymized* next to hashed email or phone
- [ ] The hash is stable, so records can be joined across tables
- [ ] Card last-four or PAN fragments appear “for matching”
- [ ] A vendor was told the feed is anonymous because names were removed

Ask: *Can a motivated insider re-identify a person by joining this table to another system we hold?*  
If yes, you have pseudonymous personal data, not an anonymous extract.

**How to fix it**

1. Relabel hashed identifiers as personal data.
2. Drop PAN from analytics datamarts. Revisit last-four with your privacy owner.
3. Limit joins that rebuild identity.
4. Update vendor and DPIA notes if they relied on the word *anonymous*.
5. Involve DPO or counsel for lawful basis — a team waiver cannot invent it.

Labels say pseudonymized where that is true, PAN is out, and privacy review matches the real identifiability. Stop external sharing of the “anonymous” feed until labels and joins are corrected.

---

### P20 — “We’ll clean PII after launch”

Present Bias (`107`) · Optimism Bias (`159`) · Bystander Effect (`005`)

Sensitive fields ride into production so a date can be kept. Cleanup is promised for “after.” After launch, the fields have consumers, screenshots, and exports. The promise expires in silence. Friday pressure wins over classification.

The impact compounds with time. The longer the fields stay, the more copies exist. Removing them later breaks dashboards and extracts that grew around the leak. What was a one-day delay becomes a migration. “Clean after launch” is how temporary exposure becomes the official datamart.

**How to spot and confirm it**

- [ ] Launch plan includes raw PII “for now”
- [ ] A cleanup ticket exists with no date or owner
- [ ] The sponsor offers to accept risk verbally
- [ ] Masking is described as a fast-follow

Ask: *Which consumers will break if we mask on day one, and have we asked them?*  
If nobody asked, “after launch” is a delay, not a dependency.

**How to fix it**

1. Mask or drop the fields before launch whenever the use case allows.
2. If a consumer truly needs a raw field, give that consumer a narrower, access-controlled path.
3. If a sponsor still wants raw PII in a broad datamart, that is a legal and privacy question — not a process waiver you can sign internally.
4. Write the refusal or the counsel decision on the Control Record.

Production scope matches the sensitivity class, or counsel has accepted a narrower exception in writing. If neither is true, move the date. “Clean after launch” is a confession with a calendar invite.

---


## Phase 4 — Development

### P21 — Author approves their own work

IKEA Effect (`088`) · Illusion of Validity (`145`)

The author merges, publishes, or “LGTMs” their own change. On a shared datamart this is working alone on something others depend on. Attachment makes flaws look like design choices. The author already knows where not to look, so the review never asks the awkward question.

A silent inheritance: a filter that drops paused accounts, a join that changes grain, or a renamed meaning lands in production because the only reviewer was the builder. Consumers discover the hole later. On a shared asset, self-approval is not speed. It is unreviewed risk with a green badge.

**How to spot and confirm it**

- [ ] Merger and author are the same person on a production model
- [ ] “Reviewed” means the author re-read the diff
- [ ] The only other person is on leave, so the rule was skipped
- [ ] A dashboard publish has no second look

Look at the merge or publish record. If no second name appears, and a second person exists on the team, the hole is confirmed.

**How to fix it**

1. Require a second name before production.
2. If truly solo, complete the self-challenge list: assumptions, Design blind spots, Decision Record, cohort drops.
3. Borrow a reviewer from an adjacent squad for material changes before inventing a committee.
4. Write on the ticket: *Author ≈ reviewer this month* only while that is true.

A second name is on the review, or a dated self-challenge exists for a true solo operator. Hold the merge until then. A delayed review is cheaper than a silent cohort drop.

---

### P22 — LGTM in four minutes

Courtesy Bias (`007`) · IKEA Effect (`088`) · Authority Bias (`004`)

Review happened as a social stamp. The reviewer glanced at style, CI green, or the author’s reputation. Load-bearing logic was never restated. Nobody asked which cohort the change could drop, or whether the Decision Record still holds. A green CI run only means the tests you wrote did not fail.

A false sense of safety: the pull request looks reviewed. The dangerous assumption was never spoken. Later Testing trusts a change that Review never challenged. When the number is wrong, the post-mortem finds a four-minute LGTM and no record of the questions that mattered.

**How to spot and confirm it**

- [ ] Review comments are only nits, or a single LGTM
- [ ] Time-to-approve is shorter than the time needed to restate the join
- [ ] Reviewer did not mention the Decision Record or blind spots
- [ ] Senior author’s PRs get faster stamps than junior authors’

Ask the reviewer to explain, without the author present: *Which cohort can this change drop, and which decision does it serve?*  
If they cannot, the review did not happen.

**How to fix it**

1. Use a short review script (paste into the PR template):
   - What decision does this serve?
   - Does the change affect what Design said the metric will not see?
   - Which join or filter can drop a cohort without failing a row count?
   - What assumption is load-bearing?
2. Require answers in the review, even if brief.
3. Treat style-only review as incomplete on material models.

The review record answers the script, including “none found” where that is honest. Re-open the review if it does not. Do not treat the stamp as done.

---

### P23 — Join silently drops a cohort

Silent Failure Bias (`261`) · Survivor Bias (`264`)

An inner join, a filter, or a “cleanup” step removes paused subscriptions, failed payments, unmatched keys, or late events. Row counts still look plausible. Design said those people mattered, or said they were excluded on purpose. The code did something else.

A metric that no longer matches the contract: churn looks better because failed-payment accounts vanished. Revenue looks cleaner because unmatched orders dropped. Stakeholders act on a healthier population than the one the decision named. The hole is hard to see because the pipeline is green and the chart is smooth.

**How to spot and confirm it**

- [ ] Inner joins on optional relationships
- [ ] `WHERE status = 'active'` with no comment
- [ ] Unmatched keys disappear with no reject table
- [ ] Design listed a cohort the SQL never mentions

Count the cohort before and after the join or filter. If the drop is non-zero, ask: *Is this drop in the Design contract?*  
If the contract is silent, the drop is a bug or an undeclared exclusion.

**How to fix it**

1. Restore the cohort, or declare the exclusion on the contract and the Decision Record.
2. Add a reject path or a warning count for unmatched keys.
3. Add a test that fails if the cohort count collapses (feeds Phase 5).
4. Write the reviewer’s finding in the PR: *paused subscriptions dropped — intentional?*

Cohort counts match the contract, and a test or review note guards the drop. Do not merge while that guard is missing. A silent drop will look like a business insight in Testing if you only run the happy path.

---

### P24 — Build drifted from the decision

IKEA Effect (`088`) · Surrogation (`263`)

The author solved an interesting adjacent problem. The model predicts a handy label. The dashboard adds cuts nobody tied to the Idea decision. The original if-true / if-false actions no longer match what the artifact can support.

Drift: capacity moves to a nicer question. The Decision Record still names the old action, but the new artifact cannot support it. Stakeholders receive extra slices and still cannot make the Monday choice. Development succeeded as craft and failed as service to the decision.

**How to spot and confirm it**

- [ ] PR description talks about elegance, performance, or extra slices — not the decision
- [ ] New fields appeared that Design never contracted
- [ ] The model objective changed “slightly” in a comment
- [ ] Reviewer cannot map the output to the Decision Record

Read the Decision Record, then the PR. Ask: *If this ships, can the decision owner still take the if-true action and the if-false action?*  
If the artifact now answers a different question, drift is confirmed.

**How to fix it**

1. Cut the extra scope back to the contract, or reopen Idea or Design and amend the Decision Record on purpose.
2. Forbid silent product changes inside a “tech” PR.
3. Re-run the review script after the amendment.

The merged artifact and the Decision Record describe the same decision. If they have drifted, split the PR. Ship the contracted slice. Park the interesting slice as a new Idea.

---

### P25 — Notebook or query nobody else can challenge

Curse of Knowledge (`134`) · IKEA Effect (`088`)

The logic lives in an uncommitted notebook, a personal query, or a chain of manual clicks. A reviewer cannot rerun it. Knowledge stays with the author. The ticket shows a screenshot, not a reproducible path.

The impact spreads forward. Testing cannot repeat the result. Handover inherits a black box. An absence or an incident turns a private notebook into a production outage. Unreproducible logic can still look finished. It cannot be trusted by anyone except the author.

**How to spot and confirm it**

- [ ] “I’ll send you the notebook” is the implementation
- [ ] Manual spreadsheet steps sit between warehouse and dashboard
- [ ] No README path from raw extract to number
- [ ] Credentials or local files are required to reproduce

Ask a second person to reproduce the headline number from the repo or the documented path. If they need the author in the room, the work is not reviewable.

**How to fix it**

1. Put the logic in version control.
2. Write the run path: inputs, commands, outputs.
3. Replace manual steps with a script or list them as known limitations.
4. Re-run review on the reproducible artifact.

A second person can rerun the headline number without the author clicking. Until that is possible, do not promote the number to a decision pack. A private notebook can support exploration, not a shared decision.

---

### P26 — Reviewer tied to the launch

Groupthink (`018`) · HiPPO Bias (`020`)

The “independent” reviewer reports to the sponsor, shares the launch OKR, or needs the author’s goodwill this week. Findings soften in edits until they read as suggestions. Separation on the org chart without separation in incentives is still self-grading.

A review that cannot fail the change: load-bearing issues become “nice to have.” The launch date survives because the reviewer pays a cost for delay. Later incidents show that the holes were seen and rewritten as comments. The organization believed it had a second mind. It had a second signature.

**How to spot and confirm it**

- [ ] Reviewer is measured on the same launch date
- [ ] Reviewer is the sponsor’s direct report and the sponsor is in the thread
- [ ] A real hole was rewritten as “nit / optional”
- [ ] On a small team, no alternative reviewer was even considered

Ask: *What happens to the reviewer if they block this launch?*  
If the honest answer is personal cost and no protection, independence is thin.

**How to fix it**

1. On Standard and Heavy work, pick a reviewer who does not own the launch date.
2. If that is impossible, write the conflict on the Control Record and add a second reader for the Decision Record only.
3. Keep findings in the reviewer’s words; do not let the author edit them into softness.
4. See **A03** if the sponsor is also the evaluator.

The reviewer’s incentive conflict is either removed or written down, and the findings are intact. Hold material merges until a second reader who does not own the date has seen the load-bearing questions.

---


## Phase 5 — Testing

### P27 — Happy path only

Normalcy Bias (`156`) · Confirmation Bias (`132`)

The team ran the extract on a normal week, opened the dashboard, and liked the picture. No empty day, no missing file, no survivor-only feed, no broken key. Happy-path screenshots become the evidence pack. The first ugly input will arrive in production.

A delayed failure: stakeholders trust a number that was never asked to survive a bad day. When the source file is short or the filter breaks, the first test is a live decision. Repair then happens under pressure, with consumers already watching. A pretty chart is not Testing.

**How to spot and confirm it**

- [ ] Test notes say *looks good* or show only screenshots
- [ ] No written case describes an input that should fail or warn
- [ ] Sample week was chosen because it “looked typical”
- [ ] Demo data is cleaner than production

Ask for the list of bad cases. If the list is empty, Testing has not started.

**How to fix it**

1. Write at least two bad cases tied to Design holes. Examples:
   - feed only survivors → metric must warn, not look healthy
   - empty source day → loud failure
   - drop a required column → loud failure
2. Run them. Record expected vs actual.
3. If a case cannot be run yet, write why and a date — that is a Hold, not a pass.

Two or more bad cases have expected results, actual results, and a link. If those cases are still missing, do not show the chart as decision-ready.

---

### P28 — Silent drop branded as cleaning

Silent Failure Bias (`261`) · Normalcy Bias (`156`)

A filter breaks, a file is short, or a join fails. Rows disappear. The pipeline stays green. For two weeks the metric looks excellent because failures were cleaned out of sight. Nobody wrote a loud failure for dropped rows.

A confident wrong number: leadership acts on a healthy chart while a cohort has silently vanished. By the time someone notices, several decisions have already used the broken series.

**How to spot and confirm it**

- [ ] `INNER JOIN` or `dropna` with no reject count
- [ ] Warnings in logs that nobody treats as failure
- [ ] Row counts are not compared with yesterday
- [ ] “We filter bad records” has no threshold

Break the filter or remove a source file in a safe environment. Watch the job status and the metric. If the job stays green and the metric still looks plausible, silent failure is confirmed.

**How to fix it**

1. Fail the job, or raise a hard warning, when reject counts exceed a written threshold.
2. Publish reject counts next to the metric.
3. Add a row-count collapse check (feeds Monitoring).
4. Re-run the break test and keep the log.

The intentional break produces a loud failure or a visible warning, and the test note shows it. Mark the pipeline unsafe for decisions until then. A green silent pipeline is worse than a red one.

---

### P29 — Window nudge flips the story

Narrative Fallacy (`154`) · Cherry Picking (`129`)

The headline “up” or “down” depends on a start date, a timezone, or a 28- versus 30-day window. Nobody tested a nearby window. Stakeholders inherit a story that a one-week shift would reverse. The chart looks decisive because one window was chosen and frozen after the fact, or never frozen at all.

A narrative that cannot survive a calendar nudge: two honest analysts produce opposite headlines from the same table. The meeting argues about the window instead of the decision. If the preferred story needs one fragile window, Testing has not happened.

**How to spot and confirm it**

- [ ] Window was chosen after looking at the chart
- [ ] No sensitivity note exists
- [ ] Different teams already quote different windows
- [ ] The Idea claim is directional (“getting worse”)

Recompute the headline on window ±7 days (or the business-relevant nudge). If the direction flips, the story is unstable.

**How to fix it**

1. Freeze the window on the metric contract.
2. If a nearby window flips the direction, the Decision Record must say the result is **unstable** — not “up.”
3. Show both windows in the pack when the decision is material.
4. Forbid post-hoc window shopping (see P30).

The frozen window is written, and either the nudge does not flip the story or the instability is explicit. Until then, do not report a direction. If the result is unstable, say so.

---

### P30 — Slice until the story appears

Data Dredging / P-Hacking (`232`) · Texas Sharpshooter (`174`) · Cherry Picking (`129`)

The first cut did not support the preferred story. The team slices by region, plan, tenure, or week until a slice does. The winning slice is presented as the finding. The slices that failed stay in the notebook.

A discovered story sold as a tested one: leadership acts on a segment that was found by hunting, not by a pre-declared question. The next period often fails to reproduce the slice. Trust falls because the “insight” was a search result. Testing that stops only when the preferred story appears is not falsification.

**How to spot and confirm it**

- [ ] Many cuts were tried; one cut is in the deck
- [ ] The slice was not named in Design or Idea
- [ ] Language shifts from “overall” to “among engaged enterprise…”
- [ ] No log of cuts that did not work

Ask for the list of slices examined. If the presented slice was not pre-declared, and other slices disagree, you are looking at dredging.

**How to fix it**

1. Separate **pre-declared** tests from **exploratory** cuts.
2. Exploratory cuts may generate a new Idea ticket. They do not close the current decision.
3. If a slice is truly the decision population, amend Design and re-test on fresh data or a holdout period.
4. Show the overall result next to any slice.

The pack labels pre-declared versus exploratory work, and the decision uses only the pre-declared test or a newly contracted slice. Pull any other slice from the decision deck. Keep it as a hypothesis.

---

### P31 — Stop rule written after the chart

Hindsight Bias (`192`) · Confirmation Bias (`132`)

Idea asked for a falsify line. Nobody froze it. After the chart looked pretty, the team negotiated what “flat” means. The threshold moved until the preferred action survived. A late stop rule is not a stop rule.

A decision that cannot fail: if the band is chosen after the result, any result can be narrated as support. The if-false action never triggers. The organization spends on the playbook anyway. Testing without a frozen falsify line cannot tell support from taste.

**How to spot and confirm it**

- [ ] Falsify-when on the Decision Record is empty or was edited after results
- [ ] Meeting debate is about whether 1.8% “counts as up”
- [ ] The band is described as “obvious in hindsight”
- [ ] Different stakeholders invent different stop rules in the room

Check the Decision Record history or ticket timestamps. If the band appeared after the result, the test was negotiated.

**How to fix it**

1. If results are not yet seen, freeze the band now in business language. Example: *if the voluntary-cancel rate does not rise by at least 2 percentage points month over month after the definition freeze, do not start save-offers.*
2. If results are already seen, you cannot honestly freeze. Write that the band was late, treat the current read as exploratory, and set a **forward** band for the next period.
3. Put the band on the Decision Record.

A dated falsify band exists, and everyone can see whether it was frozen before or after the first result. Do not take the if-true action on a late band. Collect the next period under a frozen rule.

---

### P32 — Coverage as proof

Illusion of Validity (`145`) · Techno-Optimism Bias (`323`)

A coverage number, a green CI badge, or a vendor eval slide is offered as Testing. The tests never included the Design holes. The badge measures activity: tests ran. It does not measure whether the story can break.

A false completion: stakeholders hear “80% coverage” and treat the number as safe. The missing cases are exactly the ones Design named: excluded cohorts, broken filters, and leakage. When production fails, the post-mortem finds a green badge and no test of the real risk.

**How to spot and confirm it**

- [ ] Pass argument is a percentage or a badge
- [ ] Tests assert types and not-null, and nothing about cohorts or decisions
- [ ] No test maps to a Design blind spot
- [ ] Model “eval” is a vendor screenshot

Map each Design blind spot to a test. Unmapped holes mean coverage is the wrong proof.

**How to fix it**

1. Keep coverage as hygiene.
2. Add decision-shaped tests: cohort presence, loud failure, window stability, leakage.
3. For models, require your own eval set (see Phase 6).
4. Rewrite the pass note: *blind spots tested: …*

The pass note lists decision-shaped tests, not only a badge. Treat CI green as “buildable,” not “decision-ready,” until those tests are named.

---

### P33 — Leakage and future information

Data Leakage (`233`) · Overfitting Bias (`253`) · Illusion of Validity (`145`)

The model or the backtest sees information that would not exist at decision time: target leakage, post-outcome fields, random splits on time-series, or labels built from the same fields as features. Offline scores look brilliant. Live decisions pay the price.

A model that cannot repeat its score in production: teams staff a rollout on a leaking evaluation. Customers or operators then meet a weaker system than the slide promised. Leakage is expensive because it feels like success until the first real decision.

**How to spot and confirm it**

- [ ] Features include fields filled after the outcome
- [ ] Train/test split is random on a time-ordered problem
- [ ] Label is a near-copy of a feature
- [ ] Backtest uses revised history that was not available then

For each feature, ask: *Would this value have been known at the moment of the decision?*  
If any answer is no, leakage is confirmed. Also rerun with a time-based split.

**How to fix it**

1. Remove or lag leaking features.
2. Use a time-aware split.
3. Rebuild labels from a definition that cannot peek.
4. Re-score. Expect the metric to fall. That fall is honesty.
5. Record the leak and the new score on the Control Record.

Every feature is available at decision time, and the eval split matches how decisions will be made. Do not promote the model while leakage remains. A leaking score is not a baseline.

---


## Phase 6 — Integration

### P34 — The model sounds sure

Automation Bias (`227`) · Anthropomorphism Bias (`042`) · Model Blindness (`249`)

The output is fluent, confident, or personable. Reviewers treat tone as accuracy. A wrong segment, an invented fee, or a fabricated policy rides through because the text sounded like a careful colleague. Nobody scored the draft against a gold set.

A quiet error with a professional voice: customers or staff receive a polished mistake. The team later says the model is “usually good,” which is not a test. Fluency becomes permission. The more human the sentence sounds, the less likely a tired reviewer is to check the fact.

**How to spot and confirm it**

- [ ] Review comments say *sounds right* or *the model is usually good*
- [ ] No gold set of cases with expected allow/deny or expected draft properties
- [ ] Hallucination checks are absent on customer-facing text
- [ ] People refer to the model as if it understood the account

Run 20–50 real-shaped cases. Include ugly ones. Score against expected properties. If you have no set, confidence is untested.

**How to fix it**

1. Build a small gold set before go-live.
2. Add fabrication checks: invented fees, fake policy, wrong segment, wrong customer name.
3. Write the pass bar.
4. Forbid “sounds sure” as a review criterion.

Gold-set results are linked, and the pass bar is written. Keep the model in internal draft until then. Do not send or write.

---

### P35 — Demo instead of eval

Availability Bias (`121`) · Techno-Optimism Bias (`323`) · Authority Bias (`004`)

A vendor or internal demo used curated accounts. The room liked the sentence “wire it to the CRM.” No offline eval, no failure cases, no version pin. The demo becomes the acceptance test. Prompt or model version is “latest.”

A production system accepted on a performance: the accounts that failed last month were never shown. When the live path meets angry tickets, messy notes, or a shifted model, the demo’s success does not transfer. The team then debugs in production what eval should have caught.

**How to spot and confirm it**

- [ ] Acceptance criteria cite the demo
- [ ] Demo accounts were chosen because they work
- [ ] No one asked what the model did on last month’s angry tickets
- [ ] Prompt or model version is “latest”

Ask for the eval set and the version pin. If either is missing, the demo is the only evidence.

**How to fix it**

1. Treat the demo as marketing, not acceptance.
2. Run the gold set on a pinned version.
3. Record failures in the same note as successes.
4. Re-eval when the pin moves.

Acceptance cites the gold set and the pin. The demo may still exist as a story. Do not expand scope past internal draft on the demo alone.

---

### P36 — Auto-send or CRM write without a human

Automation Bias (`227`) · Automation Complacency (`228`)

The model drafts and sends, or writes to CRM, billing, or access, with no named human approval. Weeks later, customers receive letters with invented content, sent to the wrong segment. The gap between fluency and control is where automation bias lives. A human “can always override later” is not a control if nobody is named to do it.

An irreversible or costly action without accountability: wrong emails, wrong holds, wrong access changes reach people before anyone reviews them. Unwinding then costs trust and time. Automation without HITL turns a draft error into an operational incident.

**How to spot and confirm it**

- [ ] Scope says auto-send, auto-write, or “human review sampling” with no sample rule
- [ ] No HITL owner is named
- [ ] Pilot already writes to production “just for a few accounts”
- [ ] Reject path is undefined

Trace one output from model to customer or system of record. If no human approval step appears in the trace, HITL is missing.

**How to fix it**

1. Classify the path with the HITL table above.
2. Insert human accept/approve before send or write.
3. Log the human decision.
4. If the business wants auto-send later, open a new Idea-phase ticket with its own eval — do not sneak it into v1.

The trace shows a named human step for every customer-visible or state-changing action. Turn off send and write until that step exists. Keep draft-only. Cutting auto-send from v1 is a valid Integration pass.

---

### P37 — “Only a flag”

Illusion of Control (`089`) · Optimism Bias (`159`)

A tiny API “only flips a flag.” The flag drives billing holds, dunning, access, or routing. The team classified the path as advise because the payload is small. Nobody followed the flag to the action it triggers.

An unreviewed state change hiding behind a small interface: customers lose access, get dunned, or are routed wrongly because a flag was treated as harmless metadata. Classification by payload size is how high-impact automation enters without HITL.

**How to spot and confirm it**

- [ ] Language: *just a flag, just a tag, just a score writeback*
- [ ] Downstream automation reads the flag
- [ ] No one mapped flag → business action
- [ ] Integration was marked skip because “we don’t have AI,” while a rules engine writes state

Follow the flag for one account. If any downstream job changes money, access, or customer communication, the path is **act**.

**How to fix it**

1. Reclassify as act.
2. Apply HITL or a documented automatic policy with audit — according to impact.
3. Update the Control Record.
4. If you cannot staff HITL, stop the writeback.

The flag’s downstream action is written, and the control matches that action. Disable writeback if the control still assumes advise. A score that stays inside the analytics app is advise.

---

### P38 — Kill switch unknown

Illusion of Control (`089`) · Normalcy Bias (`156`)

Everyone believes the integration can be stopped. Nobody has stopped it. Credentials, cron, or a vendor console are undocumented. In an incident, the model keeps writing. The kill switch exists as a belief, not as a rehearsed path.

A longer incident: bad outputs continue while people search for the off switch. Customers or systems keep receiving actions after the team already knows something is wrong. An untested stop path is how a contained error becomes a prolonged one.

**How to spot and confirm it**

- [ ] No runbook line: *how to stop writes in five minutes*
- [ ] Kill switch was never drilled
- [ ] Only the author knows the toggle
- [ ] Vendor status page is the plan

Ask a non-author to disable the act path in staging or in a drill. If they cannot, the switch is unproven.

**How to fix it**

1. Write the stop steps.
2. Drill once. Record time-to-stop.
3. Name the owner who can stop it at night.
4. Add the stop path to the handover one-pager (Phase 10).

A non-author has stopped the path in a drill, and the note is linked. Do not enable act before that drill. An advise-only path can proceed without one.

---

### P39 — HITL that never disagrees

Automation Complacency (`228`) · Courtesy Bias (`007`)

A human is “in the loop” on paper. Override rate is zero. Reviews happen at 17:55 in a batch. Seeded bad drafts are never planted. The human step is theater: present in the diagram, absent in behavior.

Automation with a false safety story: leadership believes a person checks the output. In practice, volume and fatigue turn approval into a stamp. When a bad send happens, the log shows a human click and no real review. Theater is worse than an honest draft-only path, because it hides the missing control.

**How to spot and confirm it**

- [ ] Override / edit rate is ~0% for weeks
- [ ] Review queue grows, then gets bulk-approved
- [ ] No seeded-error test
- [ ] Reviewers are measured on speed only

Plant a small number of known-bad drafts in a drill. If none are caught, HITL is theater. Also plot override rate.

**How to fix it**

1. Measure override rate, time-to-review, and seeded catch rate.
2. Set a review SLA.
3. Investigate zero overrides: either the model is perfect (rare) or review is empty.
4. Slow the queue rather than bulk-approve.

The three signals are visible, and a seeded drill has a recorded catch rate. Reduce volume to what a human can actually read if the drill is still missing.

---

### P40 — Prompts and logs leave quietly

Illusion of Control (`089`) · Bystander Effect (`005`)

Prompts contain ticket text, emails, or account notes. Logs store full outputs. A vendor retains data for training or support. Compliance classified the warehouse and never classified the prompt path. The new route was treated as a feature, not as data leaving the store.

An ungoverned copy of sensitive text: personal data and confidential notes leave the controlled environment. Access to logs is wider than access to the datamart. When someone asks where customer text went, the team cannot answer. Integration without egress classification recreates the Compliance hole on a new path.

**How to spot and confirm it**

- [ ] No egress note on the integration ticket
- [ ] Raw customer text is pasted into a public or vendor model
- [ ] Logs retain prompts “for debugging” with broad access
- [ ] Training opt-out was never checked

Read the vendor data-processing terms and your log settings. List what leaves the tenancy. If nobody can produce that list, the hole is open.

**How to fix it**

1. Write the egress note: what leaves, where, how long, who can read logs.
2. Redact or minimize prompt content.
3. Turn off vendor training if policy requires it.
4. Align retention with Phase 3 sensitivity.
5. Involve DPO/counsel when personal data leaves.

The egress note exists, and log access matches the sensitivity class. Stop sending personal or confidential text to the model until both are true.

---


## Phase 7 — Delivery

### P41 — Friday cutover

Present Bias (`107`) · Optimism Bias (`159`) · Planning Fallacy (`105`)

The date is chosen because the sprint ends, the board meets Monday, or someone wants it “done this week.” The only people who can undo leave for the weekend. On Saturday, the team is left digging for the cause of an empty dashboard. The calendar won over ownership.

A cutover with no reachable undo: consumers meet a broken or empty asset while the people who can repair it are offline. A Friday success story becomes a weekend incident. The date looked efficient. It removed the people the rollback needed.

**How to spot and confirm it**

- [ ] Cutover is Friday afternoon, eve of holiday, or during the owner’s leave
- [ ] “Two hours, no downtime” is the plan
- [ ] Consumers were promised Monday numbers
- [ ] On-call for the new path is unnamed

Ask: *If this fails at T+2 hours, who is awake, authorized, and practiced?*  
If nobody clearly fits, the window is wrong.

**How to fix it**

1. Move the window to a time the rollback owner is present (often Tuesday morning).
2. If politics demand Friday, use **A02**: ship with signed residual risk, or move the date.
3. Tell consumers the real window.
4. Write the window on the Control Record.

The window and the reachable owner match. Hold the cutover if they do not. A late Monday is cheaper than a blind weekend.

---

### P42 — Rollback unrehearsed

Optimism Bias (`159`) · Illusion of Control (`089`)

A rollback note exists: “redeploy previous tag.” Nobody has done it. Snapshots are missing, migrations are one-way, or the dashboard pointer cannot move back. The first rehearsal happens during the incident.

An undo that fails when it is needed: the team discovers missing steps, missing permissions, or a one-way schema change under pressure. Downtime lengthens. Consumers stay on the broken version longer. A documented rollback that was never rehearsed is still unproven.

**How to spot and confirm it**

- [ ] Rollback is a sentence, not a timed drill
- [ ] Schema change cannot reverse
- [ ] Previous dashboard version was overwritten
- [ ] Nobody knows how long undo takes

Rehearse rollback in staging or on a canary. Time it. If you cannot complete undo, rollback is not yet real.

**How to fix it**

1. Define undo as concrete artifacts: previous tag, snapshot, feature flag, dashboard version.
2. Rehearse once. Record duration.
3. If undo is impossible, say so and require a heavier forward plan plus sponsor acceptance — or change the design to make undo possible.
4. Keep the rehearsal note.

A timed rehearsal succeeded, or the impossibility is written and accepted by the sponsor. Do not cut over a one-way change on hope.

---

### P43 — Undo owner unreachable

Bystander Effect (`005`) · Planning Fallacy (`105`)

Rollback owner is “the team,” a person on a flight, or the author who will be in a workshop. Authorization lives in an account nobody else can use. The window opens anyway. Reachability was never checked against the cutover hour.

A named plan with no executable owner: when something breaks, people wait for a person who cannot answer. Shared responsibility becomes no responsibility. The asset stays wrong because the undo path required a login or a human who was not there.

**How to spot and confirm it**

- [ ] Owner field is a team name
- [ ] Owner calendar conflicts with the window
- [ ] Only one person has the deploy keys
- [ ] Backup owner is unnamed

At T-1 day, message the owner and the backup: *Confirm you can undo during [window].* Silence is a failed check.

**How to fix it**

1. Name a human owner and a backup.
2. Confirm access rights for both.
3. Move the window if neither can be present.
4. Put names on the Control Record.

Owner and backup have confirmed, and both can execute undo. Move the window if either name is still missing.

---

### P44 — “We’ll fix forward”

Optimism Bias (`159`) · Action Bias (`069`)

The team skips rehearsal because defects can be patched live. No owner, no time bound, no definition of “fixed.” Consumers become the test environment. The first real users discover the gaps the dry-run never ran.

Production used as QA: customers or internal consumers hit errors, wrong numbers, or missing fields. Trust drops faster than a delayed launch would have. “Fix forward” without an owner and a time bound is an open incident with a hopeful name.

**How to spot and confirm it**

- [ ] Fix-forward is the rollback plan
- [ ] No severity rule for pulling back
- [ ] Author will “watch Slack”
- [ ] Known defects are listed as acceptable without a sponsor

Ask: *At what symptom do we undo rather than patch, and who decides within how many minutes?*  
If that rule is missing, fix-forward is hope.

**How to fix it**

1. Prefer rehearsed rollback as the default undo.
2. If fix-forward is truly required, write: owner, symptom that triggers undo anyway, time bound, consumer notice.
3. Get sponsor acceptance if known defects will be live.
4. Do not use fix-forward to skip P42 on a reversible change.

An undo rule and an owner exist, even if the chosen path is a bounded fix-forward. Hold until both exist.

---

### P45 — Staging unlike production

Normalcy Bias (`156`) · Overconfidence Effect (`062`)

Dry-run used a tiny sample, stale sources, empty permission sets, or a feature flag that hid the real path. Production has volume, late files, and real roles. The rehearsal proved only that a small, friendly copy works. Nobody compared staging behavior with production behavior.

A go-live that fails on the first real load: jobs that passed on a sample time out. Roles that were empty in staging cannot see the dashboard. The team then debugs in front of consumers. A dry-run that does not resemble production is a rehearsal of a different system.

**How to spot and confirm it**

- [ ] Staging sources are weeks old or incomplete
- [ ] Volume is orders of magnitude smaller
- [ ] Permissions in staging are admin-for-all
- [ ] Masked data removed the fields that break joins

List production conditions that can fail the cutover: freshness, volume, roles, flags, downstream jobs. Tick which ones staging actually exercised.

**How to fix it**

1. Refresh staging sources or run a production-shadow read.
2. Exercise real roles.
3. Include the downstream job that consumes the datamart.
4. Write remaining gaps as go-live assumptions (P46).

The dry-run note lists which production conditions were real, and which remain assumptions. Narrow the blast radius until that list exists: feature flag, one consumer, or read-only shadow.

---

### P46 — Assumptions unwritten

Optimism Bias (`159`) · Illusion of Transparency (`293`)

The cutover silently assumes source freshness under four hours, CS trained on new columns, finance mapping unchanged, and that staging reflects production. Those assumptions are not written. When one fails, nobody can say which one failed first.

A chaotic incident: people argue about symptoms because the hidden assumptions were never listed. Repair takes longer. The same unwritten assumptions return on the next go-live. Failed deliveries are often failed assumptions that nobody owned.

**How to spot and confirm it**

- [ ] Go-live ticket has a time and no assumption list
- [ ] Training is “we’ll announce in Slack”
- [ ] Source SLA is folklore
- [ ] Decision Record does not mention launch conditions

Ask two people to list launch assumptions. If the lists differ or are empty, assumptions are unwritten.

**How to fix it**

1. Write assumptions in plain language.
2. Mark each as checked or still open.
3. Put open assumptions on the Decision Record.
4. If a critical assumption is open, delay or narrow launch.

The assumption list exists, and critical open assumptions are resolved or accepted in writing. Delay the launch if they are not.

---


## Phase 8 — Usage

### P47 — Metric used as the goal

McNamara Fallacy (`152`) · Goodhart’s Law (`243`) · Surrogation (`263`)

The metric was built to serve a decision. In use, the metric becomes the decision. People manage the number: close more tickets, lift the score, hit the weekly target. The original question — should we change the save-offer, the staffing, the price — is no longer asked.

A better-looking dashboard and a worse decision: teams spend effort on the figure that is rewarded. The real outcome can stay flat or get worse while the metric improves. When someone later asks what the number was for, the room can quote the target and cannot quote the action.

**How to spot and confirm it**

- [ ] The meeting asks how to move the metric, not which decision the metric serves
- [ ] Success is defined as hitting the number
- [ ] The Decision Record is not opened when the figure is discussed
- [ ] A proxy, such as tickets closed or logins, is treated as the business result

Ask: *If this number improves and the original decision still looks wrong, what do we do?*  
If nobody can name that decision, the metric has become the goal.

**How to fix it**

1. Put the Decision Record back on the table: the decision, the if-true action, the if-false action.
2. Write what the metric is evidence for, and what it is not.
3. Name the gaming path: how the number can rise while the outcome does not.
4. Stop rewarding the figure until that path is watched.

A reviewer can read the meeting note and state the decision the metric serves, and the gaming path that is being watched. Hold the target change until then. Do not launch a new incentive on a number whose decision is unnamed.

---

### P48 — Chart confirms the story already believed

Confirmation Bias (`132`) · Framing Effect (`142`) · Narrative Fallacy (`154`)

The consumer opens the report looking for the story they already hold. A rise confirms the worry. A fall is “a one-off” or “the wrong filter.” The same chart can be framed as recovery or as decline, depending on the starting week and the colour. A forced narrative then travels faster than the contract.

A decision made before the reading: the report becomes illustration. Opposite or flat results have nowhere to go. Trust falls later, when another slice tells a different story and nobody can say which reading was allowed to change the action.

**How to spot and confirm it**

- [ ] The meeting starts with the conclusion, then opens the dashboard
- [ ] Only the slice that fits the story is shown
- [ ] A flat or opposite result is explained away without a written rule
- [ ] The same figure is described as good or bad depending on who presents it

Ask: *What result on this page would make us reverse today’s action?*  
If the answer is “nothing,” the chart is being used as confirmation.

**How to fix it**

1. Write the falsify-when line before the discussion: the result that would change course.
2. Show the opposite slice and the total, not only the fitting cut.
3. Separate the frame from the figure: what the number is, then what story is being told.
4. Put the action on the Decision Record, including the if-false path.

The meeting note names the result that would reverse the action, and that result was actually looked at. Do not record the decision as data-backed before that. Write: *story reviewed; falsify-when still missing.*

---

### P49 — One vivid slice decides

Availability Bias (`121`) · Availability Heuristic (`123`) · Cherry Picking (`129`) · Identifiable Victim Effect (`056`)

A recent complaint, a single large customer, or a dramatic week stands in for the population. The case is easy to remember, so it feels like the pattern. Other slices that would change the action stay off the page. Selective evidence then looks like analysis.

A policy built on the loudest example: capacity moves to the vivid case. The quieter majority keeps the old treatment. When the next vivid case arrives, the rule changes again, and nobody can say which population the metric actually covered.

**How to spot and confirm it**

- [ ] The discussion starts from one customer, one incident, or one week
- [ ] The total and the base rate are not on the page
- [ ] A slice was chosen after the story appeared
- [ ] “Everyone is saying” replaces a count

Ask: *Out of how many, and compared with which base rate?*  
If the vivid case cannot be placed in a denominator, it is not yet evidence for the decision.

**How to fix it**

1. Put the denominator and the base rate next to the vivid case.
2. Show the slices that were left out.
3. Write whether the case is an exception, a segment, or the population.
4. Tie the action to the population, not to the anecdote.

The note shows the case, the denominator, and whether the action applies to the exception or to the whole. Treat the case as a lead, not as a decision, until those three are visible. Do not change the playbook on one vivid example.

---

### P50 — First or loudest number wins

Anchoring Bias (`071`) · Authority Bias (`004`) · Primacy Effect (`210`)

The first figure on the slide, or the figure spoken by the most senior person, becomes the fact. Later numbers are judged as deviations from that anchor. A hallway percentage from Idea can survive all the way into the live meeting. Rank then replaces the contract.

A discussion that never returns to the definition: people argue whether the new reading is “close enough” to the first number. The action follows the anchor or the title. When the measured figure later differs, the analysis is treated as wrong and the first number is treated as the baseline.

**How to spot and confirm it**

- [ ] The first number in the meeting is a hallway figure, not the contract reading
- [ ] Later figures are discussed only as higher or lower than that first number
- [ ] A senior speaker’s figure is accepted without the definition
- [ ] Nobody asks for the window, the grain, or the source

Ask: *What is the contracted definition, and what does it read today, before we compare it with the first number we heard?*  
If the room cannot answer without the senior speaker, the anchor is still in charge.

**How to fix it**

1. Write the contracted reading first: definition, window, grain, source.
2. Mark any earlier hallway figure as an unverified anchor.
3. Let rank challenge the reading in writing, not replace it.
4. Put the contracted number on the Decision Record.

The note shows the contracted reading, and any earlier anchor is labelled as unverified. Do not minute the first number as the fact. Write: *anchor heard; contract reading still required.*

---

### P51 — Average hides the split

Simpson’s Paradox (`262`) · Base Rate Fallacy (`125`) · Sampling Bias (`259`)

The headline average moves one way, and the segments that matter move the other way. A total conversion can rise while every important cohort falls, because the mix changed. A rate can look safe because the base is large. The consumer acts on the total and misses the split that would reverse the action.

A company-wide move that helps the average and hurts the segment the decision was about. Meetings then argue about the chart instead of the mix. Trust falls when a team that lives in one cohort sees a different reality from the headline.

**How to spot and confirm it**

- [ ] The decision uses only the total or the average
- [ ] Mix, cohort, or channel is not shown
- [ ] A large base is treated as proof that the rate is stable
- [ ] Two teams quote different truths from the same metric

Ask: *Does the action stay the same if we split by the segment that owns the outcome?*  
If the split reverses the story, the average is not enough.

**How to fix it**

1. Show the total and the splits that can reverse the action.
2. Write whether the mix changed.
3. Name the segment the decision is actually about.
4. If the split and the total disagree, hold the company-wide action until the Decision Record says which one governs.

The note shows the total, the governing split, and which one the action follows. Do not take a company-wide action on the average alone. Limit the action to the segment you have actually read.

---

### P52 — Official-looking page trusted without the contract

Illusion of Validity (`145`) · Overconfidence Effect (`062`) · Automation Bias (`227`)

The page looks finished: clean layout, confident model score, a scheduled refresh. People treat that finish as validity. Nobody opens the metric contract, the freshness, or the eval. An automated output is trusted because it is automated. Overconfidence then travels into the decision.

An action on a number that was never checked for this use: a stale refresh, a drifted definition, or a model outside its eval window can still look official. When the result fails, the room is surprised, because the page looked sure.

**How to spot and confirm it**

- [ ] The page is trusted because it is polished, scheduled, or model-made
- [ ] Freshness, owner, and contract are not checked before the decision
- [ ] A model score is used outside the eval that justified it
- [ ] “The system says” ends the discussion

Ask: *When did this refresh, who owns the contract, and what is this number not allowed to decide?*  
If those three answers are missing, the official look is doing the work of evidence.

**How to fix it**

1. Put freshness, owner, and contract on the meeting note.
2. Write the use this page is allowed to support.
3. If a model score is involved, name the eval window and the out-of-scope uses.
4. Keep a human decision owner for any high-impact action.

The note shows freshness, owner, allowed use, and the human who owns the decision. Treat the page as a draft reading until those four are written. Do not take a high-impact action because the page merely looks official.

---

### P53 — Metric used outside its contract

Framing Effect (`142`) · McNamara Fallacy (`152`) · Measurement Bias (`247`) · Survivor Bias (`264`)

The metric was contracted for one grain, one window, and named exclusions. In use, it is stretched: a weekly figure is quoted as a daily truth, a survivor cohort is quoted as all customers, a team dashboard is quoted in a board decision. Blind spots written in Design are left behind. The number is easy to fetch, so it is used for a question it does not answer.

A precise answer to the wrong question: the excluded population is invisible, so the action looks complete. Later, the omitted group appears as an incident, a complaint, or a second report that “does not match.”

**How to spot and confirm it**

- [ ] The quoted window or grain differs from the contract
- [ ] Named exclusions or blind spots are missing from the discussion
- [ ] A team metric is used for a decision it was never contracted to serve
- [ ] “Close enough” replaces the contract

Ask: *What grain, window, and exclusions does the contract name, and does today’s use stay inside them?*  
If the use is outside the contract, the number is not evidence for this decision.

**How to fix it**

1. Read the metric contract before the decision.
2. Restate grain, window, exclusions, and blind spots on the note.
3. If the decision needs a different contract, send it back to Design. Do not stretch the live figure.
4. If a limited use is accepted, write the limit next to the action.

The note shows the contract limits, and the action stays inside them or a new Design ask is opened. Do not use the figure for the wider decision. Write the limit, or return the ask to Design.

---

### P54 — Action without the story

Curse of Knowledge (`134`) · Illusion of Transparency (`293`) · Narrative Fallacy (`154`)

Someone acts on the report without the story that should travel with it. The developer, the dashboard builder, or the analyst was once given “make chart X.” Now a consumer is given the chart and not the rest: why it exists, who needs it, what it is for, and what it will change. People fill the missing sentences themselves. The room thinks the context is obvious. It is not.

This is the main failure the book is written to prevent. Incomplete communication lets biases fill the gaps. The work can then fail even when the extract is correct. A missing sentence, an assumed context, or a story that stayed in one person’s head becomes a live decision.

**How to spot and confirm it**

- [ ] The page is forwarded with no decision, owner, or if-false action
- [ ] The consumer cannot say who the number is for
- [ ] “They already know the context” is the handover
- [ ] The action is taken from the screenshot alone

Ask the person about to act: *Why do we need this number, who needs it, what will it change, and what do we do if it disappoints?*  
If those answers are missing, Usage is not ready.

**How to fix it**

1. Write the story next to the number: why, who, what for, what it will change.
2. Attach the Decision Record, or a four-line stub if the work is Lite.
3. Name the action and the if-false action.
4. Send that note with the report. Do not send the screenshot alone.

The person acting can restate why, who, what for, what it will change, and the if-false action. Do not take the action from the screenshot. Ask for the story, or hold the decision.

---


## Phase 9 — Monitoring

### P55 — Green dashboard, nobody watching

Ostrich Effect (`101`) · Silent Failure Bias (`261`)

The dashboard still opens. The refresh died on Friday. Executives see stale or empty cohorts all weekend. No alert existed, or the alert went to a channel nobody reads. Unpleasant signals were easy to avoid. A green page was treated as proof that someone was watching.

Decisions on stale data: Monday meetings quote last week’s number as current. Trust falls when someone finally notices the freeze. The longer the silence, the more actions used the old figure. A dashboard that opens is not monitoring.

**How to spot and confirm it**

- [ ] Freshness is checked only when someone complains
- [ ] No alert on job failure
- [ ] Alerts go to a mailbox nobody owns
- [ ] “The dashboard looked fine yesterday” is the detection method

Ask: *If refresh failed at 02:00, who would know by 08:00, and how?*  
If the answer is a consumer complaint, Monitoring has not started.

**How to fix it**

1. Add a freshness / job-failure alert.
2. Point it at a named owner and a watched channel.
3. Write the first fifteen minutes: check job, check source, notify consumers or stay quiet.
4. Test the alert by failing a job in a safe way.

A forced failure notifies the owner, and the owner knows the first response. Until the alert exists, give a named person a calendar reminder to check, and record who it is.

---

### P56 — Alert flood

Decision Fatigue (`275`) · Normalcy Bias (`156`)

Forty alerts fire for noise, deploys, and vanity thresholds. People mute the channel. The one alert that mattered arrives in a muted room. Silent failure wins by volume. The alert list looks mature because it is large.

Numbness: real failures hide among noise. On-call learns that most pages are ignorable. When a refresh dies or a row count collapses, nobody looks. Too many alerts are as useless as none.

**How to spot and confirm it**

- [ ] Channel is muted or filtered
- [ ] Alerts fire daily with no action
- [ ] Nobody can list the alerts that matter
- [ ] Vendor default pack was enabled wholesale

Count pages or alerts for the last 14 days. Count how many led to an action. If most led to nothing, the alert list is flooding.

**How to fix it**

1. Inventory every alert.
2. Delete or demote anything with no human action.
3. Raise thresholds that cry wolf.
4. Keep a short list. Re-test that the survivors still fire on real breaks.

Every remaining alert has an action, and the 14-day noise is gone or explained. Create a separate channel with only the three critical alerts if the flood is still there. Mute is not a strategy; a short list is.

---

### P57 — Alert without an owner

Bystander Effect (`005`) · Ostrich Effect (`101`)

The alert exists. It lands in a shared channel. Everyone assumes someone else will look. The incident review later says “the alert fired.” Firing is not ownership. No person was named, and no first response was written.

A notified failure that nobody handled: hours pass. Consumers notice before the team does. The post-mortem blames the channel, not the missing owner. An alert without an owner is a log line with extra noise.

**How to spot and confirm it**

- [ ] Alert routing is a channel only
- [ ] Owner field is blank or “data team”
- [ ] Overnight coverage is undefined
- [ ] First response lives in someone’s head

Pick one alert and ask three people who owns it. If you get three answers or none, ownership is missing.

**How to fix it**

1. Name an owner and a backup for each remaining alert.
2. Write the first-fifteen-minutes line.
3. Put the inventory on the Control Record.
4. Review owners when people change roles (feeds Phase 10).

Each alert shows owner, backup, and first response. Disable paging you cannot own. An unowned page trains people to ignore pages.

---

### P58 — Vanity alerts

Surrogation (`263`) · McNamara Fallacy (`152`)

The team alerts on “dashboard viewed,” login counts, or other signals that flatter the build. The signals that protect the Decision Record — refresh, row collapse, PII reappearance, HITL bypass — are missing. Vanity pages feel like care.

Attention spent on the wrong events: the team looks busy and still misses the failures that change decisions. A viewed dashboard can be stale, wrong, or leaking. Monitoring that celebrates usage does not protect the work.

**How to spot and confirm it**

- [ ] Alert list includes usage vanity
- [ ] No alert maps to a Design blind spot or a Compliance rule
- [ ] Success of monitoring is “we have alerts”
- [ ] Decision Record can go stale with no signal

For each alert ask: *What action does a human take, and which decision or control does that action protect?*  
If the answer is “we know people use it,” the alert is vanity.

**How to fix it**

1. Delete vanity pages.
2. Start with what would embarrass you: what would hurt if noticed three weeks late?
3. Typical short list: refresh failure; row-count collapse; forbidden PII column reappears; HITL bypass or auto-send spike.
4. Usage can stay on a dashboard. It does not page.

Every page maps to an action that protects a decision or a control. Stop paging on vanity today. Add the protective alerts next.

---

### P59 — Rare error treated as noise

Normalcy Bias (`156`) · Silent Failure Bias (`261`)

A rare log line appeared when a filter broke. The team had seen odd lines before. “It’s usually fine” became policy. The metric stayed pretty and wrong. Rare errors were never classified as fail or ignore, in writing.

A normalized warning: the next real break looks like the old noise. People skip the line that would have shown the silent drop. By the time the chart looks wrong, the ignored lines have already cost several cycles. Unclassified rare errors become a habit of ignoring evidence.

**How to spot and confirm it**

- [ ] Logs contain recurring warnings nobody classified
- [ ] On-call advice is *ignore unless it repeats*
- [ ] A past incident started as a “rare” line
- [ ] No threshold turns a rare line into a page

List warnings from the last 30 days. For each, ask: *If this is the start of silent data loss, would we know?* Unclassified warnings are the hole.

**How to fix it**

1. Classify each warning: fail the job, page, or ignore with a reason.
2. Turn “ignore” into a written rule, not a habit.
3. After the first silent production miss, tighten this rule even on a small team.
4. Add a test that reproduces the rare line (Phase 5).

Warnings that can hide data loss are classified, and ignore-rules are written. Treat unclassified warnings as fail until classified.

---

### P60 — Masked column can return unseen

Silent Failure Bias (`261`) · Illusion of Control (`089`)

Compliance removed email or PAN from a datamart. A later join or a source change puts the column back. No schema test watches for the forbidden column. Access rules still assume the datamart is clean. The original masking decision is forgotten.

A reopened exposure: people who were allowed to see the cleaned datamart now see personal or payment data again. Exports and screenshots restart the leak. Compliance that is not monitored is a one-time cleanup, not a control.

**How to spot and confirm it**

- [ ] Masking was a one-time cleanup
- [ ] No test asserts absence of forbidden columns
- [ ] Source systems still hold the raw field
- [ ] A new consumer requested “just add email back”

Inspect the current datamart schema for forbidden columns. If any are present, you already have an incident. If none are present and no test exists, the hole is still open.

**How to fix it**

1. Add a schema test: forbidden columns fail the build or page.
2. If a consumer needs the field, send that through Phase 3 and Phase 11 — do not slip it into the shared datamart.
3. Link the test to the Control Record.

A forbidden-column test exists and has been seen to fail on a planted column. Manually inspect schema on each change until that test exists.

---


## Phase 10 — Handover

### P61 — Docs assume everyone already knows

Curse of Knowledge (`134`) · Illusion of Transparency (`293`)

Runbooks skip the path to the repo, the warehouse role, the Decision Record, and the meaning of the chart title. The author finds them obvious. A new operator cannot restore the datamart. Polished UI poses as documentation. Private knowledge is treated as shared knowledge.

The impact appears at the first absence. Refresh fails, rollback is unknown, and nobody can find the decision the datamart serves. The team waits for the author. A dashboard that looks finished can still be impossible for anyone else to run.

**How to spot and confirm it**

- [ ] Docs start in the middle: *just refresh the datamart*
- [ ] Links are missing; names are nicknames
- [ ] Failure modes are absent
- [ ] Someone said *the dashboard explains itself*

Give the docs to a non-author and ask them to find: Decision Record, refresh path, rollback path, who to call. Every sticking point is a doc hole, not a personal failing.

**How to fix it**

1. Rewrite the first page as a path a stranger can follow.
2. Add links, role names, and the four items above.
3. Keep it short enough to use at 02:00.
4. Re-test with the same non-author.

The non-author can find the four items from the docs alone. Do not transfer on-call until they can. A meeting cannot replace the missing path.

---

### P62 — Handover meeting, no cold-run

Illusion of Transparency (`293`) · Courtesy Bias (`007`)

People meet, nod, and share a recording. Nobody attempts the critical path from the docs. Courtesy treats the meeting as completion. The first real incident becomes the test. Questions that would have exposed missing steps were never asked in practice.

A false handover: the new operator leaves the meeting confident and fails on the first refresh or rollback. The author is pulled back in. The organization believed ownership moved. Only a conversation moved.

**How to spot and confirm it**

- [ ] Handover artifact is a calendar invite or a slide
- [ ] No cold-run script or result
- [ ] “Sam shadowed while Maya clicked” is offered as training
- [ ] Owner field never changed

Ask for the cold-run result table. If it does not exist, handover has not finished.

**How to fix it**

1. Use the cold-run script: find docs / Decision Record; refresh or operate; resolve a common incident; roll back; know who to call.
2. Non-author runs it. Record pass/fail per step.
3. Fix docs where they stick. Repeat.
4. Update the owner field.

A cold-run table exists with a non-author result, and remaining fails have owners. Keep the author on-call until then. Shadowing is preparation, not handover.

---

### P63 — Author clicks during the test

Curse of Knowledge (`134`) · IKEA Effect (`088`)

During the supposed cold-run, the author helps: “click there,” “that job is always slow,” “ignore that warning.” The non-author succeeds with live expertise. The docs stay incomplete. The next incident has no author in the room.

A passed test that proved nothing: the missing steps remain missing. When the author is away, the same path fails. A helped cold-run trains the team to trust a handover that will not survive a real night-time incident.

**How to spot and confirm it**

- [ ] Author is on the call “just in case” and talks
- [ ] Steps passed only after a hint
- [ ] Hints were not written back into the docs
- [ ] Everyone wants to be kind and finish early

Read the cold-run notes. If any pass depends on a spoken hint, the step failed.

**How to fix it**

1. Author stays silent unless safety requires a stop.
2. Mark hinted steps as fail.
3. Write the missing hint into the docs.
4. Repeat those steps.

Critical steps pass with no spoken help. Watching someone struggle without helping is the test working. Stop the transfer if the author still has to click. Helping out of kindness hides the gaps again.

---

### P64 — Operate without the decision

Surrogation (`263`) · Curse of Knowledge (`134`)

The new operator can refresh the datamart and still steer the business wrong. They do not know which Decision Record the datamart serves, which definition fights are open, or which waiver is live. Operational knowledge without decision context produces caretakers of a chart.

Competent operation of the wrong meaning: the number keeps refreshing. The action it was meant to support is forgotten. A waiver expires unnoticed. Handover that moves only the job, not the decision, leaves the organization with a live dashboard and a lost purpose.

**How to spot and confirm it**

- [ ] Handover pack has jobs and no Decision Record link
- [ ] New operator cannot say the if-false action
- [ ] Contested terms are unmentioned
- [ ] Open waivers live in a private chat

Ask the new operator: *What decision does this asset serve, and what do we do if the falsify band hits?*  
If they cannot answer from the pack, context did not travel.

**How to fix it**

1. Put Decision Record link, if-false action, and definition links on page one.
2. List open waivers and definition fights.
3. Include this question in the cold-run.
4. Tell the new operator how consumers request a definition change.

The new operator can state the decision, the falsify rule, and where to find both. Delay decision-facing use by the new operator until they can. They may shadow operations only.

---

### P65 — Leave is on the calendar, handover is not

Present Bias (`107`) · Inertia (`090`)

The author goes on leave next month. Documentation is postponed because “we’re still the ones on-call.” The leave calendar wins. Weekend on-call inherits a polished dashboard and a silent phone tree. Postponing was honest only while the date was far away.

A predictable incident: the leave date was known. The cold-run was not scheduled. The first absence becomes the first real handover test. What could have been a planned transfer becomes an emergency.

**How to spot and confirm it**

- [ ] Leave or rotation date is known
- [ ] Cold-run is unscheduled
- [ ] Docs are “almost done”
- [ ] Backup is named only in a chat

Compare leave date with cold-run date. If cold-run is after leave starts, or missing, the hole is confirmed.

**How to fix it**

1. Schedule cold-run at least one week before leave.
2. Name the interim owner now.
3. Write the one-pager this week, even if incomplete — then cold-run the incomplete version to see the holes.
4. Put the dates on the Control Record.

Cold-run is scheduled before the trigger date, and the interim owner is named. Move the on-call change, or write an agreement that the author stays reachable.

---


## Phase 11 — Expand

### P66 — “Only an hour”

Present Bias (`107`) · Planning Fallacy (`105`)

A small column add or filter tweak is treated as too small for impact thinking. A silent break hits a consumer who never heard about the hour. “Only an hour” became a reason to skip the impact note.

Damage far larger than the diff suggests: shared consumers lose a field, a filter, or a meaning. Trust drops because the change felt casual. Small shared changes are how large trust failures start.

**How to spot and confirm it**

- [ ] Change description is a time estimate, not a consumer list
- [ ] No impact note
- [ ] Review is skipped because the diff is small
- [ ] Second consumer already exists

Ask: *Who reads this asset besides us?*  
If the answer is anyone else, “only an hour” is not a classification.

**How to fix it**

1. Write a one-page impact note: consumers, contracts touched, what could break, how you will know, rollback, who was notified, Decision Record still true?
2. If you cannot fill those lines, explore in a branch. Do not merge.
3. Keep the note on the PR.

The impact note is complete enough that a consumer lead can see their name. Do not merge before that. Small diffs break shared trust as well as large ones.

---

### P67 — Consumers told after the break

Courtesy Bias (`007`) · Illusion of Transparency (`293`)

The change merges. A dashboard or finance pack breaks. Only then does someone post in Slack. Consumers experience the data team as surprise. Notification was planned for after deploy, which is after the break.

An operational shock: finance reconciles a moved number in public. CS cannot explain a changed cohort. The data team spends the day apologising and repairing. Notice before the merge would have shortened that. Surprise is not a communication style. It is a failed Expand.

**How to spot and confirm it**

- [ ] Notification plan is “we’ll announce after deploy”
- [ ] Consumer list is unknown
- [ ] Exposures / lineage are stale
- [ ] A past break was discovered by a consumer ticket

Look at the last shared change. Was any consumer notified before merge? If not, the habit is confirmed.

**How to fix it**

1. List consumers from lineage, exposures, and known packs.
2. Notify before merge, with what changes and when.
3. Give a rollback contact.
4. After merge, confirm with the highest-risk consumer.

Notification timestamps are earlier than merge, and the consumer list is on the impact note. Hold the merge until the list and the notice exist.

---

### P68 — Backward compatible as a feeling

Overconfidence Effect (`062`) · Illusion of Validity (`145`)

The author believes additive columns cannot hurt. Downstream jobs select `*`, dashboards bind to positions, or a renamed meaning kept the same column name. Compatibility was never tested. “Backward compatible” was a feeling.

A break the author did not expect. Consumers experience a contract change sold as a safe add. Untested compatibility is how quiet Expand becomes an incident.

**How to spot and confirm it**

- [ ] PR says *backward compatible* with no test
- [ ] Downstream `SELECT *` exists
- [ ] Column meaning changed; name did not
- [ ] No consumer contract test ran

Run the touched consumer contract or a snapshot of the consumer query against the change. If you cannot run anything, compatibility is a feeling.

**How to fix it**

1. Replace the feeling with a test or a consumer dry-run.
2. If meaning changed, treat it as a breaking change even if the name stayed.
3. Version the contract if consumers need time.
4. Record the test on the PR.

A test or consumer dry-run supports the compatibility claim. Treat the change as breaking until that evidence exists. Notify and version.

---

### P69 — Feature creep on a brittle path

Escalation of Commitment (`084`) · Inertia (`090`) · Present Bias (`107`)

New requests keep landing on the same brittle datamart because stopping would admit the path is wrong. Each add is locally rational. The asset becomes a pile of exceptions. Sometimes the honest impact note says “stop bolting features; redesign.” That sentence is avoided.

Rising fragility: every new consumer and every new exception makes the next change more dangerous. Incidents cluster on the same asset. The team spends more time protecting a brittle path than replacing it. Feature creep on a weak datamart is deferred redesign with interest.

**How to spot and confirm it**

- [ ] Same datamart received repeated “small” adds this quarter
- [ ] Incidents cluster on this asset
- [ ] Nobody wants to open a redesign Idea
- [ ] Exceptions are documented only in comments

Count changes and incidents on the asset for 90 days. If both are high, creep is confirmed. Ask: *If we started tomorrow, would we still choose this shape?*

**How to fix it**

1. Put the honest conclusion on the impact note: ship the column, or stop and redesign.
2. If redesign, open a new Idea with a decision and a stop rule.
3. Freeze non-critical adds until the redesign decision.
4. Do not treat freeze as failure. Silent pile-on is the failure.

The note chooses ship-with-retest or redesign, in writing. Ship only fixes that restore correctness. Park new features.

---

### P70 — Silent redefinition

Illusion of Transparency (`293`) · Inertia (`090`)

A dbt model or dashboard measure changes what “active” or “revenue” means. The column name stays. Board packs keep the old wording. Consumers discover the new dialect in a reconciliation fight. The change was treated as cleanup, not as a definition change.

Historical comparisons break. Two teams quote the same title and different meanings. Trust falls because the warehouse appeared to rewrite history. A renamed meaning with an unchanged name is a contract break.

**How to spot and confirm it**

- [ ] Filter or formula changed; chart title did not
- [ ] Definition card date is older than the model change
- [ ] No consumer notice
- [ ] Commit message says *cleanup* or *align logic*

Diff the formula and the definition card. If formula moved and the card did not, redefinition is silent.

**How to fix it**

1. Update the definition card with a new date.
2. Notify consumers.
3. Amend Decision Records that used the old meaning.
4. If the new meaning is not yet agreed, revert and open **A01**.

Card, formula, title, and consumer notice match. Revert the meaning change if they do not. A silent dialect shift is a break.

---

### P71 — Grain change without retest

Measurement Bias (`247`) · Silent Failure Bias (`261`)

A fact table moves from order grain to line grain, or a key changes. Downstream metrics double-count or drop. Authors retest their own model. Consumers do not. The grain change looked internal. It was not.

A widespread numeric error: revenue doubles, counts fall, joins fan out. Downstream owners discover the break in their own packs. Repair requires every consumer contract to be retested. A grain change without downstream retest is an Expand failure, even if the author’s tests are green.

**How to spot and confirm it**

- [ ] Grain or primary key changed
- [ ] Downstream tests were not run
- [ ] Row counts jumped and were explained as “more detail”
- [ ] Finance or CS packs use the table

Recompute one downstream headline metric before and after on the same window. If it moves without a declared definition change, retest failed.

**How to fix it**

1. Declare the grain change on the impact note.
2. Retest every listed consumer contract.
3. Notify before merge.
4. Keep before/after numbers on the PR.

Downstream headlines are explained, and consumers have the note. Do not merge the grain change until both are true.

---


## Phase 12 — Sunset

### P72 — “We spent months on it”

Sunk Cost Fallacy (`111`) · Escalation of Commitment (`084`)

Keep is justified by past effort, public launch, or political cost of admitting the asset is idle. Future value is unexamined. Usage was remembered, not looked up. The asset continues to consume attention, licenses, and false authority.

Sunk cost ends up running the backlog: people maintain, cite, and defend an unused asset. New work waits. The organization pays to keep a history alive. Sunset that cannot say no to past effort will keep every zombie.

**How to spot and confirm it**

- [ ] Keep arguments cite effort, not usage
- [ ] Nobody pulled 90-day usage
- [ ] Sponsor who launched it is the only voice
- [ ] Kill feels like disloyalty

Pull usage, cost, and the Decision Record the asset once served. Ask the acid test. If usage is ~zero and the acid test is no, sunk cost is driving the decision to keep it.

**How to fix it**

1. Put usage and cost on the table.
2. Ask the acid test in writing.
3. Choose keep / migrate / kill on future value.
4. If a sponsor insists on keeping it, they own residual cost in writing (**A05**).

The decision cites usage and future value. Effort may be acknowledged. It does not decide. Park new investment in the asset until the decision is written.

---

### P73 — Unused asset still decides meetings

Sunk Cost Fallacy (`111`) · Authority Bias (`004`) · Inertia (`090`)

A tracker nobody opens still appears in arguments: “the old churn file said…” False authority survives usage. People quote a stale number because it is familiar. The unused file still votes in meetings.

Decisions steered by a ghost source: current metrics are challenged with an old extract nobody maintains. Reconciliation starts from a file that should have been retired. An unused asset that is still cited is still in production.

**How to spot and confirm it**

- [ ] Usage is near zero; citations in meetings are not
- [ ] Two sources of the same metric disagree
- [ ] New joiners are told to “also check the old file”
- [ ] No owner will say the file is retired

Search recent decks and tickets for the asset name. Any citation plus near-zero maintained usage is zombie authority.

**How to fix it**

1. Name the official source.
2. Redirect or kill the old asset.
3. Tell the rooms that cited it.
4. Close or redirect the Decision Record.

Meeting citations point at the official source, and the old asset is unreachable or clearly marked retired. Watermark the old asset *retired — do not use for decisions* and remove broad access until then.

---

### P74 — Archive as unofficial source of truth

Inertia (`090`) · Legacy Bias (`246`)

The team “archived” a datamart or workbook. Access stayed open “just in case.” Analysts still query it because the new path is slower or less familiar. Archive became a second production. The official source and the archive now disagree.

Split truth: some packs use the new datamart. Some analysts quietly use the archive. Leadership sees two numbers and no owner. An archive with open access is not retired. It is an unofficial system of record.

**How to spot and confirm it**

- [ ] Archive folder is still readable by the old audience
- [ ] Queries against archive continue
- [ ] Docs still link the archive
- [ ] Kill was declared; access was not removed

Check query logs or access logs on the archive. Any decision use after the archive date is unofficial production.

**How to fix it**

1. Remove access, or leave a read path only for a named auditor with expiry.
2. Fix docs and links.
3. If the new path cannot support the job, reopen Expand or Idea — do not keep a shadow source.
4. Record the access removal.

The archive is not usable as a casual source of truth. Rename and banner the archive if it still is. Schedule access removal.

---

### P75 — Kill without notify or close

Illusion of Transparency (`293`) · Bystander Effect (`005`)

Someone deletes or turns off an asset. Consumers find out by error. Decision Records stay open and later get revived by nostalgia. Next quarter’s Idea starts with a scavenger hunt. Kill happened as an action, not as a decision with notice.

Downstream work breaks and context is lost. Dashboards fail. People rebuild from memory. Open Decision Records drift. A kill without notice, access removal, and a closed or redirected record is not Sunset. It is an outage.

**How to spot and confirm it**

- [ ] Deletion plan has no consumer list
- [ ] Decision Record still open
- [ ] Access remains for some groups
- [ ] No redirect sentence exists

Write the kill checklist: consumers, notice, access off, Decision Record closed or redirected, owner. Any empty line means kill is incomplete.

**How to fix it**

1. Notify consumers with the redirect: *Decision now served by datamart Y* or *no replacement; stop using.*
2. Remove access.
3. Close or redirect the Decision Record.
4. Keep the deprecation note on the Control Record.

Notice, access, and Decision Record all match the kill. Do not delete yet if any of the three still disagrees. An unannounced delete creates shadow copies.

---

### P76 — Keep without an owner

Bystander Effect (`005`) · Inertia (`090`)

The asset survives the review because it still has some use. Nobody owns it. Definitions rot. Alerts rot. Next year’s sunset finds the same zombie with a new coat of dust. Keep was chosen without an owner or a next review date.

Slow decay: the asset remains quotable and unmaintained. When it finally breaks, nobody is accountable. Keeping it without an owner is Sunset postponed, not Sunset completed.

**How to spot and confirm it**

- [ ] Keep decision has no human owner
- [ ] Next review date is missing
- [ ] Alerts or docs already stale
- [ ] “The team owns it”

Ask who will answer for this asset next quarter. If the name is empty, keep is incomplete.

**How to fix it**

1. Name an owner.
2. Set a next review date.
3. Confirm Monitoring and definition links still work.
4. If nobody will own it, the honest decision is migrate or kill.

Keep shows an owner and a next review date. Treat keeping it without an owner as a kill-candidate. Unowned assets are already sunsetting in slow motion.

---


## Always-on problems

### A01 — Same word, two meanings

Curse of Knowledge (`134`) · Illusion of Transparency (`293`)

Finance says churn is down. Customer Success says churn is up. Both open the “same” dashboard. Both are sincere. The warehouse inherited two meanings and called them one metric. The same hole runs through the layers. The source system holds a status code. The data engineer renames it to a technical column. The report layer gives it a readable label. The analyst turns it into a metric. The business uses a word that appears in none of those layers. Someone said everyone knows what the word means. The definition lives in a senior analyst’s head.

A week lost to reconciliation and a delayed Idea decision. Meetings argue language instead of action. Trust falls because the same title produced two directions, or because five names hid one concept. Until the word has a dated definition, and the layers can point to it, every later phase inherits the fight.

**How to spot and confirm it**

- [ ] Two teams quote different directions for the same metric name
- [ ] Source system, data engineering, report layer, analytics, and business use different names for the same concept
- [ ] The definition or the translation between layers lives in a head or a private notebook
- [ ] Someone said *everyone knows what X means*
- [ ] “Align offline” ended a meeting with no dated card

Ask each team, and each layer that uses the term, to define it in one sentence, without the dashboard. Differing sentences confirm the fight. If the sentences do not point to the same concept, shared language is missing.

**How to fix it**

1. Write a definition card: term, plain meaning, formula or rule, owner, blind spots, date.
2. Add a name map next to it: source name, technical name, report label, metric name.
3. Link the card from Idea and Design tickets. Use the agreed term on the ticket and on the report. The technical name can stay in SQL.
4. If the card is wrong, change the card — with a date — not the hallway story.
5. On Lite weight, five decision terms and their name map on one page are enough. A 200-page unread PDF is not shared language.
6. A governed store of approved terms can hold the card.

The next ticket links the card, both teams can read the same sentence, and the layers can point from their local name to that sentence. Label every chart with the draft definition until then: *voluntary cancels / paid logos (Finance draft)*. Do not use the bare contested word.

---

### A02 — Rank overrides evidence

HiPPO Bias (`020`) · Authority Bias (`004`) · Groupthink (`018`)

A titled person wants the chart that confirms the board story, the Friday cutover, or the skipped test. Soft pushback — “we’re not comfortable” — gets lost as the deadline approaches. Rank overrides evidence without paper. The hole becomes production’s problem.

Accepted risk that was never accepted: nobody can find the moment the team agreed, because they never wrote it down. Later incidents look like analyst failure. The real failure was a control waived by seniority. Without a written trade-off, the checklist is optional for titled requests.

**How to spot and confirm it**

- [ ] The deciding sentence is a title or “we’ll fix forward”
- [ ] Dissent is treated as delay or disloyalty
- [ ] Evidence is in the ticket; the decision ignores it
- [ ] Someone suggests “aligning offline”

Ask for the written choice. If the only record is a meeting memory, rank won without paper.

**How to fix it**

1. Stop debating tone. Open a three-line trade-off:

| Option | Benefit | Residual risk |
|--------|---------|----------------|
| Ship now, skip the control | Hits the date | Name the blast radius |
| Slip the date, run the control | Control holds | Misses the calendar |
| Narrow the blast radius | Partial date win | Still name what remains |

2. Ask the sponsor to pick an option **in writing**.
3. If they skip a required control, fill a waiver: what is skipped, why, residual risk, owner, revisit, sponsor.
4. Offer the paper as a service: *We can ship Friday if you accept residual risk on rollback rehearsal — here is the one-pager.*

An option is chosen in writing, or the control ran. Do not silently comply if neither happened. Record that the control was requested and not completed.

---

### A03 — Sponsor grades their own work

HiPPO Bias (`020`) · Groupthink (`018`)

The same person sponsors the project, evaluates the checklist, and closes the Decision Record. The checklist is green by noon. Grading your own homework can look like governance. The sponsor’s incentive is the launch, not the hole.

A control that cannot fail: required checks pass because the person who wants the outcome also grades the evidence. Later incidents show skipped tests that were marked complete. Self-evaluation is not a second mind.

**How to spot and confirm it**

- [ ] Sponsor chairs the review that can fail their date
- [ ] Sponsor closes Decision Records that would embarrass the launch
- [ ] Reviewer is the sponsor’s direct report on the same OKR
- [ ] On a tiny team, the fiction of independence is unstated

Draw three names: sponsor, evaluator, Decision Record closer. If one human holds all three on material work, the hole is confirmed.

**How to fix it**

1. Separate sponsor from evaluator on material passes (Standard and Heavy).
2. Who closes the Decision Record should not be the only person who can sponsor residual risk.
3. On Lite, write down that the roles overlap: *Author ≈ operator this month.*
4. Borrow a reviewer from an adjacent squad before inventing a committee.

The three roles are named, and material evaluation is not solely the sponsor. Add one outside reader for the Decision Record, even if the rest of the review stays internal.

---

### A04 — Blame the person, skip the system

Fundamental Attribution Error (`051`) · Defensive Attribution (`047`)

The datamart served empty cohorts. The room already knows the plot: Sam merged late, Sam was careless. Or the room asks for a slide that says “be more careful.” Neither path changes a checklist, an alert owner, or a falsify band. A quieter cousin: the Decision Record said *if false, stop*, evidence went false, and the playbook continued.

A repeated failure: blame feels like learning and changes nothing. The next incident finds the same missing control. A Decision Record that is ignored after a false result teaches the team that the if-false line was theatre.

**How to spot and confirm it**

- [ ] Post-mortem language is character: sloppy, careless, that team
- [ ] Output is tone, not a changed control
- [ ] No phase, alert, or Decision Record line is named
- [ ] A logged if-false action was ignored and nobody treated that as an incident

After thirty minutes, ask: *Which checklist line will be different next month?*  
If nobody can point, the loop has not run.

**How to fix it**

1. Write a short timeline.
2. Name which phase failed or was skipped, which alert had no owner, which waiver expired.
3. Change **one** control. Owner and date.
4. Follow up once: did the change land?
5. Blameless does not excuse fraud or willful harm. The default hypothesis after an honest miss is system, then person.

One control changed, with an owner and a follow-up date. Write the missed control even if the meeting ran out of time. A named hole beats a finished feeling.

---

### A05 — Verbal “I’ll take the risk”

Hindsight Bias (`192`) · HiPPO Bias (`020`)

Someone says they accept the risk. Nothing is written. Later, hindsight rewrites the week. The analyst who “took the risk” in Slack accepted career risk. The organization still has no residual-risk line. A process waiver also cannot invent lawful basis or cancel a DPIA.

Unowned risk: when the skipped control fails, nobody can show who accepted it, until when, or what would trigger a revisit. Verbal acceptance protects the calendar and exposes the person who spoke. Residual risk without paper is not a decision. It is a future argument.

**How to spot and confirm it**

- [ ] Risk acceptance lives in a call or a chat
- [ ] No revisit date
- [ ] Analyst is named as the risk owner for a business skip
- [ ] Waiver does not say what was skipped

Ask for the waiver fields: skipped control, reason, residual risk, owner, revisit, sponsor. Missing fields confirm the hole.

**How to fix it**

1. Fill the waiver (see `forms.md`).
2. Sponsor owns residual *process* risk. Analytics owns evidence.
3. Set a revisit trigger.
4. Link the waiver from the Control Record.
5. If the issue is legal duty, stop and involve DPO or counsel.

The waiver is complete, or the skip was refused and the control ran. Treat the control as still required until one of those is true.

---

### A06 — Polite yes, private no

Abilene Paradox (`001`) · Courtesy Bias (`007`) · Groupthink (`018`)

The room agrees to the dashboard, the date, or the metric. Afterward, people admit they had doubts. Courtesy and assumed consensus produced a decision nobody owned. The checklist was ticked to end the meeting. Tired agreement was treated as conviction.

A false pass: the work moves forward on a yes that will not survive the first problem. Doubts reappear as delay, rework, or quiet non-use. A meeting that ends because people are tired is not a verdict.

**How to spot and confirm it**

- [ ] Agreement arrived quickly after a senior nod
- [ ] Private chats after the meeting reopen the decision
- [ ] Nobody was asked for a written dissent window
- [ ] Checklist ticks appeared without evidence links

Ask each person, separately: *What would make this the wrong call?*  
If the private answers differ from the meeting yes, consensus was false.

**How to fix it**

1. Re-open the decision with the private objections on the table.
2. Require evidence links for checklist ticks on material work.
3. Give a short written dissent window before pass.
4. Record the real decision owner’s choice after dissent, not the room’s fatigue.

Objections were heard in the open, and the pass still has evidence. Hold the pass if the yes was only polite. A polite yes is not a verdict.

---

### A07 — Messenger punished

Mum Effect (`023`) · Defensive Attribution (`047`)

The person who filed the incident, failed the ticket, or named the PII is treated as the problem. The next messenger stays quiet. Monitoring then depends on green dashboards and hope. Reporting a hole becomes personally expensive.

A hidden failure: issues surface later, larger, and from consumers rather than from the team. A culture that punishes the messenger disables the cheapest control the organization has: someone willing to say the number is wrong.

**How to spot and confirm it**

- [ ] The reporter is asked to justify raising the issue
- [ ] Career comments follow a justified stop
- [ ] People say *don’t bring this to the sponsor*
- [ ] Incident volume falls while consumer complaints rise

Ask two recent reporters whether they would file the same issue again. Hesitation confirms the hole.

**How to fix it**

1. Thank the report in the same channel where it was filed.
2. Separate the quality of the report from the discomfort of the news.
3. Review whether a phase checklist made the report necessary — then change the control (A04).
4. Leaders name justified stops in public.

The report is closed with a control change or a reasoned pass, and the reporter is not left to carry the fallout. Protect the reporter first. Then repair the control.

---

### A08 — Definition changed in silence

Illusion of Transparency (`293`) · Inertia (`090`)

A model “cleanup” changes the meaning of a shared term. Chart titles stay friendly. Consumers still rely on the old meaning. Monday’s pack is a surprise. The definition card was not dated, or the date does not match the formula change.

A silent contract break: historical series no longer compare. Consumers discover the new meaning in a fight, not in a notice. Trust falls because the warehouse changed the language without changing the label. A definition that can move in silence cannot support a Decision Record.

**How to spot and confirm it**

- [ ] Formula diff without a definition-card date change
- [ ] Commit message says cleanup
- [ ] No consumer notice
- [ ] Two official numbers appear after a deploy

Compare definition-card date with the deploy date of the formula change.

**How to fix it**

1. Revert or complete the change properly (see **P70**).
2. Date the card.
3. Notify consumers.
4. Amend Decision Records that used the old meaning.

Card, formula, and notices share one date. Revert if they do not. Silent meaning change is a break.

---


## Manual inputs

### M01 — Manual source with no owner

Bystander Effect (`005`) · Curse of Knowledge (`134`)

The metric joins a mapping, a seed, or a catalog that “everyone knows.” The owner field is a team, a folder, or empty. When a code in the lookup is wrong, nobody can say who may change it. Design proceeds because the table already exists. The fight arrives after the dashboard is loved.

A number depending on an unowned value cannot be repaired on purpose. Two analysts can “correct” the same row in two files. Trust falls because the warehouse looked official while the meaning sat in a spreadsheet. Until the source has a named owner and a dated definition, later phases inherit a private dialect.

**How to spot and confirm it**

- [ ] The join, filter, or label depends on a mapping, seed, catalog, or upload
- [ ] The owner of that value is a team, a tool, or blank
- [ ] Nobody can name who may add or retire a code
- [ ] The definition of the mapping lives in a head or a hallway
- [ ] Someone said *that lookup has always been there*

Ask two people, separately: *Who owns this mapping, and who may change a code?* If the answers differ, or if either cannot answer, the source is unowned.

**How to fix it**

1. Name one owner for the manual source.
2. Write a definition: what the value means, grain, allowed codes, blind spots, date.
3. Link the definition from the metric contract and the ticket.
4. Put the file, table, or screen where a second person can find it without the author.
5. On Lite weight, one line on the contract is enough: source, owner, date.

The next ticket names the source, the owner, and where a second person opens it. Label the metric until then: *depends on unowned mapping X — not for decisions*. Do not ship the bare number.

---

### M02 — Config or mapping changed without a ticket

Illusion of Transparency (`293`) · Inertia (`090`)

A threshold moves. A mapping row is edited. A seed file is replaced. The change never entered a ticket, a pull request, or a review. The author treats it as operations, not as logic. Consumers still assume the old rule. Monday’s pack is a surprise.

A silent logic change: the SQL did not move, so review never ran. Historical comparisons break. Two teams quote the same title and different cuts. If a mapping can change without a record, treat it as unreviewed production code.

**How to spot and confirm it**

- [ ] A threshold, flag, mapping, or seed changed and the ticket is silent
- [ ] The edit happened in an admin UI, a shared drive, or a warehouse table
- [ ] No second person reviewed the change
- [ ] Chart title and definition card did not move with the value
- [ ] Someone said *it’s only config*

Diff the current mapping, seed, or config against the last reviewed version. If a value that the number depends on moved, and no ticket records that move, the change is unreviewed.

**How to fix it**

1. Put config, seed, and mapping changes on the same ticket path as SQL.
2. Require a second name before the new value is used for a decision.
3. Date the definition card when a code, threshold, or rule changes meaning.
4. Notify consumers of a shared mapping the same way Expand notifies a shared column.
5. If the new meaning is not yet agreed, revert.

The current value, the ticket, and the definition card share one date, and a second name is on the review. Revert to the last reviewed value if that trail is missing. An unreviewed mapping is a break.

---

### M03 — Upload silently drops unmatched keys

Silent Failure Bias (`261`) · Survivor Bias (`264`) · Normalcy Bias (`156`)

A file is uploaded. A join to master data finds only the rows that match. Unmatched customers, products, or cost centres disappear. The pipeline stays green. The chart looks cleaner. Nobody wrote a loud failure for the dropped keys.

The population now looks healthier than the one the decision named: coverage rises because the unmatched were cleaned out of sight. Stakeholders act on the survivors. The hole is hard to see because the upload “succeeded.” A silent drop on an uploaded file is not cleaning. It is an untested exclusion.

**How to spot and confirm it**

- [ ] An upload or master-data join uses an inner join
- [ ] Unmatched rows have no count, no warning, and no quarantine
- [ ] The metric improved on the day the file arrived
- [ ] The contract never named the unmatched as a blind spot
- [ ] Someone said *if it does not match, it is not in scope*

Count source rows, matched rows, and unmatched rows on the last upload. If unmatched rows vanished from the metric and no alert fired, the drop is silent.

**How to fix it**

1. Count unmatched keys on every upload and every master-data join.
2. Fail loud, or quarantine the unmatched, when the contract did not exclude them.
3. Name the unmatched as a Design blind spot if they are excluded on purpose.
4. Add a Testing bad case: upload with a missing key → the job fails or warns.
5. Do not treat a green upload as coverage.

A second person can see the unmatched count, and a missing key cannot leave the metric looking complete. Mark the metric unsafe for decisions until then. A silent drop is worse than a late file.

---

### M04 — Spreadsheet became the production source

Inertia (`090`) · Illusion of Control (`089`)

The governed path exists. The number that decisions use still comes from a spreadsheet, a CSV on a shared drive, or an admin screen that one person edits. The pipeline may even read that file. Governance covers the warehouse. The decision happens on the typed copy. Versions diverge. When someone asks which number is official, the honest answer is “whichever file was opened last.”

A second production path: the spreadsheet becomes the system of record without saying so. P18 covers a dump that leaves the warehouse. This hole is the reverse: the dump, or a sibling file, comes back in as truth. Warehouse controls then protect a copy nobody uses.

**How to spot and confirm it**

- [ ] The headline number can be traced to a spreadsheet, CSV, or personal admin screen
- [ ] The “temporary” file has lived past the week it was meant for
- [ ] Two versions of the file exist, and both have been quoted
- [ ] The warehouse extract is refreshed from that file
- [ ] Someone said *we will put it in the warehouse later*

Ask: *If the spreadsheet and the warehouse disagree tomorrow, which number wins?* If the spreadsheet wins, or if nobody can answer, the spreadsheet is production.

**How to fix it**

1. Name the official source on the ticket: warehouse table, governed catalog, or the file — one of them.
2. If the file must remain, give it an owner, a path, a date, and a review. Treat it as a system of record.
3. Stop quoting a second copy in meetings.
4. Put the lineage on the Control Record: file → load → datamart → consumer.
5. On Lite weight, one named file and one owner are enough. Two informal copies are not.

A second person can name the official source, and meetings quote that source. Watermark every chart if they cannot: *source = file X, dated Y — not the warehouse*. Do not present the number as governed.

---

### M05 — Two editors, one lookup, no history

Bystander Effect (`005`) · Illusion of Transparency (`293`)

The lookup is a shared spreadsheet or an unlocked table. Two people edit it in the same week. Neither sees the other’s change. There is no lock, no history, and no named editor. When the metric moves, nobody can reconstruct which row changed, or why.

The cause of a change is lost, and repair becomes archaeology. Handover inherits a file that “someone updates.” Testing cannot repeat last week’s number because last week’s lookup is gone. A shared lookup without history is not master data. Whoever saves last wins.

**How to spot and confirm it**

- [ ] More than one person can edit the lookup or mapping
- [ ] There is no lock, no check-out, and no change history
- [ ] Last month’s file cannot be recovered
- [ ] Two “current” copies exist
- [ ] The runbook says *update the sheet* and names no editor

Ask for the lookup as it stood on the date of the last Decision Record. If nobody can produce that version, history is missing.

**How to fix it**

1. One editor at a time, or a table with row history.
2. Keep dated versions a second person can open.
3. Name the editor on the ticket when a code changes.
4. Put the restore path on the Handover one-pager.
5. On Lite weight, dated copies of the file are enough. An overwritten sheet is not.

A non-author can open last week’s lookup and say who changed the current one. Freeze edits until that history exists. Decisions wait until one dated version is restored.

---

### M06 — Staging config is not production config

Optimism Bias (`159`) · Overconfidence Effect (`062`) · Illusion of Validity (`145`)

Testing and the dry-run used a staging mapping, a sample catalog, or a threshold that production does not use. Staging is “close enough.” Production has last year’s hierarchy, a different flag, or a spreadsheet that staging never loaded. The rehearsal proved a different system.

A go-live that fails on the first real mapping: codes that matched in staging miss in production. Thresholds that looked quiet on the sample fire, or never fire. The team then tunes in front of consumers. A dry-run on the wrong config is a rehearsal of another number.

**How to spot and confirm it**

- [ ] Staging mapping, seed, or catalog is older or smaller than production
- [ ] Production flags or thresholds were not listed
- [ ] The dry-run used a hand-made file
- [ ] Nobody compared staging config with production config
- [ ] Someone said *we will align the lookup at cutover*

List the config, mapping, and master-data versions on staging and on production. If any value the number depends on differs, and the difference was not rehearsed, the environments are not the same system.

**How to fix it**

1. List every value the cutover depends on.
2. Refresh staging from the production mapping and catalog, or document each remaining gap.
3. Re-run the Testing bad cases on that aligned config.
4. Write remaining differences on the go-live assumption list (**P46**).
5. Do not treat a miniature lookup as production truth.

The dry-run used the same mapping, catalog, and thresholds production will use, or each gap is written and accepted. Delay the cutover otherwise. A staging number is not a production number.

---

### M07 — Override or adjustment with no audit trail

Illusion of Control (`089`) · Automation Complacency (`228`)

Someone types an adjustment, forces a status, or overrides a model score so the pack looks right. The screen accepts the edit. No reason is stored. No second person sees it. Next month the override is still there, or a different override has replaced it. The dashboard looks official. The number is a private correction.

A decision on a hidden edit: Finance cannot reconcile. The author of the override is on leave. Monitoring watches the pipeline, not the typed exception. An override without a trail is not operational control. It is an unreviewed rewrite of the evidence.

**How to spot and confirm it**

- [ ] A screen, notebook, or table accepts a typed override of the metric or the score
- [ ] The override has no reason, no owner, and no expiry
- [ ] History of overrides cannot be listed
- [ ] The published number differs from the pipeline number, and the ticket is silent
- [ ] Someone said *we always adjust this before the meeting*

Ask for the list of overrides that affected the last published number. If the list cannot be produced, or if a row has no reason and no owner, the trail is missing.

**How to fix it**

1. Every override stores who, when, why, old value, new value, and expiry.
2. A second person reviews overrides that can change a decision.
3. The published pack names that an override is in force.
4. Expired overrides fall back to the pipeline number, loudly.
5. On Lite weight, a ticket comment with those fields is enough. A silent cell edit is not.

A second person can list the overrides behind the published number, with owner, reason, and expiry. Publish the pipeline number and label any remaining override in the pack. Do not hide the edit.

---

### M08 — Nobody watches lookup or master-data drift

Ostrich Effect (`101`) · Silent Failure Bias (`261`)

The mapping, catalog, or monthly file can go stale, lose a code, or change grain, and the dashboard still opens. Job failure is watched. The mapping is not watched. A retired product code remains. A new cost centre never arrives. The metric stays green because the pipeline still runs.

A late discovery: Finance notices the hole in a reconciliation, not in an alert. Consumers keep using the number. Monitoring asked whether the job succeeded. It did not ask whether the lookup still describes the business. A live mapping without a watcher is an unowned control.

**How to spot and confirm it**

- [ ] Freshness of the mapping, catalog, or upload is not checked
- [ ] A new or retired code can arrive with no notice
- [ ] The alert inventory watches jobs, not lookups
- [ ] Last upload date is unknown
- [ ] Someone said *master data is someone else’s problem*

Ask: *Who notices if this lookup is a month stale, or if a code disappeared?* If nobody is named, or if the last load date cannot be shown, drift is unwatched.

**How to fix it**

1. Name a human who sees freshness, unmatched keys, and schema change on the manual source.
2. Put one alert or one calendar check on that source, with a first response.
3. Treat a mapping or catalog change as Expand when the asset is shared.
4. Review the watcher when the product or the organisation changes.
5. On Lite weight, a named person and a weekly freshness check are enough.

A named human will notice a stale, unmatched, or changed lookup, and the first response is written. Watermark the metric until then: *lookup freshness unknown*. Do not use it for a decision that cannot wait.

---
