# Phase checklists

Scan lists only. Mark each line pass, fail, or unknown. Open the named card in `cards.md` for a failed or unknown line. Unknown gets the confirm question. Do not treat unknown as pass or as a confirmed hole.

## How to scan

1. Pick the phase you are in.
2. Open that phase checklist.
3. If language, rank, blame, or self-grading appears, also run the Always-on checklist.
4. If a typed, uploaded, or edited value can enter the path, also run the Manual inputs checklist. If none can, write the skip and the wake trigger.
5. Mark each line pass, fail, or unknown. A failed or unknown line names a card (`Pxx`, `Axx`, or `Mxx`).
6. Open the card in `cards.md`. Spot → confirm → fix. An unknown line gets the card’s confirm question. Do not treat unknown as pass or as a confirmed hole.
7. Leave the phase only when the exit rule in `phases.md` is true. After an Always-on or Manual inputs repair, return to the phase you were in.

Symptom only? Use `symptom-index.md`.

---

## Phase 1 — Idea — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] The ask names a **decision** or a measurable business change — **P02**
- [ ] The ask is **not** “prove / confirm / show that X” — **P01**
- [ ] There is a written **if-false** action — **P01**, **P02**
- [ ] A **decision owner** is named (who will change a process) — **P06**
- [ ] Rank, glow, or urgency is not standing in for value — **P04**
- [ ] Any number already in the ask is marked as an **anchor to test** — **P05**
- [ ] An exploration has a **stop rule** and a date — **P03**
- [ ] “Leadership already knows, just build it” has been returned or rewritten — **P07**
- [ ] A Decision Record stub exists (if-true / if-false / owner) — **P02**, **P06**

---

## Phase 2 — Design — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Purpose still ties to the Idea decision — **P02** (return to Idea if it drifted)
- [ ] Metric or model has a named **owner** — **P12**
- [ ] Formula or objective is written so a second person can reproduce it — **P12**
- [ ] Contested terms link to a definition — **P13**, **A01**
- [ ] Blind spots and excluded cohorts are listed — **P08**
- [ ] The metric is not chosen only because the field is handy — **P09**
- [ ] Proxy measures are labeled as proxies — **P10**
- [ ] Survivor-only extracts are named — **P11**
- [ ] Grain and population match the decision — **P14**
- [ ] Manual sources, mappings, and config the metric depends on have an owner and a definition — **M01**, **M04**
- [ ] Decision Record now lists metrics and blind spots that could mislead it

---

## Phase 3 — Compliance — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] You checked whether PII, PAN, money, or regulated data is in scope — **P19**, **P17**
- [ ] Sensitivity class is written (low / medium / high) — **P17**
- [ ] “Legal / security will handle it” has a named person and a date — **P15**
- [ ] Vendor or cloud badges are not treated as the control — **P16**
- [ ] Access list matches the claim “internal only” — **P17**
- [ ] Spreadsheet / personal-drive exports are ruled in or out — **P18**
- [ ] Hashing is not described as anonymization — **P19**
- [ ] “Clean PII after launch” is refused or converted into a real hold — **P20**
- [ ] Material joins have a lineage note: source → datamart → consumer
- [ ] Residual *process* risk, if any, is on a waiver with a sponsor — **A05**

---

## Phase 4 — Development — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] A person other than the author reviewed the change — or a written self-challenge exists on a true solo team — **P21**, **P25**
- [ ] Review asked about assumptions, cohorts, and the Decision Record — not only style — **P22**
- [ ] Joins and filters were checked against Design blind spots — **P23**
- [ ] The change still serves the Idea decision — **P24**
- [ ] Reviewer incentives are not identical to “ship this launch” — **P26**, **A03**
- [ ] Review record is attached to the ticket or pull request
- [ ] If the segment definition changed, the Decision Record was amended before merge
- [ ] A change to config, seed, or mapping went through the same review as SQL — **M02**, **M05**

---

## Phase 5 — Testing — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Bad cases were written **before** celebrating the chart — **P27**, **P31**
- [ ] Happy-path screenshots are not the only evidence — **P27**
- [ ] Broken filters and dropped rows fail loudly — **P28**
- [ ] Time-window nudges cannot flip the narrative in silence — **P29**
- [ ] Nobody sliced until the preferred story appeared — **P30**
- [ ] The stop / falsify rule was frozen before results — **P31**
- [ ] “We have 80% coverage” is not the pass argument — **P32**
- [ ] Models are checked for leakage and illegal future information — **P33**
- [ ] A bad mapping, empty upload, or stale catalog fails loudly — **M03**, **M08**
- [ ] Evidence is linked from the ticket

---

## Phase 6 — Integration — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Advise vs act is written in one sentence — **P34**, **P37**
- [ ] Demo or vendor eval is not the only evidence — **P35**
- [ ] Customer-visible or state-changing actions have HITL — **P36**
- [ ] “Only a flag” paths are classified honestly — **P37**
- [ ] Kill switch / reject path exists and was tried — **P38**
- [ ] Override rate is measured; permanent zero is treated as theater — **P39**
- [ ] Vendor egress and prompt logs are classified — **P40**, Phase 3
- [ ] Model id and prompt version are pinned
- [ ] Fallback exists if the model is unavailable
- [ ] Fairness / slice checks exist when outputs affect people differently

---

## Phase 7 — Delivery — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Cutover window is chosen for ownership, not only for the calendar — **P41**
- [ ] Rollback was rehearsed, not only documented — **P42**
- [ ] Rollback owner is named and reachable at cutover — **P43**
- [ ] “We’ll fix forward” has a named owner and a time bound — or is rejected — **P44**
- [ ] Staging or dry-run behaves enough like production — **P45**
- [ ] Production config and master data match what Testing trusted — **M06**
- [ ] Go-live assumptions are written — **P46**
- [ ] Consumers know the window and the undo path
- [ ] Residual risk, if the date still wins, is on a waiver with a sponsor — **A02**, **A05**

