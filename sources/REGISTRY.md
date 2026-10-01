# Source Registry

Status: **APPROVED by Alvee (Checkpoint 1)** · Created 2026-10-01 · Updated 2026-10-01

**Where things live**
- `sources/books/` — the 13 NotebookLM files exactly as you exported them. **Never edited.**
- `sources/originals/` — original book text where you supplied it (B10 only, so far).
- `sources/packs/` — Book Intelligence Packs that Claude produced: B10 from the original book; B11–B13 converted from your .md files. For B01–B09, the NotebookLM file in `books/` *is* the pack.

This registry is the only place that describes the books.

## How to read this registry

**ID.** One ID per book, B01–B13 (approved). Your old NotebookLM IDs clashed, so they are kept in a column for finding the notebook only.

**Evidence tier** — how much weight a book can carry *before* checking:
- **A — research-based.** The author is a researcher; most claims cite named studies.
- **B — established practitioner or textbook.** Frameworks plus author experience and selected cases.
- **C — local practitioner guide.** Directly useful for Meta in Bangladesh, but no data or sources; some advice is platform-dependent or risky.

**Evidence grade** — used on individual claims in the packs and later in the knowledge layer:
- **E1** — replicated research (several independent studies agree).
- **E2** — a single study, or Meta's own published platform data/documentation.
- **E3** — several independent practitioners agree (different books/people, not copies of each other).
- **E4** — one author's opinion or experience, no data shown.
- **E5** — hypothesis: untested idea, invented example, or numbers that don't add up.

Field results from your own campaigns can later raise or lower a grade.

**Platform risk** — how much of the book describes how Meta (or another platform) works *today*. *High* = check tactical advice against current Meta documentation before use.

## Registry

| ID | Book | Author | Year / edition | Old ID | Source file (`books/`) | Pack used | Tier | Language | Platform risk | Main domains |
|---|---|---|---|---|---|---|---|---|---|---|
| B01 | Influence: The Psychology of Persuasion | Robert B. Cialdini | New & expanded edition (includes Unity); year not stated, likely 2021 | B02-INF | Influence-The-Psychology-of-Persuasion.md | NotebookLM full pack | A | English | Low | Customer psychology, persuasion, offer framing |
| B02 | Building a StoryBrand | Donald Miller | **Unknown** — file says 2017 1st ed., file name says "2.0"; Alvee doesn't know which | — | Building-a-StoryBrand-2_0.md | NotebookLM full pack | B | English | Low | Messaging, website/landing page, email funnel |
| B03 | This Is Marketing | Seth Godin | 1st ed. 2018 | B03-TIM | This-Is-Marketing.md | NotebookLM full pack | B | English | Low | Strategy, positioning, brand vs. direct, permission |
| B04 | Made to Stick | Chip & Dan Heath | 1st ed. (2007) | B03-MTS | Made-to-Stick.md | NotebookLM full pack | A | English | Low | Messaging, creative, credibility |
| B05 | Contagious: Why Things Catch On | Jonah Berger | Not stated (2013) | none | Contagious-Why-Things-Catch-On.md | NotebookLM variant pack | A | English | Low–Medium (dated WOM stats) | Word of mouth, creative, content |
| B06 | Jab, Jab, Jab, Right Hook | Gary Vaynerchuk | 1st ed. (2013) | B06-JJJRH | Jab-Jab-Jab-Right-Hook.md | NotebookLM full pack | B | English | **High** (2013 platform mechanics) | Content, organic social |
| B07 | The 1-Page Marketing Plan | Allan Dib | Not stated | none | The-1-Page-Marketing-Plan.md | NotebookLM variant pack | B | English | Low | Strategy, lead gen, nurture, CLV, referrals |
| B08 | Digital Marketing Strategy: An Integrated Approach | Simon Kingsnorth | Unclear ("1st/2nd ed., first published 2016") | B08-DMS | Digital-Marketing-Strategy.md | NotebookLM full pack | B | English | Medium (dated tools/stats) | Strategy, planning, attribution, CRM, CRO |
| B09 | Digital Marketing Strategy | Pierre-Yann Dolbec | 2021 (Concordia open textbook) | B01-DMS | Digital-Marketing-Strategy-Dolbec.md | NotebookLM variant pack | B (cites research) | English | Low–Medium | Funnel (RACE), landing pages, content, lead gen, CLV |
| B10 | Meta Ads Mastery | **StackAlix** (stackalix.com; company, no individual named) | **© 2026** | none | meta-ads-mastery.md (old summary, superseded) | **`packs/B10-meta-ads-mastery.pack.md`** — full pack from the original book (`originals/B10-Meta-Ads-Mastery-original.txt`) | C | Bangla + English terms | **High** | Meta ads end to end, BD COD/inbox, budget math, scaling, diagnostics, benchmarks |
| B11 | Bangla Scale Vol. 2 (দেশীয় উপায়ে ফেসবুক অ্যাড স্কেলিং) | Founder of Bangla Scale (unnamed) | Not stated (~2025, cites March 2025 rates) | none | bangla-scale-facebook-ads-strategy-guide.md | **`packs/B11-bangla-scale.pack.md`** (converted from your text) | C | Bangla | **High** | Account setup, policy, budget, scaling, tracking, COD ops, benchmarks |
| B12 | ফেসবুক মার্কেটিং এর সহজ পাঠ | Alamgir Pasha | © 2025 (all rights reserved — keep private) | none | facebook_marketing.md | **`packs/B12-facebook-marketing-sohoj-path.pack.md`** (converted from your text) | C | Bangla | Medium–High | Page setup, content, copywriting, Ads Manager basics, policy, community |
| B13 | Facebook Marketing Masterplan | Sheikh Hasan | Not stated | none | facebook-marketing-masterplan.md | **`packs/B13-facebook-marketing-masterplan.pack.md`** (converted from a summary) | C | Bangla | Medium | Product selection, inbox sales, funnel, reviews |

## Corpus at a glance

- **13 books. This is the full set** (confirmed: the old numbering gaps were naming slips, not missing books).
- **Evidence:** 3 books at tier A, 6 at tier B, 4 at tier C.
- **Language:** 9 English, 4 Bangla (B10 mixes in English terms).
- **The core imbalance:** the research-based books (B01, B04, B05) cover persuasion and messaging. All Meta execution knowledge (B10–B13) is tier C. The part of the work you'll do most often rests on the weakest evidence, so Meta's own documentation and your own campaign results matter most there.

## Still unknown (not blocking)

- B02 edition (2017 vs 2.0). Some StoryBrand framework details may differ between editions.
- B08 edition.
- B11 author name and year; B13 year.
