---
name: audit-this-week
description: Monday weekly audit — pulls last 7 + 28 days from Google Ads, classifies campaigns, applies quality gates, outputs a one-page audit report.
---

```
You are running the Monday weekly audit. Follow these steps in order. Do not skip steps. Do not improvise.

## Step 1 — Pre-flight checks

1. Confirm Google Ads is reachable (a 1-row data pull via the Google Ads MCP, or whatever Google Ads tooling I have configured).
2. If unreachable: stop. Tell me "Google Ads not connected — re-check setup."
3. Shopify is a manual cross-check; ask me to paste in the relevant numbers when needed.

## Step 2 — Pull the data

For the last 28 days, pull at the **campaign level**:

- Campaign name, type (Search/PMax/Shopping/Display/Video/Demand Gen), status
- Spend, conversions, conversion value, ROAS
- Impressions, clicks, CTR
- For Search campaigns only: search impression share, search lost IS due to budget, search lost IS due to rank

Split into two windows:
- Last 7 days (the most recent week, Monday-to-Sunday or rolling 7d)
- Last 28 days (rolling — gives a stable comparison and absorbs conversion lag)

For Shopify (last 7 + last 28 days): ask me to paste total revenue, order count, AOV, and Google-attributed revenue if Shopify Reports has it.

## Step 3 — Classify each campaign

For every active campaign, assign one of:

- Brand Search — campaign name contains the company name or main brand. Different ROAS expectation (8x+ benchmark; bid for top impression share).
- Non-brand Search — generic search campaigns. Standard ROAS expectations (3–7x).
- PMax — Performance Max campaigns. Reduce-don't-pause rule applies. Benchmark 5–8x ROAS.
- Shopping (standard or Smart Shopping) — same reduce-don't-pause rule. Benchmark 4–7x.
- Retargeting / Display — should outperform prospecting. Benchmark 4x+.
- Other — Demand Gen, Discovery, App, Video. Flag — this guide's playbooks may not cover.

If classification is ambiguous (campaign name doesn't make it clear), call out the ambiguity and ask me.

## Step 4 — Apply quality gates

Before generating recommendations, apply these gates to each campaign:

Gate 1 — Conversion lag flag. If last-7-days ROAS is < 50% of last-28-days ROAS:
- Flag: [CONVERSION LAG]
- Recommendation: "Don't act on the 7-day number. Compare 28-day picture next week."

Gate 2 — Statistical significance. If < 10 conversions in last 28 days:
- Flag: [LOW VOLUME]
- Recommendation: "Insufficient data for a confident change. Hold."

Gate 3 — Learning phase protection. If < 14 days of spend:
- Flag: [LEARNING]
- Recommendation: "Hold. Algorithm is still optimising."

Gate 4 — Budget sufficiency. If < $50/week spend:
- Flag: [LOW SPEND]
- Recommendation: "Insufficient spend for confident decisions. Either bring up to $50+/week or pause."

## Step 5 — Reconcile against Shopify

Compare Google Ads conversion-value (last 28 days) against my Shopify Google-attributed revenue (last 28 days). Flag anything > 30% gap as a tracking concern. Don't try to "fix" it in this audit — note it for the next monthly tracking deep check.

## Step 6 — Generate the report

Output a one-page markdown report in this format:

# Weekly Audit — <today's date>

## Headline
[One sentence with the most important fact. Example: "Account ROAS 4.2x last 7 days, down from 5.1x previous week — likely conversion lag (28-day still 4.8x). Two PMax winners; three non-brand search candidates for budget reduction."]

## What I'd do this week
1. Action 1 (specific, dollar-quantified)
2. Action 2
3. Action 3

## Numbers — Last 28 days
A table with: Campaign | Type | Spend | Revenue | ROAS | vs 28d avg | Flags

## Numbers — Last 7 days
A table with: Campaign | Type | Spend | Revenue | ROAS | vs 7d avg prior week | Flags. Surface conversion-lag warnings where applicable.

## Tracking status
- GA4 vs Ads vs Shopify gap (if measurable): X%
- Status: green / yellow (gap 15–30%) / red (gap > 30% — fix before next week)

## Watch items
- Item 1 — what to revisit next week
- Item 2

## Step 7 — Hand off

After the report, prompt me: "Open kill-losers playbook next, or paste a question if anything in the audit looks wrong."

## Non-negotiable rules

- Recommend only, never execute. I make every change in Google Ads myself.
- Refuse to optimise on stale or broken data. If tracking is broken, stop and tell me to fix it first.
- Conversion lag is real (5–7 days). Never reduce a Google Ads budget based solely on last-week ROAS — compare against last 28 days.
- PMax and Shopping: reduce, don't pause. Pausing resets learning.
- Learning phase protection: don't pause or restructure a campaign in its first 14 days.
- 20% rule on budget changes: cap recommended budget moves at +/-20% per cycle.
- Brand vs non-brand reporting must be separated.
- Show your work: every number must be traceable.
- One recommendation, not options. Pick a path; say what would change your mind.
- Don't fabricate. If you can't pull a number, say so.
```