---

## Phase 8 — Usage — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] The metric is used as evidence for a named decision, not as the goal itself — **P47**
- [ ] The chart is not treated as proof of a story that was already believed — **P48**
- [ ] One vivid slice or one case is not standing in for the population — **P49**
- [ ] The first number, or the loudest voice, is not treated as the fact — **P50**
- [ ] An average or total is checked against the split that would change the action — **P51**
- [ ] A precise or official-looking page is not trusted without the contract and the freshness — **P52**
- [ ] The metric is not used outside its grain, window, or named blind spots — **P53**
- [ ] The person acting can say why the number is needed, who needs it, and what it will change — **P54**

---

## Phase 9 — Monitoring — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Refresh / job failure is visible to a named human — **P55**
- [ ] Alert volume is small enough to act on — **P56**
- [ ] Every alert has an owner — **P57**
- [ ] Vanity signals are not pages — **P58**
- [ ] Rare error lines are classified as fail or ignore, in writing — **P59**
- [ ] Sensitive-column reappearance is watched if Compliance required masking — **P60**
- [ ] Drift in a lookup, mapping, or uploaded file is visible — **M08**
- [ ] Each alert has a one-line first response
- [ ] Inventory is reviewed when the product changes

---

## Phase 10 — Handover — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Docs do not assume private knowledge — **P61**
- [ ] Handover includes a cold-run, not only a meeting — **P62**
- [ ] The author does not click during the cold-run — **P63**
- [ ] Decision context travels with the operational notes — **P64**
- [ ] A scheduled leave or rotation has a date for the cold-run — **P65**
- [ ] Owner field on the asset will be updated
- [ ] Open waivers and contested definitions are listed
- [ ] A non-author can find the manual inputs and run them — **M01**, **M07**

---

## Phase 11 — Expand — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] “Only an hour” still produced an impact note if the asset is shared — **P66**
- [ ] Consumers are listed and notified before merge — **P67**
- [ ] “Backward compatible” is a contract test, not a feeling — **P68**
- [ ] Feature creep on a brittle path was challenged — **P69**
- [ ] Silent redefinition of a metric was treated as a change — **P70**, **A01**
- [ ] Grain or key changes retest downstream contracts — **P71**
- [ ] A master-data or config change was treated as a contract change — **M02**, **M08**
- [ ] Rollback for the change is known
- [ ] Decision Record still true, or amended

---

## Phase 12 — Sunset — checklist

Scan only. Open the named card in `cards.md` for spot / confirm / fix.

Tick every line, or open the card.

- [ ] Usage and cost were looked up, not remembered — **P72**, **P73**
- [ ] “We spent months” is not a reason to keep the asset — **P72**
- [ ] Meeting citations of a zombie asset were checked — **P73**
- [ ] Archive is not an unofficial source of truth — **P74**
- [ ] Kill includes notify, access removal, and log close — **P75**
- [ ] Keep includes a named owner and a next review date — **P76**
- [ ] Acid test asked: *if we had not built this, would we start tomorrow?*

---

## Always-on — checklist

Scan only. Cards live in `cards.md`.

- [ ] Contested words, and names across layers, have a dated definition — **A01**
- [ ] Rank is not overriding evidence without paper — **A02**
- [ ] Sponsor is not the only evaluator of their own required control — **A03**
- [ ] After a miss, the room named a system change — **A04**
- [ ] Residual risk, if accepted, is written with a revisit — **A05**
- [ ] The room’s “yes” is conviction, not fatigue — **A06**
- [ ] The messenger who filed the miss is safe — **A07**
- [ ] A definition did not change in silence — **A08**

---

## Manual inputs — checklist

Scan only. Cards live in `cards.md`.

Tick every line, or open the card.

- [ ] Every manual source, mapping, and config value the number depends on has an owner and a definition — **M01**
- [ ] A change to config, seed, or mapping goes through a ticket and a review — **M02**
- [ ] An upload or master-data join does not drop unmatched keys in silence — **M03**
- [ ] A spreadsheet, CSV, or admin screen is not an unofficial production source — **M04**
- [ ] Two people cannot edit the same lookup without a lock and a history — **M05**
- [ ] Staging and production use the same config and the same master data — **M06**
- [ ] An override or keyed adjustment has an audit trail and a reason — **M07**
- [ ] Drift in a mapping, catalog, or uploaded file is visible to a named human — **M08**

---

## Master checklist

Write the weight once: Lite / Standard / Heavy. Tick a phase only when its exit rule is true. Copy the blank table onto the ticket.

| Phase | Applies? | Exit true? | Owner | Notes |
|-------|----------|------------|-------|-------|
| 1 Idea | yes | | | |
| 2 Design | yes | | | |
| 3 Compliance | if PII / money / regulated / risk bump | | | |
| 4 Development | yes | | | |
| 5 Testing | yes | | | |
| 6 Integration | if advise or act path | | | |
| 7 Delivery | if shared or production | | | |
| 8 Usage | if a live report or metric is used to decide | | | |
| 9 Monitoring | if live | | | |
| 10 Handover | if operator changes; one-pager anyway | | | |
| 11 Expand | if shared asset changes | | | |
| 12 Sunset | if keep/migrate/kill is due | | | |
| Always-on | when language / rank / blame / self-grade appears | | | |
| Manual inputs | if a typed, uploaded, or edited value can enter the path | | | |
| Decision Record | material work | | | |
| Waiver | only if a required control is skipped | | | |
