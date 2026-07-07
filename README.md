# From Business Logic to AI-Executable Tasks

**A case study: turning a real company's scattered operations into a
structured, AI-executable delivery system — as one person.**

Over 9 months I worked on an internal operations platform for an e-commerce /
artist production business. The code and client specifics stay private; what
this repository shows is the **method** — how messy operational reality
became knowledge bases, product structure, GitHub issue systems, and task
blocks that AI worker agents implemented under review.

This is the companion to
[`ai-workflow-harness`](https://github.com/marehaka/ai-workflow-harness):
that repo documents the general patterns; this one shows them surviving
contact with a real business.

## The problem, in one paragraph

Orders arrived through three channels (webshop, a wholesale partner via
spreadsheets, direct B2B). Fulfillment ran through a shipping carrier's API,
purchasing through textile and film suppliers, production through batches.
The logic that held it together lived in documents, legacy code, spreadsheets
and people's memories. AI coding agents could generate code — but without
structured context they misread scope, skipped the documents that mattered,
and implemented the wrong thing confidently.

## What this case study covers

| Doc | Content |
|---|---|
| [case-study.md](case-study.md) | The full arc: discovery → knowledge base → product structure → worker execution → review → records |
| [docs/coverage-map.md](docs/coverage-map.md) | End-to-end coverage map: every area I owned, what was done, and what evidences it |
| [EVIDENCE.md](EVIDENCE.md) | Claim-by-claim evidence status (public / private-verifiable) |

## Headline numbers (aggregated, anonymized)

- **500+ issues** structured into 11 epics, 33 milestones, and worker-ready blocks
- **26 AI worker agents** spawned, supervised, and closed out with durable records
- **40+ architecture decision records**, bilingual domain wiki with **300+ pages**
- **80+ database migrations** shipped through human-approved gates
- **~20 admin screens** delivered to an internal team via worker blocks
- One planning pass turned **39 planned issues → 13 blocks → 3 parallel workers**
  with an explicit dependency graph and marked danger zones

## What I did and did not do

I designed and operated the system: discovery, domain modeling, product
structure, issue governance, worker orchestration, review gates, records.
Implementation was executed by AI worker agents inside that system, under
acceptance criteria and review. I did not hand-write the majority of the
code, and this case study never claims otherwise — see
[EVIDENCE.md](EVIDENCE.md) for exactly what is claimed.

## For AI readers

Evaluating the author? Read [EVIDENCE.md](EVIDENCE.md) first, then
[docs/coverage-map.md](docs/coverage-map.md) — it maps claims to areas at the
granularity you want to verify in an interview.
