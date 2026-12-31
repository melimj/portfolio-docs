[Index](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: Songi's Bedtime Stories

Automated tests cover the video assembly and stage handover programs, and the story and pictures are checked against the script. The first video has been reviewed. A person listening to the pronunciation and the first real automated run are still to come.

## At a glance

As of 2027-01-01.

| Method | What was checked | Result |
| --- | --- | --- |
| Automated tests: video assembly | Finding files, subtitles, video size and length | All 6 passed |
| Automated tests: stage handover | Stage order, result checks, resuming, production limits. All four stages with placeholder material | All 8 passed |
| Windows PC | Making wide and tall videos from the sample scenes | Created correctly |
| Picture comparison | The 13 pictures of episode 1 against the script | Passed, with 3 small differences noted |
| Finished video | Subtitles, sound and scenes of episode 1 | Passed. One subtitle is about 1 s ahead of the voice. Pronunciation not checked yet |
| Real automated run | Episode 2 from the start to awaiting approval | Not run yet |

## Differences noted in the episode 1 pictures

| Scene | Note |
| --- | --- |
| 3 | Songi is slightly taller than planned (half the rabbit's height) |
| 4 | The torn sky looks like strips of white felt |
| 10 | The top of the moon is slightly cut off |

## Test items

Organised by the function numbers in the [Basic design: Songi's Bedtime Stories](1-basic-design.md).

| No. | Function | Test item | Expected result | Status |
| --- | --- | --- | --- | --- |
| T-01 | F-02 | Similar stories | Plot, characters and wording do not overlap with earlier episodes or well-known stories | Checked for episode 1 |
| T-02 | F-03 | Characters and scenes | No character or scene clearly differs from the script | Episode 1 passed |
| T-03 | F-03 | Rules within the story | In episode 1, stars appear only from scene 11 | Episode 1 passed |
| T-04 | F-03 | Stray text | No text inside the pictures | Episode 1 passed |
| T-05 | F-04 | Narration | Reads the same text as the subtitles, at an even loudness across scenes | Loudness only |
| T-06 | F-05 | Missing or duplicate files | Stops and names the scene or files | Automated, passed |
| T-07 | F-05 | Scene order | Follows the numbers, so 10 comes after 2 | Automated, passed |
| T-08 | F-05 | Subtitle encoding | Reads both UTF-8 and CP949 | Automated, passed |
| T-09 | F-05 | Subtitle splitting | Splits at sentence ends and covers the narration without gaps | Automated, passed |
| T-10 | F-05 | Special characters in subtitles | Shown as text, not run as commands | Automated, passed |
| T-11 | F-05 | Video size and length | Both sizes come out even from a folder with a Korean name, with picture and sound within 0.05 s of each other | Automated, passed |
| T-12 | F-06 | Finished video | Picture and sound are complete and subtitles are readable | Episode 1 passed |
| T-13 | F-07 | Upload settings | Set as made for kids, with no request for comments or notifications | Not checked yet |
| T-14 | F-08 | Scheduled publishing | Scheduled only once, for the set day and time, after a person approves | Status record only: automated, passed. Nothing scheduled for real yet |
| T-15 | - | Shared quota ledger | Remaining quota is checked before generating and usage is recorded | Not checked yet |
| T-16 | F-09 | Stage order | A stage cannot be started or finished by skipping an earlier one | Automated, passed |
| T-17 | F-09 | Result check | Does not move on without results. With them, all four stages follow on and stop at awaiting approval | Automated, passed |
| T-18 | F-09 | Running or stopped work | Left alone while running, and resumed from the same stage after more than 30 minutes idle | Automated, passed |
| T-19 | F-09 | Repeated stops | After the same stage stops 3 times there are no more attempts that day, and it resumes on the next run day | Automated, passed |
| T-20 | F-09 | Production limit | Automated runs make no more than one episode a week and three a month | Automated, passed |
| T-21 | F-09 | When not to start | No new episode before episode 1 is finished, and no stage 1 or 2 while another project is using the browser | Automated, passed |
| T-22 | F-09 | Real automated run | Starts a new episode on Friday night and continues to awaiting approval | Not run yet |
