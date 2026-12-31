[Index](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Songi's Bedtime Stories

As of 2027-01-01. Written from the actual instructions and programs. Automated production is ready but has not been run for real.

## 1. About this document

| Item | Content |
| --- | --- |
| Scope | Story, pictures, narration, video assembly, video review, upload preparation, scheduled publishing, stage handover |
| Basic design | F-01 to F-09 in the [Basic design: Songi's Bedtime Stories](1-basic-design.md) |
| Tests | [Test items: Songi's Bedtime Stories](3-test-items.md) |
| Revision | Version 3 (2027-01-01). Changed to scheduling on YouTube without approval, and added the upload methods |

## 2. Modules and files

| Layer | File | Role |
| --- | --- | --- |
| Instructions | CLAUDE.md | Tool order, art style and review criteria |
| Guide | README.md | How to use the video assembly tool |
| Instructions | automation/README.md, automation/steps/ | Order of automated production and instructions for each stage |
| Program | storyvideo.py | Combines pictures, narration and subtitles into a video |
| Program | automation/songi.py | Names the next task, checks results and records status |
| Program | automation/serve\_video.py | Temporary server that passes on the original video. Tried with episode 1 |
| Program | automation/upload\_youtube.py | Alternative that uploads and schedules through a dedicated Chrome |
| Tests | test\_storyvideo.py | 6 automated tests |
| Tests | automation/test\_songi.py | 8 automated tests |
| Tests | automation/test\_upload.py | 9 automated tests |
| Ideas | automation/topics.md | Ideas for coming stories |
| Episode | episodes/epNN/ | story.md, picture, audio and text per scene, reference art, status file |
| Sample | sample/ | Three short scenes for checking the assembly |

The programs run on the Python standard library and ffmpeg. Only upload\_youtube.py also needs Playwright.

## 3. How it runs

- For episode 1, a person started each step. From episode 2, one session carries out the four stages in a row without asking.
- Runs are set for Fridays at 20:00, 21:00, 22:00 and 23:00 (Japan time). The 20:00 run starts a new episode and the others resume one that stopped. New episodes start only after episode 1 is finished.
- The plan is to publish on Saturdays at 20:00 (Japan time), three a month.

```mermaid
flowchart LR
  A["1 Script and voice<br>in progress"] -->|check passed| B["2 Pictures<br>in progress"] -->|check passed| C["3 Video assembly and review<br>in progress"] -->|check passed| D["4 YouTube scheduling<br>in progress"] -->|check passed| E["Scheduled"]
```

| songi.py command | What it does |
| --- | --- |
| next | Names the one task to do now |
| start | Takes on a stage and counts the attempt |
| done | Checks the results and, if they pass, names the next stage. In stage 4 it also takes and records the video address and publishing time |
| stop | Records why it stopped. An episode that cannot be saved is put on hold |

## 4. Processing

### 4.1 Story writing and review (F-01, F-02)

1. Copilot writes the story, and GPT takes over only when the limit is reached. This order was set after the story for episode 1 had been chosen. For episode 1, a person picked from ideas Claude proposed.
2. Each scene has its text, characters, place and time, picture description and points to watch.
3. Claude compares the plot, characters and wording with earlier episodes and well-known stories, including a web search.
4. If something overlaps, the story goes back for rewriting with the reason.
5. From episode 2, a story has 8 to 15 scenes, with narration text of up to 300 bytes per scene and 1,750 bytes in total. That length allows three episodes a month on free narration.

### 4.2 Pictures (F-03)

1. The art style is chosen to suit each story.
2. Character reference art is made first and attached for every scene the character appears in.
3. Copilot writes the picture prompts and Google Flow makes the pictures.
4. Claude compares them with the script. A clearly different character or scene fails; small differences are noted. In automated production only failed pictures are remade, up to 3 times.

### 4.3 Narration (F-04)

1. Each scene gets its own audio file, reading the same text as the subtitles.
2. Loudness is set to -17 LUFS. The quiet last scene is set to -20 LUFS.
3. Only free Fish Audio credits are used. Automated production checks the balance first and stops without generating anything if it is too low.

### 4.4 Video assembly (F-05)

1. Groups the picture, audio and text that share a number and sorts them in number order. The subtitle text is optional.
2. Splits subtitles at line breaks and sentence ends, but not inside quotation marks.
3. Divides the time by character count. It is an estimate, so subtitles can drift slightly from the voice.
4. Adds 0.4 s before and 0.7 s after the narration, with a 0.3 s fade in and out for each scene.
5. Fits the whole picture and fills the rest with a blurred copy. A slow zoom trims 3% from each edge by the end of the scene.
6. Joins the scenes, adds the sound and saves an mp4.

### 4.5 Video review (F-06)

A video fails when picture or sound is missing, subtitles cannot be read, or a character or scene clearly differs from the script. Small differences are noted and passed. A program cannot check pronunciation or subtitle timing, so the scheduling report says they were not checked.

### 4.6 Upload preparation (F-07)

1. Writes the title, description, tags and scheduled time in upload.md and makes the thumbnail.
2. Once the check passes, moves straight on to scheduling.

### 4.7 Scheduled publishing (F-08)

The instructions are ready, but nothing has been scheduled for real yet.

1. Starts without approval, only for episodes that passed the stage 3 review (episode 1 excluded).
2. Uploads the wide video, sets it as made for kids and schedules it for the next free Saturday at 20:00. It never publishes immediately.
3. The file attach tool accepts up to 10MB, so the video is compressed to about 9.4MB with two-pass H.265 and uploaded in the Claude app's built-in browser. If that fails, the dedicated upload Chrome is used when it is signed in. If neither works, nothing is uploaded and a notice is sent.
4. After saving, reads the scheduled time again and sets the status to scheduled only if it is right.

### 4.8 Stage handover (F-09)

These items are checked at the end of each stage. If the check fails, the next stage does not start.

| Stage | What is checked |
| --- | --- |
| 1 Script and voice | 8 to 15 scenes, text length, scene numbers matching story.md, one audio file of at least 1 s per scene |
| 2 Pictures | One picture per scene, 16:9, at least 1280 wide |
| 3 Video assembly and review | Size, sound and length of the wide and tall videos, and that they are newer than the pictures, audio and text |
| 4 YouTube scheduling | Title, description, tags, scheduled time, thumbnail. YouTube video address, and that the publishing time is not past and not used by another episode |

An automated run starts a new episode only when:

- no other episode is in production and episode 1 is finished
- no episode was made in the last 5 days and fewer than three were made this month
- no other project is using the same browser. This is also checked when resuming stages 1 and 2

## 5. Data: episode folder

| File | Content |
| --- | --- |
| story.md | Audience, length, plot, characters, shared picture rules, scene descriptions |
| 01.txt and on | Subtitle and narration text per scene, one sentence per line |
| 01.png and on | Picture per scene |
| 01.mp3 and on | Narration per scene |
| Subfolder | Character reference art and working notes, kept apart from the scene files |
| out/ | Finished videos and thumbnail |
| status.json | Status, creation date, attempts, reason for stopping, notes for the next stage, scheduled address and time. Episode 1 has none |
| upload.md | Title, description, tags, scheduled time |

## 6. External services and tool order

| Service | Use | Limits and cautions |
| --- | --- | --- |
| Copilot | First choice for stories, picture prompts | Stop and notify if signed out or on a screen error |
| GPT | Second choice for stories | Only when Copilot reaches its limit |
| Google Flow | Pictures | Image quota shared with other projects |
| Fish Audio | Narration | Free credits only. The free voice is for non-commercial use |
| YouTube | Upload and scheduling (scheduling not run yet) | Made-for-kids setting, never publishes immediately |

The shared quota ledger is checked before generating, and usage is recorded afterwards.

## 7. Output specifications

| Output | Specification |
| --- | --- |
| Wide video | 1920×1080, 30 fps, H.264, AAC 192 kbps |
| Tall video | 1080×1920, otherwise the same. Subtitles sit higher to clear the title and buttons in Shorts |
| Subtitle size | 72 wide, 80 tall |
| Picture input | png, jpg, webp |
| Audio input | mp3, wav, m4a, aac, flac, ogg |

## 8. Errors and exceptions

| Situation | Handling |
| --- | --- |
| A scene has no picture or audio | Stop and name the scene |
| Two pictures share a number | Stop and name the files |
| Unreadable subtitle file | Stop and ask for UTF-8. The older Korean Windows encoding (CP949) is accepted |
| Character missing from the font | Make the video and report the character |
| ffmpeg not installed | Stop and point to the setup steps |
| A finished video with the same name | Overwritten |
| Stage results missing or out of specification | Give the reason and do not move on |
| Another session is working | Leave it alone and end. If no file changes for 30 minutes, treat it as stopped and take over |
| The same stage stops 3 times in a day | No more attempts that day |
| Signed out, limit reached, unfamiliar screen, safety filter | Record the reason, stop and notify |
| The same video is already in YouTube Studio | Do not upload another |
| An episode without a status file (episode 1) | Automated runs leave it alone |

## 9. Test mapping

| Processing | Test numbers |
| --- | --- |
| 4.1 Story writing and review | T-01 |
| 4.2 Pictures | T-02 to T-04 |
| 4.3 Narration | T-05 |
| 4.4 Video assembly | T-06 to T-11 |
| 4.5 Video review | T-12 |
| 4.6 Upload preparation | T-13 |
| 4.7 Scheduled publishing | T-14, T-23, T-24 |
| 4.8 Stage handover | T-16 to T-22 |
