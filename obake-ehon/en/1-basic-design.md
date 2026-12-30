[Index](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: Obake Picture Book

As of 2026-12-30. Written after the build, from the actual code and working instructions.

Test items: [Test items: Obake Picture Book](3-test-items.md)

## ① System overview

| Item | Detail |
| --- | --- |
| Purpose | A picture book where the obake a child drew moves, and the story changes with their answers |
| User | A second-grade elementary school child |
| Device | Safari on iPad, landscape and portrait |
| In scope | Drawing, movement, stories, collection, Korean and Japanese |
| Out of scope | Login, server, ads, payments, sending data out, analytics, AI APIs, app store listing |

## ② System configuration

```mermaid
flowchart LR
  H["GitHub Pages<br>HTML, CSS, JavaScript"] --> B["iPad Safari"]
  B --> C["canvas<br>drawing"]
  B --> D[("IndexedDB<br>on-device storage")]
  B --> V["On-device voice<br>read aloud"]
```

Screens and rules are in separate files, and the rule files (`*-core.js`) are covered by automated tests.

## ③ Function list

| No. | Function | Description |
| --- | --- | --- |
| F-01 | Drawing | 23 colours, 3 line widths, eraser, undo, clear all |
| F-02 | Stickers | 8 kinds. Drag to place; undo and eraser apply |
| F-03 | Movement | Float, jump, grow, bottom dance on double tap |
| F-04 | Naming | Up to 8 characters, or let the app suggest one |
| F-05 | Stories | 100 safety stories, 2 choices, 3 endings |
| F-06 | Read aloud | Reads with the device voice and highlights the sentence |
| F-07 | Collection | Auto save, list, read again, delete |
| F-08 | Japanese | Switch on the first screen, with furigana |

## ④ Processing flow

```mermaid
flowchart LR
  A["First screen"] --> B["Draw"] --> C["Move"] --> D["Name"] --> E["Story<br>2 choices"] --> F["Ending"]
  A --> G["Collection"] --> H["Obake detail"] --> E
```

## ⑤ Screen design

| Screen | What you can do |
| --- | --- |
| First screen | Start drawing, open the collection, switch to Japanese |
| Drawing | Pick colour, width and stickers, undo, clear all, finish |
| Finished | Make it move, keep drawing, name it, read a story |
| Collection | List of saved obake |
| Obake detail | Watch it move, read again, new story, delete |
| Confirmation | Confirms actions that can't be undone, such as deleting |

- Large buttons, one task per screen
- The screen doesn't scroll or zoom while drawing
- You can't continue with a blank picture
- Finger touches are ignored while the pen is in use and for 5 seconds after

## ⑦ Data design

Data is stored in IndexedDB on the device and is never sent out.

| Store | Holds |
| --- | --- |
| Obake | ID, created time, name, picture, story in progress, finished stories (number, path, ending) |
| Drawing in progress | Temporary save so drawing can resume after the app closes |
| Seen stories | Numbers already seen; starts over once all are seen |

- Pictures are redrawn from the strokes, stored in order.
- Story text is kept in `story.js` (Korean) and `story-ja.js` (Japanese), and Japanese screen text in `text-ja.js`.

## ⑨ Non-functional and operations design

- <b>Privacy:</b> the child's drawings and collection never leave the device
- <b>Mistakes:</b> clear all can be undone; deleting from the collection asks first
- <b>Storage faults:</b> if the connection drops, reopen and try once more. Running out of space has its own message
- <b>Content:</b> no scenes of anyone getting hurt; stories end by telling a trusted adult. No characters or text from existing works
- <b>Publishing:</b> confirm before publishing, then compare the published files with the ones on the PC
