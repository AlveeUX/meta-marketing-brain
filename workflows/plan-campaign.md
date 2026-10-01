---
file: plan-campaign
covers: building a campaign plan from the owner's brief
---

# Plan a Campaign

## 0. Before starting
- Run `platform-refresh.md` (quick check).
- If the client exists, read `experience/clients/<client>.md`. Read the matching lessons in `experience/learnings.md` and the numbers in `experience/benchmarks-observed.md`.

## 1. Get only the essentials (ask in one message, max 5 questions)
Skip anything already in the client file or the brief.
1. Product(s), selling price, product cost
2. Market (Bangladesh / country) and how people buy: inbox, website, or lead form
3. Monthly or daily ad budget
4. Delivery: who pays, RTO rate if known (Bangladesh)
5. Goal for this campaign (first sales, scale, launch, season)

If the owner wants a plan immediately, make reasonable assumptions, label them, and continue.

## 2. Check viability
- Margin math (PB-01): contribution → breakeven CPA → target CPA.
- Budget floor (PB-02): can the budget fund at least one ad set at 3–5 × the cost of its **optimisation event** per day (purchases → target CPA; messaging → cost per conversation)? If not, say so plainly and suggest the smallest viable setup (one broad ad set, conversation-optimised inbox funnel, weekend retargeting push).
- Operations and cash (PB-03).
- NEVER list and policy (07): is the product or claim risky?

## 3. Build the plan

| Part | What to decide | Draw on |
|---|---|---|
| Objective and destination | Sales / messaging / leads | PB-05, MP-10, MP-11 |
| Structure | Test campaign (ABO) + later scaling; number of ad sets | PB-21, PB-02, PB-29 |
| Audience | Broad + Advantage+ audience, buyer exclusions, small retargeting | PB-10–PB-13, MP-12–MP-14 |
| Offer | Price shown, risk reversal, stage-based offers | PR-24–PR-27, PB-18, PB-19, BD-02 |
| Creative | 3 angles × 1–2 hooks, formats, a short brief per creative | PB-14–PB-17, 09-library |
| Copy | First lines, structure (PAS/AIDA/trust-first), language | PR-17–PR-21, 09-library |
| Tracking | Checklist; inbox-only alternative | PB-06, MP-16, MP-18 |
| Kill rules | Filled with this campaign's numbers | PB-22 |
| Scaling path | Readiness conditions, step size, rollback | PB-25–PB-28 |
| Operations | Inbox SOP, confirm calls, advance rule, courier | BD-05–BD-16 (Bangladesh) or GL-01 |
| Timing | Season, launch day, first review date | PB-33, BD-21 |
| Predictions | 1–3 things we expect, incl. one open question to test | `experience/open-questions.md` |

## 4. Personalise
- Where the owner has a **pattern or proven** lesson in a matching context, use it and say so: *"Across your three home-textile campaigns, UGC videos had the lowest cost per delivered order, so two of the three test ads are UGC."*
- An **observation** (1–2 results) is an "early sign". Mention it, maybe include it as a test, but don't let it override the playbook.
- Where a pattern contradicts the playbook, follow the pattern for that context and mention the difference in one line.
- Check the client file for client-level defaults.
- Where there's no experience, use the playbook default and mark it "first test for you".

## 5. Output (plain language)
1. **One-paragraph summary:** what we'll run, the budget, and what success looks like in 7 and 30 days.
2. **The numbers:** target CPA, budget per ad set, kill rules.
3. **Setup:** campaigns, ad sets, ads (with names).
4. **Creative brief:** 3 angles, hooks, formats, and the first lines of copy.
5. **Pre-launch checklist:** short, only the relevant lines.
6. **Predictions.**
7. **Risks**, and what we don't know yet.

No book references unless asked.

## 6. Save (automatic)
- Create `experience/campaigns/<YYYY-MM>-<client>-<name>.md` from the campaign template, with status `planned`, the plan and the predictions.
- Create or update `experience/clients/<client>.md`.
- Add a `CHANGELOG.md` line. Commit if possible.
