[Contents](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Work outfit reels

As of 2027-01-02. The codi programs and stage instructions are written, and research through reel assembly has been tried once. The scheduled tasks are registered but have not run yet.

## 1. Modules and files

| File | Role | Status |
| --- | --- | --- |
| codi/state.py | Weekly folder and status record | Exists |
| codi/content.py | Check product and plan data, write captions | Exists |
| codi/reel.py | Build videos with HyperFrames and add the music | Exists |
| codi/music.py | List and fetch free background music | Exists |
| stages/ | Instructions for each stage | Exists (tried once) |
| samples/reel.py | Generate the sample video | Exists |

## 2. Execution (planned)

Five sessions run in turn on Friday evening and make the next week's three reels. They do not call each other and connect only through the status file.

| Time | Stage |
| --- | --- |
| 20:10 | Research |
| 20:40 | Planning |
| 21:10 | Illustration |
| 22:00, 23:00 | Assembly and review |
| 22:30, 23:30 | Scheduling |

A run from Friday to Sunday prepares the next week; a run from Monday to Thursday (making up a missed run) prepares the remaining days of this week.

Stages 2 to 5 run once more at the same times on Saturday.

```mermaid
flowchart LR
  A["New"] --> B["Researched"] --> C["Planned"] --> D["Illustrated"] --> E["Reviewed"] --> F["Scheduled"]
```

## 3. Processing

### 3.1 Research and planning (F-01, F-02)

- Before any ideas, GPT opens and reads the five newest articles on each of three fashion magazine sites (VOGUE JAPAN, ELLE Korea, W Korea). Articles that look like advertising are left out, and only the general direction is used. One trial opened all 15; this has not been confirmed in an automated run.
- The research stage first gets three statement-look candidates; the planning stage picks one from confirmed products.
- The three posts are a calm monotone (Mon, at most one black item), a bright tone (Wed, no black) and a statement look (Fri); the program checks the number of black items.
- A product that cannot be confirmed on its official page is not used. One exception: if clothing found in a magazine article is not on the shopping sites, at most one such item a week is used under the brand named in the article, and the caption names the magazine.
- With fewer than three confirmed items, that post is not made and this is reported.
- The program checks that a statement colour or print is not repeated within 8 weeks. For titles (8 weeks) and hairstyles (4 weeks) the program lists recent ones and the instructions forbid repeats.
- Size is not checked. Clothes that fit the plan are used even without M or L.

### 3.2 Illustration and assembly (F-03, F-04)

- Pose and framing stay the same so the lines land in the right places.
- Three or four clothes and shoes plus one accessory: a bag, necklace, earrings, belt, scarf or hat. The three posts of a week use different kinds. The program checks the count and the kinds.
- The title is two lines of Japanese, with no count, effect or price that the video does not show.
- The image tool's limit is shared with other projects, so drawing starts only after the priority project has finished its images and video. When the Nano Banana 3 limit is reached, Nano Banana 2.1 is used, and after that ChatGPT image generation.
- GPT picks the background music from a list of free tracks (Kevin MacLeod, CC BY 4.0). The program leaves out tracks used in the last 8 weeks, skips the silence at the start, uses 11 seconds and fades the end. The credit goes at the end of the caption.
- Images are saved as screen captures instead of through the download button, so nobody has to click a save dialog.

### 3.3 Review and scheduling (F-05 to F-07)

- Only serious problems fail: wrong product details, a price, unreadable text, a clearly broken face or hand, clothes unlike the item, a brand logo.
- A post that fails twice is dropped and reported.
- The scheduled list is checked first so nothing is scheduled twice.
- Nothing is scheduled until the posting account is decided.

## 4. External services

| Service | Use |
| --- | --- |
| GPT, Claude | Ideas and text |
| Gemini, GPT, Claude | Research |
| Google Flow, ChatGPT images | Illustration |
| HyperFrames | Render HTML to video |
| incompetech.com | Free background music (CC BY 4.0) |
| Meta Business Suite | Schedule reels (three reels scheduled on a real account and confirmed in the scheduled list) |

## 5. Test mapping

| Processing | Tests |
| --- | --- |
| Research and planning | T-01 to T-03, T-11 |
| Assembly | T-04 to T-07, T-13, T-14 |
| Scheduling and handover | T-08 to T-10 |
