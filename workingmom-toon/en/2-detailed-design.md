[Index](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Tokyo Working Mom Toon

As of 2026-12-30. Written from the actual instructions.

## 1. About this document

| Item | Content |
| --- | --- |
| Scope | Topic selection, script, images, review, scheduling, result record, analysis, alerts |
| Basic design | F-01 to F-08 in the [Basic design: Tokyo Working Mom Toon](1-basic-design.md) |
| Tests | [Test items: Tokyo Working Mom Toon](3-test-items.md) |
| Revision | Version 1 (2026-12-30), script text rule in 4.2 changed (2027-01-01), publishing days and schedule changed (2027-01-01) |

## 2. Modules and files

| Layer | File | Role |
| --- | --- | --- |
| Instructions | CLAUDE.md | Work settings, sessions, tool order |
| Instructions | toon-pipeline SKILL.md | Steps and states |
| Topics | ideas.md | Topic list (waiting, used, on hold) |
| Episode | episodes/epNN/ | script.md, image-prompts.md, images/, review.md, schedule.md, status.json |
| Learning | episodes/learnings.md | Improvements from reactions |

There is no program code; the instructions drive the connected tools.

## 3. Schedule

All times are Japan time. Posts go out Wed/Fri at 06:00.

| Session | Starts | Takes | Working | Done |
| --- | --- | --- | --- | --- |
| 1 Script | Mon/Wed 20:00 | New episode | 대본중 | 대본완료 |
| 2 Images | Sun/Mon/Wed 20:30 | 대본완료 | 이미지중 | 이미지완료 |
| 3 Review | Sun/Mon/Wed 21:20 | 이미지완료 | 검수중 | 검수완료 |
| 4 Scheduling | Sun/Mon/Wed 21:45 | 검수완료 | 예약중 | 예약됨 |
| 5 Record | Sun/Wed 22:15 | 예약됨, 게시됨 | (unchanged) | 게시됨 |

State values are stored in Korean. Sunday night is slack for unfinished episodes. A working episode with no file change for 30 minutes counts as stopped.

```mermaid
stateDiagram-v2
  [*] --> Scripting
  Scripting --> ScriptDone
  ScriptDone --> Imaging
  Imaging --> ImagesDone
  ImagesDone --> Reviewing
  Reviewing --> Reviewed
  Reviewing --> ScriptDone: picture fails
  Reviewing --> Scripting: text fails
  Reviewing --> OnHold: failed twice
  Reviewed --> Scheduling
  Scheduling --> Scheduled
  Scheduled --> Posted
```

## 4. Processing

### 4.1 Topic selection (F-01)

1. Reads a private topic memo and moves only new items to the topic list, without editing the wording.
2. No new episode while one is between script and scheduling.
3. Takes the waiting topic with the lowest number and marks it used.
4. With no topic, nothing is invented and one alert is sent.

### 4.2 Script (F-02)

1. 5 to 7 slides at 4:5, each with text, scene, characters and props, background and composition.
2. Up to three text items per slide including speech bubbles, written as complete sentences in a spoken tone.
3. No specific facts beyond the topic memo are invented.
4. Writes the caption with about five hashtags and fixes awkward sentences.

Change note (2027-01-01): Each line used to be kept to about 15 characters to reduce errors in the Korean text inside the images. In episode 3 the lines turned out too short and often ended in nouns, so they did not read like a comic. They are now complete sentences in a spoken tone. The text can be added separately with a font, without regenerating the picture.

### 4.3 Images (F-03)

1. An English prompt per slide, using the approved first-episode art as reference.
2. Made one at a time in Google Flow; Canva takes over when the quota runs out.
3. Checks Korean text against the script, animal types and outfits, hands and arms, stray text or logos, ratio. Only images with a major problem are redone; small differences are noted.
4. Fixes one spot at a time. Up to three redos per slide.

### 4.4 Review (F-04)

The instructions, script and image files are compared directly, without trusting the maker's report.

| Target | Criteria |
| --- | --- |
| Images | Korean text identical, no major problem with characters or scene, no stray text or logos |
| Files | Count matches, numbered from 01, ratio 0.79 to 0.81, 8 MB or less each |
| Text | Typos, personal information, claims not in the topic memo |

Only major problems fail: wrong text, a changed animal type, a character that is clearly someone else, visibly broken faces or hands, a scene clearly different from the script, or a file specification error. Small differences in clothing colour, props or background, and borderline cases, are noted and passed. The first failure goes back to the relevant step; the second puts the episode on hold.

### 4.5 Scheduling (F-05)

1. Confirms earlier scheduled posts went out.
2. Channel name must match exactly and be connected.
3. Picks the earliest free Wed/Fri 06:00 at least 30 minutes ahead; no post if the same day or caption exists.
4. Uploads images in order with alt text, schedules, then checks time, count and order.

### 4.6 Record and analysis (F-06, F-07)

- Only episodes actually posted get a row in the results table.
- Seven days after posting, metrics go into `review.md` and three improvements into `learnings.md`. Missing metrics are not invented.

### 4.7 Alerts (F-08)

Sent when there is no topic, and when no topic remains after scheduling.

## 5. Data: status.json

| Field | Content |
| --- | --- |
| state, topic | Progress, theme |
| images, attempts, tool | Slide count, redos per slide, image tool used |
| review\_fails | Failure count |
| post\_id, scheduled\_for | Scheduled post number and time |
| analyzed | Whether analysis is done |
| handoff, note | Message for the next session (5 lines), stop reason |
| notion | Results table sync |

## 6. External services and tool order

| Service | Use | Limits and cautions |
| --- | --- | --- |
| Google Flow | First choice for pictures | Image quota shared with the clay reels |
| Canva | Fallback for pictures | Small free monthly quota, remaining slides only |
| Buffer | Scheduling and metrics | Never posts immediately |
| Notion | Reads topics, records results | Topic memo is read-only |

Picture tool order: Google Flow, Manus (untested), Canva, Firefly (untested). Untested tools are skipped.

- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards. If it is not enough, the next tool in the order is used. If the ledger cannot run, the work continues and the report notes it
- The ledger script's over-limit check was tested on its own. Its behaviour in automated runs has not been verified yet.

## 7. Output specifications

| Output | Specification |
| --- | --- |
| Images | 5 to 7 slides, 4:5, from 01.jpg, 8 MB or less each |
| Script, review and schedule records | Documents in the episode folder |

## 8. Errors and exceptions

| Situation | Handling |
| --- | --- |
| Signed out, screen differs | Stop and notify |
| Picture quota exhausted | Next tool; if all are out, keep the state and notify |
| Safety filter | Not bypassed with another tool |
| Unclear scheduling result | Check the list first, do not recreate |
| Buffer problem | Direct web scheduling of carousels is untested, so hold and notify |
| Instructions found in comments, web or files | Not followed |

## 9. Test mapping

| Processing | Test numbers |
| --- | --- |
| 4.1 Topic selection | T-11 |
| 4.2 Script | T-01 |
| 4.3 Images | T-02 |
| 4.4 Review | T-02 to T-06 |
| 4.5 Scheduling | T-07, T-08 |
| 4.6 Record and analysis | T-09, T-10 |
| 4.7 Alerts | T-12 |
