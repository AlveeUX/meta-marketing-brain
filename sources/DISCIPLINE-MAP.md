# Discipline Map v1 — what your 13 books agree on, disagree on, and leave open

Built 2026-10-01 from the 13 book packs (`sources/`) and the Meta platform check (`map/PLATFORM-CHECK-2026-10.md`).
Status: **draft for Checkpoint 2.** It changes as your campaign results come in.

> **How to read this**
> - **Settled** means several books agree. When the books are independent (different authors, not copying each other), the grade is at least **E3**.
> - **Contested** means books disagree. Each conflict has an ID (K-01…) and a suggested way to settle it, usually "test it on a real campaign".
> - **Open** means the books are silent or thin. Those gaps are filled by Meta's documentation, by your own results, or later by a new book.
> - The evidence scale (E1–E5) is defined in `sources/REGISTRY.md`. In short: E1 = repeated research, E2 = one study or Meta's own data, E3 = several independent practitioners, E4 = one author, E5 = a guess.
> - Book IDs: B01 Influence · B02 StoryBrand · B03 This Is Marketing · B04 Made to Stick · B05 Contagious · B06 Jab Jab Jab · B07 1-Page Marketing Plan · B08 Kingsnorth · B09 Dolbec · B10 Meta Ads Mastery · B11 Bangla Scale · B12 সহজ পাঠ · B13 Masterplan.
> - Lines marked **Claude's note** are my reasoning, not book content.

---

## The one-page view

| # | Domain | Who covers it | Best evidence | State | The one thing to know |
|---|---|---|---|---|---|
| D1 | Strategy & positioning | B02 B03 B04 B07 B08 B09 B13 | E3 | Mostly settled | Be specific about who you serve, and sell the outcome, not the features |
| D2 | Customer psychology | B01 B02 B03 B04 B05 + BD books | **E1** | Settled | Social proof, reciprocity, authority, real scarcity and loss aversion are research-backed |
| D3 | Offer & pricing | B01 B02 B03 B05 B07 B10 B11 B13 | E3 | **Contested** | Remove the buyer's risk. Discount-led vs value-priced is unresolved (K-11). |
| D4 | Messaging & copy | B02 B04 B07 B09 B10 B12 B13 | E3 | Settled | One message, one CTA, concrete words, the customer's own language |
| D5 | Creative | B04 B05 B06 B10 B11 B12 B13 | E3 (E2 parts) | Mostly settled | The first 3 seconds carry the message; native beats polished |
| D6 | Funnel & conversion | B02 B07 B08 B09 B10 B11 B12 B13 | E3 | **Contested** | Lead magnet vs direct inbox sale (K-01); show or hold the price (K-02) |
| D7 | Account setup & tracking | B10 B11 B13 + Meta | E2 | Mostly settled | Own your Business Manager and pixel; Purchase events with value; pixel + CAPI |
| D8 | Audience & targeting | B03 B07 B08 B10 B11 B13 + Meta | E2 (platform) | Settled, with changes | Niche *message*, broad *delivery*. Detailed-targeting exclusions are gone. |
| D9 | Budget, bidding, learning | B10 B11 B12 B13 + Meta | E2 | **Contested** | Budget from your margin math; Meta's learning rule is 50 events in 7 days (K-03) |
| D10 | Testing & optimisation | B08 B10 B11 B12 B13 | E3 | Settled basics, **thin** | One variable at a time, wait before judging. No book covers test statistics. |
| D11 | Scaling | B03 B08 B10 B11 + Meta | E3 | **Contested** | Scale in steps with a rollback rule; the step size is disputed (K-04) |
| D12 | Measurement & reporting | B05 B06 B07 B08 B10 B11 B12 B13 + Meta | E3 | Settled principle, **thin** method | Judge profit in your own sheet, not Meta's numbers. Attribution changed in 2026. |
| D13 | Retention, LTV, word of mouth | B01 B02 B05 B07 B08 B09 B10 B12 B13 | E3 (E2 parts) | Mostly settled | The buyers list is an asset; ask for reviews after delivery |
| D14 | Policy & ethics | B01 B04 B10 B11 B12 + Meta | E2 | Settled | No fake proof or urgency, no personal attributes, never evade a ban |
| D15 | Operations (COD, inbox, RTO) | B10 B11 B12 B13 | E3 (BD only) | Settled | Reply in minutes, confirm before shipping, take an advance where risky |
| D16 | Organic content & community | B06 B07 B09 B10 B12 B13 | E3 | Settled | Give value before asking; use organic winners as ad-test candidates |

