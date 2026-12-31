[Index](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: Songi's Bedtime Stories

As of 2027-01-01. The first episode is in production and no video has been published yet. Anything not settled is marked as planned or undecided. The videos are in Korean.

Test items: [Test items: Songi's Bedtime Stories](3-test-items.md)

## ① System overview

| Item | Detail |
| --- | --- |
| Purpose | Make videos of original stories for children to watch before going to sleep |
| Audience | Children aged 4 to 7 and their parents |
| In scope | Story, pictures, narration, video assembly, review and preparing the YouTube upload |
| Out of scope | Publishing without a person's approval, payments. No stories that resemble existing ones |
| Publishing | Planned: Saturdays at 20:00 (Japan time), three a month. Automatic scheduling will be built after episode 1 is finished |

## ② System configuration

```mermaid
flowchart LR
  A["① Story<br>Copilot, GPT"] --> B["② Story review<br>Claude"] --> C["③ Pictures<br>Google Flow"] --> E["⑤ Video assembly<br>Python, ffmpeg"]
  B --> D["④ Narration<br>Fish Audio for episode 1"] --> E
  E --> F["⑥ Video review<br>Claude"] --> G["⑦ Upload preparation<br>YouTube"] -.planned.-> H["⑧ Scheduled publishing"]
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
| F-08 | Scheduled publishing (planned) | Schedule on YouTube for a set day and time |

## ④ Processing flow and progress

| Step | Takes | Leaves | Episode 1 |
| --- | --- | --- | --- |
| ① Story, ② Review | Story ideas | Text and picture description per scene | Done. A person chose from several ideas |
| ③ Pictures | Picture descriptions, reference art | One picture per scene | All 13 done |
| ④ Narration | Text per scene | One audio file per scene | All 13 done, about 2 min 10 s |
| ⑤ Video assembly | Pictures, audio, text | Wide and tall videos | Not started |
| ⑥ Video review | Finished videos | Review result | Not started |
| ⑦ Upload preparation | Finished videos | Title, description, thumbnail | Templates only |

Nothing runs automatically yet. A person starts each step.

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

## ⑧ External interfaces

| Service | Exchanged | If unavailable |
| --- | --- | --- |
| Copilot | Writes the story and picture prompts | GPT writes the story, only when the limit is reached. Stop and notify if signed out or on a screen error |
| Google Flow | Generates scenes from the reference art | No fallback decided |
| Fish Audio | Generated the narration for episode 1 | The tool for later episodes is undecided |
| YouTube | Video upload | Not connected yet |

## ⑨ Non-functional and operations design

- <b>Cost:</b> made within free limits. Any payment is a person's decision
- <b>Voice licence:</b> the free voice in episode 1 is for non-commercial use, so the plan is to publish that episode without monetisation
- <b>Quality:</b> only major problems fail. Small differences are noted and passed
- <b>Made for kids:</b> comments and notifications are off on YouTube videos made for kids, so the videos never ask for them
- <b>Shared quota ledger:</b> several projects share the same AI tool limits, so the remaining quota is checked before generating and usage is recorded afterwards
