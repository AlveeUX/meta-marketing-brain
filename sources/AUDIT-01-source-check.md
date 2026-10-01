# Audit 01 — Source Check (Checkpoint 1)

Date: 2026-10-01 · Scope: all 13 book files · Status: **closed — decisions recorded in §9** (updated 2026-10-01 after reading the B10 original and converting B11–B13)
Book IDs follow `sources/REGISTRY.md`.

This audit checks the **files**, not marketing truth. It asks four questions:
1. Is each extraction complete?
2. Can every claim be traced back to the book?
3. Did NotebookLM add anything that isn't in the book?
4. What must be fixed or kept out before synthesis?

Where I flag a factual error, I explain how I know. Where I can't be sure without the original book, I say "check".

---

## 1. Summary

**Usable as they are (minor issues only):** B01 Influence, B02 StoryBrand, B03 This Is Marketing, B04 Made to Stick, B09 Dolbec.

**Usable, but with known problems to work around:** B05 Contagious, B06 Jab Jab Jab, B07 1-Page Marketing Plan, B08 Kingsnorth.

**Needed re-extraction — now done (see `sources/packs/`):**
- **B10 Meta Ads Mastery.** Re-extracted from the original book, including the Bangladesh benchmark table, checklists, case studies, FAQ and all appendices.
- **B11, B12, B13.** Converted into the standard 17-section pack from your text, with nothing added.

**Must be quarantined:** some tactics in B11 and B13 break Meta's advertising policies or help evade them (§5). They stay in the source layer for the record but never enter the Operating System.

---

## 2. Problems that affect every file

### 2.1 ID collisions and missing IDs
Two books were labelled B01 (StoryBrand and Dolbec). Two were labelled B03 (This Is Marketing and Made to Stick). Kingsnorth and Dolbec were both "DMS". Six books had no ID at all.

**Fix:** use the new B01–B13 registry IDs. The old IDs are kept in the registry for reference.

### 2.2 Three different extraction formats, plus raw text
- 6 files use the full 17-section pack.
- 3 use variant packs: B05 has a custom layout, B07 has 14 sections, B09 has 13.
- 2 are summaries: B10 and B13.
- 2 are near-full book text: B11 and B12.

During synthesis I can map different section names onto each other, so you **don't need to re-run everything**. But summaries and raw text have no evidence classification, limitations or "claims requiring validation". Those are exactly the fields the synthesis depends on.

### 2.3 Source locators are mostly not portable
Most citations look like `[13]` or `[19, 26]`. These are **NotebookLM passage numbers**. They only mean something inside that specific notebook. Outside NotebookLM they can't be traced to a page.

In several files, PDF export also fused citation numbers onto the text, which makes locations unreadable:
- B08 says "Location: Ch. 23" — it's unclear whether that means Chapter 23 or Chapter 2 plus citation 3.
- B01 says "pp. 3–579" — almost certainly pp. 3–5 plus citation 79.
- B09 says "Ch. 52223" — probably Chapter 5 plus citations 22 and 23.

**Fix:** treat the **chapter** as the reliable locator. Keep the NotebookLM notebooks; don't delete them. Before any claim becomes a decision rule in the OS, confirm it against the original book by chapter or page.

### 2.4 The labels don't mean what they seem to mean
- "[SOURCE FACT]" is used to mean "the book says this", **not** "this is true". For example, B06 labels a 2013 EdgeRank rule as SOURCE FACT. The labels SOURCE FACT and AUTHOR CLAIM are also applied inconsistently, even within one file.
- "Validation Required: NO" is **NotebookLM's own judgement**, not evidence. For example, B08 marks a 2014 Nielsen statistic as needing no validation.

**Fix:** I'll ignore these labels and re-grade every claim during synthesis using the E1–E5 evidence scale.

### 2.5 NotebookLM's own ideas are mixed in with the book's
Every pack has "Candidate OS entries", "Candidate hypotheses" and "Analytical application" sections. These are NotebookLM's suggestions, and some go beyond what the book says:

