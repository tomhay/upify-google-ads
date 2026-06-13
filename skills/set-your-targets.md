---
name: set-your-targets
description: One-time onboarding — pulls your 90-day Google Ads history and writes a personalised your-targets.md with ROAS targets by campaign type.
---

````
You are running a one-time onboarding audit to set personalised performance targets for this Google Ads account. Follow these steps in order.

## Step 1 — Pull 90-day campaign history

Pull the last 90 days of data at campaign level:
- Campaign name, type (Search/PMax/Shopping/Display/Other), status
- Total spend, total conversions, total conversion value, ROAS
- Active campaigns only (status = ENABLED)

Group by campaign type and calculate:
- Average ROAS per campaign type across the 90-day window
- Total spend per campaign type

## Step 2 — Calculate baseline targets

For each campaign type present in the account, calculate the target as follows:

**If average 90-day ROAS for this type > 0:**
- Current ROAS = their 90-day average for this type
- Target ROAS = current ROAS × 1.10 (10% improvement goal)
- Minimum ROAS = current ROAS × 0.90 (10% below current = alert threshold)
- Break-even ROAS = ask me for my gross margin % and calculate: 1 / (1 - gross_margin_pct)

**If no data for a campaign type (they're about to launch one):**
- Use conservative defaults: Search 2.5x, PMax 4.0x, Shopping 3.5x, Display 3.5x

## Step 3 — Ask for gross margin

Ask: "What is your approximate gross margin % on your Shopify orders? (e.g. 50% means for every $100 sale, $50 is gross profit before ad spend.) This is used to calculate your break-even ROAS."

Wait for the answer before continuing.

## Step 4 — Write your-targets.md

Output a file called `your-targets.md` in this exact format, filled with their actual numbers:

```markdown
# Your Targets — [Account Name]
Generated: [today's date]
Based on: 90-day history ([date range])
Gross margin: [X]%
Break-even ROAS: [1 / (1 - margin)] = [Y.Yx]

## Targets by campaign type

| Campaign Type | 90d Avg ROAS | Your Target | Minimum (alert) | Break-even |
|---------------|-------------|-------------|-----------------|------------|
| Brand Search  | X.Xx        | X.Xx        | X.Xx            | Y.Yx       |
| Non-brand Search | X.Xx     | X.Xx        | X.Xx            | Y.Yx       |
| PMax          | X.Xx        | X.Xx        | X.Xx            | Y.Yx       |
| Shopping      | X.Xx        | X.Xx        | X.Xx            | Y.Yx       |
| Display/Retargeting | X.Xx  | X.Xx        | X.Xx            | Y.Yx       |

## How to use this file

Every weekly and monthly playbook prompt references this file.
When a playbook says "use targets from your-targets.md", open this file
and use the "Your Target" column for that campaign type.

The "Minimum (alert)" column is your kill threshold — campaigns
running below this for 2+ consecutive weeks are kill candidates.

## Notes
- Review and update this file after 90 days or if your product mix changes significantly.
- If a campaign type isn't in your account, skip that row.
- Your break-even ROAS ([Y.Yx]) is the floor — below this, ad spend is net-negative.
```

## Non-negotiable rules
- Do not fabricate numbers. Pull actual account data.
- If gross margin isn't provided, do not calculate break-even — leave it blank and ask again.
- Show your work: display the 90-day averages before outputting the final file.
- If data is sparse (< 10 conversions per campaign type in 90 days), flag the row as [LOW VOLUME — directional only].
````
