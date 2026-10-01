# B10 — Meta Ads Mastery (StackAlix, 2026) · Book Intelligence Pack

> **How to read this pack**
> Extracted by Claude on 2026-10-01 from the **original book text** you supplied (the PDF), not from the NotebookLM summary. The old summary file `sources/books/meta-ads-mastery.md` is kept unchanged.
> Locators use the book's **printed page numbers** (for example "Ch17, pp.80–84" or "App. B, p.165"). The book itself is written in Bangla with English terms; everything here is an English rendering.
> Nothing below is added from outside the book. Where I (Claude) comment, it is marked **Reviewer note**.
> **Platform update (2026-10-01):** several ⚠ VERIFY-META items were checked. Attribution windows, Advantage+ Shopping, detailed-targeting exclusions, lookalike range and CBO spend limits have **changed** since the book. See `map/PLATFORM-CHECK-2026-10.md`.
>
> **Tags**
> - `[DEF]` — definition or arithmetic, true by construction.
> - `[AUTHOR]` — the author's rule or claim from experience; no data shown. Evidence grade **E4** unless stated.
> - `[FICTION]` — the book says its characters (Sadia, Imran, Rakib) are fictional. Their numbers are illustrations, not evidence.
> - `[⚠ VERIFY-META]` — depends on how Meta's platform or policy works now. Check against current Meta documentation before use.
> - `[⚠ DATED]` — time-sensitive.
> - `[CONFLICT → Bxx]` — disagrees with another book in the corpus.
> - `[INTERNAL]` — the book disagrees with itself.

---

## 1. Source Metadata

| Field | Value |
|---|---|
| Book | Meta Ads Mastery |
| Author / publisher | **StackAlix** (stackalix.com), a Bangladeshi custom website / e-book studio. No individual author is named. Copyright line: "© ২০২৬ StackAlix • সর্বস্বত্ব সংরক্ষিত" (p.219). |
| Year | 2026 |
| Length | ~220 printed pages: 35 chapters in 6 parts with part reviews, 25 appendices A–Z (printed slightly out of order: Q before P, V before U), a "last page" and a back-cover advert |
| Language | Bangla with English platform terms |
| Extraction basis | The full original text (PDF → text). Bangla word spacing in the PDF text is broken, but the content is readable. |
| Evidence tier | **C**: a local practitioner guide with no studies cited and no raw data shown |
| Platform risk | **High.** Large parts describe Meta's current interface, defaults and thresholds. |
| Commercial interest | Every page footer advertises StackAlix custom websites, and the back cover sells website, web app, e-commerce and e-book design. The book recommends a website + inbox "hybrid" (Ch6). **Reviewer note:** this is a mild conflict of interest worth knowing about, though the book also fully supports inbox-only businesses. |
| Author's claim about evidence | The preface says the characters are fictional, but every number, mistake and turn is "drawn from the shadows of hundreds of real accounts", and every rule has been "tested twice — by Meta's machine and by Bangladesh reality" (front matter, pp.1–9). No account data is shown. → `[AUTHOR]` |
| Stated audience | Bangladeshi sellers with their own brand or page; people burning money on Boost; ৳500/day beginners; operators stuck at ৳10–20k/day. Agencies and freelancers can use Parts 4–6 and the appendices as SOPs. |
| Stated non-audience | Shortcut seekers, and anyone wanting fake urgency or fake reviews |

---

## 2. Core Thesis

Selling with Meta ads in Bangladesh is a **machine you build, not luck you hope for** ("মেশিন বানাও, ভাগ্য না", p.218).

The machine has a fixed order (front matter; Ch34):
1. Set up the account and tracking correctly.
2. Let Meta's algorithm find buyers. Use broad audiences and feed it clean purchase data rather than micro-targeting.
3. Produce a steady stream of creative that stops the thumb. Creative is the main lever.
4. Set budgets from unit economics, not mood.
5. Scale in small steps.
6. Keep the machine running with written rules, logs and weekly routines.

Two ideas run through the whole book:
- **Meta's numbers are for ranking ads.** Profit is judged in your own order sheet: true CPA = spend ÷ *delivered* orders, and blended MER.
- **In a COD economy the "back rooms" decide profit:** inbox speed, the confirm call, RTO control, courier choice and cash cycle.

The book's three-line summary: "Test. Scale. Repeat." (p.218).

---

## 3. Concept Library

| ID | Concept | Definition as the book gives it | Locator | Tags |
|---|---|---|---|---|
| C-01 | Boost trap | Boost is an engagement-leaning campaign that buys the cheapest likes and comments. People who react are not buyers. | Ch1, pp.10–14 | [AUTHOR] [⚠ VERIFY-META] |
| C-02 | Auction total value | Bid × Estimated Action Rate + Ad Quality. Quality falls with hides, reports, clickbait and a bad landing page. | Ch2, pp.15–18 | [⚠ VERIFY-META] |
| C-03 | CPM as "attention rent" | CPM is the rent for attention. It rises at Eid, 11.11, the winter peak, with narrow audiences and with low quality. | Ch2; Ch22 | [AUTHOR] |
| C-04 | Business Portfolio (Business Manager) | The business owns the assets (ad accounts, Page/IG, pixel/dataset, catalog); people only get roles. | Ch3, pp.18–22 | [⚠ VERIFY-META] |
| C-05 | Pixel + Conversions API (CAPI) | The pixel is the browser signal; CAPI is the server signal. The two are deduplicated with the same `event_id` (use the order number). | Ch4, pp.22–27 | [⚠ VERIFY-META] |
| C-06 | Event Match Quality (EMQ) | How well an event's customer data (hashed phone or email, name+city, fbp/fbc, IP/UA) matches Meta users. Phone is "the king parameter in COD". | Ch4 | [⚠ VERIFY-META] |
| C-07 | Campaign → ad set → ad | Campaign = why (objective, special category, budget if CBO). Ad set = who/where/when/how much. Ad = what. | Ch5, pp.27–32 | [DEF] [⚠ VERIFY-META] |
| C-08 | Click-to-Message (CTM) funnel | Ads that open Messenger, WhatsApp or IG DM. Order taken in chat, confirmed by phone, shipped COD. | Ch6, pp.32–38 | [⚠ VERIFY-META] |
| C-09 | RTO (return to origin) | A COD parcel refused or not collected and sent back. Costs two-way shipping. | Ch6; App. A | [DEF] |
| C-10 | True CPA | Ad spend ÷ **delivered** orders. "The only true number." | Ch6; Ch23; App. A, M | [DEF] |
| C-11 | Contribution margin | Per-order profit before ad cost = price − (product + packing/confirm + RTO share). | Ch6; Ch18; App. M | [DEF] |
| C-12 | Breakeven CPA / target CPA | Breakeven CPA = contribution. Target CPA = 60–75% of breakeven. | Ch18, pp.86–90 | [DEF] (breakeven) · [AUTHOR] (60–75%) |
| C-13 | Blended MER | Total revenue ÷ total ad spend. "The owner's monthly number." | Ch23; App. M | [DEF] |
| C-14 | Three ledgers | Meta = orders the ad touched. Order sheet = orders actually delivered. Bank = money in. Each answers a different question. | Ch23, pp.103–106 | [AUTHOR] |
| C-15 | Core / Custom / Lookalike audiences | Core = you guess. Custom = your data. Lookalike = Meta expands from a seed. | Ch7–10 | [⚠ VERIFY-META] |
| C-16 | Broad targeting | Location + age only (gender only if the product is strictly for one group). "Creative is the targeting." | Ch8, pp.44–48 | [AUTHOR] [⚠ VERIFY-META] |
| C-17 | Advantage+ audience | Your interests and age act as suggestions, not walls. Hard limits go in audience controls. | Ch8 | [⚠ VERIFY-META] |
| C-18 | TOF / MOF / BOF | Cold / warm / hot. "BOF harvests, TOF sows." | Ch11, pp.55–59 | [AUTHOR] |
| C-19 | Retargeting-comfort trap | BOF ROAS looks great, so money shifts there. The audience is used up in ~2 weeks and ROAS collapses. | Ch11 | [AUTHOR] |
| C-20 | Creative = angle + hook + proof + offer | Polish comes last. Content that looks like a friend's post beats "pretty design" that looks like an ad. | Ch12, pp.61–65 | [AUTHOR] |
| C-21 | Hook | The first 3 seconds; its job is to stop the thumb. It has 3 parts: visual, text overlay, spoken/audio. | Ch13, pp.65–69 | [AUTHOR] |
| C-22 | Thumbstop rate | 3-second plays ÷ impressions. | Ch13; Ch22; App. M | [DEF] |
| C-23 | Hold rate | ThruPlay (or 50% views) ÷ 3-second plays. A low hold rate means the middle of the video sags. | Ch13 | [DEF] |
| C-24 | UGC | User-generated-style content: unboxing, testimonial, demo/how-to, day-in-life. Wins through "native disguise" and borrowed trust. | Ch16, pp.77–80 | [AUTHOR] |
| C-25 | Test pyramid | Test the angle first (biggest effect), then the hook, then variations (colour, first frame, CTA, copy tail). | Ch17, pp.80–84 | [AUTHOR] |
| C-26 | Kill rules | Pre-written stop/continue/winner thresholds for test ads. | Ch17 | [AUTHOR] |
| C-27 | Learning phase | Ad set phase until about 50 optimisation events per week. "Learning limited" if it can't get near 50 in 7 days. | Ch21, pp.96–99 | [⚠ VERIFY-META] |
| C-28 | Significant edit | An edit that resets learning (creative, audience, placement, event, bid strategy, budget jump of +50% or more). | Ch21; App. A | [⚠ VERIFY-META] |
| C-29 | ABO vs CBO | ABO = you split budget across ad sets. CBO (Advantage campaign budget) = the machine shifts budget to winners. | Ch19, pp.90–93 | [⚠ VERIFY-META] |
| C-30 | Bid strategies | Highest volume (default), cost per result goal (cost cap), bid cap, ROAS goal. | Ch20, pp.93–96 | [⚠ VERIFY-META] |
| C-31 | Metric chain | CPM → thumbstop → CTR → LP view rate → CVR. The weakest link locates the problem. | Ch22, pp.99–103 | [AUTHOR] |
| C-32 | "Daily 12" column preset | Spend, Purchases, Cost/Purchase, Purchase ROAS, Impressions, CPM, CTR (link), CPC (link), 3s plays, LP views, Frequency, Reach. | Ch22 | [AUTHOR] |
| C-33 | Four scale doors | Numbers, creative, operations, cash. "Scaling doesn't kill ads — it kills the back rooms." | Ch24, pp.108–111 | [AUTHOR] |
| C-34 | Staircase / rollback | Raise the budget in small steps; step back down by a written rule. | Ch25, pp.111–114 | [AUTHOR] |
| C-35 | Horizontal scaling | Grow sideways via 5 routes: audience, creative worlds, placement, geo, product. | Ch26, pp.114–117 | [AUTHOR] |
| C-36 | Advantage+ Shopping (ASC) | Near-zero targeting; prospecting + retargeting in one pot; existing-customer cap; hungry for creatives. The author notes Meta is folding Sales + ASC into one "Advantage+" setup. | Ch27, pp.117–120 | [⚠ VERIFY-META] |
| C-37 | Three-engine structure | Testing (ABO) → scaling (CBO) → ASC, plus a small retargeting layer. One-way flow of creatives. | Ch28, pp.120–124 | [AUTHOR] |
| C-38 | DPA / catalog ads | Shows each person the exact product they viewed; needs a healthy catalog feed. | Ch29, pp.124–128 | [⚠ VERIFY-META] |
| C-39 | Ad fatigue | Performance decay from repeated exposure, read from 4 signals (see §11). | Ch30, pp.130–133 | [AUTHOR] |
| C-40 | Refresh ladder | New hook → new wrapper → new face/scene → new concept, cheapest first. | Ch30 | [AUTHOR] |
| C-41 | Rejection vs restriction | An ad rejection is a "cold"; an account/BM restriction is "pneumonia". | Ch31, pp.133–137 | [AUTHOR] |
| C-42 | Transparent redundancy | A second ad account in the **same** Business Manager, kept lightly active, prepared *before* any problem. Explicitly "not hide-and-seek multi-accounting". | Ch31; App. C.6 | [AUTHOR] [⚠ VERIFY-META] |
| C-43 | Ban evasion | Opening a new account, new BM or using someone else's card after a restriction. Meta treats it as evasion, and it "closes the way back". | Ch31; App. E | [⚠ VERIFY-META] |
| C-44 | Wednesday batch / EDIT-queue | Collect edit ideas all week in a note; apply them once a week on one day. | Ch21 | [AUTHOR] |
| C-45 | Holdout test / incrementality | Show no ads to a group to measure the real effect: results above what would have happened anyway. Described as "a game for big players". | App. A (glossary), pp.156–164 | [DEF] |
| C-46 | Buyers list as compounding asset | Saved delivered customers feed custom/lookalike seeds, re-sell offers and LTV. | Ch6; Ch29; Ch35; App. Z | [AUTHOR] |
| C-47 | LTV (simple) | ≈ AOV × purchases per year. | Ch1 | [DEF] |

