# Case study: an operations platform, delivered by one person + AI agents

*Client details anonymized: an e-commerce / artist production business in
Europe. Channel and partner names are generalized (Channel A/B/C). All
numbers are aggregates.*

## 1. Starting point

The business ran on a patchwork: a webshop (Channel A), a wholesale partner
whose orders arrived via spreadsheets (Channel B), direct B2B ordering
(Channel C), a shipping carrier's API for labels and tracking, textile and
film suppliers for production, and batch-based manufacturing. A legacy
database (50+ tables) and 30+ automation workflows held partial truths;
the rest lived in people's heads.

The mandate grew from "analyze the legacy system" (first 3 months) into
"build the internal operations platform" (next 6): a Next.js + Supabase
admin system the team would run daily operations on.

## 2. Knowledge before code

The first structural decision: **capture business logic as a knowledge base
before turning it into software.** Eight business domains (artist, product,
supplier, sales, web, marketing, finance, team) became a bilingual wiki —
300+ pages, with authoring rules and an AI-reading protocol so both humans
and agents could consume it. Primary sources (carrier invoices, price lists,
partner briefs) were reconciled into it rather than paraphrased from memory.

Why first: every downstream artifact — requirements, issue bodies, worker
briefs — cites the wiki instead of re-explaining the business. When an agent
misunderstands something, the fix lands in one place.

## 3. Product structure: a PM operating model

Scattered work becomes deliverable through an explicit hierarchy:

```mermaid
flowchart TD
  V["Product vision / IA<br/>(what the platform is for)"] --> SG["Stage gates<br/>(time-boxed 'usable state' targets)"]
  SG --> M["Milestones (33)<br/>(delivery areas, e.g. shipping, order screens)"]
  M --> E["Epics (11)<br/>(long-running themes on the project board)"]
  E --> B["Blocks<br/>(what one worker can own end-to-end)"]
  B --> I["Issues (500+)<br/>(scope, acceptance, verification, links)"]
  I --> W["Worker tasks / PRs"]
```

Two details did the heavy lifting:

- **Issue bodies as contracts**: background, current facts, scope in/out,
  acceptance criteria, verification steps, links. An issue that an AI worker
  cannot execute from its body alone is not ready.
- **The one-cycle alignment method**: periodically, every open issue is
  re-examined against five layers (issue / milestone / epic / labels /
  board fields) — but as a **written plan first, mutations second**. Design
  the target state on paper, then apply it to the live board. This is what
  kept a 500-issue board trustworthy.

## 4. Worker execution: 39 issues → 13 blocks → 3 workers

For the largest epic (order management), 39 planned issues were decomposed
into 13 vertical-slice blocks and assigned to 3 persistent AI workers
running in parallel git worktrees:

```mermaid
flowchart LR
  subgraph "Worker 1 — shipping"
    D1["carrier foundation<br/>(DB, API client, weights)"] --> D2["tracking automation"]
    D1 --> D3["batch labels + notifications"]
  end
  subgraph "Worker 2 — order screens"
    O0["IA design (interrogate first)"] --> O1["channel summary + alerts"]
    O0 --> O2["batch UX + history + realtime"]
  end
  subgraph "Worker 3 — order data"
    S1["webshop intake / webhooks"] --> S2["SKU integration + backfill"]
    S2 --> S3["customer data integrity"]
  end
```

The rules that made parallelism safe:

- **Danger zones are explicit**: anything touching migrations, customer
  data, or shipping never ships on a worker's sole authority — it stops at a
  human-approved gate.
- **Design-first blocks are marked**: blocks whose scope was still soft went
  through an interrogation session before implementation, so they never
  blocked the pipeline.
- **Shared-file warnings**: workers must declare files other branches touch
  in their close-record — the cheap sentence that prevents the expensive
  semantic merge conflict.

## 5. Review and records

Every block ended in a close-record (what changed and why, verification
stats, known risks, out-of-scope, handoff notes); a maintainer agent
reviewed and merged against it; decisions were promoted to ADRs (40+,
bilingual); session records preserved the reasoning trail. The full
mechanics live in the harness repo — here the point is the outcome:
**26 workers came and went, and the project never lost its memory.**

## 6. Outcomes

- The team operates daily order management (three channels), shipping,
  and production batches on the platform — ~20 admin screens in production use
- 80+ database migrations landed without a data-loss incident, because the
  gate existed
- The board (500+ items) remained an execution tool, not an archive — the
  one-cycle method kept structure and reality aligned
- The delivery system itself became reusable: the harness patterns extracted
  from this project now run other projects

## 7. Honest lessons

- **AI made implementation cheap; it made judgment more expensive.**
  Discovery, decomposition, review, and governance did not shrink — they
  became the job.
- **Over-recording is real.** The audit trail saved the project's memory,
  but parts of it were recording for recording's sake; the next iteration
  of the system cuts the record pipeline in half.
- **Scope creep toward "one person does everything"** is the standing risk
  of this working style. Explicit role boundaries (even between yourself and
  your own agents) are the countermeasure.
