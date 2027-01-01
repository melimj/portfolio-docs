[Contents](../../README.md) · [한국어](../ko/2-detailed-design.md) · [日本語](../ja/2-detailed-design.md) · English

[Basic design](1-basic-design.md) · Detailed design · [Test items](3-test-items.md)

# Detailed design: Work outfit reels

As of 2027-01-01. This records the design and implementation plan. Apart from the sample assembly script, the programs below are not built yet.

## 1. Modules and files

| File | Role | Status |
| --- | --- | --- |
| codi/state.py | Weekly folder and status record | Planned |
| codi/content.py | Check product and plan data, write captions | Planned |
| codi/reel.py | Build videos with HyperFrames | Planned |
| stages/ | Instructions for each stage | Planned |
| samples/reel.py | Generate the sample video | Exists |

## 2. Execution (planned)

Five sessions run in turn on Friday evening and make the next week's three reels. They do not call each other and connect only through the status file.

| Time | Stage |
| --- | --- |
| 20:10 | Research |
| 20:40 | Planning |
| 21:10 | Illustration |
| 22:00 | Assembly and review |
| 22:30 | Scheduling |

Stages 3 to 5 run once more at the same times on Saturday.

```mermaid
flowchart LR
  A["New"] --> B["Researched"] --> C["Planned"] --> D["Illustrated"] --> E["Reviewed"] --> F["Scheduled"]
```

## 3. Processing

### 3.1 Research and planning (F-01, F-02)

- A product that cannot be confirmed on its official page is not used.
- With fewer than three confirmed items, that post is not made and this is reported.
- A statement colour or print and a title are not repeated within 8 weeks, a hairstyle not within 4.

### 3.2 Illustration and assembly (F-03, F-04)

- Pose and framing stay the same so the lines land in the right places.
- Three or four items.
- The title is two lines of Japanese, with no count, effect or price that the video does not show.

### 3.3 Review and scheduling (F-05 to F-07)

- Only serious problems fail: wrong product details, a price, unreadable text, a clearly broken face or hand, clothes unlike the item, a brand logo.
- A post that fails twice is dropped and reported.
- The scheduled list is checked first so nothing is scheduled twice.

## 4. External services

| Service | Use |
| --- | --- |
| GPT, Claude | Ideas and text |
| Gemini, GPT, Claude | Research |
| Google Flow | Illustration |
| HyperFrames | Render HTML to video |
| Meta Business Suite | Schedule reels (not yet checked with a real account) |

## 5. Test mapping

| Processing | Tests |
| --- | --- |
| Research and planning | T-01 to T-03 |
| Assembly | T-04 to T-07 |
| Scheduling and handover | T-08 to T-10 |