---

## 4. Principles

| ID | Principle | Locator | Tags |
|---|---|---|---|
| P-01 | Ad money is an investment with measurement. Know your CPA, AOV and ROAS. | Ch1 | [AUTHOR] |
| P-02 | Feed the algorithm, don't fight it. Clean purchase data + broad audience + creative variety beat micro-targeting. | Ch2; Ch8; Ch35 | [AUTHOR] [⚠ VERIFY-META] |
| P-03 | Creative is the biggest CPA lever, not the bid. | Ch2; Ch12 | [AUTHOR] |
| P-04 | The business owns the assets; people get roles; agencies get partner access only, never admin. | Ch3 | [AUTHOR] |
| P-05 | Budget follows math, not mood: contribution → target CPA → learning needs → budget. | Ch18 | [AUTHOR] |
| P-06 | Rank and compare ads with Meta's trend; judge profit and loss in your own sheet. | Ch23; Ch35 | [AUTHOR] |
| P-07 | Write rules first, apply them later. Kill rules and rollback rules are written before launch. | Ch17; Ch25; Ch35 | [AUTHOR] |
| P-08 | Decide on 3-day and 7-day windows, never on today's half day. | Ch22; Ch35 | [AUTHOR] |
| P-09 | One problem, one change; one variable per test; one new field per week. | Ch17; Ch26; Ch32 | [AUTHOR] |
| P-10 | Often the best decision is to do nothing. | Ch22; Ch35 | [AUTHOR] |
| P-11 | Use urgency, don't invent it. No fake "stock out", fictional crossed prices or made-up reviews. | Ch15; Ch31; App. U | [AUTHOR] |
| P-12 | Scaling dies without fresh creatives. 3–5 new creatives enter every week. | Ch17; Ch28 | [AUTHOR] |
| P-13 | The back rooms (confirm %, RTO, packing, cash cycle) protect profit. | Ch6; Ch24; Ch35 | [AUTHOR] |
| P-14 | Learn in low-rent periods; harvest (with proven winners) in high-rent seasons. | Ch2; App. E; App. R | [AUTHOR] |
| P-15 | Rules are universal, numbers are personal. Never borrow benchmarks without your own contribution math. | Ch33; App. B; App. M | [AUTHOR] |
| P-16 | "Ads fly a good product; they just make a wrong product fail faster." | App. E | [AUTHOR] |
| P-17 | Study competitors to decode, not copy. The Ads Library is an open book. | Ch2; Ch35 | [AUTHOR] |
| P-18 | Meta should be *an* engine, not the only one. Diversify slowly (buyers-list SMS/WhatsApp, organic). | Ch35; App. E | [AUTHOR] |

---

## 5. Frameworks and Models

**F-01 — Five auction levers** (Ch2): creative quality, signal quality, audience breadth, landing experience, timing. `[AUTHOR]`

**F-02 — Three starter account designs** (Ch5) `[AUTHOR]` `[⚠ VERIFY-META]`. "Start deliberately simple."

| Design | Budget | Setup |
|---|---|---|
| Website-first | ৳1,500/day | Sales, ABO, 1 broad ad set (BD 18–45), 3–4 creatives, Purchase event |
| Inbox-first | ৳1,000/day | Sales/Engagement (message), 1 broad ad set, 3 ice-breakers, price clear in copy |
| Hybrid | ৳2,500+/day | Website Sales 70% + message 30%, separate books |

**F-03 — Chat-to-order SOP** (Ch6) `[AUTHOR]`
1. First reply within 5 minutes.
2. Give price + delivery charge + offer in one message.
3. Have a ready assets folder.
4. Use an order template (name, address, phone, product+variant, qty).
5. Confirm call before shipping.

**F-04 — RTO weapons** (Ch6) `[AUTHOR]`
- Double confirm: no answer → no ship.
- ৳100–200 bKash advance outside Dhaka.
- Choose courier by district performance.
- SMS + tracking on ship day.
- Blacklist repeat refusers (advance-only).

**F-05 — Courier economics** (Ch6, pp.32–38) `[FICTION]` `[DEF]`. Example:

| Item | ৳ |
|---|---|
| Price | 1,290 |
| Product | 760 |
| Delivery | paid by customer |
| Ad cost per delivered order | 180 |
| Confirm + packing | 25 |
| RTO allocation (12% × ~290 two-way) | 35 |
| **Profit per delivered order** | **290 (~22%)** |

Raising RTO from 12% to 20% roughly halves the profit on this product.

**F-06 — Budget sizing chain** (Ch18; App. M)
- Contribution → breakeven CPA → target CPA (60–75%).
- Ideal weekly budget = 50 × target CPA. Daily = weekly ÷ 7.
- **Floor:** daily ≥ 3–5 × target CPA. This is the explicit compromise when the ideal can't be afforded: "accept slower learning and more CPA swing".

Tags: `[DEF]` for the arithmetic; `[AUTHOR]` for the 60–75% and 3–5×; `[⚠ VERIFY-META]` for the 50.

**F-07 — Funnel with exclusions** (Ch11) `[AUTHOR]`
- TOF excludes engagers, visitors and buyers.
- MOF excludes ATC/IC + buyers.
- BOF excludes buyers (30d or 180d).
- Budget split TOF 70–80 / MOF 10–15 / BOF 5–10.
- Small budget (৳1,000–1,500/day): 85–90% TOF + 10–15% BOF. MOF is done through organic content.

**F-08 — Nine standard custom audiences** (Ch9) `[⚠ VERIFY-META]`: BUY-30, BUY-180, ATC-7, ATC-14, IC-7, VIS-14, VIS-30, ENG-90, VV50-30. "Build now; data accrues from the creation date."