| File | Item | What NotebookLM added |
|---|---|---|
| B01 | CH-01, CH-02 | Invented specific numbers: ">25% less cart abandonment", ">30% conversion lift" |
| B04 | H-01 | Invented ">30% CTR" |
| B08 | OS-R01 | Extends a programmatic-display rule to "automatically pause … social" bidding, which the book doesn't say |
| B09 | OS-R2 | Hardens "CLV ≥ 3× CAC" into "pause acquisition spend", which is stronger than the book |
| B06 | OS-RULE-02 | Mentions "lookalike audiences", possibly an addition (check) |

**Fix:** candidate entries count as **hypotheses from NotebookLM**, never as source content. Invented numbers are dropped.

### 2.6 The extraction prompt may have leaked content between books
B09 Dolbec opens with a notice: the prompt template contained Seth Godin–specific terms (Smallest Viable Market, The Dip, Zipcar, Patagonia), so it created placeholder entries marked "NOT IN SOURCE". That means **the same template was probably used for other books**.

I didn't spot obviously imported Godin content elsewhere, but I can't rule it out without the books.

**Fix:** a spot-check rule. If a concept appears in two books with **identical wording**, I'll flag it for checking against the originals rather than counting it as agreement.

### 2.7 Leftover chatter from NotebookLM
- B06 ends with "Let me know if you would like me to generate…"
- B07 begins with "I have dispatched the generation of a Source Intelligence Report in your Studio panel…"

These are harmless but not book content. They'll be ignored. I haven't edited them out, because source files stay untouched.

---

## 3. Book-by-book findings

### B01 — Influence (Cialdini) · tier A · full pack · good
- **Likely misreading (ST-01, the Langer copy-machine study):** the extract calls "because I'm in a rush" the *empty* reason. In the original study, "because I'm in a rush" was the *real* reason (94% compliance). The empty, placebo reason was "because I have to make copies" (93%). The lesson barely changes, but the extract has the details wrong. **Check against the book before using.**
- **Check (ST-05, energy study):** it is cited as Schultz et al. 2007. The "most of your neighbours conserve" comparison is usually attributed to a related 2008 paper by the same team. Also check the "3.5×" figure against the book.
- **DR-04 / M-01:** the "4 to 3 fields gives +50% form completion" claim needs a page check.
- Low-ball (T-03) is an ethically loaded tactic. Cialdini himself warns about it. It goes in as "know it, recognise it", not as a recommended tactic.
- The file calls itself "Source-Audited / OS-Ready". Treat that as NotebookLM's self-assessment.

### B02 — Building a StoryBrand (Miller) · tier B · full pack · cleanest file
- **Edition mismatch:** the file name says "2.0", but the metadata says the 2017 first edition. There is a newer revised edition called *Building a StoryBrand 2.0*. If you used it, some framework details may differ from this extraction.
- Locators are chapter-level only, with no passage numbers. That's fine.
- The case results (Kyle Shultz $25k → $103k, CarMax) are author-reported. The file itself correctly flags this.

### B03 — This Is Marketing (Godin) · tier B · full pack · good
- The source-map table is malformed (broken brackets), but that's cosmetic.
- TAC-02 says loss framing "doubles conversion rates". That comes from **one** case (VisionSpring). The file's own §14 flags it. It will be graded as a single-case claim.

### B04 — Made to Stick (Heath & Heath) · tier A · full pack · good, with two errors
- **Columns shifted in the decision-rules table:** scope sits in the Classification column and exceptions in the Scope column. I'll read it accordingly.
- **Arithmetic inconsistency (MB-02):** it says statistics cut donations by "~50%". The file's own numbers ($2.38 → $1.43) give about **40%**.
- **Case to retire:** Jared Fogle / Subway (see §6).

### B05 — Contagious (Berger) · tier A · variant pack · usable
- No metadata section and no ID (now B05). Citation numbers are fused to the text throughout.
- **Dated statistics:** "93% of word of mouth is offline" and "word of mouth is 10× more effective than ads" come from data that is more than ten years old. Mark them as time-sensitive.
- The arousal rule ("use anger and anxiety for sharing") is research-based. But for client brands it carries brand-safety and ethical risk, so it needs a usage note.
- **Case to retire:** Jared Fogle / Subway (see §6).

