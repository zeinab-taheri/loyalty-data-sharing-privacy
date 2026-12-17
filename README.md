# Can we share it? Making loyalty member data safe for a marketing partner

**Question:** A retailer wanted to share its loyalty members' data with an external marketing partner for a joint campaign. Could it do that safely, and what would have to be true first?

**Answer:** Yes, but only as group totals. Never as member records.

**My role:** Data lead in a team of four. I built and tested the dataset in Excel, measured the risk of identifying people, and produced the summary the team recommended for sharing. The legal analysis was a team effort.

**Context:** Two-day team project in the iO-Sphere Data Analytics Skills Bootcamp (November 2026), based on Prism, a simulated UK retailer, and its loyalty programme, Prism+.

---

## The problem

The file held 3,757 loyalty members. It had no names, so at first glance it looked anonymous. It wasn't.

- **537 members** were the only person in the file with their combination of city, tier and month joined. Anyone who knew them could find their record.
- In one city there were six members, and only one of them was Platinum tier. That person could be identified without a name.
- Every member had "opted in", but the box was pre-ticked and named no partner. That consent could not support sharing member records with a third party.
- Some locations were not real home addresses. Dublin, Frankfurt and Ashburn sat outside the UK (two are known data-centre locations), and 136 members had an unknown city.

## What I did

**1. Checked the file before trusting it**
- 3,757 unique member IDs, with no duplicates
- Mapped every city to a UK region with XLOOKUP

**2. Removed 167 records I could not trust, and logged why**

| Excluded | Members | Reason |
|---|---|---|
| Outside the UK | 26 | City looks server-based, and the campaign is UK-only |
| Unknown city | 136 | Location can't be confirmed |
| Tier but no purchases | 3 | No way to explain how they got a tier |
| Tier doesn't match purchases | 2 | Breaks the tier rule (1 order = Bronze, up to 4+ = Platinum) |
| **Total** | **167** | **3,757 down to 3,590** |

**3. Generalised the details**
- City became region
- Exact join date became year joined
- Exact spend and order counts became bands (for example, spend under £25, £25 to £50)

**4. Re-tested the risk**

![Re-identification risk before and after](images/re_identification_risk.png)

| Grouping | Members alone | Members in groups under 10 |
|---|---|---|
| City + tier + month joined | 537 | 1,626 |
| Region + tier + year joined | 12 | 178 |

Generalising cut the number of members who could be singled out by 98%.

**5. Built the summary and hid small groups**
- 46 region-by-tier groups, with member count, average spend and average orders
- Hid every group with fewer than 10 members (19 groups, 74 members)
- Removed totals, so the hidden numbers can't be worked out by subtraction

**6. Tested pseudonymisation as an alternative**
- Replaced each member ID with a random token and stored the key in a separate password-protected file
- Conclusion: pseudonymised data is still personal data under UK law, so this file was **not** recommended for sharing

## The result

[`data/safe_summary.csv`](data/safe_summary.csv) is the shareable output: 27 groups released, 19 hidden, and **3,516 of 3,590 members (98%) still counted in the released figures**.

| Region | Tier | Members | Avg spend | Avg orders |
|---|---|---|---|---|
| London | Bronze | 1,278 | £25.89 | 1.0 |
| London | Platinum | 69 | £172.00 | 7.6 |
| West Midlands | Platinum | 25 | £109.96 | 5.0 |
| East Midlands | Gold | <10 | hidden | hidden |

*Excerpt. Full table in the CSV.*

## The recommendation

Share region-by-tier totals only, on these conditions:

- A data sharing agreement for one named campaign
- Groups under 10 stay hidden, with no totals that could reveal them
- Secure transfer to named people, never email
- The partner deletes the data after the campaign
- Any member-level use needs fresh consent: an unticked box that names the partner

## The challenge to our answer

Our coach pushed back on the recommendation: if the original consent wasn't fit for purpose, should the data be used at all, even as totals? It's a fair point. Aggregation cuts the risk of identifying people, but it doesn't fix weak consent. The safest route would be to ask members for fresh consent first, and treat the summary as a fallback that still needs the retailer's own sign-off.

## What I learned

- "No names" doesn't mean anonymous. Combinations of ordinary fields can point to one person.
- Reducing re-identification risk and having a lawful basis are two separate questions. Both need an answer.
- You can cut the risk sharply and still keep most of the business value.
- Logging every exclusion and step makes the work easy to check and defend.

## Tools

Excel (Power Query, XLOOKUP, COUNTIFS, IFS, PivotTables, RANDBETWEEN/DEC2HEX for tokens), UK data protection principles.

## Repository contents

| Path | What it is |
|---|---|
| `data/safe_summary.csv` | The final shareable summary (small groups hidden) |
| `method/excel_steps.md` | Every step I took in Excel, with formulas |
| `images/` | Re-identification risk chart |

**Data note:** this repo contains no member-level data, IDs or tokens. It follows the same rule the project recommends.

## Sources

- ICO, [Data sharing: a code of practice](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/data-sharing-a-code-of-practice/)
- ICO, [Anonymisation and pseudonymisation guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/anonymisation/about-this-guidance/)
- [UK GDPR, Article 4 (definitions) and Article 5 (principles)](https://www.legislation.gov.uk/eur/2016/679/contents)

---

*Simulated business scenario from the iO-Sphere Data Analytics Skills Bootcamp. Prism and its data are not a real company or real customers.*