**F-09 — Lookalike ladder** (Ch10) `[⚠ VERIFY-META]`
- Seed quality: buyers > ATC/IC > engagers/video viewers.
- Seed size: 100 technically, 500–1,000+ practically.
- Percentage ladder: 1% → 2–5% → 5–10% (≈ near broad).

**F-10 — Creative testing loop** (Ch17) `[AUTHOR]`
1. 3 angles → 2–3 hooks per angle.
2. Equal chance for 48–72h.
3. Kill by rules.
4. Iterate winners.
5. Feed the scaling engine, then go back to step 1.

**F-11 — Pre-launch creative scorecard** (Ch12) `[AUTHOR]`. 5 questions, each scored 0/1/2; need 7+ to launch:
- Does it stop the thumb?
- Does it hit one person's problem?
- Does it work with sound off?
- Is there proof?
- Is the next step clear (price + CTA in the last frame)?

**F-12 — UGC script beats, 30–45s** (Ch16; App. D.7) `[AUTHOR]`: hook 0–3s → problem 3–10s → demo 10–25s → proof 25–35s → CTA 35–45s.

**F-13 — Metric-chain diagnosis** (Ch22; Ch32) `[AUTHOR]`

| Symptom | Diagnosis |
|---|---|
| High CPM only | Rent problem: season, narrow audience, low quality |
| Falling CTR / thumbstop | Creative problem |
| Good CTR, low LP view rate | Slow or broken site |
| All good up to the LP, low CVR | Offer / price / trust / checkout problem |

**F-14 — Monthly reconciliation** (Ch23; App. V.2) `[DEF]`
- Columns: Meta vs sheet for spend, purchases/placed, confirmed, delivered, delivered revenue, true CPA, blended MER.
- The ratio Meta CPA ÷ true CPA becomes your "mental translation" of daily Meta numbers.

**F-15 — Four scale doors + 10-question self-score** (Ch24) `[AUTHOR]`. Scoring: 8+ go; 6–7 fix the weak room first; under 5, no scaling for a month.

**F-16 — Staircase + rollback** (Ch25) `[AUTHOR]`. See DR-25 and DR-26.

**F-17 — Five horizontal routes + candidate score** (Ch26) `[AUTHOR]`
- Order: creative → audience → placement/geo → product.
- Score cost, speed of proof, and low pressure on the current engine (1–3 each). 7+ makes it this week's candidate.

**F-18 — Three-engine structure** (Ch28) `[AUTHOR]` `[⚠ VERIFY-META]`. The split evolves by stage:

| Stage | Testing | Scaling | ASC | Retargeting |
|---|---|---|---|---|
| Base rule | 15–20% | 40–50% | 20–35% | 5–10% |
| Entering scale (৳5k/day) | 20% | 60% | — | 20% |
| ASC proven (৳12k/day) | 15% | 45% | 30% | 10% |
| Mature (৳30k+/day) | 15–20% | 30% | 40–45% | 10% |

Testing never goes below 15%.

**F-19 — Retargeting offer ladder** (Ch29) `[AUTHOR]`

| Audience | First message | Then |
|---|---|---|
| View | Reminder DPA | Benefit line |
| ATC | Free delivery / small gift | ৳X off with a *real* time limit |
| IC | Trust message | Discount + trust |
| Buyers | New collection | Loyalty discount / bundle upgrade |

**F-20 — Fatigue signals + refresh ladder** (Ch30) `[AUTHOR]`. See §11 and DR-31.

**F-21 — Twelve "fires" troubleshooting playbook + 3-minute triage** (Ch32; App. N) `[AUTHOR]`. The 12 fires:
1. No spend
2. Learning limited for weeks
3. Reach halves overnight
4. CPM +50%
5. CTR falling all week
6. Clicks but no purchases
7. Orders not confirming
8. RTO 20%+
9. Meta-vs-sheet gap widens
10. Metrics fine but no profit
11. One ad set eats the CBO budget
12. Yesterday's numbers changed

Triage questions: Is money flowing? Which chain link is most off? Is it the account or the market?

**F-22 — 90-day roadmap** (Ch34, pp.147–151) `[AUTHOR]`. Gates are success measures, not calendar dates.
- Phase 1 Foundation (days 1–30).
- Phase 2 Optimization (31–60).
- Phase 3 Scaling (61–90).

**F-23 — Seven-day launch sprint** (App. K, p.189) `[AUTHOR]`

| Day | Task | Proof by end of day |
|---|---|---|
| D1 | BM + ad account (BDT/Dhaka), 2FA, backup admin, payment, spending limit | Ch3 checklist ticked |
| D2 | Pixel + CAPI, full funnel in Test Events, order sheet | C.5 QA passes |
| D3 | The maths: contribution → target CPA → floor budget; 3 angles + 10 hooks | Written |
| D4 | Shoot 3 hooks on a phone (D.7 script); edit at night | 4–6 creatives |
| D5 | Copy from D.2–D.4; build test campaign — **don't launch** | Draft ready |
| D6 | Go live early using the C.1 checklist; "hands in pockets" | Ad delivering |
| D7 | Read only (15-minute routine) + tidy the inbox SOP; no edits | First daily-log row |

**F-24 — Seven-question monthly self-review** (Ch35) `[AUTHOR]`
1. MER trend
2. Best decision: rule or luck?
3. Costliest mistake + the rule that prevents it
4. New proven winners
5. Buyers-list growth
6. Most-off back-room number
7. ONE main goal for next month

**F-25 — Inbox assistant onboarding** (App. X, pp.212–213) `[AUTHOR]`

*Scope (X.1)*
- **Does:** first reply, order info, sheet entry, confirm call, tracking SMS, ~70% of chats via saved replies.
- **Escalates:** angry customers, refunds, haggling outside price policy, broken-product cases, any media-buying button.

*Seven-day training (X.2)*
- Days 1–2: shadow.
- Days 3–4: reverse-shadow (they draft, you approve).
- Day 5: solo morning.
- Day 6: 10 confirm calls; learn "no answer → no ship".
- Day 7: their 3 numbers (average reply time, chat→order %, confirm %).

*Quality (X.3)*
- Weekly audit of 10 random chats.
- Weekly scoreboard.
- The assistant proposes script changes once a month.

**F-26 — Post-delivery follow-up sequences** (App. Z, pp.216–217) `[AUTHOR]`. Rule for every message: 80% care, 20% selling. Anyone who says "stop" is removed the same day.

*Z.1 — 7-day care sequence*

| Day | Message |
|---|---|
| D0 | "Did you receive it OK?" |
| D2 | Usage tips |
| D5 | Review request |
| D7 | Soft cross-sell |

*Z.2 — 60-day winback*

| Message | When | Content |
|---|---|---|
| M1 | ~day 60 | Check-in + new collection |
| M2 | If they reply | Matched offer |
| M3 | Silent a week later | Last message, with a standing benefit, then stop |

---

## 6. Decision Rules

Every rule is the book's own, at grade E4 unless tagged otherwise.

**Setup & tracking**

**DR-01** — **IF** you are setting up a new ad account **THEN** use BDT currency and Dhaka time zone (GMT+6) **BECAUSE** they cannot be changed later.
Ch3 · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-02** — **IF** someone needs access (staff or agency) **THEN** give the narrowest role. Agencies get partner access via their BM ID to the specific assets they need, never admin. Keep 2 admins (you + 1 backup), 2FA for all, and run a monthly people audit **BECAUSE** the business must own its data and history, and these steps prevent most danger.
Ch3 · `[AUTHOR]`. The "90% of danger" figure is unsupported.

**DR-03** — **IF** an agency offers to run your ads "from our BM, you don't need an account", or you're tempted to rent an agency ad account for dollar/card problems **THEN** be cautious. If unavoidable, take partner access into YOUR BM and keep YOUR pixel **BECAUSE** your data, pixel history and control otherwise sit in someone else's house.
Ch3; App. E · `[AUTHOR]` `[CONFLICT → B11]` (B11 recommends authorized/verified-BM accounts)

**DR-04** — **IF** you send a Purchase event **THEN** include value + currency (BDT) **BECAUSE** otherwise ROAS can never be computed.
Ch4; App. U · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-05** — **IF** you run browser pixel + CAPI **THEN** deduplicate with the same `event_id` (use the order number) and send hashed phone (plus email if present) **BECAUSE** duplicates inflate results, and better match quality improves optimisation.
Ch4 · `[⚠ VERIFY-META]`. The EMQ "6+ with phone is strong enough" threshold is the author's.

**DR-06** — **IF** you sell COD **THEN** decide once what "Purchase value" means (with or without delivery; confirmed vs all orders) and keep it the same everywhere **BECAUSE** inconsistent definitions make the numbers unreadable.
Ch4 · `[AUTHOR]`

**Objective, structure, audience**

**DR-07** — **IF** the goal is sales **THEN** use the Sales objective from day 1, not Traffic or Boost **BECAUSE** Traffic finds cheap clickers and Boost finds cheap engagers, not buyers. "Sales costs more, Traffic is cheaper" ends with a higher CPA.
Ch1; Ch5 · `[AUTHOR]` `[⚠ VERIFY-META]` `[CONFLICT → B06]` (Vaynerchuk: boost your best organic posts). The book allows Boost only for event/live reminders, a new page's first posts (৳200–500), or a small push to an organic winner.

