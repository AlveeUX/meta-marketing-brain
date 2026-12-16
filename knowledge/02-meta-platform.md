---
file: 02-meta-platform
covers: how Meta Ads works right now — mechanics, settings, policy. Changes often.
last_full_check: 2026-10-01
last_quick_check: 2026-12-16
update_rule: facts here may be updated automatically with a dated source (see workflows/update-protocol.md). If a change affects a playbook rule, propose that rule change for approval.
---

# Meta Platform Facts (volatile)

**Status key**
- ✅ **Verified** — Meta documentation, or several reliable reports quoting Meta.
- 🟡 **Partly verified** — trade press only, or Meta was unclear.
- ❓ **Unverified** — from practitioner books; not yet checked.

Every session that plans, validates or diagnoses a campaign runs `workflows/platform-refresh.md` first.

## Auction and delivery

**MP-01 · Auction value = bid × estimated action rate + ad quality.** ❓
Quality drops with hides, reports, clickbait and poor landing pages. Practical result: creative quality and relevance lower costs more than bidding does.

**MP-02 · CPM rises at Eid, 11.11, the winter peak, with narrow audiences and with low ad quality.** ❓ (Bangladesh practitioner observation)

## Learning phase and edits

**MP-03 · An ad set needs about 50 optimisation events within 7 days (after the last significant edit) to exit learning. Otherwise it shows "Learning limited".** ✅ (Help Center, quoted by trade press; checked 2026-10-01)
Lower thresholds for some campaign types are rumoured but not published by Meta.

**MP-04 · These edits reset learning:** any change to targeting, creative or optimisation event; adding a new ad; pausing. Budget and bid changes *may* reset it "depending on the magnitude". ✅ (2026-10-01)
**Meta gives no percentage.** The popular "20% rule" does not come from Meta.

## Campaign types and budgets

**MP-05 · Advantage+ Shopping (ASC) no longer exists for new campaigns. It is replaced by Advantage+ sales campaigns** (objective Sales, with Advantage+ campaign budget, Advantage+ audience and Advantage+ placements all on). ✅ (Marketing API v24, 8 Oct 2025; old ASC API ended Q1 2026)

**MP-06 · The "existing customer budget cap" is gone.** Meta's replacement: one ad set for existing customers and one that excludes them. ✅ (2026-10-01)

**MP-07 · Advantage+ sales campaigns can spend up to 75% above the daily budget on good days**, balanced over the Sunday–Saturday week. ✅ (API v24 changelog)

**MP-08 · Ad-set spending limits inside a campaign budget (CBO) still exist, but now work as averages, not hard caps.** 🟡 (trade press)

**MP-09 · Bid strategies:**
- Highest volume (or Highest value)
- Cost per result goal (cost cap)
- Bid cap
- ROAS goal

✅ (Meta developer docs)

**MP-10 · Objectives (ODAX):** Awareness, Traffic, Engagement, Leads, App promotion, Sales. ✅

**MP-11 · A messaging destination (Messenger / WhatsApp / Instagram) is available in Engagement, Traffic and Sales. Leads supports chat through "lead ads that click to message".** 🟡 (2025 trade press + Meta page title)

## Audiences and targeting

**MP-12 · Advantage+ audience treats interests, age, gender, lookalikes and custom audiences as *suggestions*.** ✅ (2026-10-01)
Hard limits ("audience controls"):
- location
- minimum age (max 25 when Advantage+ audience is on)
- custom-audience exclusions
- languages

**MP-13 · Detailed-targeting *exclusions* were removed in 2025.** ✅ (Meta developer blog, 21 Jan 2025)
Custom-audience exclusions still work. More interests were merged from Oct 2025, and ad sets using retired interests stopped delivering on 15 Jan 2026.

**MP-14 · Lookalikes:**
- need a source audience of at least 100 people, and a country;
- the API allows 1–20%;
- with Advantage+ audience on, lookalikes are suggestions for most goals.

✅ / 🟡 (Ads Manager slider range not checked)

**MP-15 · Custom audience sources:** website/pixel events, customer list, Page and Instagram engagers, video viewers (by % watched), lead forms. ❓ (standard; retention windows not re-checked)

