---
file: 03-campaign-playbook
covers: the rules for planning, launching, testing, scaling and maintaining Meta campaigns
last_reviewed: 2026-10-01
rule_change_policy: any change to a rule's wording, numbers or confidence needs the owner's approval (workflows/update-protocol.md). Field status counts are updated automatically.
field_status_scale: untested → trial (used 1–2×) → promising (worked ≥3×, failed 0×) → proven (worked ≥5× across ≥2 clients) · revise / retired after 2 failures in the same context
---

# Campaign Playbook

Each rule has:
- the rule itself;
- a **why**;
- **confidence**, from books and Meta;
- **field status**, from the owner's real campaigns;
- **when not to use it**.

When the owner's experience (`experience/learnings.md`) contradicts a rule *in a matching context* **and the learning has reached `pattern` or higher**, the experience wins for that context. Say so in the answer. An `observation` (1–2 results) is mentioned as an "early sign"; it doesn't override a rule.

**Shared definitions for every rule**

| Term | Means |
|---|---|
| **Order / sale** | A **delivered** order (or placed orders × expected delivered %, while waiting for delivery), never a Meta "result" or a conversation. |
| **Strict true CPA** | Spend ÷ delivered orders *tagged to ads*. Use this for kill and scale decisions. |
| **Blended true CPA** | Spend ÷ *all* delivered orders, including organic/unknown. Use this for the overall money picture (with MER). |
| **Optimisation event** | What the ad set optimises for (purchase, conversation, lead). |

**For contested items**, say "practitioners disagree on this; your data will settle it". Don't say "a book says".

## 1. Before spending

**PB-01 · Do the margin math first.**
- **Steps:**
  1. Contribution per order = price − (product cost + packing + confirm-call cost + delivery if the seller pays + COD/gateway fees + RTO cost per delivered order). Here, RTO cost per delivered order = RTO % × (two-way shipping + packing lost) ÷ (1 − RTO %).
  2. Breakeven CPA = contribution
  3. Target CPA = 60–75% of breakeven
- **Why:** every budget and kill decision depends on the target CPA.
- **Confidence:** Working belief.
- **Field:** untested.
- **Adjust:** new accounts may accept near-breakeven CPA for 2–3 weeks to "buy data". Proven repeat buying allows a higher target.

**PB-02 · Give each ad set enough budget to learn, or run fewer ad sets.**
- **Ideal:** ~50 *optimisation events* per week per ad set (weekly budget ≈ 50 × cost per event).
- **Floor:** daily ≥ 3–5 × the cost of the optimisation event. Below that, cut ad sets rather than spread thin.
  - **Purchase-optimised:** 3–5 × target CPA.
  - **Messaging-optimised:** 3–5 × expected cost per conversation. Check that ~50 conversations a week fit the budget, then judge the result on true CPA.

  A small inbox budget is often viable with conversation optimisation when purchase optimisation isn't.
- **Why:** MP-03.
- **Confidence:** Strong (the 50-event rule) / Working belief (the 3–5× floor).
- **Field:** untested.
- **Contested:** one Bangladesh source uses daily = past cost-per-result × 15–20. Its numbers don't add up, so it isn't used.

**PB-03 · Check the operations can handle more orders before money goes in.**
- **Checks:**
  - stock for 2–3 weeks at the target order rate;
  - packing and confirm-call capacity;
  - courier capacity;
  - reply speed;
  - working capital ≈ (daily ad spend + daily product cost) × days until COD cash returns (often 7–15 days).
- **Confidence:** Working belief.
- **Field:** untested.

**PB-04 · Profit isn't the goal of month 1.**
- Month 1 buys data: tracking working, the first 20–40 orders, the first winning creative.
- A stable, profitable machine typically takes 2–3 months.
- **Confidence:** Working belief.
- **Field:** untested.

## 2. Setup

**PB-05 · Use Ads Manager with Sales, or a messaging destination, for sales. Never Boost or Traffic-to-website.**
- **Why:** Boost and Traffic buy cheap likes and clicks, not buyers.
- **Fine to Boost:** event or live reminders, a new page's first few posts, a small push to an organic winner.
- **Confidence:** Good.
- **Field:** untested.

**PB-06 · No launch until tracking passes.**
- **Checks:**
  - Purchase event with value + currency;
  - pixel + CAPI deduplicated (MP-16);
  - full journey visible in Test Events;
  - the Purchase event fires once only.
- **Confidence:** Strong (deduplication) / Working belief (the rest).
- **Field:** untested.
- **Inbox-only shops:** see open question OQ-07.

**PB-07 · The client owns the assets.**
- Client's own Business Manager.
- 2 admins with 2FA.
- The agency gets **partner** access, never admin.
- Customer list, creatives and order sheet backed up outside Meta.
- Optional: a second ad account set up in advance in the same Business Manager (never used to dodge a restriction — MP-23).
- **Confidence:** Working belief.
- **Field:** untested.
- **Contested:** one Bangladesh source favours "authorized" agency accounts for higher limits. Rejected as the default because the client loses data and control.