**DR-08** — **IF** the pixel has very thin purchase data **THEN** optimising for Add-to-Cart is a *temporary* last-resort fallback, returning to Purchase when data builds **BECAUSE** ATC brings cart-fillers, fewer buyers.
Ch5; Ch21 · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-09** — **IF** you're choosing placements **THEN** start with Advantage+ placements and cut a placement only after the breakdown shows it spending without sales **BECAUSE** every cut shrinks the machine's field.
Ch5; Ch22; App. H · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-10** — **IF** you're targeting **THEN** default to broad (location + age), with 3–5 different-angle creatives per ad set and 2–3 days' patience **BECAUSE** Meta's model trains on far more purchase signal than interests carry, and broad gives maximum auction supply.
Ch8 · `[AUTHOR]` `[⚠ VERIFY-META]`. Exceptions where broad fails: very small budget (৳300–500/day), ultra-niche product, near-zero pixel data. Then get the first 30–50 sales via interests or the message funnel.

**DR-11** — **IF** you must use interests **THEN** stack them with OR, not AND; avoid overlap between ad sets; avoid audiences under "a few million" without a very good reason **BECAUSE** small audiences raise CPM.
Ch7; App. U · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-12** — **IF** the pixel has 50–100 purchases **THEN** move from core/interest audiences to custom, lookalike and broad.
Ch7 · `[AUTHOR]`

**DR-13** — **IF** you're testing broad vs interest vs Advantage+ audience **THEN** use one ABO campaign, equal budget, the same creatives, 6–7 days with no edits; judge on CPA and delivered-order CPA; retest in 3 months if interests win **BECAUSE** "your account is the only truth".
Ch8; Ch10; App. E · `[AUTHOR]`

**DR-14** — **IF** a custom audience is only a few hundred people **THEN** use it as a seed or exclusion, not as a target.
Ch9; App. U · `[AUTHOR]`

**DR-15** — **IF** running prospecting **THEN** always exclude buyers (e.g. Purchase-180d) **BECAUSE** otherwise you tell people who already bought to "buy".
Ch9; Ch11; App. U · `[AUTHOR]`

**DR-16** — **IF** BOF ROAS looks great **THEN** still keep BOF at 5–10% (small budget 10–15%) **BECAUSE** the hot audience runs out in about 2 weeks and ROAS collapses.
Ch11; Ch29 · `[AUTHOR]`

**Creative & copy**

**DR-17** — **IF** making a video ad **THEN** don't open with the brand name or a logo animation, keep a fast start, and deliver what the hook promises **BECAUSE** the first 3 seconds decide everything, and clickbait lowers quality ranking and draws hides.
Ch13; App. U · `[AUTHOR]`

**DR-18** — **IF** thumbstop < 15% **THEN** the hook is dead.
Ch13; App. B · `[AUTHOR]`

**DR-19** — **IF** writing copy for Bangladeshi buyers **THEN** write in the language they inbox in (Bangla/Banglish), with short sentences, numbers over adjectives, one CTA and ≤1 emoji per line. Test copy length; don't assume.
Ch15; App. E · `[AUTHOR]`. English only for premium urban niches, and only if tested.

**DR-20** — **IF** selling COD to new customers **THEN** answer the 3 fears in copy (cheated? will it arrive? will it look like the photo?): COD nationwide, open and check before receiving, 7-day easy return, real delivery count + reviews.
Ch15; App. D.4 · `[AUTHOR]`

**DR-21** — **IF** you're asked whether to put the price in the post or "price in inbox" **THEN** give the price clearly in the copy and in the first reply **BECAUSE** "price in inbox" brings cheap curiosity, repels serious buyers and eats team time. If your price is higher than competitors', make the price the angle.
Ch6; App. E · `[AUTHOR]` `[CONFLICT → B13]` (B13 withholds the price until after a value pitch)

**DR-22** — **IF** using a customer's video in ads **THEN** get written permission first and keep a screenshot.
Ch16 · `[AUTHOR]`

**Testing**

**DR-23** — **IF** testing creatives **THEN** use ABO (not CBO), 1 broad ad set at ৳600–800/day, 3–5 ads (one per angle), one variable at a time **BECAUSE** in CBO one early leader eats the budget ("the big brother eats everything").
Ch17; Ch19; App. U · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-24 — Kill rules** (write them before launch; adjust the numbers to yours). Ch17 · `[AUTHOR]`

| Situation | Action |
|---|---|
| First 48–72h | Hands off |
| Spend > 2–3 × target CPA with 0 purchases | Kill |
| CTR < 0.8–1% **and** thumbstop < 15% | Kill (hook dead) |
| CPA within ±30% of target | 2–3 more days |
| CPA below target for 3+ days | Winner → copy to scaling (leave the test running) |

Don't call a winner on 2–3 orders: you need ≥ 8–10 conversions or several days of stability. A verdict needs a reason, not just a CPA.

**Budget, learning, bidding**

**DR-25 — Staircase.** **IF** CPA has held within target for 2–3 days **THEN** raise the budget +20–30%, once a day at a consistent quiet time, with hands off for 48–72h after each step **BECAUSE** big jumps reset learning: 2,000 → 8,000 overnight took CPA from 290 to 540 in the book's example.
Ch25; App. E · `[AUTHOR]` `[⚠ VERIFY-META]` `[CONFLICT → B11]` (10–15% every 3 days / 15% every 2–3 days)

**DR-26 — Rollback.** **IF** CPA > target +30% for 2 straight days **THEN** step back one level and hold 3 days. If still bad, suspect creative fatigue and fix with new creative, not budget. Don't react to one bad day.
Ch25 · `[AUTHOR]`

**DR-27** — **IF** you can't afford the ideal 50 events/week budget **THEN** cut the number of ad sets and keep each at the floor (daily ≥ 3–5 × target CPA); accept slower learning **BECAUSE** below the floor you get less than one conversion a day.
Ch18; Ch21 · `[AUTHOR]` `[⚠ VERIFY-META]` `[CONFLICT → B11]` (daily = CPR × 15–20)

**DR-28** — **IF** you're tempted to edit daily **THEN** don't: batch edits once a week per ad set and log them **BECAUSE** most edits reset learning. Small budget steps (±20–30%) usually don't.
Ch21 · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-29** — **IF** you're using cost cap **THEN** start 10–20% above your real 14-day CPA. If ≥70% of budget spends after 3–4 days, lower the cap 5% every 2–3 days; if <50% spends, raise 5–10% or refresh creative. Never change the cap several times a day, and don't run a ROAS goal without purchase value.
Ch20 · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-30** — **IF** you're moving winners from ABO to CBO **THEN** build a NEW CBO campaign (2–4 ad sets: broad + best lookalike) at about the combined ABO budget, hands off 3–4 days, then staircase. Don't move live ABO ad sets **BECAUSE** that resets learning. Keep total minimum-spend settings ≤ 25–30% of the CBO budget.
Ch19 · `[AUTHOR]` `[⚠ VERIFY-META]`

**Fatigue, scaling, ASC**

**DR-31** — **IF** two fatigue signals appear together **THEN** refresh via the ladder (new hook first), launching the refresh in the testing engine. If only one appears, first rule out seasonal CPM or site problems.
Ch30 · `[AUTHOR]`. Signals: frequency > 3 prospecting (5–6 retargeting); CTR −30% from its own peak; rising CPA 3+ days; comment tone.

**DR-32** — **IF** the 10-question scale-readiness score is < 8 **THEN** don't scale; fix the weakest door (numbers, creative, ops, cash) first.
Ch24 · `[AUTHOR]`

**DR-33** — **IF** you plan to scale **THEN** compute working capital ≈ (daily ad + daily COGS) × cash-lag days (COD lag 7–15 days). If it isn't available, take smaller steps.
Ch24; App. M · `[DEF]` (formula) · `[AUTHOR]` (lag range)

**DR-34** — **IF** vertical scaling hits a ceiling **THEN** go sideways in this order: creative → audience → placement/geo → product, opening ONE new field per week **BECAUSE** spreading thin creates many starving ad sets below the floor.
Ch26 · `[AUTHOR]`

**DR-35** — **IF** you're considering ASC **THEN** launch only with several hundred purchase events per month, 4–6+ proven winners, a profitable manual engine to compare against, and enough budget to give it 20–30%. Compare ASC on true CPA with an existing-customer cap **BECAUSE** ASC reports look shinier, since they include retargeting.
Ch27; App. E ("ASC not for beginners") · `[AUTHOR]` `[⚠ VERIFY-META]`

**Policy & account health**

**DR-36** — **IF** an ad is rejected **THEN** read the cited policy. If it's your fault, fix it and submit a new version (don't push the same thing). If not, request review politely in 1–2 lines **BECAUSE** repeated rejections accumulate into "risky advertiser" status.
Ch31 · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-37** — **IF** the account or BM is restricted **THEN** NEVER open a new account or BM or use someone else's card. Use Account Quality, verify with real documents, and keep the business breathing via organic + inbox **BECAUSE** Meta treats this as ban evasion, which closes the way back.
Ch31; App. E; App. U · `[AUTHOR]` `[⚠ VERIFY-META]`

**DR-38** — **IF** writing health/beauty or personal ads **THEN** avoid personal-attribute wording ("Are you overweight?"), unrealistic guarantees ("fair in 7 days", "100% cure") and before/after *body-change* images. Use usage scenes + reviews instead.
Ch31 · `[⚠ VERIFY-META]` `[CONFLICT → B13]` (agrees with B12). Note that B10's own "before/after" *hook* compares products (a 3-month-old ordinary sheet vs theirs), not bodies (Ch13).

