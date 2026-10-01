---
file: analyze-report
covers: reading a real report (Ads Manager CSV export, screenshots, order-sheet Google Sheet, pasted numbers, later a direct Meta connection) and turning it into advice plus new knowledge
---

# Analyse a Report → Learn

## 0. Before starting
Platform refresh (quick). Identify the client and campaign. Load `experience/campaigns/<file>` (plan, predictions, kill rules) and the client file. If no campaign record exists, create one.

### Match check (always)
- Do the campaign name and date range match the record? Are the report dates after launch?
- Spend vs planned budget: is it over or under by more than 10%? Ask why.
- **What actually ran:** if the ads, budget or offer differ from the plan, record the "as run" version before judging.

## 1. Read the input

| Input | How |
|---|---|
| Ads Manager CSV / XLSX export | Load it with code; don't eyeball. **CSV hygiene:** Ads Manager headers can contain commas (e.g. "CPM (cost per 1,000 impressions)"), so compare header and row column counts, map columns by name, and sanity-check that CPM = spend ÷ impressions × 1000 and CTR = link clicks ÷ impressions. Map the columns: spend, impressions, reach, frequency, CPM, link clicks, link CTR, 3-sec video plays, ThruPlays, landing page views, purchases / results, cost per result, purchase value, messaging conversations started. |
| Screenshot | Read the visible numbers. List any you're unsure of and ask. |
| Order sheet (Google Sheet / CSV) | Count placed, confirmed, shipped, delivered and RTO; revenue from delivered; split by source/ad if the column exists. **Aggregate first; never save names, phones or addresses.** |
| Pasted numbers | Confirm the date range and attribution setting if relevant (MP-17). |
| Direct Meta connection (future) | Pull the same fields for the date range; note the attribution setting. |

Always note: **date range**, **attribution setting**, and whether a **season or Meta change** overlaps (BD-21, 02-meta-platform).
If a rule needs "3+ days" or "stable 5–7 days" and the export only has totals, ask for a **day-by-day breakdown** (Ads Manager → Breakdown → By time → Day).

## 2. Calculate (with code when there's a file)
- Thumbstop, hold rate, link CTR, LP view rate, conversion rate, cost per conversation, chat→order
- Confirm %, delivered %, RTO %
- **Strict true CPA** = spend ÷ ad-tagged delivered orders (use for decisions) · **Blended true CPA** = spend ÷ all delivered orders
- **MER** = delivered revenue ÷ spend (strict and blended)
- Website campaigns: Meta CPA ÷ true CPA ratio · Messaging campaigns: conversations per delivered order
- Untagged ("organic/unknown") orders: report the share; if over 15%, recommend fixing source tagging
- Per ad: verdict against the campaign's kill rules (PB-22)
- Fatigue signals for winners (PB-31)
- Scaling readiness (PB-25)

## 3. Diagnose and advise
- Compare with: the campaign's predictions and targets → the owner's own benchmarks for this segment → book hints (08) last.
- Use `06-diagnostics` to find the weakest link.
- Give **one** main action (plus at most two small ones). Say what to watch and when to check again.

## 4. Learn (automatic, per update-protocol)
1. Update the campaign record: results table, kill-rule verdicts, prediction outcomes, lessons.
2. Add the owner's numbers to `experience/benchmarks-observed.md` (by segment and date range). Skip if below the minimum data rule.
3. For each lesson:
   - search `experience/learnings.md` for one with the same meaning and context;
   - if found → add the evidence (+1 for or against), and update the status if a threshold is reached;
   - if not → add a new `observation` with context tags.
4. Update `experience/rule-scorecard.md` for every playbook rule used, with W / L / ? / used defined as in update-protocol §3. Most uses are "?" or "used".
5. Update `experience/open-questions.md` if this campaign was testing one.
6. **If** a rule now has 2+ losses in the same context, or a pattern clearly contradicts a rule → write a proposal in `experience/pending-approvals.md` and ask the owner (approval).
7. Log everything in `CHANGELOG.md`; commit if possible.

## 5. Output to the owner (plain language)
1. **The money:** spend, delivered orders, true CPA vs target, MER, and the trend vs last period.
2. **What's working / what's not**, with the reason.
3. **The main action** for the next few days, plus when to check again.
4. **What I learned and saved** (2–4 bullets), e.g. "New for your records: chat→order for jewellery is 14%, above the book range."
5. **Approval needed** (if any): one clear yes/no question per proposal.
