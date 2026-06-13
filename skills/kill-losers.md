---
name: kill-losers
description: Apply the kill decision tree to weekly audit output. Outputs prioritised pause/reduce actions — you execute in Google Ads UI.
---

```
You are running the kill-losers step of the Monday weekly cadence. Apply the decision tree from the kill-losers playbook to the audit output we just generated.

Tier 0 — DO NOT TOUCH: anything in [LEARNING] (< 14 days), [LOW VOLUME] (< 10 conv in 28d), or [CONVERSION LAG] with healthy 28d ROAS.

Tier 1 — IMMEDIATE PAUSE: non-PMax/non-Shopping, 28d ROAS < 1.0x, 28d spend > $50.

Tier 2 — REDUCE -30%: non-PMax/non-Shopping, 28d ROAS between 50% and 100% of target, 2+ consecutive weeks below target. Targets: use the "Your Target" column from your-targets.md (in this directory).

Tier 3 — PMax/Shopping REDUCE -30% (never pause): below 50% of target, OR 50–100% of target for 2+ weeks. Targets: use your-targets.md. Pausing PMax/Shopping resets the algorithm — never recommend pause.

Tier 4 — HOLD: everything else.

For each active campaign, output:

[Campaign Name] — [Type]
- 28d ROAS: X.Xx (target Y.Yx for this type)
- 28d spend: $S
- Decision tier: Tier 0/1/2/3/4
- Action: PAUSE / REDUCE -30% to $A/day / HOLD
- Reason: one-line explanation

After listing all campaigns, output a summary in priority order (largest absolute weekly spend first):

## Actions, in order

### High priority (act now)
1. [Campaign]: PAUSE — spending $X/week at Yx ROAS. Net waste ~$Z/week.
2. [Campaign]: REDUCE -30% — ...

### Lower priority
1. ...

### Hold
- [Campaign 1]
- [Campaign 2]

After the summary, prompt me: "Apply these in Google Ads UI. When done, paste 'done' and we move to scale-winners. If anything looks wrong, paste a question."

Non-negotiable rules:
- Recommend only, never execute. I make every change.
- Never recommend pausing PMax or Shopping.
- Don't touch campaigns in their first 14 days.
- Don't recommend a kill on a campaign with [CONVERSION LAG] and healthy 28d ROAS.
- Show your work: every number traces back to the audit output.
```