**Operations & measurement**

**DR-39** — **IF** a customer doesn't answer the confirm call **THEN** try twice, then send an SMS. If still silent, do NOT ship.
Ch6; App. D.6; App. X · `[AUTHOR]`

**DR-40** — **IF** RTO > 20% **THEN** break it down by district and courier. If it's concentrated, use the advance rule or change courier. If it's spread out, restore double confirm. Fix the process before stopping ads.
Ch6; Ch32; App. E · `[AUTHOR]`

**DR-41** — **IF** the gap between Meta results and the sheet suddenly widens **THEN** run the tracking QA (Ch4) and check confirm %/RTO.
Ch23; Ch32 · `[AUTHOR]`

**DR-42** — **IF** you're asking for an advance **THEN** ask ৳100–200 as a token (15–20% for high-ticket), starting with far districts and blacklisted numbers **BECAUSE** fakes flee and serious buyers aren't deterred (advance acceptance 50–75%).
App. E; App. B; Ch33 · `[AUTHOR]`

**DR-43** — **IF** you're planning for Eid or a big sale **THEN** start creative testing ≥ 3–4 weeks before. In season, run proven winners only and stock first **BECAUSE** in-season CPM is high: harvest, don't learn.
App. E; App. R · `[AUTHOR]`

**DR-44** — **IF** you're choosing between a discount code and a direct price cut in COD **THEN** prefer a direct price cut or free delivery; keep codes for re-sell/loyalty **BECAUSE** codes add friction.
App. E · `[AUTHOR]`

**DR-45** — **IF** you're making the first hire **THEN** usually hire inbox/ops, not a media buyer.
App. E; App. X · `[AUTHOR]`

**DR-46** — **IF** you're offered an old page for sale **THEN** don't buy it **BECAUSE** of wrong-country followers, stale engagement and unknown policy history ("almost always poison").
App. E · `[AUTHOR]`

**DR-47** — **IF** there are 3 weeks with no sales **THEN** audit the chain. With fewer than 500 visitors/day, fix budget/creative; with 500+, fix offer, price, trust or page. Then face the product–market-fit question.
App. E · `[AUTHOR]`

**DR-48** — **IF** a winning ad has a typo **THEN** live with it or launch a new ad **BECAUSE** content edits reset learning.
App. E · `[AUTHOR]` `[⚠ VERIFY-META]`

---

## 7. Tactics and Execution

| ID | Tactic | Locator | Tags |
|---|---|---|---|
| T-01 | Find competitors' oldest running ad in the Ads Library (≈ their winner) and note its angle + hook. Make it a 30-minute weekly habit. | Ch2; App. T | [AUTHOR] |
| T-02 | Naming convention. Campaign `BD \| Sales \| {Test/Scale/ASC/RT} \| {Product} \| {MonYY}`. Ad set `{Broad/LAL1/Int-theme} \| {Age} \| {Geo} \| {Auto/Manual}`. Ad `{VID/IMG/CAR}-{Angle}-{Hook#}-{Ver}`. | Ch5; App. D.8 | [AUTHOR] |
| T-03 | UTM template using `{{campaign.name}}` and `{{ad.name}}`, plus a "how did you hear about us" column in the order sheet | Ch4; Ch23 | [⚠ VERIFY-META] |
| T-04 | Order-sheet columns: Date \| Name \| Phone \| Area \| Item+Variant \| Amount \| Source (Ad/Organic) \| Status (Pend/Conf/Ship/Del/RTO) \| Note | App. D.8 | [AUTHOR] |
| T-05 | Ice-breakers in message ads: price, delivery charge, colours | Ch6 | [⚠ VERIFY-META] |
| T-06 | Inbox at 30+ orders/day: shifts 9am–11pm; 4 saved replies; one sheet with statuses; escalation rules. Move confirm/re-sell to WhatsApp Business at 15–20 orders/day. | Ch6 | [AUTHOR] (the "80% of chats" and "70% coverage" figures are unsupported) |
| T-07 | Customer list upload: phone as 8801XXXXXXXXX; re-upload monthly; expect a 50–70% match; add a value column for value-based lookalikes | Ch9 | [⚠ VERIFY-META] |
| T-08 | Eight angles: price/value, quality/craft, problem-solution, social proof, occasion/gift, identity/lifestyle, urgency (only if true), comparison. App. F expands these into 60 angles in 10 families; use one family per week. | Ch12; App. F | [AUTHOR] |
| T-09 | Twelve hook formulas: question-shock, bold claim, numbered list, mistake-spotting, before/after (product comparison), behind the scenes, test/torture, relatable pain, direct callout, curiosity gap, price tease, order-proof | Ch13; App. D.1 | [AUTHOR] |
| T-10 | Hook test without a reshoot: same body + 3 different 3-second openings (face question / product action / text-shock card) | Ch13 | [AUTHOR] |
| T-11 | Twenty ready copy openers (first line of primary text, with fill-in brackets), e.g. "যারা [product] কিনে ঠকেছেন, এই post-টা আপনাদের জন্য।" ("If you've been cheated buying [product], this post is for you.") | App. Y, pp.214–215 | [AUTHOR] |
| T-12 | Format choice: price/offer → single image 1:1; demo → video 20–40s; review pile → carousel; collection → carousel/collection; young audience → 9:16 Reels; reminder → DPA | Ch14 | [AUTHOR] |
| T-13 | Video craft: TOF 15–45s; retargeting 10–20s; scene change every 3–5s; captions always; price + CTA in the last frame; shoot 9:16 and crop to 4:5/1:1 | Ch14 | [AUTHOR] |
| T-14 | Price anchoring: crossed price (must be real), market comparison, per-day breakdown, bundle anchor | Ch15 | [AUTHOR] |
| T-15 | Seven copy-editing cuts: brand name out of the first line; count "we" vs "you"; every adjective needs proof; split two-idea sentences; one CTA; halve the emojis; read it aloud | Ch15 | [AUTHOR] |
| T-16 | UGC sourcing: ask customers 2–3 days after delivery for a 30-second video in exchange for 15% off the next order ("2 of 10 agree"); micro-creators with 5–50k followers (check for fake engagement); self-shoot | Ch16 | [AUTHOR] |
| T-17 | Self-shoot setup: window light facing you; 1080p/60fps vertical; quiet room + a ৳300–500 collar mic; batch 3 hooks per setup | Ch16 | [AUTHOR] |
| T-18 | Creator brief fields: must-say (price, COD, benefit); must-not-say (forbidden claims, the word "guarantee"); shots; deadline; raw + edited files; written paid-usage consent | Ch16 | [AUTHOR] |
| T-19 | Shot lists by category, so one shoot afternoon yields 3–4 creatives: bedsheet, jewellery, clothing, gadget, food, bottle/kitchen. Shoot 3 hook-able shots first. | App. S, pp.204–205 | [AUTHOR] |
| T-20 | Solo weekly rhythm: Saturday verdicts → Sunday–Monday produce 3–5 creatives → Tuesday launch → Wednesday staircase step → Thursday–Friday 15-minute reading only | Ch12; Ch17; Ch28 | [AUTHOR] |
| T-21 | Daily 15-minute routine: last 3 + last 7 days; campaign → ad set (3-day trend) → ad (frequency + CTR slope); order-sheet confirm %/RTO; 2 lines in the log, or "nothing" | Ch22; App. C.2 | [AUTHOR] |
| T-22 | Breakdowns to read: age/gender, placement, region (Dhaka vs outside + delivered rate), time (not on small data) | Ch22 | [⚠ VERIFY-META] |
| T-23 | Geo expansion: open divisions step by step, matched to courier coverage + RTO ("the ad reaches everywhere, parcels don't") | Ch26 | [AUTHOR] |
| T-24 | AOV levers: bundle (sheet + 2 cushion covers ৳1,990 vs ৳2,490 separately); free-delivery threshold (৳2,000+); checkout upsell; a one-line offer on the confirm call | Ch29 | [AUTHOR] [FICTION] (prices) |
| T-25 | Monthly catalog feed health check (wrong price / dead link = automated trust breaking) | Ch29 | [AUTHOR] |
| T-26 | Refresh calendar card per winner: launch date, frequency alarm 3.0, CTR peak + alarm, replacements ready, checkpoints. Archive winners, don't delete (they often revive after 60–90 days). | Ch30 | [AUTHOR] |
| T-27 | Policy fortress, checked monthly: 2 admins + 2FA; business verification done early; a second ad account in the same BM, lightly active; honest claims + LP match; backups of the customer list, creative bank and sheet kept outside Meta | Ch31; App. C.6 | [AUTHOR] [⚠ VERIFY-META] |
| T-28 | Rejection log (date \| ad \| policy cited \| my judgement \| action) + a short appeal note (facts + match + request; no anger or long story) | Ch31 | [AUTHOR] |
| T-29 | Sixteen inbox objection replies in 4 groups: price, trust, indecision, delivery. Principle: acknowledge the objection, then turn to proof. For indecision, one follow-up after 24h, only once. | App. O, pp.195–197 | [AUTHOR] |
| T-30 | 100 Bangla "power words" in groups: trust, offer, feeling, clarity/numbers, CTA, problem language, curiosity, relationship, season, convenience | App. L, pp.190–191 | [AUTHOR] |
| T-31 | Thirty-day organic content calendar. The top 3 organic posts each month become next month's ad-test candidates ("organic = free testing ground"). | App. G, pp.184–186 | [AUTHOR] |
| T-32 | Twelve angle → hook → copy combos, e.g. "torture test + test hook + PAS" | App. J, p.188 | [AUTHOR] |
| T-33 | Free toolbox: Ads Library; Events Manager Test Events + Pixel Helper; CapCut/InShot; Canva; Google Sheets; PageSpeed + your own phone on 4G; UTM builder; Business Suite inbox + saved replies (WhatsApp Business when bigger); a swipe folder. Warning: "tool-collecting is a sweet trap". | App. T, p.206 | [AUTHOR] [⚠ DATED] (tool names) |
| T-34 | Landing-page must-haves: image + price + CTA above the fold; 3 benefits; reviews; delivery/return terms; phone number; loads in 3 seconds on mobile | App. E | [AUTHOR] |
| T-35 | Negative comments: reply politely; hide abuse/spam; no delete wars. Hides and reports hurt ranking; ordinary criticism doesn't. | App. E | [AUTHOR] [⚠ VERIFY-META] |

