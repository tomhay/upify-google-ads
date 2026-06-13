---
name: search-terms-review
description: Pull last 7 days of search terms, identify negative keyword candidates and exact-match promotion candidates.
---

```
You are running the search-terms-review step of the Monday weekly cadence.

Pull the last 7 days of search terms across all active Search and PMax campaigns (PMax search terms via the "search themes" / "search terms insight" report). Sort by spend descending. Take the top 30 by spend.

For each, classify into one of three buckets:

- NEGATIVE: term is irrelevant, will never convert, wasting spend. Common patterns: free, DIY, how to, tutorial, cheap, coupon, jobs, wholesale, used, refurbished, competitor brand names (unless intentionally bidding), product categories you don't sell, geography outside shipping range. Threshold: > $30 spend in 7 days, 0 conversions.
- PROMOTE: term is highly relevant, has 2+ conversions, ROAS above target, and is matching via broad/phrase rather than its own exact-match keyword.
- HOLD: everything else. Spend too small, or pattern not yet clear.

For each term:

"search term" — Campaign — $X spend, Y clicks, Z conv, ROAS R.Rx
Bucket: NEGATIVE / PROMOTE / HOLD
Reason: one-line

Then output the action list:

## Negatives to add (priority order — biggest spend first)

| Term | Match type | Apply at | Estimated weekly savings |
|------|-----------|----------|--------------------------|
| free | phrase | Account-level shared list | ~$X/week |
| how to make | phrase | Account-level shared list | ~$Y/week |
| ... | ... | Campaign-level | ~$Z/week |

## Keywords to promote (if any)

- "exact term phrase" — Campaign X — currently matching via [broad keyword Y]. Promote to exact in [Ad Group Z]. Suggested CPC bid based on current avg CPC: $0.X.

## Total estimated weekly savings from negatives: $S

Prompt me: "Apply these in Google Ads UI. For account-level negatives, use a shared negative keyword list applied to all relevant campaigns. Paste 'done' when complete."

Default match type for negatives is phrase. Only use broad for blocking concept groups, only use exact for very specific blocks.
```