**PB-08 · Naming convention.**
- Campaign: `BD | Sales | {Test/Scale/RT} | {Product} | {MonYY}`
- Ad set: `{Broad/LAL1/Int-theme} | {Age} | {Geo}`
- Ad: `{VID/IMG/CAR}-{Angle}-{Hook#}-{Ver}`
- **Why:** reports become readable and comparable.
- **Confidence:** Working belief.

**PB-09 · Placements: start with Advantage+ placements.** Cut a placement only when the breakdown shows it spending without results. Supply 4:5 or 1:1 for feed and 9:16 for Reels/Stories, with captions.
- **Confidence:** Working belief.
- **Field:** untested.

## 3. Audience

**PB-10 · Niche in the message, broad in the targeting.**
- Target country or delivery zone + age, with Advantage+ audience on.
- Put "who it's for" in the creative.
- **Why:** MP-12. Interests are only suggestions now, and the creative's first seconds select the buyer.
- **Confidence:** Strong (platform behaviour) / Working belief (that broad wins).
- **Field:** untested.
- **Not when:**
  - budget under ~৳500/day;
  - ultra-niche product;
  - near-zero purchase data. Use interests or the message funnel for the first 30–50 sales.

**PB-11 · Always exclude recent buyers from prospecting** (custom audience, 30 or 180 days by product).
- **Confidence:** Good.
- **Field:** untested.

**PB-12 · Retargeting: small and layered.**
- **Budget:** 5–15% of spend.
- **Audiences:**
  - viewers 14 days
  - add-to-cart 7 days
  - checkout 7 days
  - buyers excluded
- **Messages:** reminder → small push (free delivery) → trust message.
- **Why:** the hot pool runs out in about 2 weeks, so its great ROAS can't absorb much budget.
- **Confidence:** Good (retargeting converts better) / Working belief (the split).
- **Field:** untested.

**PB-13 · Lookalikes: seed from buyers, at least 500–1,000 of them for good results** (the minimum is 100 — MP-14). Start at 1%. With Advantage+ audience they act as suggestions.
- **Confidence:** Working belief.

## 4. Creative and copy

**PB-14 · One message, one CTA. The first 3 seconds (or first line) carry the message.**
- No logo intros.
- Concrete numbers.
- Price + CTA in the last frame.
- **Confidence:** Good.
- **Field:** untested.

**PB-15 · Pre-launch creative score — 7 out of 10 needed.** Score each 0–2:
- stops the thumb?
- names one person's problem?
- works with sound off?
- shows proof?
- clear next step with price?

**Confidence:** Working belief.

**PB-16 · Test angles before details.**
- Order: angle (biggest effect) → hook → small variations (colour, first frame, CTA).
- **Angle families:**
  - price/value
  - quality/craft
  - problem→solution
  - social proof
  - occasion/gift
  - identity/lifestyle
  - urgency (only if true)
  - comparison
  - behind the scenes
  - risk reversal
  - local pride
- **Confidence:** Working belief.

**PB-17 · Native beats polished.** Phone-shot UGC, unboxing, demos and real customers outperform studio ads ("not looking like an ad is the trick"). Get written permission before using a customer's video.
- **Confidence:** Good.
- **Field:** untested.

**PB-18 · Answer the COD fears in the ad.**
- COD nationwide
- open and check before paying
- return terms
- real delivery numbers / reviews

**Confidence:** Good. **Field:** untested.

**PB-19 · Show the price clearly in the ad and in the first reply.**
- **Why:** hiding it brings cheap curiosity, repels serious buyers and wastes team time.
- **Confidence:** **Contested.** Another Bangladesh source says tell the value story first, then the price.
- **Field:** untested. **Test OQ-02 before treating it as settled.**

**PB-20 · Real proof and real urgency only.** Nothing from the never-do list (07-policy-and-risk).
- **Confidence:** Good.

## 5. Testing and reading results

**PB-21 · Test in a separate test campaign with ad-set budgets (ABO).**
- One broad ad set at ~৳600–800/day with 3–5 ads, each a different angle.
- For a strictly equal split, one ad per ad set (needs more budget).
- Change one thing per test.
- Copy winners to the scaling campaign and leave the original running.
- **Why:** with a shared campaign budget, one early ad eats everything.
- **Confidence:** Good (one variable, several creatives) / Working belief (ABO).
- **Field:** untested.

**PB-22 · Write kill rules before launch. No edits for 48–72 hours.**

| Situation | Action |
|---|---|
| Spend > 2–3 × target CPA with 0 sales | Stop |
| Link CTR < 0.8–1% **and** thumbstop < 15% | Stop (dead hook) |
| CPA within ±30% of target | Wait 2–3 more days |
| Has sales, but CPA > target +30% for 3+ days | New hook in the next batch; pause if it's above breakeven |
| CPA under target 3+ days, on ≥ 8–10 delivered orders or several stable days | Winner |