## Tracking and attribution

**MP-16 · Pixel + Conversions API events are deduplicated when the event ID and event name match** (within 48 hours). Event Match Quality is scored out of 10. ✅ (Meta developer docs)

**MP-17 · Attribution changed in 2026.** ✅ (Meta developer blog; trade press for the March change)
- **12 Jan 2026:** the 7-day view and 28-day view windows were removed.
- **Mar 2026:** "click" means a **link click** only. Likes, comments, shares, saves and engaged video views count in a new **1-day engage-through** window.
- **Default for Sales:** 7-day click + 1-day engage-through + 1-day view.
- **Effect:** reported purchases are not directly comparable with periods before 2026.

**MP-18 · Purchase events should carry a value and currency**, or ROAS can't be calculated. ✅ (standard)

## Account and billing

**MP-19 · Ad account currency and time zone:** Meta now has "change" help pages, but how it works is unclear (it may create a new account). Choose BDT / Dhaka correctly at the start. 🟡

**MP-20 · Bangladesh: Meta has been registered for VAT since June 2021** (15% VAT on Bangladesh revenue). Separate withholding-tax rules apply to local payments for digital ads. Check a recent invoice. 🟡 (local news)

## Policy

**MP-21 · Personal attributes:** ads must not assert or imply the viewer's personal attributes (health, medical condition, finances, religion, race and others). "You" is fine; "Are you overweight?" is not. ✅ (policy page "Privacy Violations and Personal Attributes")

**MP-22 · Health and wellness:** ❓ / 🟡
- Unrealistic outcome claims and guaranteed timelines are not allowed.
- Weight-loss ads need 18+ targeting.
- Before/after images for weight loss and cosmetics were long restricted. Trade press says that since 22 Jul 2026 they are reviewed by the claims around them rather than rejected outright. **Not confirmed by Meta. Keep avoiding body/skin before-after.**

**MP-23 · Account Integrity (formerly "Evading enforcement"):** don't create new assets after a restriction, and don't run similar violating ads across several accounts. Having several ad accounts isn't banned; *using* another account to continue after a restriction is. ✅ (policy page name)

**MP-24 · Circumventing systems:** cloaking, hidden text or anything that bypasses ad review is prohibited. ✅

**MP-25 · The 20% text-in-image rule was removed in 2020.** Text-heavy images aren't rejected for that reason, but clutter still hurts results. ✅ (trade press)


## Organic (Page posts, not ads)

**MP-26 · Facebook is limiting clickable links for some non-verified professional accounts and Pages** (reported as about 2 link posts per month without a paid Meta Verified / Meta One tier). Later reports say the limit also counts links placed in comments; past the limit a link still posts but isn't clickable. 🟡 (trade press: Social Media Examiner, Feb + later 2026; Social Media Today 2026 — not confirmed on a Meta page; check the composer notice on your own Page)
Meta's own Widely Viewed Content report shows link posts are a very small share of feed views (about 1.3% in Q1 2026, per Social Media Today).

**MP-27 · Engagement bait ("comment X", "tag a friend", "like if…") is demoted in Feed, with stricter Page-level demotion for repeat use.** ✅ (Meta Newsroom, "Fighting Engagement Bait on Facebook", Dec 2017; videos with bait in the audio since Jan 2019). Supports NV-05.

## Leads to verify (single source or unconfirmed — don't use as fact)

| Date seen | Lead | Source | Next step |
|---|---|---|---|
| 2026-10-01 | Meta reportedly testing removal of ad-set placement exclusions for Sales and Leads campaigns | Trade press (Jon Loomer, adsuploader) | Confirm in Ads Manager or Meta docs |

## Change log for this file

| Date | Change | Source |
|---|---|---|
| 2026-10-01 | First full check of 16 claims | sources/PLATFORM-CHECK-2026-10.md |
| 2026-12-16 | Quick check (organic focus); added MP-26 (Facebook link limits, 🟡) and MP-27 (engagement bait demotion, ✅). Full check is overdue (last 2026-10-01). | Social Media Examiner, Social Media Today, Meta Newsroom |
