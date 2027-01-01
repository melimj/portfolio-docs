[Contents](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: Work outfit reels

As of 2027-01-01. One sample reel has been checked and the programs pass 38 automated tests. They have not been run with real products or a real account. The products in the sample are layout examples, not confirmed real products.

## Test items

| ID | Function | Test | Expected | Current |
| --- | --- | --- | --- | --- |
| T-01 | F-01 | Product check | Only products confirmed on official pages are used | Automated test rejects items without a check record; not run on real products |
| T-02 | F-02 | No repeats | Points, hairstyles and titles are not reused within the set period | Automated for point looks only; hair and titles not run |
| T-03 | F-02 | Price | No price on screen or in the caption | Automated test; checked on screen |
| T-04 | F-04 | Video format | 1080×1920, 11 seconds | Automated test |
| T-05 | F-04 | Text and lines | Japanese is not cut off and lines link clothes to items | Checked on the sample and on the program's render |
| T-06 | F-04 | Video check tool | No errors from the HyperFrames check | Automated test; safe-area warnings remain |
| T-07 | F-04 | Phone screen | Instagram buttons and caption do not hide key text | Not run |
| T-08 | F-07 | Scheduling | A reviewed reel is scheduled exactly once | Automated test only for not processing twice; real scheduling not run |
| T-09 | F-08 | Stage order | No stage is skipped and past dates are not scheduled | Automated test |
| T-10 | F-08 | Unattended run | Research through scheduling runs without a person | Not run |
