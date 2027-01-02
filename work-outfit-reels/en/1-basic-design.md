[Contents](../../README.md) · [한국어](../ko/1-basic-design.md) · [日本語](../ja/1-basic-design.md) · English

Basic design · [Detailed design](2-detailed-design.md) · [Test items](3-test-items.md)

# Basic design: Work outfit reels

As of 2027-01-02. The design, programs and stage instructions are written, and one trial from research to reel assembly produced three reels with real products. Five scheduled tasks are registered but have not run yet, and nothing has been posted.

## ① Overview

| Item | Detail |
| --- | --- |
| Purpose | Outfit reels that working women in their 30s and 40s can use straight away when choosing what to wear to the office |
| Scope | Product research, planning, illustration, reel assembly, review, scheduling |
| Out of scope | Menswear, photo-realistic people, prices, replying to comments or DMs, ads |
| Posting | Planned: Mon, Wed, Fri at 07:00 Japan time. Calm monotone on Mon, a bright tone on Wed, a statement look on Fri |

## ② System diagram (planned)

```mermaid
flowchart LR
  A["① Research and product check"] --> B["② Planning<br>GPT"] --> C["③ Illustration<br>Google Flow"] --> D["④ Assembly and review<br>HyperFrames, Claude"] --> E["⑤ Scheduling<br>Meta Business Suite"]
  D -.-> B2["rejected"] -.-> C
```

## ③ Functions

| ID | Function | Description |
| --- | --- | --- |
| F-01 | Product research | Find candidates at ZARA, H&M, BEAMS, GU and UNIQLO and confirm name, number and colour on the official product page. Size is not checked. ZOZOTOWN women's tops, skirts, dresses, trousers and accessories are also covered, and the card shows the product's own brand |
| F-02 | Outfit planning | Theme, clothes and shoes plus one accessory, title and three points. Statement looks alternate between colour and print |
| F-03 | Illustration | A full-body picture of one recurring character and pictures of the items. Hair and glasses change each time |
| F-04 | Reel assembly | Place pictures, text and lines linking clothes to items in a 9:16 video |
| F-05 | Review | Check product details, that there is no price, and for serious problems in text and pictures |
| F-06 | Caption | Brand, product name and number for each item, with a stock note |
| F-07 | Scheduling | Schedule without approval once review passes |
| F-08 | Stage handover | A separate session per stage reads the status file and continues |

## ④ Progress

| Item | Status |
| --- | --- |
| Design and implementation plan | Written |
| Sample reel | One approved |
| Programs for status, checks and reel assembly | Written, 67 automated tests pass |
| Stage instructions | Written; research to assembly tried once |
| Scheduled tasks | Five registered, no unattended run yet |
| Account and real posts | Account ready and three reels scheduled; nothing posted yet |

## ⑤ Output design

| Item | Detail |
| --- | --- |
| Format | 1080×1920, 30fps, 11 seconds, free background music (credited in the caption) |
| Layout | Title at the top, full-body character on the left, items on the right, lines from points on the clothes to the items |
| Motion | Items appear one by one, then three points |
| Style | Watercolour illustration, late-20s impression, M to L body |
| Notices | States that the illustration is an image. No prices |

## ⑥ Operations

- <b>Cost:</b> free allowances only, no payments
- <b>Division of work:</b> AI draws, code places text and layout
- <b>Tool order:</b> ideas from GPT, then Claude. Research by Gemini, then GPT, then Claude
- <b>Stopping:</b> stop and report on lost sign-in, changed screens or used-up allowances
- <b>No copying:</b> no pictures, text or characters from other accounts
