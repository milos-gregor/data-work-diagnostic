# Forms

Blank records to paste into a ticket. Use them when a card asks for a Decision Record, waiver, contract, or cold-run.

## Cold-run script

Non-author only. Author stays silent unless safety requires a stop.

| Step | Expected | Result | Hole |
|------|----------|--------|------|
| Find docs and Decision Record | | | |
| Refresh / operate | | | |
| Handle one common incident | | | |
| Roll back | | | |
| Who to call | | | |
| State the if-false action | | | |

---

## Control Record — `WRK-____`

| Field | Entry |
|-------|--------|
| Work ID (same) | WRK-____ |
| Weight | Lite / Standard / Heavy |
| Phases passed / returned / held | |
| Sensitivity class | |
| HITL required? | |
| Go-live assumptions | |
| Rollback owner | |
| Risk bump fired? | |
| Waiver link | |

Linked Decision Record: …

---

## Decision Record — `WRK-____`

| Field | Entry |
|-------|--------|
| Work ID | WRK-____ |
| Weight | Lite / Standard / Heavy |
| Decision if evidence **true** | |
| Action if evidence **false** | |
| Decision owner | |
| Evidence owner | |
| Evidence / metrics | |
| Blind spots | |
| Falsify when | |
| Outcome / learn | |
| Status | open / closed / redirected |

Linked Control Record: …

---

## Definition card

| Field | Entry |
|-------|--------|
| Term | |
| Plain meaning | |
| Formula or rule | |
| Owner | |
| Blind spots | |
| Date | |

---

## Impact note (Expand)

| Field | Entry |
|-------|--------|
| Change | |
| Consumers | |
| Contracts touched | |
| What could break | |
| How we will know | |
| Rollback | |
| Notified before merge? | |
| Decision Record still true? | |

---

## Metric contract

| Field | Entry |
|-------|--------|
| Metric / model | |
| Owner | |
| Formula / objective | |
| Grain / window | |
| Serves which Decision Record? | |
| Exclusions / blind spots | |
| Proxy / gaming path | |
| Definition link | |

---

## Phase ticket header

Paste at the top of a material ticket.

```text
Work ID:
Phase now:
Weight: Lite / Standard / Heavy
Decision Record:
Risk bump: no / yes (PII / money / acting AI)

Checklist fails:
Cards opened:
Verdict: pass / return / hold
Owner:
```

---

## Post-mortem (lite)

| Field | Entry |
|-------|--------|
| Timeline | |
| Which phase / alert / record failed | |
| Bias IDs if known | |
| One control we will change | |
| Owner / follow-up date | |

---

## Sunset decision

| Field | Entry |
|-------|--------|
| Asset | |
| 90-day usage | |
| Cost / risk of keeping | |
| Acid test: would we start tomorrow? | |
| Keep / migrate / kill | |
| Owner (if keep) | |
| Next review date | |
| Consumers notified | |
| Decision Record closed / redirected | |
| Access removed? | |

---

## Process waiver

**Not a legal waiver.** Cannot invent GDPR lawful basis, cancel a DPIA, or override security policy. Hard PII or high-risk AI → DPO / counsel acknowledgment required.

| Field | Entry |
|-------|--------|
| Control / phase skipped | |
| Why | |
| Residual risk | |
| Risk owner (sponsor) | |
| Revisit date or trigger | |
| Sponsor assent / date | |
| Legal/privacy acknowledgment | N/A / name + date |

Link from the Control Record. Copy one line into the Decision Record.

---