### B06 — Jab, Jab, Jab, Right Hook (Vaynerchuk) · tier B · full pack · mostly dated
- RULE-01 to RULE-04 describe EdgeRank-era Facebook, 140-character Twitter, Tumblr and Vine. They are **historical** and won't be promoted to the OS.
- The lasting ideas are platform-native content, give value before asking, and context matters. These survive and will be synthesised.
- The source map's passage-index column is empty.

### B07 — The 1-Page Marketing Plan (Dib) · tier B · variant pack · usable
- No metadata, ID or publication year. It has no statistics or metrics sections.
- The "up to 1,200% efficiency" and "21× repeat purchase" claims are author claims with no evidence shown.
- Its central rule ("for cold traffic, offer a lead magnet instead of selling") **conflicts with the Bangladesh COD/inbox model** in B10–B13. This is a context difference, not necessarily a contradiction (see §7).

### B08 — Digital Marketing Strategy (Kingsnorth) · tier B · full pack · limited Meta relevance
- The edition is unclear ("1st / 2nd").
- Most of the tactical content covers SEO, Google Ads and programmatic display. The tool names (Topsy, AdGooroo) and 2014 statistics are dated.
- The strongest parts for you are the strategy models: CLTV over CPA, attribution models, CRM vs. retention, and the 6S proposal format for client pitches.
- Fused citation digits make many locations ambiguous (see §2.3).

### B09 — Digital Marketing Strategy (Dolbec) · tier B · variant pack · good
- Placeholder entries C-09, C-10 and CS-07 are template artefacts (see §2.6) and will be ignored.
- **"Inbound leads cost 50% less and convert 10× better"** is HubSpot data. HubSpot sells inbound software, so this needs the vendor-bias flag.
- **CLV ≥ 3× CAC and payback within 12 months** are subscription and SaaS benchmarks. For Bangladeshi COD e-commerce, where many customers buy once, they may not apply. This needs a context note.

### B10 — Meta Ads Mastery · tier C · **re-extracted from the original → `packs/B10-meta-ads-mastery.pack.md`**
**Update after reading the original:**
- **Author/publisher:** StackAlix (stackalix.com), © 2026. StackAlix is a website/e-book studio, and the book carries its adverts, which is a mild bias flag.
- **The unit-economics "gap" is resolved.** The book's formula includes the RTO share, and delivery is customer-paid in its example. The summary had dropped this. Courier COD fees and gateway fees appear only as a troubleshooting check (Ch32).
- **The "50 events vs 3–5× floor" tension is resolved.** The book itself calls the floor a compromise when the ideal can't be afforded.
- **Confirms two audit flags.** The book itself says text-heavy images are no longer blocked by policy (B12 is outdated). It also says before/after *body-change* images are a policy risk, which supports the B13 quarantine. B10's own "before/after" hook compares products, not bodies, which is fine.
- **New internal inconsistencies** (pack §17):
  - The "normal" RTO range is given as 8–10% in one place and 7–15% in another.
  - Imran's true CPA is stated as ৳920, but the book's own numbers give ≈ ৳955.
  - Imran's MER is 5.2 in one place and 5.0 in another.
  - The 3-engine percentages in the text differ from the diagram.
- All characters (Sadia, Imran, Rakib) are fictional by the book's own statement. Their numbers are illustrations only.

*Original findings (from the summary file), kept for the record:*
- **No author, year or publisher.**
- **The most valuable parts were never extracted.** The table of contents lists Appendix B (Bangladesh benchmark table), C (launch, daily, weekly and scaling checklists), D (copy and creative templates), E (FAQ), F–M (angle bank, KPI formulas) and N–V (media buyer logs, worksheets). The Chapter 33 case studies (Sadia, Imran/Aurelia) are also missing. Only 2 short checklists made it in.
- It's a summary with no evidence labels, limitations or source map.
- **Claims to verify:**
  - "Creative = ~70% of ad performance" has no source given.
  - "50 optimisation events per week", the learning-phase rules, the CBO/ABO roles, the ASC (Advantage+ Shopping) structure and "1% lookalike" are all **platform-dependent**. Meta has been reorganising its Advantage+ campaign types, so they must be checked against Meta's current documentation.
