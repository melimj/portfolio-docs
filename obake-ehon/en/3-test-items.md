[Index](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: Obake Picture Book

The tests I ran while making Obake Picture Book: a story app where a child's drawings move. Rules were checked with automated tests, screens in a PC browser, and finally everything on the iPad the child uses.

## At a glance

As of 2026-12-30.

| Method | What was checked | Result |
| --- | --- | --- |
| Automated tests | Rules for drawing, movement, stories, the collection and Japanese | All 281 passed |
| PC browser | Screen sizes, buttons, drawing, dancing, Japanese screens | Done |
| Comparison after release | Whether the published app files match the files on the PC | All 17 match |
| Gemini review | The finished collection | Found 9 problems, 7 fixed |
| iPad | Drawing, stories, collection | Works well |
| iPad | The fixed rainbow back view | Not yet checked |

## 281 automated tests

| Area | What is checked | Tests |
| --- | --- | --- |
| Drawing | Undoing one stroke at a time, restoring a cleared drawing, pressing buttons on blank paper | 5 |
| Drawing | Ignoring the palm and a second finger, the pen taking over, drawing with a finger 5 seconds after the pen is lifted | 5 |
| Stickers and colours | Keeping sticker names, gold and silver patterns, seven rainbow lines, a rainbow made with a single tap | 4 |
| Movement | Cropping to just the area with the drawing | 4 |
| Movement | Hiding the face in the back view, finding the body colour, drawings with a missing or broken outline | 8 |
| Movement | Whether the bottom sits at the lower centre of the body | 4 |
| Movement | Matching the size and position of the bottom to the two legs | 9 |
| Movement | Back views painted in rainbow, gold, silver and several colours | 10 |
| Movement | One tap to jump, two quick taps to dance | 5 |
| Story rules | Tidying and inserting names, choosing the Korean particles 이/가 and 은/는 to match | 4 |
| Story rules | Whether every branch reaches an ending, reopening along the chosen path, ignoring invalid choices | 3 |
| Story rules | Whether a story never repeats until all have been seen | 1 |
| Story rules | Splitting sentences and the text to read aloud | 2 |
| Korean stories | Each of the 100 stories checked: 2 choices, button text length, an ending that fits the choices, a safety promise. Also checks that no numbers are duplicated | 101 |
| Japanese stories | Each of the 100 stories checked: same choices and endings as the Korean, kanji up to second grade, furigana, no leftover Korean | 100 |
| Japanese screens | Story order, translated screen text, sentence splitting, text to read aloud, inserting names | 5 |
| Collection | Whether new obake come first, how dates are shown | 3 |
| Collection | Gathering stories that have been read, and whether all 100 reach the same ending when reopened along the saved path | 4 |
| Collection | What to do next, the record of stories seen, telling when storage is full | 4 |
| <b>Total</b> |  | <b>281</b> |

## How the tests grew

| What was built | Tests passed |
| --- | --- |
| ② Movement | 30 |
| ③ Stories | 151 |
| ④ Collection | 162 |
| Skin tone and pastel colours. Japanese tests were also added in between | 267 |
| Grey, gold, silver and stickers | 269 |
| Rainbow | 271 |
| Rainbow back view fixed | 281 |

## What I checked in a PC browser

| Area | What I tried | Result |
| --- | --- | --- |
| Drawing screen | Colours, line widths, eraser, undo, clear all, transparent background, landscape and portrait | Works well |
| Pastel colours | Button positions and the finished screen at 1024×690 landscape and 744×1000 portrait | Works well. Pale purple is close to the background of the finished screen, so it looks a little faint |
| Stickers | Dragging, undo, eraser, whether they stay after reopening, the finished screen, Japanese, landscape at a height of 640 | Works well. The paper is about 10% smaller in portrait |
| Rainbow | Undo, eraser, whether it stays after reopening, single tap, drawing in circles, the finished screen, Japanese | Works well |
| Rainbow speed | Drawing time per hand movement | 0.64 milliseconds on the PC |
| Back view | Comparing the front and back of 9 obake with different colours and line widths | The face is hidden and the colour is right on all of them |
| Story screen | Opening at phone size (390×720) | Text overflows. Not fixed, because this is an iPad app |
| Obake in the collection | Reopening a saved rainbow obake and watching the bottom-wiggle dance | The rainbow back view appears without redrawing |

## What I checked on the iPad

| Area | Result |
| --- | --- |
| Drawing | Works well |
| Stories | Works well |
| Collection | Works well |
| Back view of rainbow obake | Found that it came out white and fixed it. Not yet checked since the fix |

## Problems found and fixed through testing and review

| How it was found | Problem | Fix |
| --- | --- | --- |
| Using it on the iPad | The back view of an obake painted in rainbow came out white | Fixed along with gold, silver and multiple colours, which had the same cause. Added failing tests before making the fix |
| Review before release | Pressing another button at the moment of deleting brought the deleted obake back into the collection | Fixed before the collection was released |
| During development | Black lines got lost against the night sky on the finished screen | Changed to a sunset background where both black and white lines show up |

## Still to check

- [ ] Whether the back view is also rainbow when a rainbow obake is double-tapped on the iPad
- [ ] Whether the child can add stickers and go back to colours without explanation
- [ ] Whether stickers stay out of the wrong places when a palm touches the screen
- [ ] Whether the paper is too small in portrait
- [ ] Whether an obake painted pale purple shows up well on the finished screen

## Test items

The tests above, organised by the function numbers in the [Basic design: Obake Picture Book](1-basic-design.md).

| No. | Function | Test item | Expected result | Method |
| --- | --- | --- | --- | --- |
| T-01 | F-01 | Undo and clear all | Goes back one stroke at a time and restores cleared art | Automated, PC |
| T-02 | F-01 | Palm and pen | Palm is ignored and the pen takes over | Automated |
| T-03 | F-02 | Stickers | Move, undo and eraser work, and they remain after reopening | Automated, PC |
| T-04 | F-03 | Movement and back view | One tap jumps, two taps dance; the back view has the right colour | Automated, PC |
| T-05 | F-04 | Names | Korean particles agree with the name's final sound | Automated |
| T-06 | F-05 | Branches of 100 stories | All reach an ending and close with a safety promise | Automated |
| T-07 | F-07 | Save and reread | Opening by the saved path gives the same ending | Automated |
| T-08 | F-07 | Delete | A deleted obake doesn't come back | Check before publishing |
| T-09 | F-08 | Japanese | Same endings as Korean, kanji up to grade 2, with furigana | Automated, PC |
| T-10 | F-01, F-05, F-07 | Real device | Drawing, stories and collection work on iPad | iPad |
| T-11 | F-06 | Read aloud | The voice plays and the sentence being read is shown | iPad |

For F-06 (read aloud), only the rule that turns text into spoken words has automated tests; the actual voice is checked on the iPad.