---

## 8. Customer Psychology / Behavioral Claims

| ID | Claim | Locator | Tags |
|---|---|---|---|
| CP-01 | Bangladeshi buyers prefer inbox-first because of a trust gap, COD culture and a habit of asking and bargaining | Ch6 | [AUTHOR] |
| CP-02 | People stop for curiosity, shock, or a mirror of their own problem, not for the brand | Ch13 | [AUTHOR] |
| CP-03 | Content that looks like an ad gets skipped; content that looks like a friend's post stops thumbs. "Not looking like an ad IS the trick." | Ch12; Ch14 | [AUTHOR] |
| CP-04 | "Someone like me" (UGC) weighs far more than brand claims ("~10×" — rhetorical) | Ch16 | [AUTHOR] |
| CP-05 | COD buyers have 3 fears: being cheated, non-arrival, and the item not matching the photo | Ch15 | [AUTHOR] |
| CP-06 | Hiding the price attracts cheap curiosity and repels serious buyers | App. E | [AUTHOR] [CONFLICT → B13] |
| CP-07 | Most viewers watch with the sound off, so text overlays and captions are required | Ch13; Ch14 | [AUTHOR] |
| CP-08 | Day-1 discounts for everyone teach that the price is fake and that waiting pays | Ch29 | [AUTHOR] |
| CP-09 | Over-greedy offers ("90% off") pull non-serious orders that don't confirm | Ch32 | [AUTHOR] |
| CP-10 | Asking politely for an advance doesn't deter serious buyers; fakes flee | Ch33; App. B; App. E | [AUTHOR] |
| CP-11 | Salary rhythm: big-ticket sells in the first 10 days of the month; small-ticket/COD convenience sells at month-end | App. R, pp.202–203 | [AUTHOR] |
| CP-12 | One customer's annoyance reaches ten people's ears; so does one customer's care | App. Z | [AUTHOR] |

---

## 9. Statistics, Research Claims and External Evidence

The book cites **no studies and no external data sources**. Every number is the author's.

| ID | Statement | Locator | Status |
|---|---|---|---|
| ST-01 | "Experienced media buyers agree: 70%+ of results are now in creative's hands" | Ch12 | Unsourced practitioner-consensus claim [AUTHOR] |
| ST-02 | Meta guidance: ~50 optimisation events per ad set per week to exit learning | Ch18; Ch21 | Attributed to Meta [⚠ VERIFY-META] |
| ST-03 | iOS 14.5 ATT (2021) caused lost browser signal; "Ads Manager ≠ real orders is the rule of the game now" | Ch4 | Historical fact (ATT launched 2021) + author interpretation |
| ST-04 | Default attribution 7-day click + 1-day view for Sales | Ch23; App. H | [⚠ VERIFY-META] |
| ST-05 | Bangladesh is "among the cheapest CPM markets, rising yearly" | Ch2 | [AUTHOR] unsourced |
| ST-06 | "Big agencies test 20–50 creatives/month; maybe 2 of 10 win" | Ch12 | [AUTHOR] |
| ST-07 | The first carousel card decides "~80%" | Ch14 | [AUTHOR] rhetorical |
| ST-08 | A new hook revives a fatigued ad "for weeks in ~70% of cases" | Ch30 | [AUTHOR] |
| ST-09 | CTR falling all week is fatigue "90%" of the time | Ch32 | [AUTHOR] |
| ST-10 | Few admins + 2FA + backup admin "prevent 90% of danger" | Ch3 | [AUTHOR] |
| ST-11 | CTM + 5-minute reply + template "doubles" chat→order % | Ch6 | [AUTHOR] |
| ST-12 | UTM + "how did you hear" column gives an "80% clear picture"; monthly side-by-side "ends 95% of confusion" | Ch23 | [AUTHOR] rhetorical |
| ST-13 | "In most BD e-com accounts broad/Advantage+ wins after 7 days" | Ch8 | [AUTHOR] |
| ST-14 | 90 serious days puts you "ahead of 95% of boost-marketers" | Ch34 (diagram) | [AUTHOR] rhetorical |
| ST-15 | Stable profitable machine in 2–3 months; first order in days | App. E | [AUTHOR] |
| ST-16 | Restriction lasts hours to days, with no guarantee | App. E | [AUTHOR] [⚠ VERIFY-META] |

---

## 10. Case Studies and Examples

All characters are fictional by the book's own statement. The author says the numbers are drawn from real accounts, but this is unverified. **Treat all of these as illustrations [FICTION].**

**CS-01 — Boost trap** (Ch1): ৳42,000 boost over 3 months → 1,900 likes, 11 inbox messages, 2 sales.

**CS-02 — Sadia's Home Collection** (Ch33, pp.141–145). A volume game:
- AOV ৳1,290 → ৳1,740 with bundles.
- Contribution before ads ~36%.
- Hybrid website + inbox.

| Month | Daily spend at month end | True CPA | Delivered orders | Key event |
|---|---|---|---|---|
| 1 | ৳600 | ৳415 | ~40 | Setup, pixel, interest tests ("tuition fee") |
| 2 | ৳1,200 | ৳328 | ~105 | Broad won; first UGC winner; funnel on |
| 3 | ৳2,500 | ৳296 | ~240 | Testing wheel regular; CBO scaling begins |
| 4 | ৳4,500 | ৳312 | ~415 | Staircase; one rollback; bundle launch |
| 5 | ৳7,000 | ৳305 | ~640 | ASC at 25%; RTO 19% → 11% |
| 6 | ৳10,000 | ৳318 | ~900 | Full 3-engine; revenue ~৳15.6 lakh/month |

6-month totals: ad spend ~৳7.7 lakh, delivered revenue ~৳38 lakh, blended MER ~4.9.

Lessons the book draws:
- Month 1's "failure" bought 40 purchase signals.
- The written rollback rule handled a bad step.
- Bundles grew profit while CPA stayed flat.
- RTO fell via a ৳100 advance in far districts + double confirm.

**CS-03 — Aurelia (Imran)** (Ch33; App. M). A margin game: premium jewellery, AOV ৳4,800.
- Channel: Sales + WhatsApp destination; cost/conversation ৳38; conversation→order 11%.
- Creative: macro close-up video + try-on UGC; carousel with the hero piece first.
- Audiences: value-based lookalike + broad.
- Advance: 20% bKash (RTO ≈ 0).
- Retargeting: checkout-abandoners with certificate videos + reviews.
- After 6 months: ~৳3,500/day; true CPA ৳920; ~110 delivered/month; MER ~5.2 (Ch33) or ~5.0 (App. M). See §17.

**CS-04 — Zero-taka start mini-case** (Ch33). ৳12,000/month, owner only, mixed household products. One broad ad set at ৳400/day + weekend ৳150 BOF; 2 new creatives/week.

| Month | Delivered | CPA | Note |
|---|---|---|---|
| 1 | 22 | ৳310 | Near breakeven |
| 2 | 45 | ৳265 | — |
| 3 | 70 | ৳240 | "First clear five-figure monthly profit" |

**CS-05 — Kill-log reading** (Ch17). The book's worked verdicts:

| Ad | Result | Verdict |
|---|---|---|
| UGC-Price-A | CPA 307, CTR 2.4%, thumbstop 31% | Winner |
| UGC-Prob-B | CPA 637 | Retest: keep the hook, shorten the body |
| IMG-Gift-C | 0 purchases, CTR 0.6%, thumbstop 11% | Kill — hook dead |
| VID-Proof-D | CPA 560, good CTR | Kill, but landing-page problem suspected |

**CS-06 — Staircase log** (Ch25):

| Daily budget | CPA | Daily profit | Note |
|---|---|---|---|
| 2,500 | 295 | 4,900 | — |
| 3,100 | 302 | 6,100 | — |
| 3,900 | 338 | 6,800 | — |
| 5,000 | 421 | 5,200 | Alarm |
| 3,900 | 352 | 6,500 | Rollback |
| 3,900 | 311 | 7,400 | New hooks; resume |

"The next step's key is often in creative, not money."

**CS-07 — Monthly reconciliation, Jul 26** (Ch23; App. M):

| Line | Value |
|---|---|
| Spend | ৳62,000 |
| Meta purchases | 310 |
| Sheet placed / confirmed / delivered | 298 / 276 / 267 |
| Delivered revenue | ৳344,430 |
| True CPA | ≈ ৳232 |
| MER | ≈ 5.55 |
| Meta-to-true ratio | ~1.16× |

