---
file: update-protocol
covers: how the knowledge base updates itself — what changes automatically, what needs the owner's approval, and how changes are recorded
owner_choice: (c) automatic for facts and numbers; approval for anything that changes a rule (decided 2026-10-01)
---

# Update Protocol

## 1. Automatic — no approval needed

The AI makes these changes and tells the owner in a short "What I updated" note at the end of the answer.

| What | Where | Condition |
|---|---|---|
| New or corrected Meta platform fact | `knowledge/02-meta-platform.md` | ✅ needs a Meta page. 🟡 needs 2+ independent reliable reports. Single-source items go to "Leads to verify" in that file. Always add the date and source. |
| A campaign record | `experience/campaigns/` | Every plan, report or result the owner shares |
| A client file | `experience/clients/` | New client, or new facts about one (prices, costs, RTO, what worked). **Client-level defaults** (e.g. "price-first for this client") need no approval; they apply only to that client. |
| The owner's real numbers | `experience/benchmarks-observed.md` | Every report with usable numbers |
| A new observation | `experience/learnings.md` (status `observation`) | Any result worth remembering |
| Evidence counts | `experience/learnings.md`, `experience/rule-scorecard.md` | When a result supports or contradicts a lesson or rule |
| Learning status `observation → pattern` | `experience/learnings.md` | 3+ consistent results in a matching context, none against |
| Open question results | `experience/open-questions.md` | When a test finishes |
| Change log | `CHANGELOG.md` | Every change above |

## 2. Needs the owner's approval

The AI writes a proposal in `experience/pending-approvals.md`, asks a clear yes/no question in the answer, and only edits after "yes".

| What | Examples |
|---|---|
| Changing a playbook rule's wording, numbers or "when not to use" | PB-26 step size from "contested" to "+20% works for our clients" |
| Changing a principle or its confidence | PR-25 price default |
| Adding a new playbook rule | A rule that comes from the owner's patterns |
| Retiring a rule | A rule that failed 2+ times in the same context |
| Promoting a learning to `proven` | 5+ wins across 2+ clients |
| Anything in the NEVER list (`07-policy-and-risk`) | Adding to it is fine to *propose*; removing needs approval plus a Meta policy check |
| A platform change that breaks a playbook rule | MP change → affected PB rule edit |

**Proposal format** (in `pending-approvals.md`):
```
### PA-<number> · <short title>  — status: waiting
- Change: <old> → <new>
- Why: <evidence: campaigns, numbers, Meta source>
- Context it applies to: <market · category · price band · funnel>
- Risk if wrong: <one line>
- Asked on: <date>
```
On "yes": apply the change, set the status to `approved <date>`, log it in `CHANGELOG.md`.
On "no": set the status to `rejected <date>` with the owner's reason (that reason is also knowledge).

## 2b. Owner-requested rule changes
If the owner asks to turn something into a rule (e.g. "make price-first a rule"):
1. Check the evidence ladder (§3).
2. **If the evidence isn't there yet**, say so honestly. Offer (a) a client-level default now, (b) a test plan (add or extend an OQ), or (c) an **owner override**.
3. An owner override is applied only after an explicit "yes, override". The rule is then labelled `owner override <date> — evidence pending` until the ladder confirms or disputes it.

## 3. Evidence rules — avoid learning the wrong lesson

- **One campaign is an observation, not a rule.** Lucky weeks happen.
- **Context must match.** A lesson from ৳1,200 COD bedsheets doesn't automatically apply to ৳8,000 jewellery or a US client. Every learning records its context tags:
  - market (BD / country)
  - category
  - price band: < ৳1k / ৳1–3k / ৳3–10k / > ৳10k (or the USD equivalent)
  - funnel: inbox / website / lead
  - objective
  - budget band, by actual average daily spend: < ৳1,000 / ৳1,000–4,999 / ৳5,000–19,999 / ≥ ৳20,000
  - format and angle (for creative lessons)
- **Minimum data before counting a result:** at least **8–10 delivered orders** (not chats or Meta "results") **or** 7 days of delivery. Below that, mark the result "too early".
- **What counts as a win (W) or loss (L) for a rule:** W = the rule's specific prediction or threshold was met against a **stated alternative or a pre-written number** (e.g. the kill rule correctly flagged a loser; broad beat interests in a side-by-side test). L = the rule's prediction failed under those same conditions. Everything else is "?". Process rules (margin math, tracking checks, naming) are logged as **used**, never W/L.
- **Predictions are frozen.** Once results exist, a campaign's predictions can't be edited. Write new ones for the next period.
- **Count = campaigns, not ads.** Three winning ads in one campaign are one result.
- **Separate cause from season.** If the result happened during Eid, 11.11 or a Meta change (MP-17), note it and don't count it as a clean test.
- **Status ladder for learnings:**
  - `observation` — 1–2 results
  - `pattern` — 3+ consistent, 0 against
  - `proven` — 5+ across 2+ clients, owner approved
  - `disputed` — results go both ways; record both
- **Rule scorecard ladder** (playbook rules): untested → trial → promising (3 wins, 0 losses) → proven (5 wins, 2+ clients) · revise or retire after 2 losses in the same context. Status changes up to `promising` are automatic; `proven`, `revise` and `retired` need approval.

## 4. Recording changes

- Every task gets **one grouped line** in `CHANGELOG.md`: date · files/IDs · what changed · why · auto/approved.
- If the session can push to GitHub: commit with a message like `learn: add L-012 (inbox price-first lifted chat→order)` or `platform: MP-17 attribution update`. Pull before editing; never force-push.
- If you can commit but not push, say so in one line ("saved locally, not pushed").
- Only if the session can't write at all: put the changed sections at the end of the answer in a block titled **"Updates to save"**, kept short.

## 5. Never
- Never delete history. Rules and learnings are marked `retired` or `disputed`, not removed.
- Never store client secrets (passwords, card numbers, access tokens) or customers' personal data (names, phones, addresses) in the repo. Order sheets are **aggregated** before anything is saved (counts and totals by ad, area or status).
- Never change anything on the NEVER list on the strength of performance data alone.
