[Contents](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: Work outfit reels

As of 2027-01-02. The programs pass 67 automated tests, and three reels were made with real products and checked on screen. Those three were scheduled on a real account and confirmed in the scheduled list. Unattended runs are still to come.

## Test items

| ID | Function | Test | Expected | Current |
| --- | --- | --- | --- | --- |
| T-01 | F-01 | Product check | Only products confirmed on official pages are used; at most one item a week from a magazine article | Automated test rejects items without a check record; tried once on real products |
| T-02 | F-02 | No repeats | Points, hairstyles and titles are not reused within the set period | Automated for point looks only; hair and titles not run |
| T-03 | F-02 | Price | No price on screen or in the caption | Automated test; checked on screen |
| T-04 | F-04 | Video format | 1080×1920, 11 seconds | Automated test |
| T-05 | F-04 | Text and lines | Japanese is not cut off and lines link clothes to items | Checked on the sample and on the program's render |
| T-06 | F-04 | Video check tool | No errors from the HyperFrames check | Automated test; safe-area warnings remain |
| T-07 | F-04 | Phone screen | Instagram buttons and caption do not hide key text | Not run |
| T-08 | F-07 | Scheduling | A reviewed reel is scheduled exactly once | Automated test for not processing twice; three reels scheduled once each on a real account and confirmed in the list |
| T-09 | F-08 | Stage order | No stage is skipped and past dates are not scheduled | Automated test |
| T-10 | F-08 | Unattended run | Research through scheduling runs without a person | Not run |
| T-11 | F-02 | Tone mix | At most one black item on Mon, none on Wed, a statement look on Fri | Automated test; no reel made under this rule yet |
| T-12 | F-03 | Image tool order | Drawing does not start while the priority project is in production | Automated test of the check command only; scheduled run not done yet |
| T-13 | F-04, F-06 | Background music | Sound starts at once and fades at the end, the credit is in the caption, and tracks used in the last 8 weeks are refused | Automated test |
| T-14 | F-02, F-04 | Accessories | One accessory per post, kinds differ within a week, and five items fit on screen | Automated test; layout checked with a stand-in picture. No real accessory drawing yet |
