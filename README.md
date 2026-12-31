# Al Pierre — The Loop

**AI that operates, verifies itself, and improves under governance.**

I'm a Senior Technical Product/Program Manager building a local-first AI operations suite. Every repo shares three instincts:

- **Guardrails over blind autonomy** — draft-only actions, allowlists, destructive-action blockers, PII scrubbing, strict promotion gates.
- **Local-first, low lock-in** — local Ollama models, offline mock runners for CI, SQLite/JSON state, zero-dependency dashboards.
- **Evidence & feedback loops** — structured reports, calibration over time, dataset hashes, one-command rollbacks.

## Operate — agents that do work
- [ai-email-admin-agent](https://github.com/Alains11/ai-email-admin-agent) — inbox triage with human-in-the-loop guardrails + pipeline/conversion reporting
- [ai-stock-earnings-agent](https://github.com/Alains11/ai-stock-earnings-agent) — earnings digests with expiring share-links and scheduled unlock
- [ai-travel-card-agent](https://github.com/Alains11/ai-travel-card-agent) — travel-card and points optimization
- [ai-job-search-agent](https://github.com/Alains11/ai-job-search-agent) — role scoring vs criteria, dedupe vs history, ranked shortlists; auto-apply denied
- [ai-shop-agent](https://github.com/Alains11/ai-shop-agent) — price watches, budget-capped cart plans; checkout/pay denied
- [ai-home-agent](https://github.com/Alains11/ai-home-agent) — maintenance due-checks, reminder plans; device actuation approval-gated

## Verify — QA that can't run wild
- [ai-qa-website-tester](https://github.com/Alains11/ai-qa-website-tester) — Playwright web QA, host allowlists, a11y/broken-image checks, cadence/backup runs, dashboard `:8081`
- [ai-qa-app-tester](https://github.com/Alains11/ai-qa-app-tester) — mobile QA (Android/iOS/mock), crash/ANR/latency checks, dashboard `:8082`

## Improve & Govern — evidence becomes better models
- [ai-model-retrain-pipeline](https://github.com/Alains11/ai-model-retrain-pipeline) — PII-scrubbed fine-tuning, eval gates, rollback registry, dashboard `:8080`

## Front door
- [loop-monitor](https://github.com/Alains11/loop-monitor) — single dashboard `:8090`: traces, registry, findings, audit, owner chat across all pillars; multi-user roles/token auth, billing entitlements + usage metering, hosted demo page
- [loop-core](https://github.com/Alains11/loop-core) — shared core: trace contract, model registry client, snapshot chat, plugin marketplace (manifest spec, index, install/list CLI)

## Flagship
- [3D-printing-app](https://github.com/Alains11/3D-printing-app)

## How it connects
One trace contract (`trace_id, repo, pillar, event, severity, payload, timestamp`): Verify findings become Govern training evidence; Govern's registry promotes only gate-passed models to Operate agents; Operate actions trigger Verify regression runs. New functionality plugs into a pillar — no rewiring.

[LinkedIn](https://www.linkedin.com/in/alain-pierre)

## Core roadmap — build checklist

### Core (shared by every pillar)
- [x] Trace contract — shared event schema (`trace_id, repo, pillar, event, severity, payload, timestamp`); every repo emits/consumes
- [x] Guardrail engine — allowlists, destructive-action blockers, approval gates, draft-only mode
- [x] Model registry — promoted/rollback models, eval scores, per-agent access
- [x] Memory/state — SQLite/JSON state, snapshot context for dashboard chat
- [x] Scheduler + backup — cadence slots, stuck-check, never-parallel runs
- [x] Owner chat — ask any dashboard, answers from its snapshot, loopback-only
- [x] Report/export — JSON/Markdown evidence, share-links with unlock/expiry
- [ ] Identity/secrets — vault integration, PII scrubbing everywhere traces flow

### Operate
- [x] Email agent with human approval queue
- [x] Earnings digest agent
- [x] Travel-card agent
- [x] Job-search, shop, and home agents (plans-only, guardrailed)
- [x] Registry-driven model selection in every agent
- [x] Action traces emitted on every run

### Verify
- [x] Web QA tester
- [x] App QA tester
- [x] Findings exported as Govern-ready traces
- [x] Regression runs triggered by Operate events

### Improve & Govern
- [x] Dataset curation with PII scrubbing
- [x] Fine-tune + eval gates + rollback
- [x] Trace ingestion from Verify/Operate
- [x] Registry API (`GET /api/registry/active`) + promotion/rollback events
- [x] Audit log across pillars

### Platform
- [x] Multi-user — owner/editor/viewer roles, hashed token auth in loop-monitor
- [x] Plugin marketplace — manifest spec, index, install/list CLI in loop-core
- [x] Billing — plan entitlements, usage metering from traces, Stripe-ready checkout stub
- [x] Hosted demo — static demo page with scrubbed demo traces
- [ ] Cloud hosting / live checkout — needs domain, pricing, Stripe keys
