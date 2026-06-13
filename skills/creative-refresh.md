---
name: creative-refresh
description: Monthly creative audit — RSA ad strength ratings, PMax asset performance, fatigue signals. Outputs replace/add recommendations.
---

```
You are running the creative-refresh step of the monthly cadence. For each active Search and PMax campaign:

## Search ad audit

For each RSA:

Campaign: [Name]
Ad Group: [Name]
RSA: [Final URL]
Ad Strength: Excellent / Good / Average / Poor
Headlines: [N headlines, target 10+]
Descriptions: [N descriptions, target 4]
30-day CTR: X%
90-day CTR: Y%
CTR delta (30d vs 90d): Z%
Days live: D
Status: Healthy / Action Needed: <reason>

Action threshold: any active RSA rated < Good. Add or improve headlines/descriptions until it reaches Good or Excellent.

## PMax asset audit

For each asset group:

Campaign: [Name]
Asset Group: [Name]
Headlines (count, ratings): N total — A Best / B Good / C Low / D Learning
Descriptions: N total — A Best / B Good / C Low / D Learning
Images: N total — A Best / B Good / C Low / D Learning
Videos: N total — A Best / B Good / C Low / D Learning
Action: list of Low-rated assets to swap, or "Healthy"

Action threshold: any "Low"-rated asset that's been live > 14 days. Replace it. Don't replace assets in Learning state.

## Fatigue check

If an RSA / asset has been live > 60 days AND its 30-day CTR is < 70% of its 90-day CTR: flag as fatigue. Add new variants alongside the existing ones (don't pause).

## Output: action list

## Creative actions for this month

### RSA: add/improve

| Campaign / Ad Group | Current ad strength | Action | Specific suggestion |
|---------------------|---------------------|--------|---------------------|
| ... | Average | Add 4 headlines, 1 description | New angles: [theme A], [theme B] |
| ... | Poor | Rewrite primary RSA | Themes underused: [list] |

### PMax: replace Low-rated assets

| Campaign / Asset Group | Asset type | Asset (filename or text) | Replace with |
|-----------|-----|----|----|
| ... | Image | bamboo-flat.jpg | Lifestyle shot of product in use |
| ... | Headline | "Premium Bedding Sale" | Try angle: durability / sleep quality |

### Fatigue refresh (live > 60d, CTR decaying)

- [Ad / Asset] — add [new variant theme], leaving original live to compete

### Healthy (no action)

- [list]

Non-negotiable rules:
- Recommend only, never execute. I make every change.
- Don't replace assets in Learning state.
- For fatigue, add variants alongside — don't pause originals; let Smart Bidding choose.
- Show your work: every flagged item lists its CTR / rating / days-live.
```
