# End-to-end coverage map

What one person actually owned across this project. This is deliberately a
**map of facts, not a title claim** — I am not presenting myself as a senior
engineer in each row; I am documenting that each area was covered, how, and
what evidences it.

**Evidence legend** — *public*: verifiable from the two public repos.
*walkthrough*: private artifacts I can show and explain in an interview.

| Area | What I actually did | Evidence |
|---|---|---|
| **Business discovery & domain modeling** | Interviewed operators; reconciled primary sources (carrier invoices, price lists, partner briefs); mapped the business into 8 domains | Bilingual wiki, 300+ pages, with authoring rules + AI-reading protocol *(walkthrough; structure described publicly)* |
| **Product / PM** | Designed the PM operating model (vision → stage gates → milestones → epics → blocks → issues → worker tasks); ran the one-cycle alignment method over a 500+ item board I own | Method docs *(public, this repo)*; live board *(walkthrough)* |
| **Database & data integrity** | Shaped schema decisions; gated 80+ migrations; drove SKU backfill, customer-record deduplication, soft-delete/recovery program | Migration gate rule + danger zones *(public)*; migration history *(walkthrough)* |
| **APIs & integrations** | Scoped and reviewed carrier shipping API (labels, tracking, customs cases), webshop webhooks (cancel/refund), spreadsheet/DB pipelines for the wholesale channel | Case study §4 *(public)*; integration code *(private, client)* |
| **UI / frontend delivery** | Decomposed ~20 admin screens into worker blocks; iterated mockups; set acceptance criteria per screen | Screens in production *(walkthrough / sanitized screenshots)* |
| **AI worker orchestration** | Designed and operated the orchestrator/worker/maintainer system; 26 workers spawned and closed out; parallel worktree execution with dependency graphs | Harness repo *(public)*; close-records ×80+ *(walkthrough)* |
| **Verification & QA** | Review gates on every block; testable acceptance criteria in issue bodies; danger-zone stops for irreversible changes | Close-record template *(public)*; review history *(walkthrough)* |
| **Knowledge infrastructure** | Built the derived-index knowledge base pattern (markdown → SQLite FTS5) agents query before acting; wiki governance | Schema + runnable demo *(public, harness repo)*; live KB 2,600+ entries *(walkthrough)* |
| **Records & auditability** | Session records, decision logs (40+ ADRs), learning logs; the project survived 26 agent lifecycles without losing its memory | Templates *(public)*; record corpus *(walkthrough)* |
| **Communication & reporting** | Progress dashboards and timelines for a non-technical client; monthly reporting separating visible delivery from foundation work | Dashboard set *(walkthrough / sanitized)* |

## How to read this honestly

- Implementation inside most rows was executed by AI agents; the
  decomposition, acceptance criteria, review, and integration judgment were
  mine. That division is the point of the case study, not a footnote.
- Depth varies by row: orchestration, PM, and knowledge infrastructure are
  the deepest; hands-on coding depth is still developing — by design, the
  system compensates with review gates rather than pretending otherwise.
