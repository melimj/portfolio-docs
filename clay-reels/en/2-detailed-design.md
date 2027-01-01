[Index](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Seven Dwarfs clay workout reels

As of 2026-12-30. Written from the actual instructions and scripts.

## 1. About this document

| Item | Content |
| --- | --- |
| Scope | From script to scheduling, episode record and weekly suggestions |
| Basic design | F-01 to F-09 in the [Basic design: Seven Dwarfs clay workout reels](1-basic-design.md) |
| Tests | [Test items: Seven Dwarfs clay workout reels](3-test-items.md) |
| Revision | Version 1 (2026-12-30), schedule in section 3 changed (2027-01-01) |

## 2. Modules and files

| Layer | File | Role |
| --- | --- | --- |
| Instructions | CLAUDE.md | Audience, content rules, tool order and limits |
| Instructions | SKILL.md | Sessions, states, handoff |
| Instructions | Step files 1 to 6, review.md | Procedure per step |
| Script | flow-frames.js | Fits scene images to 9:16 |
| Script | still-clip.js | Makes a close-up clip from two stills |
| Script | build.ps1, shorts.html | Composes the video and the check sheet |
| Script | music.js | Picks, adds and checks music |
| Script | dashboard/update.ps1 | Builds the session dashboard |
| Data | topics.md, episodes/, logs/runs.md | Topics, episode files, run log |

Each session reads only CLAUDE.md and its own step file.

## 3. Schedule

| Session | Starts (Tue/Thu/Sat) | Takes | Working | Done |
| --- | --- | --- | --- | --- |
| 1 Script | 20:00 | New episode | 대본중 | 대본완료 |
| 2 Images | 20:20 | 대본완료 | 이미지중 | 이미지완료 |
| 3 Video and check | 21:05 | 이미지완료 | 영상중 | 제작완료 |
| 4 Instagram | 22:15 | 제작완료 | 예약중 | 예약됨 |
| 5 YouTube and record | 22:45 | 예약됨, 게시됨 | youtube: 예약중 | youtube: 예약됨 |

State values are stored in Korean.

<b>If a run is missed:</b> a working state with no file change for 30 minutes counts as stopped and is resumed. At 22:15 session 4 also takes over a stopped image or video step through to scheduling.

```mermaid
stateDiagram-v2
  [*] --> Scripting
  Scripting --> ScriptDone
  ScriptDone --> Imaging
  Imaging --> ImagesDone
  ImagesDone --> Filming
  Filming --> Produced
  Produced --> Scheduling
  Scheduling --> Scheduled
  Scheduled --> Posted
  Filming --> OnHold: cannot be fixed
```

## 4. Processing

### 4.1 Script (F-01)

1. No new episode if one is in progress or three or more are already scheduled.
2. Takes the first waiting topic.
3. The demonstrating character is drawn at random, excluding those in the last three episodes.
4. Muscle, safety in that place and exaggeration are checked.
5. Text, scene settings and caption go into `episode.json`.

### 4.2 Images (F-02)

1. Seven 4:5 images are made one at a time from the character sheet: cover, full body (start, peak, end), two close-ups and ending.
2. Model, ratio and count are checked before sending; nothing is generated if it would cost credits.
3. Each is compared with the sheet. Up to two redos per image.

### 4.3 Video (F-03)

1. Images are fitted to 9:16.
2. Three 8-second clips (up, down, close-up). With identical start and end poses the AI invents the middle, so the move is split at the peak image.
3. Approval only at the expected cost (10 credits per clip).
4. Every clip is watched end to end. Up to two redos per episode.

### 4.4 Composition and music (F-04)

1. Headless Chrome draws pictures, captions and the ending on a 1080×1920 canvas and records it. The cover lasts 2.2 s; scene changes overlap by 0.25 s.
2. Total length 18 to 25 s, including a close-up.
3. A track from a free catalog (CC BY 4.0) is chosen to match body part, place and tempo; recent tracks are excluded.
4. Music is muxed without re-encoding the picture, then played to the end to check length, picture difference and volume.
5. The music credit is appended to the caption.

### 4.5 Check (F-05)

The check sheet is used to look for missing scenes, text covering the face or movement, cropped close-ups, caption timing and safety of imitating the pose. Only major problems fail: a different exercise or risky pose, visibly broken joints, faces or limbs, a clearly different character, missing scenes or sound, and wrong or unreadable text. Small differences such as slight glow spill or a slightly cropped close-up are noted and passed. If unfixable, the episode is put on hold.

### 4.6 Instagram scheduling (F-06)

1. Confirms earlier scheduled posts actually went out.
2. Checks channel name and connection; no new post if the same caption exists.
3. Picks the first Tue/Thu/Sat 07:00 free in both the queue and the state files.
4. Uploads, checks size and audio, then schedules once as a reel labeled AI-generated.
5. Reads the result back.

### 4.7 YouTube scheduling (F-07)

The same video is scheduled for the next free Tue/Thu/Sat 07:00, marked not made for kids and AI-used. Up to two per day to catch up.

### 4.8 Record and suggestions (F-08, F-09)

The table is searched for the episode number first; a row is added only if missing. Metrics are entered by a person. The weekly report proposes at most three improvements from the last 7 days and changes no instructions.

## 5. Data

### episode.json

| Field | Content |
| --- | --- |
| no, slug, area, moment | Number, name, body part, spare moment |
| cards | Cover image, small label, title lines |
| video.segments | Clip, start and length, color, step label, title, body |
| video.ending | Ending image and text |
| caption, music | Post text; track, composer, license |
| scene | Character, place, start and end pose, muscle, motion |

### status.json

| Field | Content | Written by |
| --- | --- | --- |
| state, step | Progress | 1 to 4 |
| scheduled\_for, post\_id | Time and scheduled post number | 4 |
| credits\_used | Credits from the paid balance (max 30 per episode) | 2, 3 |
| assets | Image and project identifiers | 2, 3 |
| handoff, note | Message for the next session (5 lines), stop reason | All |
| youtube, notion | YouTube schedule, table sync | 5 |

## 6. External services

| Service | Exchanged | Limits and cautions |
| --- | --- | --- |
| Google Flow | Reference image and prompt, returns images and clips | 50 free video credits a day. Image quota shared with the toon project |
| Buffer | Video, caption, time, returns schedule result | Requested only once |
| YouTube Studio | Video, title, description, returns link | Screen operation |
| Notion | Episode, dates, links, one table row | Human columns untouched |
| incompetech | Track list and audio | Credit required |

## 7. AI generation rules and tool order

| Task | Order |
| --- | --- |
| Script | Claude, then Gemini |
| Images | Google Flow, Firefly (untested), Manus (untested), wait |
| Video | Google Flow, still-image composite on PC (close-up only), Flow next day, Firefly (untested), remaining Higgsfield credits |
| Music | Claude chooses, then Gemini |

The next tool is used only when the previous one is out of quota or credits. Untested tools are skipped. Prompts forbid text and watermarks and spell out where hands and feet touch.

- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards. If it is not enough, the next tool in the order is used. If the ledger cannot run, the work continues and the report notes it
- The ledger script's over-limit check was tested on its own. Its behaviour in automated runs has not been verified yet.

## 8. Output specifications

| Output | Specification |
| --- | --- |
| Scene image | PNG, 4:5 |
| Clip | 9:16, 8 s |
| Posted video | MP4 1080×1920 with music, under 10 MB |
| Check sheet | check.png |

## 9. Errors and exceptions

| Situation | Handling |
| --- | --- |
| Signed out, verification, new terms | Stop and notify; never enter a password |
| Out of quota or credits | Keep the state and notify; no payment |
| Safety filter | No rewording to get around it; only the close-up is replaced by the PC composite |
| Unclear scheduling result | Check the list first, do not recreate |
| Buffer disconnected or rate limited | Schedule directly on Instagram (no deleting or setting changes) |
| Failed check | Redo, otherwise hold |

## 10. Test mapping

| Processing | Test numbers |
| --- | --- |
| 4.1 Script | T-01, T-02 |
| 4.2 Images | T-03 |
| 4.3 Video | T-04 |
| 4.4 Composition and music | T-05, T-06, T-07 |
| 4.5 Check | T-08 |
| 4.6, 4.7 Scheduling | T-09, T-10 |
| 4.8 Record and suggestions | T-11, T-12 |
