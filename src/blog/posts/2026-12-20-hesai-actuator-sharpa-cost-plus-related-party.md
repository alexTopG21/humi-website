---
title: "Reading Hesai's Actuator Revenue: Sharpa Cost-Plus Margins Rise from 40–50% to 70–80%"
date: 2026-12-20
description: "We examine LiDAR maker Hesai's robot actuator revenue through its cost-plus contract with related party Sharpa and its 2026 SEC filings, and outline the caveats behind the numbers."
translation: /ja/blog/hesai-actuator-sharpa-cost-plus-related-party/
templateEngineOverride: md
---

## Introduction

This article looks at the humanoid joint actuator business of Hesai (禾賽科技), a maker of LiDAR (sensors that measure distance to surroundings using lasers). It is often discussed in the context of rising humanoid demand. Here, we focus on how revenue and margins are actually determined, based on what the filings disclose.

The primary sources are the SEC (U.S. Securities and Exchange Commission) Form 6-K filings from March to November 2026, and the third-quarter results published on November 10. The analysis includes the author's estimates. We keep what the documents say separate from what we infer from them.

## Joint Actuators and Hesai's Position

A humanoid joint typically uses a module that integrates a motor, a reducer, and an encoder that measures position and angle. This is called a joint actuator. Sourcing it as a module reduces the assembly and tuning work compared with buying individual parts.

Hesai is fundamentally a LiDAR company. According to its third-quarter 2026 results materials, shipments in the quarter were as follows:

- LiDAR: 729,673 units
- Robotic actuation modules: 23,405 units (35,295 cumulative)

The company states that actuation modules typically account for more than 50% of a humanoid robot's bill-of-materials (BOM) cost. This is the company's own framing, and we have not found any independent verification. Still, if this premise holds, who assembles the joints shapes the economics of the robot.

## The Third-Quarter Numbers

The key figures are as follows:

- Revenue: RMB 1,068.3 million (RMB 1.0683 billion)
- Net income: RMB 80.8 million, down 68.5% from RMB 256.2 million a year earlier
- Company-wide gross margin: 41%
- Strategic growth initiatives (SGI, which includes actuation) revenue: RMB 91.0 million, up 101% quarter over quarter

In the quarter when SGI revenue doubled, company-wide net income fell to less than a third of the prior year's level. The materials alone do not allow us to separate the causes of the decline. Still, the picture is not one where growth in a new business automatically lifts company-wide profit.

Reports indicate that SGI's full-year 2026 guidance was raised in August from RMB 100 million to RMB 200–300 million, and was maintained in the November results.

## Related-Party Transactions with Sharpa

### The Contract Framework

On March 25, 2026, Hesai entered into a product supply framework agreement with Sharpa (シャーパ). It covers LiDAR products and robotic actuators, with a term from March 25 to December 31, 2026. According to the disclosures, Sharpa is a connected person because a co-founder holds a majority of its voting rights. The transactions are therefore disclosed as continuing connected transactions under Hong Kong listing rules.

### Pricing Is Set by a Formula, Not the Market

Pricing is cost-plus: a fixed profit margin is added on top of manufacturing cost. The stated rationale is that actuators are highly customized and there are few comparable products on the market.

The markup benchmark is the median of the interquartile range of cost-plus markups for comparable companies identified in a transfer pricing analysis report, using a weighted average over the past three years. In other words, the benchmark is the midpoint of profit margins at companies in similar businesses.

If pricing is set by formula, then higher volume does not bring in market supply-and-demand swings. Conversely, the margin itself can be changed through contract revisions. And it was.

### The July 31, 2026 Revision

There are two main points in the revised contract:

1. The annual transaction cap for 2026 was raised from RMB 100 million to RMB 300 million
2. The cost-plus markup for actuators was raised from roughly 40–50% to roughly 70–80%

The stated reason was that R&D expenses for robotic actuators rose by about 29.9% quarter over quarter in the second quarter of 2026.

This explanation has points that are hard to verify. The materials do not indicate how much of the increase in R&D costs should be reflected in product cost or price. Nor do they explain how a one-quarter rise in costs connects to a roughly 30-percentage-point increase in the margin level itself. Whether this is "fair compensation" or "a markup" cannot be determined from these documents alone.

### Markup Rate Is Not Gross Margin

Let's align the units here. The cost-plus markup is the increase over cost, while gross margin is profit as a share of price. Simple arithmetic gives:

- Markup of 40–50%: gross margin of about 29–33% (40/140 to 50/150)
- Markup of 70–80%: gross margin of about 41–44% (70/170 to 80/180)

This is simply a conversion of the contractual markup. Actual results depend on how cost is defined (for example, how much R&D and overhead are included). The result is close to the company-wide gross margin of 41%, but the definitions may differ, and no conclusion can be drawn from that similarity.

## Caveats When Reading the Numbers

### 1. Relationship Between Related-Party Revenue and SGI (Author's Estimate)

The third-quarter income statement table shows related-party revenue of RMB 90,323 thousand for the three months and RMB 135,266 thousand for the nine months. SGI revenue for the third quarter was RMB 91.0 million, so the two are roughly the same size. This suggests that most SGI revenue may come from related parties. However, the table does not state this. Related-party revenue may also include LiDAR. Before citing this, the full filing needs to be checked.

The same table allows a further calculation. Subtracting the third quarter from the nine-month figure gives related-party revenue of about RMB 44.94 million for the first and second quarters.

- Sharpa's disclosure gives about RMB 42 million for March 25 to June 30 (including LiDAR). The periods differ, so near values are not necessarily the same figure.
- Against the RMB 300 million transaction cap, nine-month related-party revenue of about RMB 135 million leaves roughly RMB 165 million. However, the period covered by related-party revenue and the period covered by the cap (from March 25 onward) do not fully match, so this is only a rough guide.