- **Possible gap in the unit-economics formula:** contribution margin = price − (COGS + packaging + RTO share). It has no courier/delivery charge, COD fee or payment fee. Check whether the book includes them and the summary dropped them.
- **Internal tension:** the "weekly goal = 50 × target CPA" works out to about 7× per day, but the daily floor is "3–5 × target CPA". One is a minimum and one is a goal, so they're compatible, but the text should make that clear.

### B11 — Bangla Scale Vol. 2 · tier C · near-full text · **extract properly + quarantine part**
- No author name or year; the "March 2025" exchange rates date it to about 2025.
- **Policy-evasion tactics in Chapter 2** → quarantine (see §5).
- **The budget formula doesn't match its own reasoning.** Chapter 16 says "Meta needs 50 conversions to exit learning", then sets daily budget = historical CPR × 15–20. That buys 15–20 results per day, or 105–140 per week, far more than 50. Either the formula or the explanation is wrong. **Check the original.**
- **Benchmarks with no data behind them:** ROAS 3–4 good / 5+ jackpot, CTR(all) 2%+ good, ATC→Purchase 20%, IC→Purchase 33%, CPV ৳0.15–0.20. These are useful starting hypotheses for Bangladesh, but they come from a single source and should be tested, not trusted.
- Tracking accuracy claims ("PixelYourSite 70–85%", "GTM + Stape 95–100%") have no source and read like vendor claims.
- **"Get past the learning phase by optimising for Add to Cart or View Content"** leaves out the trade-off: those events are cheaper, but the people they bring are often less likely to buy. *Correction after the full conversion:* the chapter heading says scaling *without* passing learning; the text doesn't claim these events get you through learning. The trade-off note still applies.
- *Added after the conversion:*
  - "Authorized account" means "from a verified Business Manager". The book never says agency or rented, so the conflict with B10 is by inference.
  - Small internal slips: ৳140 + 15% VAT is ৳161, not ৳155; the cart-abandoner discount is 5% in one place and 10% in another; Ch 3 lists 2 budget types, Ch 6 lists 3.
- **Time-sensitive data:** the dollar exchange rates (৳130 / ৳140 / ৳155) and card limits will go stale.

### B12 — ফেসবুক মার্কেটিং এর সহজ পাঠ (Pasha) · tier C · near-full text · beginner level
- This is close to the full book text rather than an extraction. It is also marked "সর্বস্বত্ব সংরক্ষিত", so keep it private to your system.
- **Outdated:** "too much text on the image reduces reach or gets rejected". Meta removed its 20% image-text rule in 2020.
- **Verify:** some Ads Manager options described ("Narrow audience", detailed targeting choices) may have changed.
- Its generic benchmarks ("frequency 1–3, fatigue above 5", "CTR above 1% is good") conflict with B11 (see §7).
- **Useful parts:** Bangla copywriting examples (AIDA, feature vs. benefit), the policy rejection basics and the community management practices.

### B13 — Facebook Marketing Masterplan (Sheikh Hasan) · tier C · summary · lowest evidence
- No year. Short and promotional in tone.
- **Policy-risky advice → quarantine (§5):** before/after images for skincare, and claims like "৩ দিনে ত্বক ঝকঝকে করে". The "৩ দিনে" claim is in the file's §6, not §4.
- The inbox script that withholds the price until after a value pitch is a testable tactic, not a proven rule. Some customers find it annoying.
- "Spend 25–30% of selling price on marketing" is a rule of thumb with no basis given.

---

## 4. What can be trusted as-is vs. what needs checking

| Category | Examples | How it will be treated |
|---|---|---|
| Named research studies (tier A books) | Rokia study, Freedman & Fraser, Newton's tappers | Strong, once the page and details are checked (see the B01 Langer error) |
| Author frameworks | SB7, STEPPS, SUCCESs, RACE, 9-Square Grid | Useful structures. They are author models, not proven laws. |
| Author-reported case results | Kyle Shultz, Blendtec 700%, CarMax | Illustrations only (grade E4) |
| Vendor statistics | HubSpot inbound, "WOM 10× ads" | Flagged as possibly biased |
| Bangladesh practitioner numbers | B10/B11 benchmarks, scaling %, budget formulas | Starting hypotheses, to be tested in your own campaigns |
| Meta platform mechanics | learning phase, ASC, CBO/ABO, lookalikes, ad policy | **Must be verified against current Meta documentation** before entering the OS |

---

## 5. Quarantine list — kept in sources, never promoted to the OS

**Status: APPROVED** (Alvee asked Claude to decide; Claude approved it on 2026-10-01). Two rows were added after the B11–B13 conversion.

| Source | Content | Why |
|---|---|---|
| B11 ch. 2 | Hide brand logos and write brand names as "N*ke" / "N1k3" to advertise branded products | This evades Meta's IP and counterfeit enforcement. It risks ad account bans for clients and possible legal liability, and is usually used to sell counterfeit or unauthorised goods. |
| B13 §4 | Before/after skin images; "৩ দিনে ত্বক ঝকঝকে" claims | Meta restricts before-and-after imagery and unrealistic-result claims in health and appearance ads (confirm the current wording). These are also unsubstantiated product claims. |
| B13 §4 | "Comment 'Glow চাই' and we'll inbox you" as a reach tactic | Meta has demoted "comment X to get Y" engagement bait in organic Feed for years (confirm current status). Comment-to-DM via ads or automation is a different, legitimate mechanism. |
| B11 ch. 2 (partial) | Wording advice for forex/crypto/trading ads | Keeping copy factual is fine. But financial products may need separate Meta authorisation, and wording alone doesn't make an ad compliant. |
| B11 ch. 2 *(added)* | Promoting branded products through organic posts or inbox offers, placed right under the logo-hiding advice | It reads as a route around the same IP enforcement. |
| B13 §5 *(added)* | Inbox-script claims "১০০% ন্যাচারাল" and "৭ দিনেই রেজাল্ট" | These are unproven result claims of the same kind as "৩ দিনে". Only the claim wording is quarantined; the script structure stays a testable tactic. |

**Not quarantined (decided):**
- B12's "keep a backup ad account" stays, read only as advance redundancy inside your own Business Manager. This matches B10 Ch31's "transparent redundancy". Using a second account *after* a restriction is evasion, which B10 forbids.
- B11's health/beauty section reads as compliance advice, not evasion. It is kept with a ⚠ verify flag.

Keeping these in the quarantine list, rather than deleting them, keeps the system auditable. You'll still recognise these tactics when you see competitors or clients using them.

---

## 6. Case studies to retire from client-facing use

**Status: DECIDED — retired** (Claude, 2026-10-01, at Alvee's request).

- **Jared Fogle / Subway** (B04 CS-02, B05 Stories). Subway ended its relationship with him in 2015 after he was criminally charged; he was later convicted and imprisoned. The marketing mechanism (a single transformation story) is still valid, but **never use this example in client material or training.** I'll swap in a different example.

---

## 7. Conflicts already visible (preview of Step 2)

These will be worked through properly in the map. Listing them now shows the synthesis will have real substance:

1. **Capture the lead first, or sell directly?** B07, B02 and B09 say cold traffic should get a lead magnet. B10–B13 sell directly through COD and inbox. *Likely a context difference:* low-price impulse purchases in Bangladesh vs. higher-consideration Western purchases.
2. **How fast to raise budgets?** B10 says +20–30% every 2–3 days. B11 says +10–15% every 3 days (ch. 7) and +15% every 2–3 days (ch. 16).
3. **How to set the learning-phase budget?** B10 says weekly budget = 50 × target CPA. B11 says daily budget = CPR × 15–20.
4. **Before/after images.** B13 recommends them; B12 says they break policy.
5. **Boosting posts.** B10, B12 and B13 say avoid Boost. B06 says boost your best organic posts. Partly an era difference and partly about the objective chosen.
6. **Brand advertising.** B07 rejects unmeasured "get your name out there" advertising. B03 says run brand and direct together, but judge them differently. B08 says judge by customer lifetime value, not cost per acquisition.
7. **How much fear or arousal?** B05 says high arousal, including anger and anxiety, drives sharing. B02 says use only moderate fear. B01 warns that pressure triggers reactance. *Likely a goal difference:* sharing vs. buying vs. trust.
8. **Price.** B01 says expensive signals good under uncertainty, and B03 says charge more. The BD books are discount-led ("20% off for 24 hours").
9. **What counts as a good CTR?** B12 says above 1%; B11 says above 2%. B10's Bangladesh range is 1.5–4% link CTR, with < 1% a warning.

*Added after reading the B10 original and converting B11–B13:*

10. **Give the price, or hold it back?** B10 says give it clearly in the post and the first reply: hiding it brings cheap curiosity and wastes team time. B13's inbox script gives value first and the price after.
11. **Whose ad account?** B10 says keep your own Business Manager and pixel, and take partner access only; don't rent agency accounts. B11 recommends "authorized" verified-BM accounts.
12. **Budget for learning.** This sharpens #3. B10: ideal weekly = 50 × target CPA, floor daily = 3–5 × target CPA. B11: daily = CPR × 15–20, which is higher than even B10's ideal (~7× per day).
13. **When is frequency "fatigue"?** B10 says above 3 for prospecting and 5–6 for retargeting. B12 says 1–3 is good and above 5 is fatigue, with no time window.
14. **Text on images.** B12 says heavy text cuts reach or gets the ad rejected. B10 says it's no longer blocked, though clutter still hurts CTR. Meta retired the 20% rule in 2020.

---

## 8. Coverage gaps in the corpus

Mapped against the domains you listed:

| Domain | Coverage | Gap |
|---|---|---|
| Customer psychology, messaging, copy, creative principles | **Strong** (B01–B06, B12) | — |
| Funnel, landing pages, CRO, email nurture | Good (B02, B07, B09) | Mostly Western, website-based funnels |
| Strategy and planning | Good (B03, B07, B08, B09) | — |
| Meta execution in Bangladesh | Covered, but **only tier C** (B10–B13) | No authoritative source. Meta's own documentation must fill this. |
| Positioning | Thin (B03's grid, B07's niche advice) | No dedicated positioning book |
| Offer design | Thin (B07 guarantees, B01 framing) | No dedicated offer book |
| Customer and market research methods | **Missing** | No method for interviewing or researching customers |
| Measurement, incrementality, experimentation | **Missing** (B08 has attribution models only) | Nothing on lift tests, holdouts or test statistics. This is a big gap for diagnosing and optimising. |
| The evidence-based counter-view | **Missing** | Several books argue niche-first and loyalty-first. The main research-based counter-argument (Ehrenberg-Bass, *How Brands Grow*) isn't in the corpus, so the synthesis will look more unanimous than the field really is. |

There's no need to add books now. These gaps can wait until real projects show which ones matter.

---

## 9. Decisions (closed)

| # | Question | Decision |
|---|---|---|
| 1 | New IDs B01–B13 | **Approved** by Alvee. They are separate books; the old clashes were naming slips. |
| 2 | B10 original | Alvee supplied the PDF. The full pack was extracted from it. |
| 3 | Convert B11–B13 | **Approved** "only from the text, nothing invented". Done; every number in the three packs was machine-checked against the source files. |
| 4 | Registry questions | B10 = StackAlix © 2026. No more books. B02 and B08 editions and B13's year are still unknown (not blocking). |
| 5 | Quarantine + Jared Fogle | Alvee asked Claude to decide. **Quarantine approved; Jared Fogle retired.** |

Step 2 (the discipline map) can start.