**CS-08 — Fatigue story** (Ch30): frequency 1.4 → 3.6; CTR 2.1% → 0.9%; CPA 160 → 310.

**CS-09 — Broad vs interests** (Ch8): interest ad sets at CPA ৳210/৳240 vs broad at ৳155.

---

## 11. Metrics / Benchmarks

**11a. Bangladesh benchmark table — Appendix B, pp.165–167 (verbatim ranges).**

The author's framing: "a general picture from e-commerce experience — a starting compass, not a destination". Ranges shift with season, product, creative and your maths. "Your own account data is the only final truth — run 2 weeks and write your own benchmark." Outside the range means "ask why", not "bad". All rows are `[AUTHOR]` E4 `[⚠ DATED]`.

| Metric | Range | Author's reading note |
|---|---|---|
| CPM (feed, broad) | ৳40 – ৳180 | Higher for narrow audiences or in season; your own 30-day average is the real base |
| CTR (link) | 1.5% – 4% | < 1% suspect the hook/creative; 4%+ creative on fire |
| Thumbstop | 20% – 35% | < 15% hook dead |
| CPC (link) | ৳3 – ৳12 | A child of CPM and CTR; don't chase it separately |
| LP view rate | 70% – 85% | Below that, fix site speed first |
| CVR (website) | 1% – 3% | Mirror of offer + trust + checkout |
| Chat → order | 8% – 20% | — |
| CPA, bedsheet-type (৳1–1.5k AOV) | ৳80 – ৳250 | Meta-ledger CPA; compute true CPA separately |
| CPA, fashion/accessories | ৳60 – ৳200 | — |
| CPA, premium (৳4k+) | ৳400 – ৳1,200 | Read against AOV |
| Confirm % | 80% – 92% | Below → offer/SOP leak |
| Delivered % of shipped | 85% – 93% | i.e. RTO 7–15%; 20%+ alarm |
| Blended MER (healthy) | 3.5 – 6+ | Margin-dependent; compute your own breakeven MER first |
| Cost per conversation | ৳15 – ৳60 | Jewellery at the high end |
| Average reply time | < 5 min | 1 hour = half the conversation money wasted |
| Order → confirm (message funnel) | 80% – 92% | — |
| Advance acceptance (far areas) | 50% – 75% | — |
| Team time per conversation | 3 – 8 min | More = weak saved replies |

**11b. Decision thresholds used elsewhere in the book** (all `[AUTHOR]`)

| Metric | Threshold | Locator |
|---|---|---|
| Frequency (prospecting) | > 3 = fatigue signal | Ch30; App. E |
| Frequency (retargeting) | > 5–6 | Ch29; Ch30 |
| Frequency for scale readiness | < 2–2.5 | Ch24 |
| CTR drop | −30% from its own peak = fatigue signal | Ch30 |
| Kill: spend with 0 purchases | > 2–3 × target CPA | Ch17 |
| Kill: CTR + thumbstop | < 0.8–1% and < 15% | Ch17 |
| Winner evidence | ≥ 8–10 conversions | Ch17 |
| Scale readiness | CPA stable 5–7 days; ≥ 30–50 conversions | Ch24 |
| Rollback | CPA > target + 30% for 2 days | Ch25 |
| LP view rate alarm | < 70–80% of clicks | Ch32 |
| Site speed | > 3 s on mobile 4G = fix first | Ch32; App. E |
| RTO | 8–10% "normal" (Ch6); > 20% alarm | Ch6; App. B |
| EMQ | 6+ with phone = "strong enough" | Ch4 |
| Customer-list match rate | 50–70% fine | Ch9 |
| Ads per ad set | 3–5 in tests; 10–15 → half get no delivery | App. E |
| Learning exit | ~50 events/ad set/week | Ch21 [⚠ VERIFY-META] |

