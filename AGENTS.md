# Instructions for AI Agents

This repository is a **marketing knowledge base for Meta (Facebook/Instagram) ads** — Bangladesh-first, also used for global clients. It is designed to be loaded by any AI agent: a Claude skill, a Claude Project, an agent framework, or an automation such as a marketing agent that drafts posts or reviews ad performance.

## Read first
1. `SKILL.md` — how to behave, how to route tasks, how to answer. It applies to every agent, not only Claude.
2. `knowledge/00-index.md` — what each knowledge file holds and the priority order when sources disagree.
3. `workflows/update-protocol.md` — what you may change on your own and what needs the owner's approval.

## Agent roles

| Agent type | May read | May write |
|---|---|---|
| Planning / strategy agent | everything | `experience/campaigns/`, `experience/clients/`, `CHANGELOG.md` |
| Reporting / analysis agent | everything | all of `experience/` per the update protocol; `knowledge/02-meta-platform.md` facts |
| Content / copy agent (e.g. drafting posts and ads) | `knowledge/01`, `04`, `05`, `07`, `09`, the client file | nothing — send suggestions to a human or the planning agent |
| Monitoring agent (Meta updates) | `knowledge/02`, `workflows/platform-refresh.md` | `knowledge/02-meta-platform.md` (facts, dated) and `experience/pending-approvals.md` |

These roles apply when *separate* automated agents share the repo. A single Claude session using SKILL.md acts in all roles.

Rule changes (`knowledge/01`, `03`, `07`) always need the owner's approval. Agents only write **proposals** to `experience/pending-approvals.md`.

## Hard rules for every agent
- Never recommend anything in the NEVER list (`knowledge/07-policy-and-risk.md`).
- Don't cite books in outputs. The `sources/` folder is a back-end audit trail.
- Pull before writing; small commits with clear messages; never force-push; never delete history (mark items `retired` instead).
- No secrets and no customers' personal data in the repo.

## File conventions
- IDs:
  - `PR-` principles
  - `MP-` Meta platform
  - `PB-` playbook
  - `BD-` Bangladesh
  - `GL-` global
  - `NV-` never
  - `PS-` policy-safe
  - `L-` learnings
  - `OQ-` open questions
  - `PA-` pending approvals

  IDs are permanent: never reuse one.
- Each file starts with YAML front matter (`file`, `covers`, dates).
- Confidence: Strong · Good · Working belief · Contested. Platform status: ✅ · 🟡 · ❓.
