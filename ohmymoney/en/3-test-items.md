[Index](../../README.md) · [한국어](../ko/3-test-items.md) · [日本語](../ja/3-test-items.md) · English

[Basic design](1-basic-design.md) · [Detailed design](2-detailed-design.md) · Test items

# Test items: ohmymoney money carousels

The account deals with numbers, so the maker (Claude) and the reviewer (GPT) are separate. Posts that fail review are not published.

## Grounds for failing

- A number or calculation that does not match the facts
- A clearly wrong explanation
- Text that is unreadable, overlapping or cut off
- Rule violations such as investment advice, a missing ad label or official figures without a source

## Automatic safeguards

| Safeguard | What it does |
| --- | --- |
| Posting time passed to the review | Also checks whether the content will be out of date at that time |
| File fingerprint | A post is not scheduled if its images or caption changed after review |
| Schedule reconciliation | Compares the booked list with the plan for times, duplicates and errors |

## Result

As of 2026-12-30, all 20 posts produced had passed review. I also confirmed that the reviewing AI catches posts with deliberate mistakes. T-11 was added on 2026-12-31 and has not been checked yet, as there is no post of this type.

## Test items

Organised by the function numbers in the [Basic design: ohmymoney money carousels](1-basic-design.md). Checked every time a post is made.

| No. | Function | Test item | Expected result |
| --- | --- | --- | --- |
| T-01 | F-02 | Numbers and sources | Match the source text and hold up when recalculated; check date shown |
| T-02 | F-02 | Terms | Monthly salary, take-home pay and standard monthly remuneration are not mixed up |
| T-03 | F-03 | Layout | No overflowing, overlapping or cut-off text |
| T-04 | F-04 | Comparison with the script | Images and caption match the script and verified facts |
| T-05 | F-04 | Rule violations | No investment advice, missing ad label or unsourced public figures |
| T-06 | F-04 | Timing | Content isn't out of date at the publishing time |
| T-07 | F-05 | Change detection | Not scheduled if images or caption change after review |
| T-08 | F-06 | Schedule check | No problems with time, duplicates, order, page count or errors |
| T-09 | F-07 | Publishing record | Only published posts are recorded, with no repeated numbers |
| T-10 | F-01 | Topic schedule | Each Tue and Fri slot in the next 8 days gets one post; the two posts in a week differ in type, with at most one news post; with fewer than 4 topics left, non-duplicate topics are added (not yet verified since the change to two a week) |
| T-11 | F-02 | Perks and events | Based on the organiser's official page; nationwide, not limited to a region or store; still valid the day after posting, with deadline and conditions; no solicitation or stock mentions in financial campaigns |
| T-12 | - | Shared quota ledger | A tool without enough quota is not used, and the generated amount is recorded (not yet verified in automated runs) |
