---
type: map
tags: [map, observability, sentry, performance]
---

# Map — Observability & Reliability

Sentry tooling, and the family of prod timeout/resilience fixes it keeps surfacing.

## Tooling
- [[Sentry observability rollout (US 22295)]] — release tracking, request context, dispatcher coverage, component tags
- Access: Sentry org `taller-wn`, `SENTRY_TOKEN` in `~/.zshrc`, `/sentry` skill. If `issues/*` 403s, query project events filtered by groupID.
- Logs: Grafana Loki via `/grafana` skill.

## Prod incidents / fixes in this window
- [[Roles statement timeout fix (PR 1600)]] — correlated column_property used as WHERE filter (chronic, tenant-scale)
- [[similar_role null-vector 500 (Bug 23362)]] — pgvector `<=> NULL` full scan; pool exhaustion; hotfixed to main+qa same day
- [[Deep pagination selectin fix (23553)]] — to-one joinedload evaluated pre-LIMIT
- [[Outbox poll backoff (Bug 23522)]] — dispatcher retry flood during DB read-only window
- [[Outbox flat payload fix (PR 1838)]] — prod-only 422 dead-lettering masked by lenient dev mock

## Structural fixes proposed (PRD stage)
- [[Enhancement queue v2 Postgres-backed (PRD 7444)]] — the structural answer to this whole family: role enhancement (2-5 min) leaves `BackgroundTasks` for a **Postgres job queue + dedicated worker pod**, reusing the outbox dispatcher's operational skeleton. Enqueue rides the role's own transaction (no dual-write window); worker concurrency becomes **bounded and configurable** — today concurrency = incoming traffic. Triggered by [[Role enhance pool timeout unhandled (Bug 23808)]] recurring the May incident class. Draft, 2026-07-28.
- Feeder: [[Create Role from Open Job (PRD 887e)]] adds a new creation path onto the current mechanism knowingly, absorbed at the queue's cutover.

## Recurring lessons
- Correlated `column_property`s are fine for SELECT projection but poison as WHERE filters or JOIN-ON conditions at scale — rewrite as set-based subqueries or pointer joins.
- A statement-timeout'd query leaves **no SQL breadcrumb in Sentry** — look for the time gap after the last recorded query.
- Dev mocks that match on path only will happily bless a broken request body.

## Known pending
- OpenAPI 500 via `partial_model` (Sentry `7600828395`, fastapi 0.139 bump; verified 1-line fix in `optional_model.py`) — **needs dev + kforce-dev PRs**.
- Keyset pagination follow-up from the deep-pagination fix.
- [[EventBus watchdog + telemetry bus split (Bug 25276)]] — single-thread EventBus hung on a client-side DB wait; watchdog + telemetry bus split + `/health` 503 (2026-10-01).
- [[Customer metrics M1 - user_events v2 and durable write path (US 25637)]] — M1: durable same-transaction user_events writes, POST /events, polling excluded from sessions; RLS RETURNING/ON CONFLICT gotcha.
- [[Customer metrics M0 - tracked events on the telemetry bus (Bug 25636)]] — follow-up regression: tracker emitters still published `user.event` on the default bus (2026-10-22).
- [[Custom fields merge returns the id as the dict on a poisoned pod (PR 2903)]] — a per-pod latent failure: SQLAlchemy caches a wrong row getter on an ORM UPDATE…RETURNING after a failed first execution (prod 2026-11-20, 2026-12-22)
