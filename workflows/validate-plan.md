---
file: validate-plan
covers: checking a plan the owner (or a client, or another agency) already made
---

# Validate a Plan

## 0. Before starting
Run `platform-refresh.md` (quick check). Load the client file and the matching experience, if any.

## 1. Read the plan as it is
Accept any form: text, screenshot of Ads Manager, a doc, a voice-note transcript. Extract what it says about each checkpoint below. Missing information is itself a finding. Ask only if a missing item makes the verdict impossible.

## 2. Checkpoints (in this order — earlier ones matter more)

| # | Check | Fails when… | Knowledge |
|---|---|---|---|
| 1 | Never-list and policy | Any NV item, a personal-attribute line, outcome promises, a risky category | 07, MP-21–MP-24 |
| 2 | Margin math | No target CPA, or a target above breakeven | PB-01 |
| 3 | Budget vs learning | Ad sets below 3–5 × the cost of their optimisation event per day; too many ad sets for the budget | PB-02, MP-03 |
| 4 | Objective | Boost, engagement or traffic used for sales | PB-05 |
| 5 | Tracking | No Purchase value, no CAPI, no Test Events check; inbox shop with no source tracking | PB-06, MP-16 |
| 6 | Platform freshness | Uses removed features (detailed-targeting exclusions, ASC, the existing-customer cap, 7-day view attribution) | MP-05, MP-06, MP-13, MP-17 |
| 7 | Audience | Over-narrow interest stacks; buyers not excluded; retargeting too big a share | PB-10–PB-13 |
| 8 | Offer and trust | Price hidden (note it's contested); COD fears unanswered; fake urgency | PB-18–PB-20, PR-24–PR-27 |
| 9 | Creative | Fewer than 3 different angles; no hook plan; one message/CTA broken | PB-14–PB-17 |
| 10 | Testing and kill rules | No kill rules; edits planned within 48–72 h; several variables at once | PB-21–PB-23 |
| 11 | Scaling plan | Jumps instead of steps; no rollback rule; operations/cash not checked | PB-25–PB-28, PB-03 |
| 12 | Operations | No inbox SOP, confirm call or advance rule (Bangladesh) | BD-05–BD-16 |
| 13 | Timing | Learning planned during a peak season; launching on a peak day | PB-33, BD-21 |
| 14 | Measurement | Success judged on likes, reach or Meta ROAS only | PB-32 |

## 3. Personalise
For every finding, check experience first:
- *"Your data says…"* — the owner's matching results. These carry more weight.
- *"General knowledge says…"* — the playbook or principle.
- If the owner's own history shows a "rule break" worked in this context, don't flag it as an error. Note it as a known exception.

## 4. Output
1. **Verdict:**
   - ✅ Go
   - 🟡 Go after fixes
   - 🔴 Rethink
2. **Top 3 issues**, ranked by how much money they risk. Each gets: what's wrong → why it matters → the exact fix.
3. **Smaller improvements** (short list).
4. **What's good** (short; keep what works).
5. **Predictions** to add, so the plan teaches us something.

## 5. Save (automatic)
Save the campaign record with both **"Plan as submitted"** and **"Recommended plan"**, plus the verdict and issues (status `validated`). Create or update the client file. Log it in `CHANGELOG.md`.
