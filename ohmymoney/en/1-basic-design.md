[Index](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: ohmymoney money carousels

As of 2026-12-31. Written after the build, from the actual code and working instructions.

Test items: [Test items: ohmymoney money carousels](3-test-items.md)

## ① System overview

| Item | Detail |
| --- | --- |
| Purpose | Explain in plain Japanese how economic news affects take-home pay |
| Audience | Company employees in their 20s and 30s working in Japan |
| In scope | Script, image production, review, scheduling, schedule check, publishing record |
| Out of scope | Investment advice or stock picks, using news media images or text, instant publishing, deleting posts, payments |
| Publishing | One post each on Tue and Fri at 20:00 (Japan time), two a week |

## ② System configuration

```mermaid
flowchart LR
  P["Primary sources<br>government, Bank of Japan, organisers"] --> A["① Script<br>GPT drafts, Claude checks"] --> B["② Production<br>Node.js, Chrome"] --> C["③ Review<br>GPT"] --> D["④ Schedule and check<br>Buffer"] --> E["⑤ Publishing record<br>Notion"]
```

## ③ Function list

| No. | Function | Description |
| --- | --- | --- |
| F-01 | Topic management | Keep the topic list; add 8 topics (four weeks' worth) when fewer than 4 are left. Up to one post a week on grants, refunds, perks and events that people lose out on if they don't know about them (nationwide only) |
| F-02 | Script writing | Draft from verified facts only, then check again |
| F-03 | Image production | Put the script JSON into a template, output 4 pages, check overflow and overlap |
| F-04 | Review | Check numbers, facts, text and rules, and save the result |
| F-05 | Scheduling | Schedule only what passed review |
| F-06 | Schedule check | Compare the schedule list with the plan |
| F-07 | Publishing record | Add published posts to the Notion table |

## ④ Processing flow and schedule

The scheduling job runs once a week, on Monday at 20:10, and does the following in order.

On 2027-01-01 publishing went from five posts a day to two a week, and the job from four runs a day to one a week, so the PC only needs to be on in the evening and the free limits can be shared with the other projects.

1. Read and save the scheduled and published status from Buffer
2. Record failed posts without re-uploading them
3. Write scripts to fill the empty Tue and Fri slots in the next 8 days (usually 3, at most 3 per run)
4. Produce images
5. Review only new or changed items
6. Schedule as many as there are free slots (10)
7. If anything new was scheduled, compare it with the plan. On a mismatch, move it back to draft
8. Update the publishing record in Notion

## ⑥ Output design

| Page | Content |
| --- | --- |
| 1 | Cover: hand-drawn art, title, key number |
| 2 | What changes |
| 3 | What it means for my pay (by salary band) |
| 4 | What to do now, and sources |

- 4:5 (1080×1350), cream background, navy and orange
- Five types: news, reading a payslip, comparison by salary, save-for-later summary, everyday money
- New art is made without text; words and numbers are added by the template.

## ⑦ Data design

| Data | Holds |
| --- | --- |
| Topic list | Topics and primary sources (dates are set by the posting slots) |
| Script (JSON and record) | Text per page, verified facts, sources, check date, caption |
| Publishing queue | Order and time |
| Review result | Pass or fail, problem list, publishing time, file fingerprint |
| Schedule status | Status read from Buffer |
| Publishing record (Notion table) | Title, number, type, date, link, verified numbers |

## ⑧ External interfaces

| Service | Exchanged | If unavailable |
| --- | --- | --- |
| GPT (Codex CLI) | Script drafts, image and caption review | Scripts: Claude → Gemini. Review: hold the post |
| Buffer | Schedule 4 images and caption, read the schedule list | Schedule directly on Instagram (multi-page scheduling is untested, so held) |
| Image tools | Saved art → Manus → Google Flow → Canva → Firefly | Untested tools are skipped |
| Notion | Publishing record | Retry on the next run |

## ⑨ Non-functional and operations design

- <b>Accuracy:</b> numbers are verified against primary sources, with the source and reference date shown. Perks and events are checked on the organiser's official page, with deadline and conditions shown
- <b>Separation of roles:</b> the maker (Claude) and the reviewer (GPT) are different. Review results are never written by hand
- <b>Change detection:</b> if images or caption change after review, the post is not scheduled
- <b>Retry limit:</b> up to 2 fixes and re-reviews after a fail, then hold the post
- <b>Cost:</b> no payments, credit purchases or upgrades
- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards. If it is not enough, the next tool in the order is used. If the ledger cannot run, the work continues and the report notes it
