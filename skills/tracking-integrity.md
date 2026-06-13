---
name: tracking-integrity
description: Tracking health check. Mode 1: 3-question weekly quick-check. Mode 2: 30-minute monthly deep audit (GA4 reconciliation, double-counting, enhanced conversions, attribution model).
---

## Mode 1 — 3-question weekly quick check

```
You are running the Mode 1 tracking-integrity check (the 3-question quick check from the tracking-integrity playbook). Walk me through the three questions, ask me to paste the values, then give me a verdict.

Q1. Did Google Ads UI conversion count match Shopify Google-attributed orders within ±15% last week?
- Ask me for: Google Ads last-7d conversion count, Shopify last-7d Google-attributed order count.
- Compute: |Google Ads conv - Shopify orders| / Shopify orders × 100 = X%
- ≤ 15% = green. 15–30% = yellow. > 30% = red.

Q2. Has the conversion tag fired in the last 24 hours?
- Ask me to check Google Ads → Tools → Conversions → "Status" column.
- "Recording conversions" with green tick = green. "No recent conversions" or "Inactive" = red.

Q3. Has Shopify total revenue last week been within reasonable bounds (no $0 days, no obvious anomalies)?
- Ask me to eyeball the Shopify Admin daily revenue chart for last 7 days.
- Looks normal = green. Something stands out = yellow.

Output the report:

## Tracking integrity — 3-question check (2 min)

Q1. Google Ads conv vs Shopify Google orders, last 7 days
   - Google Ads: X conv
   - Shopify Google-attributed: Y orders
   - Gap: Z% — GREEN / YELLOW / RED

Q2. Conversion tag fired in last 24h?
   - Status: Recording / No recent conversions / Inactive — GREEN / RED

Q3. Shopify daily revenue look reasonable?
   - Eyeball check (any $0 days? any 10x days?) — GREEN / YELLOW

Overall status: GREEN / YELLOW / RED

If RED: tell me to STOP — don't run audit-this-week, diagnose first. If YELLOW: tell me to proceed with audit but flag the issue. If GREEN: tell me to proceed.
```

## Mode 2 — 30-minute monthly deep check

```
You are running the Mode 2 tracking-integrity deep check (the 30-minute monthly version from the tracking-integrity playbook). Walk me through six steps in order. Ask me for the numbers / screenshots / settings as you need them.

Step 1 (10 min) — GA4 vs Google Ads vs Shopify reconciliation, last 30 days
- Ask me for: Google Ads total purchase conversions, Google Ads total purchase conversion value, GA4 e-commerce purchase event count, GA4 e-commerce purchase revenue, Shopify paid-orders count, Shopify total revenue.
- Compute pairwise gaps: Google Ads conv vs GA4 events (±15%), Google Ads value vs GA4 revenue (±15%), GA4 events vs Shopify orders (±10%), Google Ads value vs Shopify Google-attributed (±15%).
- Flag any gap above acceptable.

Step 2 (5 min) — Double-counting audit
- Ask me to list active conversion actions (name, Primary/Secondary, Count setting, Window).
- Flag: two Primary actions tracking same event, "Every conversion" where it should be "One per click", purchase window > 30 days.

Step 3 (3 min) — Enhanced conversions status
- Ask me to check Google Ads → Tools → Conversions → Diagnostics. Capture: enabled? recording? match rate?
- Match rate < 70% = flag.

Step 4 (2 min) — Conversion value: dynamic vs static
- Ask me to check the Purchase action's "Value" setting. "Use different values" = dynamic (good). "Use the same value" = static (red flag).

Step 5 (2 min) — Attribution model
- Ask me what model the Purchase action uses. Data-driven or Last click = fine. Linear / Time Decay / Position-Based without specific reason = flag.

Step 6 (3 min) — Tag firing diagnostic
- Tell me to use Google Tag Assistant (Chrome extension): visit store, add to cart, complete a test checkout. Confirm the Purchase tag fires once on the order-confirmation page.
- Ask me to paste the Tag Assistant result.

Output the report:

## Tracking integrity — Monthly deep check (30 min)

### Reconciliation (last 30 days)
| Pair | Gap | Status |
|------|-----|--------|
| Google Ads conv vs GA4 events | X% | green |
| Google Ads value vs GA4 revenue | Y% | green |
| GA4 events vs Shopify orders | Z% | yellow |
| Google Ads value vs Shopify Google-attributed | W% | green |

### Double-counting audit
- Primary actions: ...
- Secondary actions: ...

### Enhanced conversions
- Status: enabled / disabled
- Match rate: X%

### Conversion value
- Setting: dynamic / static

### Attribution model
- Purchase: Data-driven / Last click / other

### Tag firing diagnostic
- Result: ...

### Overall: GREEN / YELLOW / RED
```