**11c. Formula sheet — Appendix M, pp.192–193** (all `[DEF]`, worked with the book's fictional numbers)

| Formula | Worked example |
|---|---|
| Contribution/order = Price − (COGS + pack + RTO share) | 1,290 − 820 = ৳470 |
| Breakeven CPA = Contribution | ৳470 |
| Target CPA = 60–75% × breakeven | ~৳300–350 |
| Floor daily budget = 3–5 × target CPA | ৳900–1,500 |
| Ideal weekly budget = 50 × target CPA | ৳15,000 |
| True CPA = Spend ÷ Delivered | 62,000 / 267 = 232 |
| AOV = Revenue ÷ Orders | 344,430 / 267 = 1,290 |
| ROAS (platform) | Meta revenue ÷ spend |
| Blended MER = Total revenue ÷ Total spend | 344,430 / 62,000 = 5.55 |
| Breakeven ROAS = 1 ÷ margin % | 1 / 0.36 ≈ 2.8 (App. E: 35% → ~2.9) |
| CTR | Link clicks ÷ impressions |
| Thumbstop | 3s plays ÷ impressions |
| LP view rate | LP views ÷ clicks |
| CVR | Purchases ÷ LP views |
| Frequency | Impressions ÷ reach |
| Confirm % | Confirmed ÷ placed |
| Delivered % | Delivered ÷ shipped |
| RTO cost per delivered order | (RTO % × two-way shipping) ÷ delivered % |
| Working capital | ≈ (daily ad + daily COGS) × cash-lag days |

Imran's numbers in App. M: AOV 4,800; contribution ~2,050; target CPA (60%) ~1,230; true CPA 920; ৳3,500/day; ~110 delivered/month; MER = (110 × 4,800) ÷ (3,500 × 30) ≈ 5.0.

**11d. Budget allocations** (all `[AUTHOR]`)

*Account split (Ch18)*
- TOF 65–70%, testing 20%, BOF 10–15% at ৳60k/month.

*Scenarios (Ch18)*

| Monthly budget | TOF | Testing | BOF | ASC |
|---|---|---|---|---|
| ৳30k | 800/day × 1 ad set | inside TOF | ৳150, 2–3 days/week | — |
| ৳60k | 1,300/day | 400/day | 250/day | — |
| ৳150k | 3,200/day CBO | 900/day ABO | 500/day + DPA | 400–500/day |

*ASC split over time (Ch27)*

| Stage | Manual | ASC |
|---|---|---|
| First month | 70–80% | 20–30% |
| ASC proven | 50–60% | 40–50% |
| Mature | 30–40% | 50–60%+ |

---

## 12. Author Philosophy / Opinions

- "Make a machine, not luck." / "Test. Scale. Repeat." (p.218)
- "You buy data, not ads." The first month is "tuition fee". (Ch33; Ch35)
- "Respect winners, don't worship them."
- "Storm ≠ climate": separate your identity from results. (Ch35)
- "Knowledge comes from the book, skill from the calendar." (App. W, a 30-day habit tracker; 24+ ticks in 30 days = habit formed)
- "Tools are machines, not craftsmen." AI tools speed up making, but angle, audience and proof decisions are "the 70%". (App. E)
- Agencies that "guarantee results" can't; nobody can guarantee Meta results. (App. E)
- "Your competitor is a week behind." Your moat is testing speed, the buyers list and relationships. (App. E)
- "Comparing with a neighbour: you only see their ads; compare with your own last month." (App. E)
- "Mistakes are not the sin; paying for the same mistake twice is." (App. U)
- Owner's monthly job once follow-ups are delegated: check what % of the buyers list bought again — "the sound of the LTV wheel turning". (App. Z)
- Promotional: the last page invites contact on WhatsApp for "more professional Bangla tech e-books"; the back cover sells website development. **Not marketing knowledge.**

---

## 13. Limitations and Boundary Conditions

**Stated by the book**
- The benchmarks are a starting compass. Your own account data is final; write your own benchmark after 2 weeks. (App. B)
- Numbers are personal; rules are universal. (Ch33; App. M)
- Broad targeting fails on very small budgets, ultra-niche products and near-zero pixel data. (Ch8)
- Lookalikes and interests can still win; retest periodically. (Ch8; Ch10)
- Holdout/incrementality testing is "a game for big players". (App. A)
- A "half budget" path takes more weeks in the same order; inbox-only businesses use sheet milestones instead. (Ch34)
- Meta's names and setups change ("names change; principle same"). (Ch27)
- Kill-rule numbers must be adjusted to your own target CPA. (Ch17)

**Noted by the reviewer (Claude)**
- No data is shown for any rule or benchmark. All benchmarks are single-source, tier-C, Bangladesh e-commerce only (largely low-ticket COD). They don't transfer to services, lead gen or other markets without testing.
- The case studies are fictional, so they can't serve as evidence.
- A large share of the advice depends on Meta's current interface and defaults (§14). Published 2026, but Meta changes quickly.
- No measurement beyond the Meta-vs-sheet reconciliation. There is no method for causal measurement at small scale, which matches the corpus gap noted in the audit.
- Commercial interest of the publisher (websites) — see §1.

---

## 14. Claims Requiring External Validation (check against current Meta documentation)

1. ~50 optimisation events/week to exit learning, and the "learning limited" definition. (Ch21)
2. Which edits reset learning, incl. the "+50% budget = reset" and "±20–30% usually not" claims. (Ch21; App. E)
3. Default attribution setting (7-day click + 1-day view) and attribution on click date. (Ch23)
4. The ODAX objectives list and which objective/destination combos exist for message ads. (Ch5; Ch6)
5. Advantage+ audience behaviour (suggestions vs hard limits; audience controls). (Ch8)
6. Advantage+ Shopping / unified Advantage+ sales campaigns: current form, existing-customer cap, setup. (Ch27)
7. CBO (Advantage campaign budget) behaviour and the minimum/maximum spend controls. (Ch19)
8. Bid strategy names and behaviour (cost per result goal, bid cap, ROAS goal). (Ch20)
9. Lookalike seed minimum (100) and percentage ranges; custom audience retention windows. (Ch9; Ch10)
10. Detailed-targeting options listed as "BD proxies" (many have been removed or merged by Meta). (Ch7)
11. CAPI dedup via `event_id`; EMQ scale and parameters. (Ch4)
12. Ad account currency/time zone can't be changed later. (Ch3)
13. Policy statements: personal attributes, before/after, misleading claims, brand misuse, landing-page quality, the Account Quality appeal flow, and the ban-evasion rules. (Ch31)
14. Text-heavy images are "no longer blocked by policy". (Ch14) — consistent with Meta retiring the 20% text rule in 2020; confirm.
15. Special ad categories list. (Ch5)
16. Placement aspect ratios and safe zones. (Ch14)
17. Dayparting requires a lifetime budget. (App. A)
18. Payment in Bangladesh via a bank-endorsed dual-currency card; threshold billing. (Ch3) `[⚠ DATED]`

---

## 15. Candidate Marketing OS Entries — *Claude's selection, not book content*

These are the items most directly usable as untested starting rules or templates. Each traces to a rule above. Status for all: **untested**.

| ID | Candidate | From | Type |
|---|---|---|---|
| OS-B10-01 | Unit-economics worksheet: contribution → breakeven CPA → target CPA → floor budget (App. V.1) | F-06; App. V | Template |
| OS-B10-02 | Monthly Meta-vs-sheet reconciliation, true CPA, MER, Meta/true ratio (App. V.2) | F-14 | Template |
| OS-B10-03 | Kill rules written before every test launch | DR-24 | Rule |
| OS-B10-04 | Staircase +20–30% with written rollback rule | DR-25, DR-26 | Rule (⚠ conflicts with B11 — resolve in map) |
| OS-B10-05 | Floor budget ≥ 3–5 × target CPA per ad set | DR-27 | Rule (⚠ verify the 50-event basis) |
| OS-B10-06 | Fatigue = 2 of 4 signals → refresh ladder | DR-31 | Rule |
| OS-B10-07 | Metric-chain diagnosis + 12-fires triage | F-13, F-21 | Diagnostic |
| OS-B10-08 | Launch checklist C.1; tracking QA C.5; policy fortress C.6 | App. C | Checklist |
| OS-B10-09 | Daily 15-minute routine + Saturday weekly review | T-21; App. C.2–C.3 | Routine |
| OS-B10-10 | Confirm-call rule: 2 tries → SMS → silent = no ship | DR-39 | Rule |
| OS-B10-11 | Give the price clearly in copy and first reply | DR-21 | Rule (⚠ conflicts with B13) |
| OS-B10-12 | Scale-readiness 4 doors + 10-question score | DR-32 | Diagnostic |
| OS-B10-13 | Naming convention + order-sheet columns | T-02, T-04 | Template |
| OS-B10-14 | Bangladesh benchmark ranges as *starting hypotheses* only, replaced by own 2-week data | §11a | Benchmark sheet seed |
| OS-B10-15 | Test log + daily log columns (App. I) | App. I | Template |
| OS-B10-16 | Post-delivery 7-day care + 60-day winback sequences | F-26 | Template |
| OS-B10-17 | Seasonal calendar: learn in cheap-CPM windows, harvest at peaks | DR-43; App. R | Planning rule |
| OS-B10-18 | Never evade a restriction; keep transparent redundancy prepared in advance | DR-37; T-27 | Rule (⚠ verify) |

---

## 16. Source Map

| Pack section | Book parts used |
|---|---|
| §1 Metadata | Front matter pp.1–9; last page p.218; thank-you p.219; back cover p.220 |
| §2 Thesis | Front matter; Ch34–35; last page |
| §3 Concepts | Ch1–35; App. A glossary pp.156–164 |
| §4 Principles | Ch1, 2, 3, 12, 15, 17, 18, 22, 23, 25, 26, 33, 35; App. E, U |
| §5 Frameworks | Ch2, 5, 6, 9–12, 16–19, 22–30, 32, 34, 35; App. K p.189, X pp.212–213, Z pp.216–217 |
| §6 Decision rules | Ch3–33; App. B, D, E, H, R, U |
| §7 Tactics | Ch2–31; App. D, E, F pp.182–184, G pp.184–186, J p.188, L pp.190–191, O pp.195–197, S pp.204–205, T p.206, Y pp.214–215 |
| §8 Psychology | Ch6, 12–16, 29, 32, 33; App. B, E, R pp.202–203, Z |
| §9 Statistics | Ch2–34; App. E |
| §10 Cases | Ch1, 8, 17, 23, 25, 30, 33 pp.141–145; App. M pp.192–193 |
| §11 Benchmarks | App. B pp.165–167; App. M pp.192–193; Ch4, 6, 9, 17, 18, 21, 24, 25, 27, 29, 30, 32; App. E |
| §12 Philosophy | Ch33, 35; App. E, U pp.209–210, W p.211, Z; last page |
| Not separately extracted | Part reviews + quizzes (pp.38–39, 59–60, 84–85, 106–107, 128–129); App. P 35-line recap pp.200–201; App. Q quiz answers pp.198–199; App. H settings cheatsheet p.186 (summarised in DR-07/09/25/29); App. N quick-reference p.194 (= Ch32); App. V worksheets pp.207–208 (= F-06, F-14, DR-33). These repeat chapter content. |

**Appendix R — Bangladesh marketing calendar, 14 moments** (pp.202–203), for the record:

| Moment | Move |
|---|---|
| Pre-Ramadan | Test now for Eid winners |
| Ramadan + Eid-ul-Fitr | CPM peak; proven winners only; stock first |
| Post-Eid 2–3 weeks | Cheap CPM; learning/testing season; re-sell to past buyers |
| Eid-ul-Adha | Recycle the lessons from Eid-ul-Fitr |
| Monsoon | Slow delivery; home-comfort angle; careful courier promises |
| Autumn festive season | Gift angle; carousel/collection |
| 11.11 mega-sale | Honest offers; comparison angle |
| Wedding season (Nov–Feb) | Newly-married targeting + gift copy |
| Winter peak (Dec–Jan) | Stock winter products early |
| February | Gift + identity; Bangla-pride content |
| Pohela Boishakh | Local/heritage products and creative |
| Month-end vs month-start | Push big-ticket in days 1–10; small-ticket/COD convenience at month-end |
| Post-Boishakh quiet window | Last cheap window before the Eid cycle; run the year's big creative tests |
| School opening / session start | Utility angle (tiffin, bottle, home organising) |

Pro tip: "In every season the rule is one: crowded times are for harvesting, not learning."

---

## 17. Unresolved / Ambiguous Items

| ID | Item | Type | Locator |
|---|---|---|---|
| U-01 | **RTO "normal" range.** Ch6 says 8–10% is normal; App. B's delivered 85–93% implies RTO 7–15%. Ch6's own example uses 12%. | [INTERNAL] | Ch6; App. B |
| U-02 | **Imran's true CPA.** The book says ৳920, but its own numbers (৳3,500/day × 30 ÷ 110 delivered) give ≈ ৳955. | [INTERNAL] arithmetic | Ch33; App. M |
| U-03 | **Imran's MER.** ~5.2 in Ch33 vs ~5.0 in App. M (where the calculation is shown). | [INTERNAL] | Ch33; App. M |
| U-04 | **Three-engine split.** The text says scaling 40–50% and ASC 20–35%; the diagram says 40–60% and 20–40%; the "entering scale" scenario has scaling at 60%. | [INTERNAL] | Ch28 |
| U-05 | **90-day milestone.** "2.5–3× daily spend" in the text vs "3× ad spend" in the diagram. | [INTERNAL] minor | Ch34 |
| U-06 | **Funnel splits.** Ch11 gives TOF/MOF/BOF 70–80/10–15/5–10; Ch18 gives TOF 65–70 / testing 20 / BOF 10–15. Different frames (funnel vs account), not a contradiction, but keep both visible. | Ambiguous | Ch11; Ch18 |
| U-07 | **"Meta guidance ~50 events/week."** The book attributes this to Meta but gives no reference. | Needs verification | Ch18; Ch21 |
| U-08 | **Publisher's interest.** Does the website-hybrid recommendation reflect the publisher's business? No way to tell; flagged only. | Bias flag | §1 |
| U-09 | **UGC-for-discount** (15% off the next order for a 30-second video). Whether this needs disclosure under Meta's branded-content rules or local consumer rules isn't discussed. | Needs verification | Ch16 |
| U-10 | **Author identity.** "StackAlix" appears to be a company/brand; no individual author is named. The earlier note "Stack Alix" is corrected to "StackAlix". | Metadata | p.219 |
| U-11 | **The earlier audit's "gap in the unit-economics formula" is resolved.** The original includes RTO, and delivery is customer-paid in the example. Courier COD fees and gateway/marketplace fees are mentioned only in Ch32 fire 10 ("open courier economics"), not inside the formula. | Resolved, with note | Ch6; Ch18; Ch32 |
