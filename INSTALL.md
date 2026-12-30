# Install the AI skill

This folder is the complete skill pack for *Where Data Work Goes Wrong*. Share this folder. You do not need to share the book.

Published skill URL: this repository.

Copy this whole folder into your assistant.

One person can run the skill in a chat. A small team can paste the diagnostic comment onto the ticket. A large company can require that comment on Heavy work. The practical paths are in the book appendix **AI skill**. A human still owns Pass, Return, or Hold.

## Files the assistant must be able to read

| File | Job |
|------|-----|
| `SKILL.md` | Instructions and output shape |
| `phases.md` | Start signals, weight, exit rules |
| `checklists.md` | Phase scan lists, always-on, and manual inputs |
| `cards.md` | Full problem cards P01–P76, A01–A08, and M01–M08 |
| `symptom-index.md` | Jump from a sentence to a card |
| `card-index.md` | Card names by phase |
| `forms.md` | Decision Record, waiver, contracts, cold-run |
| `crosswalk.md` | Book 1 ID pointers |
| `example.md` | One ticket walked card by card |

## GitHub

1. Download or clone this repository.
2. Copy the whole repository into the skill folder below.
3. Keep `SKILL.md` at the root of that skill folder.

## Cursor

1. Copy this folder to `.cursor/skills/data-work-diagnostic/` in your project  
   **or** to `~/.cursor/skills/data-work-diagnostic/` for personal use.
2. Keep `SKILL.md` at the root of that folder, with the other files beside it.
3. Ask the assistant to review a ticket, metric, go-live, or AI integration.

## ChatGPT / Claude / other agents

1. Create a custom assistant, project, or skill.
2. Paste `SKILL.md` as the instructions.
3. Attach every other file in this folder as knowledge files.
4. Do not attach the book unless you also want the long-form chapters. The skill can run without it.

## Local prompts

> Review this ticket with the data-work diagnostic skill. Name the phase, run the checklist, open the failed cards, and propose Pass, Return, or Hold.

> I only have this sentence: “Leadership already knows, just build it.” Which card is this, and what do we ask back?

> The dashboard joins a SharePoint eligibility list. CS updates it when they remember. Run Manual inputs. If the mapping has no owner, Return and name the missing owner, dated file, and official source.

## Jira or Azure DevOps

Treat the agent as an extra reviewer on the work item, not as the assignee.

1. Send the work-item text to an assistant that has this whole folder.
2. Ask for one short diagnostic comment: phase and weight, failed cards, confirm question, proposed verdict, and the question back.
3. Post that comment on the task.
4. Let a human repair the ticket and own Pass / Return / Hold.
5. Do not let the agent close the work item, merge, or waive a control.

Run it when the ticket is created, when it changes phase, or when someone tries to skip a control. Do not run it on every comment.

## What the skill does

The assistant should:

1. pick the work phase, or Always-on / Manual inputs when those apply
2. in Idea, if the ask names an artifact and not a decision, use the 5 Whys tip in `phases.md`
3. run that phase checklist; also Always-on or Manual inputs when they apply
4. open the matching problem card for a failed or unknown line
5. confirm the hole, or ask the confirm question
6. propose the repair and a verdict: pass / return / hold

It should not dump the bias encyclopedia or invent legal advice.