**Biggest gaps** (no book covers them well):
1. Customer research methods
2. Testing statistics (how many orders before a result is real)
3. Incrementality — did the ad *cause* the sale?
4. Offer design
5. Services and lead-gen clients (the BD books are about e-commerce products)
6. The Ehrenberg-Bass counter-view: "reach many, not a niche"

---

## D1 · Strategy & positioning

**Settled**
- **Be specific about who you serve.** B03 says serve the smallest viable market. B07 says "an inch wide, a mile deep". B02 says one main desire per campaign. B04 says one core message. — **E3** (four independent authors).
- **Sell the outcome or feeling, not the features.** B02 (the internal problem), B03 (the drill bit, status), B07 (benefits), B09 (customer representation), B12 (benefit + emotional benefit). — **E3**.
- **Ads can't save a bad product.** B10 says "ads make a wrong product fail faster". B02 says messaging can't fix product, price or fulfilment. B13 says sell what already sells. — **E3**.
- **Plan from the business model, not the channel.** B08 (business model decides channels), B09 (RACE), B07 (one-page plan). — E3 as a principle; each framework itself is E4.

**Contested**
- **Invent something remarkable (B03) vs sell what already sells (B13).** This is a context difference. B13 is about low-risk product selection for small sellers; B03 is about building a brand. *Claude's note:* for agency clients with existing products, use B13's demand check before spending. B03 matters when helping a client position.
- **Niche-first vs mass reach.** The books lean niche-first. The research-based counter-view (Ehrenberg-Bass) is **not in your corpus**, so this looks more unanimous than the field really is. B03 itself admits mass markets need network effects.

**Open**
- **How to research customers** (interviews, review mining, surveys). Only fragments exist: B10 says mine comments and inbox messages; B13 suggests Trends and competitor checks. → Gap G-01.

---

## D2 · Customer psychology & persuasion

**Settled — your strongest domain**
- **The core levers are research-backed** (B01, E1 as described in the book):
  - social proof, strongest with similar others and under uncertainty
  - reciprocity
  - commitment and consistency
  - liking
  - authority
  - scarcity
  - unity / shared identity
- **Loss aversion:** people care roughly 2–3× more about losing than gaining. Supported by B01 and B02 (Kahneman & Tversky). — **E1**.
- **Under time pressure or low involvement, people use shortcuts**; with high stakes they think carefully. (B01) — **E1**. *Claude's note:* this is why low-ticket COD impulse buys and high-ticket jewellery need different ads (see B10's two case studies).
- **A reason increases compliance, even a weak one, for small asks.** Langer study, corrected reading. (B01) — **E2**.
- **Identity drives action:** "people like us do things like this". B01 (unity), B03, B04 (identity appeals), B05 (social currency). — **E3**.
- **Real proof beats claims.** Real customers can out-credit experts (B04); peer reviews matter (B08, B09); testimonials and unboxing videos (B10, B12). — **E3**.
- **The BD-specific angle:** Bangladeshi buyers fear being cheated, the item not arriving, and the item not matching the photo (B10). The market is emotion-led, using family and small-happiness themes (B11). — E4 each.

**Contested**
- **K-12 · How strong should emotion be?** B05 says high arousal, even anger or anxiety, drives *sharing*. B02 says use moderate fear only. B03 says create tension, not fear. B01 warns that pressure triggers resistance. B04's best *giving* appeal is a sad, identifiable person. — **Goal difference:** sharing ≠ buying ≠ giving. Pick the emotion by the campaign goal.
- **Who asks vs what is said.** B01 says the messenger matters; B05 says the message drives spread. They apply to persuasion vs sharing respectively.

