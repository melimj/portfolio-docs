[Index](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: Songi's Bedtime Stories

As of 2027-01-01. The first episode has been made and reviewed, and no video has been published yet. Automated production, to be used from episode 2, is ready but has not been run for real. Anything not settled is marked as planned or undecided. The videos are in Korean.

Test items: [Test items: Songi's Bedtime Stories](3-test-items.md)

## ① System overview

| Item | Detail |
| --- | --- |
| Purpose | Make videos of original stories for children to watch before going to sleep |
| Audience | Children aged 4 to 7 and their parents |
| In scope | Story, pictures, narration, video assembly, review and preparing the YouTube upload |
| Out of scope | Publishing without a person's approval, payments. No stories that resemble existing ones |
| Publishing | Saturdays at 20:00 (Japan time), three a month. From episode 2, a video that passes review is scheduled without approval (nothing scheduled for real yet) |

## ② System configuration

```mermaid
flowchart LR
  S["Friday night runs<br>start after episode 1"] -.-> A["① Story<br>Copilot, GPT"] --> B["② Story review<br>Claude"] --> C["③ Pictures<br>Google Flow"] --> E["⑤ Video assembly<br>Python, ffmpeg"]
  B --> D["④ Narration<br>Fish Audio"] --> E
  E --> F["⑥ Video review<br>Claude"] --> G["⑦ Upload preparation<br>Claude"] --> H["⑧ Scheduled publishing<br>YouTube"]
```

## ③ Function list

| No. | Function | Description |
| --- | --- | --- |
| F-01 | Story writing | Write the text and picture description for each scene |
| F-02 | Story review | Check for similarity to earlier episodes and well-known stories |
| F-03 | Pictures | Generate each scene with the character reference art attached |
| F-04 | Narration | Turn the subtitle text into one audio file per scene |
| F-05 | Video assembly | Combine pictures, narration and subtitles into wide and tall videos |
| F-06 | Video review | Check picture, sound, subtitles and scenes |
| F-07 | Upload preparation | Prepare the title, description, tags, thumbnail and made-for-kids setting |
| F-08 | Scheduled publishing (not run yet) | Schedule episodes that pass review on YouTube for a set day and time |
| F-09 | Stage handover (not run yet) | Move to the next stage without asking once the results pass a check, and resume from the same stage after a stop |

## ④ Processing flow and progress

| Step | Takes | Leaves | Episode 1 |
| --- | --- | --- | --- |
| ① Story, ② Review | Story ideas | Text and picture description per scene | Done. A person chose from several ideas |
| ③ Pictures | Picture descriptions, reference art | One picture per scene | All 13 done |
| ④ Narration | Text per scene | One audio file per scene | All 13 done, about 2 min 10 s |
| ⑤ Video assembly | Pictures, audio, text | Wide and tall videos | Done, 2 min 24 s each |
| ⑥ Video review | Finished videos | Review result | Passed. A person has not checked the pronunciation yet |
| ⑦ Upload preparation | Finished videos | Title, description, thumbnail | Draft title, description and tags, plus a thumbnail candidate |

For episode 1, a person started each step. From episode 2, one session carries out the four stages below in a row without asking. The program and instructions are ready but have not been run for real.

| Automated stage | Steps covered | Status |
| --- | --- | --- |
| 1 Script and voice | ①, ②, ④ | Script in progress → Script done |
| 2 Pictures | ③ | Pictures in progress → Pictures done |
| 3 Video assembly and review | ⑤, ⑥ | Video in progress → Video done |
| 4 YouTube scheduling | ⑦, ⑧ | Upload in progress → Scheduled |

Runs are set for Fridays at 20:00, 21:00, 22:00 and 23:00 (Japan time). The 20:00 run starts a new episode and the others resume one that stopped. New episodes start only after episode 1 is finished.

## ⑥ Output design

| Item | Detail |
| --- | --- |
| Format | Videos at 1920×1080 (wide) and 1080×1920 (tall) |
| Length | Episode 1 has 13 scenes. Tall videos stay within 3 minutes so they can also go up as Shorts |
| Art style | Chosen for each story and kept the same within an episode. Episode 1 looks like felt dolls and quilted cloth |
| Pictures | 16:9, no text. The bottom quarter is left clear for subtitles |
| Narration | A calm, warm voice reading the same text as the subtitles |
| Subtitles | White bold Nanum Gothic with a dark outline |

## ⑦ Data design

| Data | Holds |
| --- | --- |
| Story file (`story.md`) | Plot, how the characters look, text and picture description per scene |
| Scene files (`01.png`, `01.mp3`, `01.txt`) | Picture, narration and subtitles sharing a number |
| Reference art | Each character's look and a height comparison |
| Finished videos | Wide and tall versions |
| Status file (`status.json`) | Current stage, number of attempts, notes for the next stage, scheduling result |
| Upload file (`upload.md`) | Title, description, tags, scheduled time |

## ⑧ External interfaces

| Service | Exchanged | If unavailable |
| --- | --- | --- |
| Copilot | Writes the story and picture prompts | GPT writes the story, only when the limit is reached. Stop and notify if signed out or on a screen error |
| Google Flow | Generates scenes from the reference art | Continue on the previous model if it is free. Stop and notify if that is blocked too |
| Fish Audio | Generates the narration for each scene | Stop without generating if free credits run short |
| YouTube | Video upload and scheduling | Checked with a private upload of episode 1. Nothing scheduled yet. Stop and notify if signed out or on an unfamiliar screen |

## ⑨ Non-functional and operations design

- <b>Cost:</b> made within free limits. Any payment is a person's decision
- <b>Voice licence:</b> the free voice is for non-commercial use, so videos using it are not monetised. Monetising would need a different voice, which is undecided
- <b>Human approval:</b> scheduling for Saturday 20:00 needs none. Publishing immediately, deleting or editing uploaded videos, and payments need a person's approval
- <b>Production limit:</b> automated runs make at most one episode a week and three a month
- <b>Stopping and resuming:</b> stop and notify when signed out, at a limit, on an unfamiliar screen or at a safety filter. If no file changes for 30 minutes the next run takes over, and each stage is tried at most 3 times a day
- <b>Avoiding clashes:</b> stages 1 and 2 do not start while another project is using the same browser
- <b>Quality:</b> only major problems fail. Small differences are noted and passed
- <b>Made for kids:</b> comments and notifications are off on YouTube videos made for kids, so the videos never ask for them
- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards
