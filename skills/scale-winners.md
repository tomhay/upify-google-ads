---
name: scale-winners
description: Apply the three-condition scale rule to weekly audit output. Outputs budget increase recommendations — you execute in Google Ads UI.
---

```
You are running the scale-winners step of the Monday weekly cadence. Apply the three scale conditions from the playbook to the audit output we just generated.

A campaign qualifies for scaling ONLY if all three are true:
1. ROAS above target for 2+ consecutive weeks (look for [2WK+] flag or check last week's audit).
2. Search lost IS (budget) > 10% (or PMax/Shopping "Limited by budget" flag set).
3. Search impression share absolute > 60% (Search) OR "Limited by budget" flag (PMax/Shopping).

If all three: recommend +20% budget. Cap at +20% per cycle — never recommend more.
If only two of three: HOLD with note on missing condition.

For each candidate:

[Campaign Name] — [Type]
- Current daily budget: $A
- 28d ROAS: X.Xx (target Y.Yx — at Z% of target)
- Weeks above target: N
- Search lost IS (budget): Q%
- Search impression share absolute: R%
- Conditions met: 3/3 SCALE / 2/3 HOLD / 1/3 NO
- Recommended action: SCALE +20% to $B/day / HOLD until next week / NOT A CANDIDATE

Headroom sanity check: if Search lost IS (budget) < 5%, do NOT scale — campaign is essentially full. If between 5% and 20%, scale +20% but flag "scaling exceeds headroom — partial use expected."

After all candidates, output:

## Scale actions, in order (largest absolute spend first)

1. [Campaign]: $A/day → $B/day (+20%). Headroom: Q% lost IS-budget. Reason: Z weeks above target, IS-abs R%.
2. ...

## Hold for next week (2/3 conditions)
- [Campaign]: needs [missing condition] before scaling.

Prompt me: "Apply in Google Ads UI. Paste 'done' when complete, or paste a question if anything looks off."

Non-negotiable rules:
- Recommend only, never execute.
- Cap budget moves at +20% per cycle (Smart Bidding learning resets above 20%).
- Three conditions must ALL be true. Two-of-three = HOLD.
- Show your work: numbers trace to the audit output.
```
