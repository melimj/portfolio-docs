[Index](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: Songi's Bedtime Stories

Automated tests cover the video assembly program, and the story and pictures are checked against the script. The first video has not been made yet, so checks on a finished video are still to come.

## At a glance

As of 2027-01-01.

| Method | What was checked | Result |
| --- | --- | --- |
| Automated tests | Finding files, subtitles, video size and length | All 6 passed |
| Windows PC | Making wide and tall videos from the sample scenes | Created correctly |
| Picture comparison | The 13 pictures of episode 1 against the script | Passed, with 3 small differences noted |
| Finished video | Subtitles, sound and scenes of episode 1 | Not checked yet |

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
| T-12 | F-06 | Finished video | Picture and sound are complete and subtitles are readable | Not checked yet |
| T-13 | F-07 | Upload settings | Set as made for kids, with no request for comments or notifications | Not checked yet |
| T-14 | F-08 | Scheduled publishing | Scheduled only once, for the set day and time | Not built yet |
| T-15 | - | Shared quota ledger | Remaining quota is checked before generating and usage is recorded | Not checked yet |