If the latter is used as a rough guide, then sustaining a similar level of transactions in the fourth quarter would keep the total within the cap. The contract expires at the end of 2026, so the terms for next year become the next point of focus.

### 2. Inconsistencies in Names and Figures

We found the following discrepancies across the documents:

- The third-quarter results materials label the new revenue source "Kosmo," while the earnings call transcript uses "Cosmo." We have not confirmed the correct name.
- One transcript summary states that SGI revenue "reached 135 million RMB cumulatively, exceeding the full-year target." This contradicts the full-year guidance (RMB 200–300 million). The figure is also close to the nine-month related-party revenue above (about RMB 135.27 million). SGI and related-party figures may have been confused, but we could not confirm this.
- One article gives first-half actuation revenue as "the first RMB 45 million." This is close to the first- and second-quarter related-party revenue difference (about RMB 44.94 million), but we have not confirmed why they match.

The documents mix different scopes of figures: whether LiDAR is included, whether the figure covers actuators only, related parties only, or SGI. The key is not to compare them using the same term "actuation revenue."

### 3. Reliance on Company Statements

The claims that actuators exceed 50% of BOM cost, the cumulative shipment count, and the "for humanoid robots" use case all rest on the company's own explanations. We could not confirm from the documents we reviewed which robots carry how many of Hesai's actuators.

## Implications for Japan

The following is the author's reasoning based on the documents. It is not a fact stated in the documents.

### Reducer and Motor Makers

A LiDAR sensor company has moved into integrating joint modules. If the company's claim that joints account for more than half of BOM cost is correct, module suppliers that combine motors and reducers could capture value that standalone component makers might otherwise have received. For Japanese component makers, the choices are to remain as standalone suppliers or to be built into part of a module. However, the documents we reviewed do not show where the reducers and motors used in Hesai's modules are sourced.

### Cost Definition Determines Revenue

In a cost-plus contract, the scope of cost (how much R&D is included) and the markup rate translate directly into revenue. Japanese component makers that supply dedicated parts to specific customers could face a similar contract structure. In that case, the definition of cost and the review clauses become critical.

### How to Read Actuator Revenue

It is risky to read growth in actuator revenue directly as an expansion of external market demand. If revenue is concentrated in specific related parties and prices are set by contract formula, quarterly growth will depend heavily on contract caps, volumes, and margin revisions. Three metrics are worth watching: the share of revenue from external customers, standalone actuator revenue, and the margin in the next contract.

## Items to Verify Going Forward

- Check the breakdown of LiDAR and actuators within related-party revenue in the full filings
- Confirm how SGI revenue corresponds to related-party revenue
- Track how the cap and margin are updated after the contract expires at the end of 2026
- Confirm whether actuator revenue from external customers will be disclosed

## Summary

- Hesai supplies humanoid joint actuators alongside LiDAR
- The Sharpa transactions are related-party dealings, with prices set by a cost-plus formula
- The July 2026 revision raised the transaction cap to RMB 300 million and the cost-plus markup from roughly 40–50% to roughly 70–80% (equivalent to a gross margin of about 29–33% rising to about 41–44%)
- Judging from the table, most third-quarter SGI revenue may come from related parties (author's estimate)
- Names and figure scopes are inconsistent across documents, so citations require checking against the full filings
- Actuator business figures may be shaped more by contract formulas and customer concentration than by market demand

## Sources

- [Hesai Group - Form 6-K (Q3 2026 results, SEC)](https://www.sec.gov/Archives/edgar/data/0001861737/000110465926125142/tm2629463d1_ex99-1.htm)
- [Hesai Group Reports Third Quarter 2026 Unaudited Financial Results (Yahoo Finance)](https://finance.yahoo.com/technology/ai/articles/hesai-group-reports-third-quarter-083000117.html)
- [Earnings call transcript: Hesai posts record Q3 2026 revenue as robotics gains traction (Investing.com)](https://www.investing.com/news/transcripts/earnings-call-transcript-hesai-posts-record-q3-2026-revenue-as-robotics-gains-traction-93CH-5015371)
- [Hesai Group - Form 6-K (2026, SEC)](https://www.sec.gov/Archives/edgar/data/0001861737/000110465926098050/tm2623467d1_ex99-1.htm)
- [Form 6-K for Hesai Group filed 03/25/2026 (Hesai Investor Relations)](https://investor.hesaitech.com/static-files/6818458c-66de-430d-a6b8-cec395b6f55b)
- [Hesai Sets Connected-Party Supply Deal With Sharpa for LiDAR and Robotics (The Globe and Mail)](https://www.theglobeandmail.com/investing/markets/markets-news/Tipranks/982892/hesai-sets-connected-party-supply-deal-with-sharpa-for-lidar-and-robotics/)
- [Hesai Group - Form 6-K (2026, SEC)](https://www.sec.gov/Archives/edgar/data/1861737/000110465926041786/tm2611481d2_ex99-1.htm)
- [Form 6-K (2026, SEC, ex99-3)](https://www.sec.gov/Archives/edgar/data/0001861737/000110465926089024/tm2621807d1_ex99-3.htm)
- [Hesai lifts 2026 Sharpa supply deal annual cap to RMB 300 million (Webull)](https://www.webull.ca/news-detail/15321966922785792)
- [Form 6-K (2026, SEC, ex99-2)](https://www.sec.gov/Archives/edgar/data/0001861737/000110465926089024/tm2621807d1_ex99-2.htm)
- [Humanoid Robot Actuator Supply Moves In-House (drillr)](https://drillr.ai/article/hsai-hesai-xpeng-xpev-build-humanoid-robot-joints-house-2026)
