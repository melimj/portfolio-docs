[Index](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: ohmymoney money carousels

As of 2026-12-31. Written from the actual code and instructions.

## 1. About this document

| Item | Content |
| --- | --- |
| Scope | Topic calendar, script, rendering, review, scheduling, reconciliation, record |
| Basic design | [Basic design: ohmymoney money carousels](1-basic-design.md) |
| Tests | [Test items: ohmymoney money carousels](3-test-items.md) |
| Revision | Version 2 (2026-12-31): added perks and events as a topic type. Version 3 (2027-01-01): two posts a week, one automated run a week |

## 2. Modules and files

| Layer | File | Role |
| --- | --- | --- |
| Instructions | CLAUDE.md, docs/auto-pipeline.md | Rules, tool order, automated run |
| Topics | content/topics.md | Topic list (dates are set by the posting slots) |
| Script | scripts/number-topic.json and .md | Template text; verified facts and sources |
| Rendering | design/types/render.mjs, chrome.mjs, style.css | Turns text JSON into 4 PNGs and checks layout |
| Settings | limits.json, arts.json, people.json | Character limits, art list, person choice |
| Review | scripts/gpt-review.mjs | GPT review and schedule reconciliation |
| Records | queue.md, schedule.md, auto-log.md under posts/ | Queue, schedule, run log |

## 3. Schedule and states

- One post goes out on Tue and one on Fri at 20:00 Japan time. The two posts in a week are of different types (news, payslip reading, salary comparison, reference sheet, everyday life), with at most one news post a week.
- The automated run is once a week, Monday at 20:10. It fills and schedules the empty Tue and Fri slots in the next 8 days (usually 3, at most 3 per run). There are 10 scheduling slots.

```mermaid
stateDiagram-v2
  [*] --> Topic
  Topic --> Script: source checked
  Script --> Rendered
  Rendered --> Review
  Review --> Scheduled: passed
  Review --> Rendered: fix, up to twice
  Review --> OnHold: failed
  Scheduled --> Reconciled
  Reconciled --> Posted
  Reconciled --> Draft: mismatch
  Posted --> Recorded
```

## 4. Processing

### 4.1 Topic calendar (F-01)

Up to one post a week, as a news or summary-sheet post, covers things people lose out on if they don't know about them: grants, refunds and deductions that must be claimed, public and commercial perks and events, and campaigns by financial firms. Only things usable anywhere in Japan are covered (nationwide stores, online shops that deliver nationwide, national schemes), not region-limited ones; sale and campaign posts show several brands side by side.

Works from the earliest empty Tue or Fri slot. With fewer than 4 unused valid topics left, 8 more (four weeks' worth) are added and GPT checks duplication, audience fit and rule violations.

### 4.2 Script (F-02)

1. Claude verifies numbers and conditions against primary sources such as government offices and the Bank of Japan. Topics that cannot be verified are skipped.
2. Only verified facts are given to GPT for a draft, run in an empty folder, read-only, without web search.
For perks and events, the organiser's official page is the primary source. Only offers still valid the day after posting are used. Financial campaigns are described by their conditions only, with no encouragement to sign up or invest.

3. Claude reviews with a checklist: numbers, reference date, source, terms, Japanese, length, no investment advice, a cover line understood at a glance, and a caption line that suggests whom to send it to.

### 4.3 Rendering (F-03)

1. The text JSON is rendered with one of five templates (news, payslip, comparison, sheet, life).
2. A woman or man is chosen per post and kept within it, once each per pair of numbers.
3. Layout checks: margins, text overflow, box overflow, overlaps, fonts, 1080×1350 size. Any problem gives exit code 1.
4. Exceeding the recommended length is only a warning.

### 4.4 GPT review (F-04)

The four images, caption, script, verified facts, rules and planned time are sent together; the result returns in a fixed JSON form.

| Level | Criteria |
| --- | --- |
| Blocker | Wrong number or calculation, clearly false explanation, unreadable text, rule violation |
| Minor | Wording, missing nuance, year notation, design taste |

No blocker means pass. A wrong finding is answered with evidence in a note and reviewed once more.

### 4.5 Scheduling (F-05)

Only when all hold:

- review passed
- images and caption unchanged since review (SHA-256 fingerprint)
- reviewed time equals the queued time
- the time has not passed

### 4.6 Reconciliation (F-06)

The schedule list is compared with the plan for time, duplicates, order, errors, swapped captions and four images. A mismatch is turned back into a draft.

### 4.7 Post record (F-07)

Only posted items get a row, without duplicate numbers. Only confirmed metrics are entered.

## 5. Data

| File | Fields |
| --- | --- |
| Text JSON | type, source, pr, slides (kind, title, art and so on) |
| review.json | pass, problems (slide, quote, correct, severity, detail), reviewer, at, fingerprint, publishAt |
| queue.md | Posting time, folder |
| schedule.md | Number, time, schedule ID, status |
| Post folder | 1 to 4.png, caption.txt, info.md, review.json |

## 6. External services and tool order

| Task | Order |
| --- | --- |
| Art | Saved art, Manus (untested), Google Flow (untested), Canva, Firefly (untested) |
| Script | GPT, Claude, Gemini |
| Review | GPT, Gemini (untested), hold |

Claude never reviews, even when it wrote the script. Buffer is used for scheduling and lookup, Notion for records.

- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards. If it is not enough, the next tool in the order is used. If the ledger cannot run, the work continues and the report notes it
- The ledger script's over-limit check was tested on its own. Its behaviour in automated runs has not been verified yet.

## 7. Output specifications

| Output | Specification |
| --- | --- |
| Post | 4-slide carousel, 4:5, 1080×1350 PNG |
| Structure | Cover, what changes, effect on your salary, what to do and sources (varies by template) |
| Design | Cream background, navy and orange, Meiryo |

## 8. Errors and exceptions

| Situation | Handling |
| --- | --- |
| GPT review fails to run (quota and so on) | Do not skip ahead; log it and retry next run |
| Failed review | Fix up to twice, otherwise hold |
| Posting failed | No repost; log and report |
| Item past its time | Move to a later slot and review again if not date-bound, otherwise hold |
| Only Buffer unavailable | Direct web scheduling of carousels is untested, so hold and notify |

## 9. Test mapping

| Processing | Test numbers |
| --- | --- |
| 4.1 Topic calendar | T-10 |
| 4.2 Script | T-01, T-02, T-11 |
| 4.3 Rendering | T-03 |
| 4.4 GPT review | T-04, T-05, T-06 |
| 4.5 Scheduling | T-07 |
| 4.6 Reconciliation | T-08 |
| 4.7 Post record | T-09 |
