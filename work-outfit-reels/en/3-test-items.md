[Contents](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: Work outfit reels

As of 2027-01-01. One sample reel has been checked and there are no automated tests yet. The products in the sample are layout examples, not confirmed real products.

## Test items

| ID | Function | Test | Expected | Current |
| --- | --- | --- | --- | --- |
| T-01 | F-01 | Product check | Only products confirmed on official pages are used | Not run |
| T-02 | F-02 | No repeats | Points, hairstyles and titles are not reused within the set period | Not run |
| T-03 | F-02 | Price | No price on screen or in the caption | Checked on the sample screen |
| T-04 | F-04 | Video format | 1080×1920, 11 seconds | Checked on the sample |
| T-05 | F-04 | Text and lines | Japanese is not cut off and lines link clothes to items | Checked on the sample |
| T-06 | F-04 | Video check tool | No errors from the HyperFrames check | Checked on the sample. Safe-area warnings remain |
| T-07 | F-04 | Phone screen | Instagram buttons and caption do not hide key text | Not run |
| T-08 | F-07 | Scheduling | A reviewed reel is scheduled exactly once | Not run |
| T-09 | F-08 | Stage order | No stage is skipped and past dates are not scheduled | Not run |
| T-10 | F-08 | Unattended run | Research through scheduling runs without a person | Not run |
