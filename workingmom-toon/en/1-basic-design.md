[Index](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: Tokyo Working Mom Toon

As of 2026-12-30. Written after the build, from the actual working instructions.

Test items: [Test items: Tokyo Working Mom Toon](3-test-items.md)

## ① System overview

| Item | Detail |
| --- | --- |
| Purpose | Draw a day of working and raising a child in Tokyo as an Instagram comic |
| Audience | People who read relatable comics on Instagram |
| In scope | Script, images, review, Instagram scheduling, publish check and results record |
| Out of scope | Instant publishing, deleting posts, comments and DMs, account settings, payments. No real names, school, company or detailed address |
| Publishing | Wed and Fri at 06:00 (Japan time) |

## ② System configuration

```mermaid
flowchart LR
  M["Story notes<br>a person"] --> A["① Script<br>Claude"] --> B["② Images<br>Google Flow, Canva"] --> C["③ Review<br>Claude"] --> D["④ Scheduling<br>Buffer"] --> E["⑤ Results record<br>Buffer, Notion"]
  S[("status.json")] -.read and write.- A
  S -.-> B
  S -.-> C
  S -.-> D
  S -.-> E
```

## ③ Function list

| No. | Function | Description |
| --- | --- | --- |
| F-01 | Story note management | Use real events written by a person, in number order |
| F-02 | Script writing | Write scenes, lines and caption for each page |
| F-03 | Image generation | Generate each page using episode 1 as the reference |
| F-04 | Review | Check Korean text, characters, art, files and personal data |
| F-05 | Instagram scheduling | Schedule the next free Wed or Fri and check status and order |
| F-06 | Results record | Add to the results table after publishing, record numbers 7 days later |
| F-07 | Response summary | Note three improvements for the next episode |
| F-08 | Low-stock alert | Notify when no story notes are left |

## ④ Processing flow and schedule

| Session | Start | Takes | Leaves |
| --- | --- | --- | --- |
| ① Script | Mon, Wed 20:00 | New episode | Script done |
| ② Images | Sun, Mon, Wed 20:30 | Script done | Images done |
| ③ Review | Sun, Mon, Wed 21:20 | Images done | Review done |
| ④ Scheduling | Sun, Mon, Wed 21:45 | Review done | Scheduled |
| ⑤ Results record | Sun, Wed 22:15 | Scheduled or published | Published |

- Monday night makes Wednesday's episode and Wednesday night makes Friday's. Sunday night is spare time for finishing earlier work.
- On 2027-01-01 publishing went from three times a week to two and production moved to the evening, so the PC only needs to be on in the evening and the free limits can be shared with the other projects.
- One failed review sends the episode back to the relevant step; two failures put it on hold with a notice.

## ⑥ Output design

| Item | Detail |
| --- | --- |
| Format | 4:5 vertical carousel, 5 to 7 pages (episode 1 is a single cover) |
| Art style | Watercolour and coloured pencil on cream paper |
| Characters | Rabbit mum, bear dad, chick daughter, with fixed clothes and props |
| Text | Up to three items per page including speech bubbles, written as complete sentences in a spoken tone |
| Caption | About 5 hashtags, alt text for each page |
| Files | Numbered from 01, 8 MB or less per page |

Change note (2027-01-01): Each line used to be kept to about 15 characters to reduce errors in the Korean text inside the images. In episode 3 the lines turned out too short and often ended in nouns, so they did not read like a comic. They are now complete sentences in a spoken tone. The text can be added separately with a font, without regenerating the picture.

## ⑦ Data design

| Data | Holds |
| --- | --- |
| Story note list | Number, original note, waiting or used |
| Script file | Lines, scene and composition per page, caption |
| Status file (`status.json`) | Progress, page count, redraw count, failed reviews, post ID, scheduled time |
| Review record | Result per item, engagement numbers |
| Results per episode (Notion table) | Title, episode, date, pages, image tool, link, engagement numbers |

## ⑧ External interfaces

| Service | Exchanged | If unavailable |
| --- | --- | --- |
| Google Flow | Generate pages with the reference art | Canva when limits or credits run out (untested Manus is skipped) |
| Canva | Image generation and full-size export | Stop and notify |
| Buffer | Schedule images and caption, read status and numbers | Schedule directly on Instagram (multi-page scheduling is untested, so held) |
| Notion | Read story notes, write the results table | Reading: continue from the file only. Writing: next run |

## ⑨ Non-functional and operations design

- <b>Cost:</b> free limits only. No payments or credit purchases
- <b>Quality:</b> only major picture problems fail; small differences and borderline cases are noted and passed
- <b>Duplicate prevention:</b> check for a post on the same day or with the same caption before scheduling. If the response is unclear, don't create again
- <b>Retry limit:</b> up to 3 redraws per page
- <b>Stop conditions:</b> signed out, screen error, account name mismatch, safety filter
- <b>Privacy:</b> family story notes are not copied to public pages
- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards. If it is not enough, the next tool in the order is used. If the ledger cannot run, the work continues and the report notes it
