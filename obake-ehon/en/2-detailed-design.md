[Index](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Obake Picture Book

As of 2026-12-30. Written from the actual code.

## 1. About this document

| Item | Content |
| --- | --- |
| Scope | Drawing, motion, naming, stories, read-aloud, collection, language switch |
| Basic design | F-01 to F-08 in the [Basic design: Obake Picture Book](1-basic-design.md) |
| Tests | [Test items: Obake Picture Book](3-test-items.md) |
| Revision | Version 1 (2026-12-30) |

## 2. Modules and files

| Layer | File | Role |
| --- | --- | --- |
| Rules | drawing-core.js | Stroke history, undo, palm rejection |
| Rules | motion-core.js | Cropping, back view, tap judging |
| Rules | story-core.js | Name and particles, story paths, picking, speech text |
| Rules | library-core.js | Obake records, ordering, reread list |
| Screen | draw.js | Drawing screen and entry point |
| Screen | motion.js, stickers.js | Obake stage, stickers and shiny colors |
| Screen | story-play.js, voice.js | Naming and story screens, read-aloud |
| Screen | library.js | Home, collection, autosave |
| Storage | library-store.js | IndexedDB access |
| Data | story.js, story-ja.js, text-ja.js | 100 stories (Korean and Japanese), Japanese screen text |

Rule files never touch the screen, so automated tests can check them. There is no build step; index.html loads the files in order.

## 3. Screens

| Screen | Main elements | State-dependent display |
| --- | --- | --- |
| Home | Draw, Collection, language button | Text follows the language |
| Drawing | Paper (1024×1024), 23 colors, eraser, 8 stickers, 3 widths, undo, clear all, done | Clear all and Done are disabled on an empty paper. Stickers replace the color row when chosen |
| Finished | Obake stage, float, jump, grow, keep drawing, name it | Keep drawing is hidden when opened from the collection |
| Name | Input (8 characters), back, pick for me, done | Suggests one of 15 names |
| Story | Title, text, choice buttons, read aloud, stop | Four page kinds: start, scene, ending, promise |
| Collection | Picture cards, newest first | Messages for empty, loading and failed to open |
| One obake | Picture, name, date, read a story, reread, delete | Shows a naming button if unnamed |

## 4. State transitions

```mermaid
stateDiagram-v2
  [*] --> Home
  Home --> Drawing
  Drawing --> Finished: done
  Finished --> Drawing: keep drawing
  Finished --> Name
  Name --> Story
  Story --> Home: home
  Story --> Collection: open collection
  Home --> Collection
  Collection --> OneObake
  OneObake --> Story
```

## 5. Processing

### 5.1 Drawing (F-01, F-02)

1. When a touch starts, the app decides which input draws. A pen replaces the stroke of an earlier finger. Finger touches are ignored for 5 seconds after the pen lifts.
2. Points are joined with curves. A rainbow line is split into seven bands and the whole stroke is redrawn as its direction changes.
3. A sticker can be dragged until the finger lifts.
4. On lift, the stroke is recorded and the draft is saved.
5. Drawing after Clear all starts a new obake, so a saved one is not overwritten.

Line widths are 10, 26 and 60 paper units; sticker sizes are 120, 200 and 320.

### 5.2 Finishing and the back view (F-03)

1. The drawn area is cropped and the strokes are redrawn so the long side is 640.
2. The largest shape is treated as the body. If the outline has gaps, they are bridged and the search repeats.
3. The outline stays and the face inside is covered with the body color. Gold, silver and rainbow are filled as patterns.
4. With two legs the bottom is drawn above them, otherwise at the lower middle of the body.
5. If the shape has no interior, the original picture is used as the back.

| Action | Motion | Duration |
| --- | --- | --- |
| Tap the obake | Jump | 1 s |
| Tap again within 0.3 s | Dance (back view) | 3 s |
| Buttons | Float, jump, grow | 2.4 s, 1 s, 1.8 s |

### 5.3 Naming and stories (F-04, F-05)

1. The name is trimmed and limited to 8 characters; an empty name gets a default.
2. In Korean, the particle is chosen from the last sound of the name.
3. No story repeats until all 100 have been seen, and the previous one is avoided.
4. Two choices (two options each) lead to one of three endings, followed by a promise page.
5. Buttons are ignored for 0.5 s after a page changes.

### 5.4 Read-aloud (F-06)

Only on-device voices are used. The standard Korean and Japanese voices are preferred, at a rate of 0.95. The sentence or button being read is highlighted, and reading stops when the screen is hidden. Emergency numbers are converted to their spoken form.

### 5.5 Language switch (F-08)

The chosen language is remembered on the device. In Japanese, text written as `車(くるま)` is shown with furigana above the kanji. Switching language turns read-aloud off.

## 6. Data

Data is stored in IndexedDB `obake-ehon` and never leaves the device.

| Store | Field | Format | Updated when |
| --- | --- | --- | --- |
| obake | id | Text (creation time and random characters) | First finished |
| obake | createdAt | Number (time) | First finished |
| obake | name | Text, up to 8 characters | A name is set |
| obake | picture, scale | PNG data, scale factor | Finished |
| obake | reading | Story number in progress, or none | Story start and ending |
| obake | stories | List of number, path and ending | An ending is reached |
| state | draft | Obake id and strokes | Every stroke |
| state | seen | Story numbers already seen | Story start |
| localStorage | obake-lang | ko or ja | Language switch |

## 7. Errors and exceptions

| Situation | Handling |
| --- | --- |
| Storage does not open within 5 s | Treated as failure |
| Connection lost while the device slept | Reopen and retry once |
| Save fails | Play continues; the child is told on leaving the story and can retry |
| Storage full | Says the collection is full and leads to it (delete, then save again) |
| Deleting | Moves to the list first so no other button can be pressed; says it is still there if it fails |
| Finishing an empty picture | Stays and shows the drawing hint |
| No voice for the language | Shows a note |

## 8. Test mapping

| Processing | Test numbers |
| --- | --- |
| 5.1 Drawing | T-01, T-02, T-03, T-10 |
| 5.2 Finishing and back view | T-04 |
| 5.3 Naming and stories | T-05, T-06 |
| 5.4 Read-aloud | T-11 |
| 5.5 Language switch | T-09 |
| 6, 7 Storage and errors | T-07, T-08 |
