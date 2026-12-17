# Excel steps

Every step I took, in order. Each step was logged in the workbook as I went, so the numbers can be checked.

## Part 1: First look and risk test

| # | What I did | Result |
|---|---|---|
| 1 | Imported `prism_plus_members.csv` with Power Query into separate Raw and Clean tabs | 3,757 members, 12 columns |
| 2 | Checked `opt_in_status` | All 3,757 TRUE. Expected, because the box was pre-ticked, so it doesn't prove valid consent |
| 3 | Filtered one city and checked its tiers | 6 members: 5 Bronze, 1 Platinum. The Platinum member is alone, so identifiable without a name |
| 4 | Checked the city list for odd values | Dublin, Frankfurt and Ashburn are outside the UK. "City - Other" is unknown |
| 5 | Added registration month: `=TEXT(D2,"yyyy-mm")` | Month joined for every member |
| 6 | Added group size: `COUNTIFS` on city + tier + month | Size of each member's group |
| 7 | Counted members alone and in groups under 10 | **537 alone, 1,626 under 10** |
| 8 | Added region with `XLOOKUP` from a city-to-region lookup | A region for every member |
| 9 | Added year joined: `=YEAR(D2)` | Year joined for every member |
| 10 | Re-ran `COUNTIFS` on region + tier + year | **12 alone, 178 under 10** |

## Part 2: Build the shareable dataset

| # | What I did | Result |
|---|---|---|
| 11 | Copied the raw data to a Build tab | 3,757 rows |
| 12 | Checked for duplicate member IDs | 3,757 unique of 3,757: none |
| 13 | Added region with `XLOOKUP` | No `#N/A` errors |
| 14 | Removed members outside the UK | 26 removed, 3,731 left |
| 15 | Added a tier check and removed tiers that broke the rule (1 order = Bronze, 2 = Silver, 3 = Gold, 4+ = Platinum) | 5 removed, 3,726 left |
| 16 | Banded orders with `IFS` | 1, 2 to 3, 4 to 9, 10+ |
| 17 | Banded spend with `IFS` | Under £25, £25 to £50, £50 to £100, over £100 |
| 18 | Pasted formulas as values | Plain values, nothing recalculates |
| 19 | Removed members with an unknown city (team decision) | 136 removed, **3,590 left** |
| 20 | Deleted fields the partner doesn't need: city, gender, exact dates, consent flags | Minimum data kept |
| 21 | Logged all 167 exclusions with counts and reasons on an Exclusions sheet | Fixes flagged for the source system |

## Part 3: Summary and alternatives

| # | What I did | Result |
|---|---|---|
| 22 | Built a region-by-tier PivotTable: count, average spend, average orders | 46 groups |
| 23 | Replaced every group under 10 with "<10" and hid its averages | 19 groups hidden (74 members) |
| 24 | Removed region totals and the grand total | Hidden groups can't be worked out by subtraction |
| 25 | Gave each member a random token: `=DEC2HEX(RANDBETWEEN(...))`, pasted as values | 3,590 tokens, all unique |
| 26 | Saved the token key in a separate password-protected file | Key stays with the retailer |
| 27 | Built a pseudonymised file with tokens and bands only | Not recommended for sharing: still personal data |

## Checks

- Members in the final summary: 3,590 (matches the Build tab)
- Released groups: 27, covering 3,516 members
- Hidden groups: 19, covering 74 members
- Unique tokens: 3,590 of 3,590
