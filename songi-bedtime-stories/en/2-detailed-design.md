[Index](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Songi's Bedtime Stories

As of 2027-01-01. Written from the actual instructions and the video assembly program.

## 1. About this document

| Item | Content |
| --- | --- |
| Scope | Story, pictures, narration, video assembly, video review, upload preparation |
| Basic design | F-01 to F-08 in the [Basic design: Songi's Bedtime Stories](1-basic-design.md) |
| Tests | [Test items: Songi's Bedtime Stories](3-test-items.md) |
| Revision | Version 1 (2027-01-01) |

## 2. Modules and files

| Layer | File | Role |
| --- | --- | --- |
| Instructions | CLAUDE.md | Tool order, art style and review criteria |
| Guide | README.md | How to use the video assembly tool |
| Program | storyvideo.py | Combines pictures, narration and subtitles into a video |
| Tests | test\_storyvideo.py | 6 automated tests |
| Episode | episodes/epNN/ | story.md, picture, audio and text per scene, reference art |
| Sample | sample/ | Three short scenes for checking the assembly |

The program uses only the Python standard library and ffmpeg.

## 3. How it runs

- For now a person starts each step. There are no scheduled runs.
- The plan is to produce on Friday nights and publish on Saturdays at 20:00 (Japan time). This will be built after episode 1 is finished.

## 4. Processing

### 4.1 Story writing and review (F-01, F-02)

1. Copilot writes the story, and GPT takes over only when the limit is reached. This order was set after the story for episode 1 had been chosen. For episode 1, a person picked from ideas Claude proposed.
2. Each scene has its text, characters, place and time, picture description and points to watch.
3. Claude compares the plot, characters and wording with earlier episodes and well-known stories, including a web search.
4. If something overlaps, the story goes back for rewriting with the reason.

### 4.2 Pictures (F-03)

1. The art style is chosen to suit each story.
2. Character reference art is made first and attached for every scene the character appears in.
3. Copilot writes the picture prompts and Google Flow makes the pictures.
4. Claude compares them with the script. A clearly different character or scene fails; small differences are noted.

### 4.3 Narration (F-04)

1. Each scene gets its own audio file, reading the same text as the subtitles.
2. Loudness is set to -17 LUFS. The quiet last scene of episode 1 is at -20 LUFS.
3. Episode 1 uses a free Fish Audio voice. The tool for later episodes is undecided.

### 4.4 Video assembly (F-05)

1. Groups the picture, audio and text that share a number and sorts them in number order. The subtitle text is optional.
2. Splits subtitles at line breaks and sentence ends, but not inside quotation marks.
3. Divides the time by character count. It is an estimate, so subtitles can drift slightly from the voice.
4. Adds 0.4 s before and 0.7 s after the narration, with a 0.3 s fade in and out for each scene.
5. Fits the whole picture and fills the rest with a blurred copy. A slow zoom trims 3% from each edge by the end of the scene.
6. Joins the scenes, adds the sound and saves an mp4.

### 4.5 Video review (F-06)

A video fails when picture or sound is missing, subtitles cannot be read, or a character or scene clearly differs from the script. Small differences are noted and passed.

### 4.6 Upload preparation (F-07)

Templates for the title, description, tags and thumbnail are ready, along with a checklist to go through before publishing. Videos are set as made for kids and go up only after a person approves.

### 4.7 Scheduled publishing (F-08)

Not built yet.

## 5. Data: episode folder

| File | Content |
| --- | --- |
| story.md | Audience, length, plot, characters, shared picture rules, scene descriptions |
| 01.txt and on | Subtitle and narration text per scene, one sentence per line |
| 01.png and on | Picture per scene |
| 01.mp3 and on | Narration per scene |
| Subfolder | Character reference art and working notes, kept apart from the scene files |
| out/ | Finished videos |

## 6. External services and tool order

| Service | Use | Limits and cautions |
| --- | --- | --- |
| Copilot | First choice for stories, picture prompts | Stop and notify if signed out or on a screen error |
| GPT | Second choice for stories | Only when Copilot reaches its limit |
| Google Flow | Pictures | Image quota shared with other projects |
| Fish Audio | Narration for episode 1 | The free voice is for non-commercial use |
| YouTube | Upload (planned) | Made-for-kids setting, a person approves first |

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

## 9. Test mapping

| Processing | Test numbers |
| --- | --- |
| 4.1 Story writing and review | T-01 |
| 4.2 Pictures | T-02 to T-04 |
| 4.3 Narration | T-05 |
| 4.4 Video assembly | T-06 to T-11 |
| 4.5 Video review | T-12 |
| 4.6 Upload preparation | T-13 |
| 4.7 Scheduled publishing | T-14 |
