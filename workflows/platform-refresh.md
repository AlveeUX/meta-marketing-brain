---
file: platform-refresh
covers: checking for the latest Meta ads changes (features, algorithm, policy) before every campaign task
owner_requirement: check every time (2026-10-01)
---

# Platform Refresh

## When
- **Quick check:** once per session that plans, validates, diagnoses or analyses a campaign.
  - Skip the searching if `last_quick_check` was less than 24 hours ago, unless the task depends on a feature not covered then.
  - Budget: ≤ 3 searches + ≤ 2 page reads.
- **Full check:** when `last_full_check` in `knowledge/02-meta-platform.md` is older than 30 days, or the quick check finds something big.
- If the session has no web access, say so in one line ("I couldn't check for Meta updates today; last check was <date>") and continue with the stored facts.

## Quick check (every session)
1. Read `last_quick_check` and `last_full_check` in `02-meta-platform.md`.
2. Search for changes since the last check, for example:
   - `Meta ads update <current month> <year>`
   - `Meta Marketing API changelog <latest version>`
   - `Meta advertising standards policy update <month year>`
   - plus one search about the specific feature the current plan depends on (e.g. "Advantage+ sales campaign changes", "Meta attribution setting change", "WhatsApp click to message ads update").
3. Prefer Meta's own sources:
   - developers.facebook.com (docs, changelog, developer blog)
   - facebook.com/business/news
   - transparency.meta.com (Advertising Standards)
   - Meta Business Help Center

   Use trade press (Jon Loomer, Social Media Today, Search Engine Land, PPC Land) to find changes and dates, and say so.
4. Compare with `02-meta-platform.md`:
   - **Nothing new:** update `last_quick_check` only.
   - **New or changed fact:** update or add the MP item with date, source and status (automatic — update-protocol §1). Single-source items go to "Leads to verify".
   - **The change affects a playbook rule:** write a proposal in `experience/pending-approvals.md` and tell the owner (approval needed).
5. In the answer, report it **once, in the footer** (SKILL.md §5): "Meta check (<date>): no relevant changes", or "Meta check: <change> — this affects your plan because…". If the change affects the plan, also mention it where it matters in the body.

## Full check (monthly)
Re-verify every MP item, oldest first, plus these themes:
- learning-phase thresholds
- significant edits
- attribution windows and defaults
- Advantage+ campaign types and controls
- targeting options and exclusions
- lookalikes
- budget flexibility
- bid strategies
- messaging ads
- Conversions API / Event Match Quality
- policy: personal attributes, health and wellness, financial services, account integrity, circumventing systems
- Bangladesh billing and VAT

Write `last_full_check` and a change-log row in 02-meta-platform.

## Algorithm updates
Meta rarely documents "algorithm" changes. Treat practitioner reports as 🟡 at most. If the owner's own data shows a shift in the same period (e.g. CPM up 40% across all clients with no seasonal reason), record it in `experience/learnings.md` as an observation, with a date range and the clients affected.