---

## D3 · Offer & pricing

**Settled**
- **Remove the buyer's risk.**
  - B02: agreement plan.
  - B07: "outrageous" guarantee.
  - B03: try first, pay if it works.
  - B10: COD + "open and check before paying" + 7-day return + real delivery count.
  — **E3**. *Claude's note:* in Bangladesh, COD is already partial risk reversal; whether adding a guarantee still lifts sales is untested (P-03).
- **Urgency must be real.** B01 (fakes backfire; pressure triggers resistance), B10 ("use urgency, don't invent it"). — **E3**. (B05 Rule 7 agrees that real time and quantity limits raise value, and recommends them; it doesn't discuss fakes.)
- **Show a reference price.** Deals are judged against an anchor (B05, E2); crossed prices must be real (B10). — E3.

**Contested**
- **K-11 · Premium price or discounts?**

  | Side | Books | Their position |
  |---|---|---|
  | Price signals quality | B01, B03, B07 | Under uncertainty "expensive = good"; charge more for transformation; raise stale prices |
  | Discount-led | B11, B13 | "20% off for 24 hours", "extra 10% today only", discounts for retargeting |
  | Middle | B10 | Never give everyone a day-1 discount (it teaches that the price is fake); use offers by funnel stage with real deadlines; prefer a direct price cut or free delivery to codes |
  | Warning | B03 | JCPenney lost over half its sales when it removed discounts from a bargain-hunting audience |

  — **Resolution: context + test.** Match the client's existing customers. Use B10's offer ladder as the default and test discount vs no-discount on the same product (P-04).
- **Showing discounts:** B05's rule of 100 says under $100 show "% off", over $100 show "money off". The threshold needs converting to taka and testing (E4).

**Open**
- **Offer design as a discipline** (bundles, tiers, guarantees, ascension) is thin. B07 and B10 give fragments. → Gap G-04.

---

## D4 · Messaging & copy

**Settled**
- **One message, one CTA.** B04 ("say three things, you say nothing"), B02 (one desire), B12 (one CTA per post), B10 (one CTA in the editing cuts), B04/B09 (choice overload). — **E3**.
- **Concrete and specific beats abstract:** numbers over adjectives, a human scale for numbers. B04 (E2 dual coding), B10, B07. — **E3**.
- **Write in the customer's own language.**
  - B10: Bangla/Banglish, the way customers write in the inbox.
  - B13: use the words of the customer's problem.
  - B03: match their worldview.
  - B10: mine comments for wording.
  — **E3**.
- **The ad and the landing page must match:** same offer, same price, same visuals. B09 (message match), B10 (a mismatch also causes ad rejection). — **E3**.
- **Name the customer's problem before the solution.** PAS (B10), AIDA (B10, B12), SB7's problem levels (B02), Problem → Solution → Proof (B07). — E3 on the idea; **no evidence that one framework beats another** (E4 each).

**Open**
- AIDA vs PAS vs SB7: which works best for BD Meta ads? → test P-05.
- Copy length: B10 says test short vs long, don't assume.

---

## D5 · Creative

**Settled**
- **The first seconds decide.** B10: the hook is the first 3 seconds, and thumbstop below 15% means a dead hook. B13: a strong hook in the first 3 seconds. B04: break an expectation, but only with your core message. — **E3**.
- **Native beats polished:** it should look like a friend's post, not an ad.
  - B06: platform-native.
  - B10: "not looking like an ad is the trick"; UGC.
  - B05: the product must be inside the story, or people share the story, not the brand (Evian).
  — **E3**.
- **Stories and single people beat statistics for emotion.** B04 (E2: donations fell ~40% when statistics were added). B05 adds: strip specs, keep emotion.
- **Show the process or proof:** demo, test, unboxing, behind the scenes. B10, B11 (production process for natural products), B06 (behind the scenes), B12. — **E3**.
- **Creative is the biggest lever on results.** B10 says "70%+ of results" — **E4, unsourced**. Claude's note: treat this as a working belief to check in your own logs, not a fact.

**Contested**
- **K-13 · Text on images. Resolved.** B12 says heavy text gets rejected; that's outdated, since Meta dropped the 20% rule in 2020 (platform check #9). B10: allowed, but clutter still hurts CTR.
- **K-08 · Before/after images.** B13 recommends them (quarantined for skin claims). B10 and B12 say avoid them for body or skin change. The platform check found trade-press reports that since 22 Jul 2026 Meta judges these by their claims rather than banning them outright, but this is **not confirmed by Meta**. → Keep "avoid for health, beauty and weight" until Meta confirms. A *product* before/after (an old sheet vs a new sheet, B10) is fine.

---

## D6 · Funnel & conversion

**Settled**
- **Landing pages:**
  - Clear in 5 seconds: B02 grunt test.
  - One goal per page: B09 1:1 attention ratio.
  - Above the fold: price, image and CTA (B10).
  - Loads in under 3 seconds on mobile 4G (B10).
  - Fewer, clearer form fields: B08, plus B01 (needs page check).
  — **E3**.
- **Inbox speed:** reply within about 5 minutes (B10); quick replies and automation (B12, B13). B03 cites "over 80% of home buyers hire the first broker who calls back" (E2 in another industry). — **E3** for BD inbox selling.
- **Follow-up wins sales.**
  - B07: "the money is in the follow-up".
  - B02: email drip.
  - B10: 7-day care and 60-day winback.
  - B13: post-purchase stage.
  — **E3**.
- **Every step must say "what happens next".** (B09, B02 plan, B10 order template.) — E3.

**Contested**
- **K-01 · Lead magnet first, or sell directly?**
  - B07 (+ B02's "transitional CTA", B09's gated content): give cold traffic a free lead magnet first.
  - B10–B13: sell directly via inbox/COD on first contact.
  - **Resolution: context.** B07 itself says lead capture underperforms for ultra-low-cost impulse goods. Use direct sale for low-ticket BD e-commerce; test lead magnets for high-ticket items, services and B2B (P-06).
- **K-02 · Show the price, or hold it back?**
  - B10: give it clearly in the post and the first reply. Hiding it brings cheap curiosity and wastes team time.
  - B12: give the price publicly in comments.
  - B13: tell the value and story first, then the price; a price-only reply makes the customer "disappear".
  - **Resolution: test.** B10 + B12 is the default (two books, with a stated reason). Test B13's script on one product (P-02).
- **K-14 · When does a website become necessary?**
  - B11: at 50–150+ orders/day, or when the inbox overloads.
  - B10: around 30+ orders/day, or low AOV + thin margin. High-ticket sells better by chat or call.
  - B13: "essential". *Claude's note:* B13's version may be a service pitch.
  - **Resolution:** use B10's and B11's triggers and log the actual order volume when the client switches.

---

## D7 · Account setup & tracking

**Settled**
- **Own your assets.** Your own Business Manager, 2 admins with 2FA, agencies as partners (never admin), customer list kept outside Meta. B10; B12 (backup admin). — E4.
- **Purchase events need value + currency (BDT).** Run pixel + Conversions API, deduplicated by matching event ID and event name. B10; **Meta confirms** (platform check #13). — **E2**.
- **Tracking QA before every launch:** run the full journey in Test Events, check the Purchase event fires once, check Pixel Helper. (B10) — E4.

**Contested**
- **K-05 · Own BM vs "authorized" accounts.** B11 says use authorized (verified-BM) accounts at scale. B10 says never run on someone else's BM or rent an agency account; if you must, take partner access into *your* BM and keep *your* pixel. → **Default B10.** It protects the client's data and history. B11's monthly-billing advantage can be had through your own verified BM.

**Platform changes (2026)**
- Ad account currency/time zone: Meta now has a "change" page, but it's unclear how it works. Still set them right at the start (check #12).

**Open**
- **Tracking for inbox-only businesses** (no website). B11 suggests data sharing and marking inbox orders as purchases or leads — ⚠ verify against Meta. → Gap G-07.

---

## D8 · Audience & targeting

**Settled**
- **Niche message, broad delivery.** *Claude's note, reconciling the books:*
  - B03, B07 and B02 say be specific about *who you serve* — a messaging and positioning decision.
  - B10 says target broadly and let the creative pick the buyer ("creative is the targeting").
  - These don't conflict: the niche lives in the ad, not in the audience settings.
- **Platform reality supports broad.** Advantage+ audience treats interests, age and lookalikes as *suggestions*. Only location, minimum age, custom-audience exclusions and language are hard limits (check #5). — **E2**.
- **Exclude recent buyers from prospecting.** B10, B11 (include ATC, exclude Purchase), B08. Custom-audience exclusions **still work** (check #6). — **E3**.
- **Warm audiences convert better and cheaper:** video viewers, engagers, add-to-cart. B10, B11, B13, B09. — **E3**. But keep retargeting small; B10 says 5–15%, because the hot pool runs out in about 2 weeks (E4).

**Platform changes (2026)** — the books are outdated here:
- **Detailed-targeting exclusions were removed in 2025**, and many interests were merged. Old ad sets using them stopped on 15 Jan 2026 (check #6).
- Lookalike: 100-person minimum confirmed; the API allows up to 20%. With Advantage+ audience on, lookalikes are suggestions (check #7).

---

## D9 · Budget, bidding & learning

**Settled**
- **Budget comes from your margin math, not mood.**
  - B10: contribution → breakeven CPA → target CPA (60–75%).
  - B11: net profit per order.
  - B13: 25–30% of selling price (E4, no basis given).
  - B08: the money "so what?" test.
  — **E4**. Only B10 links the budget directly to margin math; the others support the idea loosely.
- **Meta's learning rule:** about 50 optimisation events per ad set in 7 days. **Confirmed** via trade press quoting Meta's Help Center (check #1). Lower thresholds are rumoured but not published. — **E2**.
- **Don't judge too early.** B10: 48–72h hands off. B12: 24–72h. B11: at least 3 days on a daily budget. — **E3**.
- **Edits reset learning:** creative, targeting, optimisation event, new ad, pausing. Meta confirms; big budget changes "may" reset, with **no percentage given** (check #2). — **E2**.
- **Don't use Boost for sales; use Ads Manager with the Sales objective** (or a message destination). B10, B12, B13. B06's "boost your best posts" is 2013-era. — **E3**. *(K-09 resolved.)*

**Contested**
- **K-03 · How much budget for learning?**
  - B10: ideal weekly = 50 × target CPA; minimum daily = 3–5 × target CPA (a stated compromise).
  - B11: daily = past cost-per-result × 15–20. That's 105–140 results a week — more than the 50 it claims to need, so the numbers don't add up.
  - **Resolution: default B10.** Its ideal matches Meta's confirmed 50-in-7-days. Log the real learning exits (P-07).

---

## D10 · Testing & optimisation

**Settled (basics)**
- **Change one thing at a time.** B10 (one variable per test), B12 (one element), B08 (structured test-and-learn). — **E3**.
- **Test several creatives, cut losers, copy winners.**
  - B10: 3–5 angles in an ABO test.
  - B11: 3 creatives, duplicate the winner.
  - B13: 5–6 variations.
  - B12: kill the weaker ad.
  — **E3**.
- **Test the angle first, then the hook, then small details.** (B10's test pyramid) — E4.
- **Kill rules written before launch**, e.g. "spend > 2–3× target CPA with 0 sales → stop". (B10 only) — **E4**. Your own data must confirm the numbers.

**Open — thin**
- **How many orders before a result is real?** B10 says 8–10 conversions; B08 says significance needs enough traffic. No book teaches test statistics. → Gap G-02.
- **Testing structure inside Advantage+ sales campaigns** (2026 form) — no book covers it.

---

## D11 · Scaling

**Settled**
- **Fix conversion and operations before scaling.** B08 (fix conversion first), B10 (four doors: numbers, creative, ops, cash; "scaling kills the back rooms"). — **E3**.
- **Scale gradually; big jumps hurt.** B10 (example: 4× overnight nearly doubled CPA), B11 (big jumps restart learning). Meta confirms large budget changes can reset learning. — **E3**.
- **Scale sideways too:** new angles, new audiences, new formats. B10 (5 routes, new angle first), B11 (duplicate winners into custom, broad and lookalike audiences). — **E3**.
- **Scaling eats creative**, so keep 3–5 new creatives entering each week. (B10) — E4.

**Contested**
- **K-04 · Step size.**
  - B10: +20–30% every 2–3 days, with a rollback rule (CPA > target +30% for 2 days → step back).
  - B11: +10–15% every 3 days (another chapter: +15% every 2–3 days).
  - Meta: **no percentage given.**
  - **Resolution: test.** Pick one step size per client, write it in the brief, and log the result (P-08).

**Platform changes (2026)**
- **Advantage+ Shopping (ASC) is replaced by Advantage+ sales campaigns** (budget + audience + placements all on). The **existing-customer budget cap is gone**; Meta's workaround is two ad sets, existing customers vs excluding them. B10 Ch27–28 needs this translation (check #4).
- CBO ad-set spend limits now work as *averages*. Advantage+ campaigns may spend up to 75% over the daily budget on some days (check #8).

---

## D12 · Measurement & reporting

**Settled**
- **Likes and views aren't money.**
  - B13: "likes never pay the bills".
  - B06: likes ≠ revenue.
  - B08: reject vanity metrics.
  - B05: Evian had record views but sales fell.
  - B10: hide reactions and likes from your columns.
  — **E3**.
- **Platform numbers ≠ real results.**
  - B10: three ledgers (Meta, order sheet, bank). Profit is judged on *delivered* orders: true CPA = spend ÷ delivered.
  - B08: channels double-count without attribution.
  — **E3**.
- **Every report must answer "so what, in money?"** (B08, B07, B10's MER meeting). — **E3**.
- **Read the metric chain to find the broken link:** CPM → thumbstop → CTR → landing page → conversion rate. (B10) — E4.

**Contested**
- **K-06 · What's a "good" CTR?** B10 says 1.5–4% *link* CTR; B11 says 2%+ *all* CTR; B12 says above 1% (type unspecified). They measure different things. → Use your own 30-day baseline, by product. Book ranges are only starting hints.
- **K-07 · When is frequency "fatigue"?** B10 says >3 for prospecting, 5–6 for retargeting, read together with a falling CTR. B12 says >5, with no time window. → Default B10, since it pairs frequency with a second signal.
- **K-15 · Judge by lifetime value or first-order CPA?** B08 and B09 say lifetime value; B09's "CLV ≥ 3× CAC" is, *Claude's note*, a subscription-business style benchmark. In BD COD many buyers buy once. B08 itself warns CPA still matters in one-purchase models; B10 allows a higher CPA only when repeat buying is real. → **Default: first-order true CPA.** Add repeat value once the client's data shows repeat rates.

**Platform changes (2026)**
- **Attribution changed.** The 7-day and 28-day view windows were removed on 12 Jan 2026. "Click" now means a *link* click only; likes, comments and shares count in a new 1-day "engage-through" window. The default for Sales is now 7-day click + 1-day engage-through + 1-day view (check #3). **Meta's reported purchases may not compare with older periods**, which is one more reason to judge in your own sheet.

**Open — thin**
- **Incrementality:** did the ad cause the sale, or would it have happened anyway? B10 calls holdout tests "a game for big players"; B08 lists attribution models; nothing on lift tests. → Gap G-03.

---

## D13 · Retention, LTV, referrals & word of mouth

**Settled**
- **Keeping customers is cheaper, and the buyers list is an asset.** B10 (compounding asset), B12, B07 (CLV levers), B08 (CRM), B09 (RFM, loyalty). — **E3**.
- **Ask for a review after delivery, and make it easy.** B10 (day 5 of the care sequence), B12, B13, B02 (testimonial prompt: before → frustration → turning point → life now). — **E3**.
- **Word of mouth:** frequent everyday cues and visible use keep people talking. (B05, partly E2)
- **Own your audience; don't rent it.** B03 calls social following "sharecropping"; B07 says build a list; B10 says keep a buyers list outside Meta. — **E3**.

**Contested**
- **K-17 · Rewards for referrals or reviews.** B07 says build an active referral system. B05 says cash rewards can crowd out natural sharing. B13 offers a discount for a review — ⚠ check Meta's and consumer rules on paid reviews. → Test small non-cash thank-yous; never pay for *positive* reviews.

---

## D14 · Policy, ethics & account health

**Settled**
- **No fake proof, fake scarcity or fake reviews.** B01, B10. — **E3**. All tactics in the quarantine list are banned from your system (`sources/AUDIT-01` §5).
- **No personal attributes** ("Are you overweight?"); talk about the product or benefit. B10, B11, B12; **Meta confirmed**, policy "Privacy Violations and Personal Attributes" (check #10a). — **E2**.
- **No unrealistic outcome promises** ("fair in 7 days", "100% cure", "lose 10 kg"). B10, B12; Meta's health policy (wording not confirmed, check #10c). — **E3**.
- **Never evade a restriction** with a new account, a new BM or someone else's card. B10 (B12 gives the appeal steps). **Meta's policy confirmed**, now called "Account Integrity" (check #11; page name confirmed, wording via trade press). A spare account made in advance is not banned, but *using* it to continue after a restriction is. — **E2**.
- **Fix the cause of a rejection before resubmitting**, since repeated rejections build up into "risky advertiser" status. (B10) — E4.

---

## D15 · Operations (COD, inbox, delivery, RTO)

**Settled — Bangladesh-specific, two or more independent BD practitioners**
- **Confirm every order before shipping.** B10: call twice → SMS → no answer = don't ship. B11: thank-you SMS, then a call. — **E3**.
- **Take an advance where the risk is high:** far districts, hill areas, known refusers. B10: ৳100–200, or 15–20% for high-ticket. B11: delivery charge in advance. — **E3**.
- **Use 2 or more couriers and compare them** on coverage, returns and COD fee. (B10, B11) — **E3**.
- **Count returns (RTO) in your profit math.** (B10. B11 P-08 shows returns as a big loss, but its profit formula has no RTO term.) — **E4**.

**Open**
- **The normal RTO rate:** B10 contradicts itself (8–10% vs 7–15%). Your own benchmark sheet will settle it.

---

## D16 · Organic content & community

**Settled**
- **Give value before you ask.** B06 (jab, jab, right hook), B07 (education-based marketing), B02 (give away the why and how), B09 (inbound). — **E3**.
- **Organic reach is small**, so paid spend is needed to reach people. (B06, B12) — **E3**.
- **Handle comments well:** reply politely, don't delete criticism, hide only abuse. (B10, B12) — **E3**.
- **Use organic winners as ad candidates.** B10 says your top 3 organic posts each month become next month's ad tests, run through the Sales test campaign. B10 does allow a *small* Boost push for an organic winner, just not as the sales engine (K-09).

---

## Conflict register (summary)

| ID | Conflict | Sides | Kind | Default until tested | Test |
|---|---|---|---|---|---|
| K-01 | Lead magnet vs direct sale | B07 B02 B09 vs B10–B13 | Context | Direct sale for low-ticket COD | P-06 |
| K-02 | Show price vs hold it back | B10 B12 vs B13 | Real disagreement | Show the price | P-02 |
| K-03 | Learning budget formula | B10 vs B11 | B11's numbers don't add up | B10 (matches Meta) | P-07 |
| K-04 | Scaling step size | B10 vs B11 | Real disagreement; Meta gives no % | Pick one, log it | P-08 |
| K-05 | Own BM vs authorized account | B10 vs B11 | Risk trade-off | Own BM | — |
| K-06 | Good CTR | B10 vs B11 vs B12 | Different metrics | Own baseline | Benchmark sheet |
| K-07 | Frequency fatigue level | B10 vs B12 | Real disagreement | B10 (two signals) | Benchmark sheet |
| K-08 | Before/after images | B13 vs B10 B12 (+ Meta change?) | Policy | Avoid for health/beauty | Re-check Meta |
| K-09 | Boost posts | B06 vs B10 B12 B13 | Era | No Boost for sales | Resolved |
| K-10 | Brand vs direct ads | B03 vs B07 vs B08 | Context | Measurable direct first | — |
| K-11 | Premium price vs discounts | B01 B03 B07 vs B11 B13 (B10 middle) | Context | B10 offer ladder | P-04 |
| K-12 | Emotion intensity | B05 vs B02 B01 B04 | Goal difference | Choose by goal | — |
| K-13 | Text on images | B12 vs B10 + Meta | Outdated | Allowed; keep it clean | Resolved |
| K-14 | When a website is needed | B10 vs B11 vs B13 | Context | B10/B11 triggers | Log |
| K-15 | LTV vs first-order CPA | B08 B09 vs BD books | Context | First-order true CPA | Log repeat rate |
| K-16 | Messenger vs message | B01 vs B05 | Goal difference | — | — |
| K-17 | Rewards for referrals/reviews | B07 B13 vs B05 | Real disagreement + policy | Non-cash thanks only | P-09 |

## Gap register

| ID | Gap | Why it matters | Fill it with |
|---|---|---|---|
| G-01 | Customer research methods | Your angles and copy depend on it | Research template (os/templates/02) using B10's comment/inbox mining; add a book later if needed |
| G-02 | Test statistics (sample size) | Avoid crowning lucky winners | Rule R-09's minimum (B10's 8–10 conversions) as a floor; add a source later |
| G-03 | Incrementality / lift | Know if ads cause sales | Monthly blended MER trend; holdouts later for big clients |
| G-04 | Offer design | Offers move CPA as much as creative | Log offer tests; consider a dedicated offer book |
| G-05 | Services & lead-gen clients | Your agency serves more than e-commerce | Use B02 B07 B09 frameworks; log carefully |
| G-06 | Reach-vs-niche counter-view (Ehrenberg-Bass) | The map looks more unanimous than the field is | Consider adding *How Brands Grow* later |
| G-07 | Tracking for inbox-only shops | Most BD sellers have no website | Verify B11's approach against Meta; log |

## Predictions to test first (they go into your campaign briefs)

| ID | Prediction | Settles |
|---|---|---|
| P-01 | A broad audience with 3–5 angles beats interest stacks on true CPA within 7 days (B10 ST-13) | D8 |
| P-02 | Price in the post + first reply gives a higher chat→order % than value-first (B10 vs B13) | K-02 |
| P-03 | Adding "open and check before paying + 7-day return" lifts CTR or conversion vs COD alone | D3 |
| P-04 | No day-1 discount + real-deadline offer at the ATC stage beats discount-for-all on contribution per order | K-11 |
| P-05 | PAS beats AIDA for problem-solving products | D4 |
| P-06 | For one high-ticket client, a lead magnet + follow-up beats direct inbox sale on cost per sale | K-01 |
| P-07 | Ad sets at ≥ 3–5× target CPA per day exit learning; below that they stay "learning limited" | K-03 |
| P-08 | +20% steps every 2–3 days keep CPA within target +30% | K-04 |
| P-09 | A non-cash thank-you increases review rate without lowering review quality | K-17 |
| P-10 | A new hook on a fatigued winner restores CTR to ≥ 80% of its peak (B10 claims ~70% of cases) | D5 |
