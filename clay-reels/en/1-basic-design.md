[Index](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: Seven Dwarfs clay workout reels

As of 2026-12-30. Written after the build, from the actual code and working instructions.

Test items: [Test items: Seven Dwarfs clay workout reels](3-test-items.md)

## ① System overview

| Item | Detail |
| --- | --- |
| Purpose | Share exercises for spare moments as short vertical videos |
| Audience | Women in their teens to 40s who don't like going out to exercise |
| In scope | Script, images, video, compositing, review, Instagram and YouTube scheduling, adding the episode to the results table |
| Out of scope | Comments and DMs, deleting posts, profile changes, payments and credit purchases, entering engagement numbers (done by a person) |
| Publishing | Tue, Thu and Sat at 07:00 (Japan time) |

## ② System configuration

```mermaid
flowchart LR
  A["① Script<br>Claude"] --> B["② Images<br>Google Flow"] --> C["③ Video, compositing, review<br>Google Flow, PC"] --> D["④ Scheduling<br>Buffer"] --> E["⑤ YouTube and record<br>YouTube Studio, Notion"]
  S[("status.json")] -.read and write.- A
  S -.-> B
  S -.-> C
  S -.-> D
  S -.-> E
```

## ③ Function list

| No. | Function | Description |
| --- | --- | --- |
| F-01 | Script writing | Write the text and scenes for the next topic on the list |
| F-02 | Image generation | Generate scene images from the reference character sheet |
| F-03 | Video generation | Turn scene images into moving clips |
| F-04 | Compositing | Add captions, layout and music into one vertical video |
| F-05 | Review | Check posture, characters, text, wording and safety |
| F-06 | Instagram scheduling | Schedule the reel on the next free publishing day and confirm it |
| F-07 | YouTube scheduling | Schedule the same video as a Short |
| F-08 | Episode record | Add the episode to the results table |
| F-09 | Weekly proposal | Read the logs on Sunday and write a proposal. A person decides what to apply |

## ④ Processing flow and schedule

On Tue, Thu and Sat evenings five sessions each start at a set time. They don't call each other; each picks up from the status file. A finished episode is scheduled for 07:00 on the next free publishing day.

On 2027-01-01 production moved from the morning to the evening, so the PC only needs to be on in the evening and the free limits can be shared with the other projects.

| Session | Start | Takes | Leaves |
| --- | --- | --- | --- |
| ① Script | 20:00 | New episode | Script done |
| ② Images | 20:20 | Script done | Images done |
| ③ Video, compositing, review | 21:05 | Images done | Production done |
| ④ Instagram scheduling | 22:15 | Production done | Scheduled |
| ⑤ YouTube | 22:45 | Scheduled | YouTube scheduled |

- An episode left in progress with no change for over 30 minutes is resumed.
- An episode that can't be fixed is put on hold and reported.

## ⑥ Output design

| Item | Detail |
| --- | --- |
| Format | One 1080×1920 vertical video with music, used for both Reels and Shorts |
| Scene order | Cover (title and seven dwarfs) → STEP 0, 1, 2 (movement and close-up) → closing |
| Characters | Seven clay dwarfs. The demonstrator is picked at random from those not used in the last three episodes |
| Text | Not left to the image AI; composited with an HTML template |
| Required wording | A note that results vary; the caption says to stop if it hurts or you feel dizzy, with an easier alternative |
| Banned wording | Weight-loss figures, promised timeframes, body shaming, before and after comparisons |

## ⑦ Data design

| Data | Holds |
| --- | --- |
| Topic list | Topics, order, waiting or on hold |
| Episode text file | Text per scene |
| Status file (`status.json`) | Progress, scheduled time, post ID, credits used, handover notes, reason for stopping |
| Run log | A record of each run |
| Results per episode (Notion table) | Episode, date, link, demonstrator, engagement numbers |

## ⑧ External interfaces

| Service | Exchanged | If unavailable |
| --- | --- | --- |
| Google Flow | Send the character sheet and scene images, receive images and clips | Next tool in order |
| Buffer | Schedule video and caption, read the schedule list | Schedule directly on Instagram |
| YouTube Studio | Upload and schedule Shorts | Stop and notify |
| Notion | Add the episode to the results table | Retry on the next run |

## ⑨ Non-functional and operations design

- <b>Cost:</b> free limits only. No payments, credit purchases or trial sign-ups
- <b>Tool order:</b> images Google Flow → Firefly → Manus; video Google Flow → PC compositing (close-ups) → Flow the next day → Firefly → Higgsfield (remaining credits only). Manus and Firefly are skipped in automated runs until they pass a test
- <b>Duplicate prevention:</b> check both the status file and the schedule list before scheduling. If the result is unclear, don't press again
- <b>Stop conditions:</b> signed out, verification requested, screen differs from the instructions, review failed
- <b>Quality:</b> only major image and video problems fail; small differences are noted and passed. A wrong exercise or a risky pose always fails
- <b>Safety:</b> no exercises for pregnancy, injury or illness, and none while driving or on stairs
- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards. If it is not enough, the next tool in the order is used. If the ledger cannot run, the work continues and the report notes it
