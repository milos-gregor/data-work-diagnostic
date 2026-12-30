# Data work diagnostic

AI skill for reviewing analytics and AI work. An assistant that can read this folder picks the work phase, runs the checklist, opens the matching problem card, confirms the hole, and proposes a repair.

This is the companion skill to *Where Data Work Goes Wrong* by Miloš Gregor. The skill is complete on its own. The book is not required.

Skill URL for readers: this repository.

## What this is

This repository is a self-contained diagnostic skill for an AI assistant. It is written so the agent can review live work the way a careful colleague would: name where the work sits, scan what can go wrong there, open the matching repair card, and leave a short comment a human can act on.

It is a reviewer. It is not the decision owner, not the assignee, and not a substitute for Compliance, counsel, or a rehearsed rollback. A human still writes Pass, Return, or Hold. The skill does not close a ticket, merge a pull request, ship a change, or invent legal advice.

Give the agent the work, not the warehouse. Paste the ticket, Slack request, metric contract, go-live note, or incident. Do not paste secrets, raw personal data, production credentials, or a full customer extract.

## Where it comes from

The skill is the method of the book *Where Data Work Goes Wrong: A phase-by-phase diagnostic checklist for analytics and AI* by Miloš Gregor. That book treats a data project as twelve phases, from the first request to retiring an unused asset:

1. Idea
2. Design
3. Compliance
4. Development
5. Testing
6. Integration
7. Delivery
8. Usage
9. Monitoring
10. Handover
11. Expand
12. Sunset

Beside those phases sit two standing chapters: Always-on problems, when language, rank, blame, or self-grading block the repair, and Manual inputs, when a typed, uploaded, or edited value can still enter the path.

The book before it, *The Human Layer: A Reference Manual for Debugging Cognitive Biases in Data and Analytics*, is the encyclopedia of biases. This skill cites those bias IDs only as pointers. It does not dump the encyclopedia.

Each phase in the book has a start, a checklist, problem cards, and an exit rule. The skill carries the same cards: `P01`–`P76` for the twelve phases, `A01`–`A08` for always-on problems, and `M01`–`M08` for manual inputs. If the skill and a published card ever disagree, the published card wins.

## What it is used for

Use it when a ticket, Slack request, metric, dashboard, model, go-live, incident, mapping, upload, or override needs a second look. Typical moments:

- a request that asks to “prove that” a story is true, or names a chart and not a decision
- a metric, dashboard, or model that two teams will read as two numbers
- PII, money, access, or “internal only”
- a pull request that changes a metric, a join, a grain, or a permission
- an LLM or API that advises, writes, or acts
- a Friday go-live, rollback, or “we’ll fix forward”
- a live number about to be treated as the decision
- an alert, lookup, spreadsheet, mapping, or override with no owner

One person can paste the work into a chat. A small team can paste the diagnostic comment onto the ticket. A large company can require that comment on Heavy work. It also works as an extra reviewer on a Jira issue, an Azure DevOps work item, or any tracker task that can send text to an assistant and write a comment back.

## What it does

The loop is always the same:

1. Name the phase, or Always-on / Manual inputs when those apply.
2. Set the weight: Lite, Standard, or Heavy. If the work touches hard personal data, money, or an AI/API that writes to a system of record or acts on a customer, jump one weight now.
3. Run the checklist. Mark each line pass, fail, or unknown.
4. Open the card for every failed or unknown line.
5. Confirm the hole, or ask the card’s confirm question and wait. Unknown is not a pass and not a confirmed hole.
6. Propose the repair and one verdict: Pass, Return, or Hold.

The default answer is a short comment: phase and weight, failed cards, the confirm question, the proposed verdict, and the question back. Ask for the long checklist only when you need the full diagnosis.

A guess is not a diagnosis. If the agent cannot confirm a hole from the ticket text, it asks the card’s confirm question and waits. Product links stay off unless you ask for tools.

## What is in this repository

| File | Job |
|------|-----|
| `SKILL.md` | Instructions, workflow, and output shape |
| `INSTALL.md` | Install notes for Cursor, ChatGPT, Claude, and trackers |
| `phases.md` | Start signals, weight, leaving notes, and exit rules |
| `checklists.md` | Scan lists for the twelve phases, always-on problems, and manual inputs |
| `cards.md` | Full problem cards `P01`–`P76`, `A01`–`A08`, and `M01`–`M08` |
| `symptom-index.md` | Jump from a sentence to a card |
| `card-index.md` | Card names by phase |
| `forms.md` | Decision Record, Control Record, waiver, contracts, and cold-run |
| `crosswalk.md` | Book 1 bias IDs as pointers only |
| `example.md` | One ticket walked card by card |

## Install

Copy this whole repository. `SKILL.md` stays at the root of the skill folder, with the other files beside it.

**Cursor.** Copy the folder to `.cursor/skills/data-work-diagnostic/` in a project, or to `~/.cursor/skills/data-work-diagnostic/` for personal use.

**ChatGPT, Claude, or another assistant.** Paste `SKILL.md` as the instructions. Attach every other markdown file in this repository as knowledge.

Then ask, for example:

> Review this ticket with the data-work diagnostic skill. Name the phase, run the checklist, open the failed cards, and propose Pass, Return, or Hold.  
> Ticket: Prove churn is up 20%, dashboard by Friday.

Give the agent the work text. Do not paste secrets, raw personal data, production credentials, or a full customer extract.

## Related books

- *Where Data Work Goes Wrong* — the diagnostic checklist this skill runs
- *The Human Layer: A Reference Manual for Debugging Cognitive Biases in Data and Analytics* — [Amazon](https://www.amazon.com/Human-Layer-Reference-Debugging-Cognitive/dp/B0GJDMGQBQ)

## Author

Miloš Gregor  
LinkedIn: [linkedin.com/in/anomalyguard](https://www.linkedin.com/in/anomalyguard)  
[anomalyguard.com](https://anomalyguard.com) · [lakeguard.anomalyguard.com](https://lakeguard.anomalyguard.com) · [entihub.com](https://entihub.com)

## License

Copyright © 2026 Miloš Gregor.

This work is licensed under the Creative Commons Attribution 4.0 International License. See [LICENSE](LICENSE).

You may share and adapt the skill if you give credit to Miloš Gregor, link to this license, and say if you changed the material.
