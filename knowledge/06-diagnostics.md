---
file: 06-diagnostics
covers: finding out why a campaign is underperforming and what to change first
last_reviewed: 2026-10-01
---

# Diagnostics

**Golden rules**
- One problem, one change, then wait 24–48 hours.
- Compare yesterday or the last 3 days with the last 7. Never judge today's half day.
- Write down the symptom, suspected cause, change made and result. (`workflows/analyze-report.md` does this automatically.)
- Check `experience/learnings.md` first: the owner may have already solved this pattern.

## Step 1 · Three-minute triage (no changes yet)

1. **Is money flowing?** Billing failed, spending limit hit, ad in review, account restricted, budget below the floor, audience too small after exclusions.
2. **Is it the market?** Eid, 11.11 or winter peak, with CPM up everywhere (04-bangladesh-market calendar).
3. **Is it the platform?** A recent Meta change (attribution, campaign type, targeting)? See 02-meta-platform and the platform refresh.

## Step 2 · Find the broken link

| Link | Formula | Healthy hint | If it's the weak link |
|---|---|---|---|
| CPM | spend ÷ impressions × 1000 | own 30-day average | Rent problem: season, narrow audience, low ad quality → broaden, fix the creative, or accept the season |
| Thumbstop | 3-sec plays ÷ impressions | 20–35% | Hook dead or tired → new hooks |
| Link CTR | link clicks ÷ impressions | 1.5–4% (BD) | Creative or angle problem → new angle or refresh |
| Landing page view rate | LP views ÷ link clicks | 70–85% | Slow or broken page → test on phone with 4G; fix speed first |
| Conversion rate | purchases ÷ LP views | 1–3% (BD web) | Offer, price, trust or checkout → change one thing at a time |
| Chat → order | orders ÷ conversations | 8–20% (BD) | Reply speed, script, price clarity |
| Confirm % | confirmed ÷ placed | 80–92% | Slow confirm calls; over-greedy offers |
| Delivered % | delivered ÷ shipped | 85–93% | RTO problem → district/courier breakdown |

The hints are book ranges; prefer the owner's numbers in `experience/benchmarks-observed.md`.

## Step 3 · The 12 common fires

| # | Symptom | Likely causes | First move |
|---|---|---|---|
| 1 | Not spending | Billing, limit, in review, cost cap too tight, audience too small | Fix billing/limit; raise the cap 10–20%; widen the audience |
| 2 | "Learning limited" for weeks | Too many ad sets, budget below the floor, narrow audience | Merge ad sets, raise to the floor (PB-02), go broader. If it's profitable, let it run. |
| 3 | Reach halved overnight | Sale season, account quality issue, audience used up | Check Account Quality and the calendar; otherwise wait 24–48 h |
| 4 | CPM +50% | Season, a new narrow audience, ad quality dropped (hides) | Accept the season or find a less contested angle; widen; change the creative |
| 5 | CTR falling all week | Fatigue (most often), or a weak hook if the ad is new | Check frequency → refresh ladder (PB-31); new ad → check thumbstop |
| 6 | Clicks but no sales | Slow site, offer/price/trust, broken tracking, junk placement clicks | LP view rate first; then offer; then Test Events; then the placement breakdown |
| 7 | Orders don't confirm | Slow reply or confirm call; over-greedy offer pulling non-serious buyers | Restore the inbox SOP (BD-05, BD-11); make the offer realistic |
| 8 | RTO 20%+ | Concentrated in a few districts or one courier, or confirm process slipped | District/courier breakdown → advance or courier change; restore double confirm |
| 9 | Meta vs sheet gap widening | Tracking duplication or leak; worse order quality; attribution change (MP-17) | Run the tracking checks; compare confirm %; check the date against MP-17 |
| 10 | Metrics fine, no profit | Hidden costs (RTO, packing, fees), AOV fell | Redo the margin math (PB-01); bundles to lift AOV |
| 11 | One ad set eats the campaign budget | Normal behaviour of campaign budgets | To give another a fair trial, test it separately with its own budget |
| 12 | Yesterday's numbers changed | Attribution assigns sales to the click/view date | Judge on 3- and 7-day windows |

## Step 4 · CPA too high — the short tree

- **CPM high?** → audience too narrow, weak quality, hot season.
- **CTR low?** → hook boring, wrong angle, fatigue.
- **Conversion rate low?** → page, price, trust, speed, checkout.

Fix the first broken link only.

## Step 5 · No sales after ~3 weeks

- **Under ~500 visitors a day:** the budget or creative isn't bringing enough people.
- **Over that:** the offer, price, trust or page isn't converting.
- If both look fine, question product–market fit (PR-13).