- **Images:** thumbstop doesn't exist, so use link CTR < 0.8% on its own.
- "Sales" here means delivered orders (or placed × expected delivered %).
- 3-day judgements need a **day-by-day breakdown**. Ask for one if the report only has totals.
- Stopping or adding ads can reset learning (MP-04), so batch these changes once per review.

- **Confidence:** Good (wait before judging) / Working belief (thresholds).
- **Field:** untested.

**PB-23 · Read with 3-day and 7-day windows, never today's half day.** Batch edits once a week per ad set. Doing nothing is often the best move.
- **Confidence:** Good.

**PB-24 · A verdict needs a reason, not just a CPA.** For example: good CTR + bad CPA = a landing page or offer problem, not a creative problem (see 06-diagnostics).
- **Confidence:** Working belief.

## 6. Scaling

**PB-25 · Scale only when ready.** All four need to hold:
- CPA stable at or under target for 5–7 days;
- 30–50+ conversions;
- 2–3 proven creatives plus new ones in the pipeline;
- operations and cash ready (PB-03).

Self-score 10 yes/no questions; 8+ means go.
- **Confidence:** Working belief.
- **Field:** untested.

**PB-26 · Scale in written steps, with a written way back.**
- One step per day at most, at the same time of day.
- Rollback: CPA > target +30% for 2 days → step back one level and hold 3 days. If still bad, suspect creative fatigue, not budget.
- **Step size — Contested:**
  - one source: +20–30% every 2–3 days;
  - another: +10–15% every 3 days;
  - Meta gives no number (MP-04).
- Pick one, write it in the plan, and record the result (OQ-08).
- **Field:** untested.

**PB-27 · CPA rising 5–15% while total daily profit grows is a win**, not a failure. Watch daily profit, not just CPA.
- **Confidence:** Working belief.

**PB-28 · Scale sideways when the budget ladder stalls.**
- Order: new angle → new audience → new format or placement → new region (matched to courier coverage) → new product.
- Open one new direction per week.
- **Confidence:** Good.

**PB-29 · Advantage+ sales campaigns are for later.**
- Use only with several hundred purchases a month, 4–6+ proven creatives and a working manual campaign to compare against.
- Start at 20–30% of spend.
- Feed new winners weekly; remove creatives with no spend for 2 weeks.
- Without the existing-customer cap (MP-06), check its share of existing customers in your own sheet.
- **Confidence:** Working belief.
- **Field:** untested.

**PB-30 · Never stop testing.** Keep 15–20% of spend on tests and add 3–5 new creatives every week. Scaling burns creatives about 2× faster.
- **Confidence:** Working belief.

## 7. Keeping it running

**PB-31 · Fatigue needs two signals together.**
- **Signals:**
  - frequency > 3 (prospecting) or > 5–6 (retargeting);
  - CTR down 30% from that ad's own peak;
  - CPA rising 3+ days;
  - "this ad again" comments.
- **Refresh, cheapest first:** new hook → new format/cut → new face/scene → new angle. Launch the refresh in the test campaign.
- **One signal only:** check season CPM or site problems first.
- **Archive** old winners rather than deleting them; they can revive after 60–90 days.
- **Confidence:** Working belief. (Another source puts the frequency limit at > 5.)
- **Field:** untested.

**PB-32 · Judge profit in your own sheet, on delivered orders.**
- Strict true CPA (ad-tagged delivered orders) for decisions; blended true CPA and MER (total revenue ÷ total ad spend) for the overall picture.
- Compare Meta vs the sheet monthly and note the ratio. For messaging campaigns, use cost per conversation ÷ true CPA (= how many conversations it takes to get one delivered order).
- Use Meta's numbers only to compare ads with each other.
- **Why:** Meta counts placed orders, can double-count, and changed attribution in 2026 (MP-17).
- **Confidence:** Good.
- **Field:** untested.

**PB-33 · Seasons:**
- **Before peaks:** test 3–4 weeks before (Eid, 11.11, wedding season, winter).
- **During peaks:** run proven winners only, with stock ready.
- **After Eid:** cheap CPM, so it's testing season.

(Full calendar in 04-bangladesh-market.) **Confidence:** Working belief.

**PB-34 · Never work around a restriction.** Appeal through Account Quality with real documents, and keep selling through organic posts and the inbox meanwhile (MP-23). Fix the cause of each rejection before resubmitting; repeated rejections damage the account.
- **Confidence:** Strong.

**PB-35 · Daily 15 minutes, weekly 45 minutes, monthly review.**
- **Daily:** last 3 + 7 days, order sheet, 2 lines of notes.
- **Saturday:** test verdicts, true CPA, fatigue check, scaling decision, next week's creatives.
- **Month end:** the 7 questions —
  1. MER trend
  2. best decision (rule or luck?)
  3. costliest mistake
  4. new winners
  5. buyers-list growth
  6. most-off operations number
  7. one goal for next month

**Confidence:** Working belief.
