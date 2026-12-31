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

## Verify — QA that can't run wild
- [ai-qa-website-tester](https://github.com/Alains11/ai-qa-website-tester) — Playwright web QA, host allowlists, a11y/broken-image checks, cadence/backup runs, dashboard `:8081`
- [ai-qa-app-tester](https://github.com/Alains11/ai-qa-app-tester) — mobile QA (Android/iOS/mock), crash/ANR/latency checks, dashboard `:8082`

## Improve & Govern — evidence becomes better models
- [ai-model-retrain-pipeline](https://github.com/Alains11/ai-model-retrain-pipeline) — PII-scrubbed fine-tuning, eval gates, rollback registry, dashboard `:8080`

## Flagship
- [3D-printing-app](https://github.com/Alains11/3D-printing-app)

## How it connects
One trace contract (`trace_id, repo, pillar, event, severity, payload, timestamp`): Verify findings become Govern training evidence; Govern's registry promotes only gate-passed models to Operate agents; Operate actions trigger Verify regression runs. New functionality plugs into a pillar — no rewiring.

[LinkedIn](https://www.linkedin.com/in/alain-pierre)
