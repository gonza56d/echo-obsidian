---
type: delivery
status: merged
env: both
delivered: 2026-12-08
tags: [perf, di, testing, ci]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2816"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26147"
prd: "Testing practice Feature 25717 (US 25724 M7) - suite cleanup PR 1a"
---

# Request-scope every service, repository and API client (Task 26147, PR 2816)

Cleanup PR 1a after [[Suite report - where the time goes and which tests prove the same outcome (Task 26144, PR 2813)]]. Started as the "strategy fixtures" refactor the user approved ("dale, arranca con el PR 1", 2026-12-08); profiling one `propose` showed the cost is the app's dependency injection, not the tests, so the user approved the app change instead ("dale, hacé el PR 1a con el request_scope").

## What
- Only the 24 classes registered in `app/dependency_registry.py` were request-scoped; every other service, repository and API client (~115 classes) was auto-bound `NoScope` by the injector and rebuilt at every injection point. One `GET /strategies/{id}` built 3,443 objects (145 classes; TenantIntegrationService 187, OrganizationTrackingAPI 172, TenantService 161), ~95 % of the request's CPU.
- `@request_scope` on the three base classes `BaseService` (app/services/base_crud_service.py), `SQLAlchemyRepository` (app/repositories/sql_repository.py) and `ExternalApiService` (app/services/external_api_service.py). The injector reads `__scope__` through inheritance (`Binder.create_binding`: `scope or getattr(cls, "__scope__", NoScope)`), so every subclass is one instance per request, or per job / event thread (`background_request_context` clears the thread cache). An explicit `scope=` on a binding still wins (singleton schedulers, PsaHttpClient).
- One wiring test in tests/unit/test_app.py (`test_job_thread_resolves_each_service_repository_and_api_client_once`): three unregistered classes resolve to the same instance inside one `background_request_context`, to a fresh one in the next. CLAUDE.md DI bullet updated.

## Azure
- Task [26147](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26147) "BE: M7 - request-scope every service, repository and API client (suite cleanup PR 1a)" under US 25724, assigned to the user: In revision 2026-12-08 → **Closed 2026-12-08** (merged to dev).

## PRs
- [#2816](https://github.com/taller-projects/echo-backend/pull/2816) → dev, **squash-MERGED 2026-12-08 `db093702`** (Pedro APPROVED on `0c5cad36`, CI green; merged by the user's ask while #2813 was still in review). Branch `26147/request-scope-bases` auto-deleted on GitHub; local worktree `.claude/worktrees/26147-request-scope-bases` still on disk.

## How it was measured
- Spike: a pytest plugin setting `__scope__ = RequestScope` on the three bases before the app is built (same mechanism as the decorator). Same machine, same commit, 4 workers, unit + multitenancy: 983 → 815 worker-s (−17 %), wall 4:21 → 3:45, 9625 passed both ways; strategy family 277 → 119 s (−57 %); rest of the suite −1 % (its cost is DB + fixtures). Per route: GET /strategies/{id} 404 75 → 18 ms, list 81 → 24 ms; /users/me unchanged (DB-bound, 30-56 ms noise).
- Real change, full local run: 9669 passed / 0 failed, 3:49 wall. CI estimate: ~5 min less of the Azure test step at 3 workers (~950 worker-s).
- Risk review before changing: schedulers hold `Inject[]` from startup (unchanged); per-instance state assigned outside `__init__` across app/: 2 sites (ProjectSolutionService MockServer validator, a test fake), benign; `ContactGroupService._enabled_cache` and `OrganizationService` TTLCache become per request (consistent). Lazy `self.injector.get(X)` lookups inside services now return the request's instance.

## Decisions
- App change over a test-only refactor: the per-request graph is the cost in production too (3,443 → 166 objects); the fixture refactor (PR 1b) stays for what remains of the family (test_strategy_plan 231 ms/test vs 65 mean).
- Scope set on the bases by inheritance, not 115 registry lines: a new service gets it without remembering to register.
- The explicit `registry.register(...)` lines for BaseService subclasses are now redundant but left alone (out of scope).

## Gotchas
- A pytest plugin that imports `app` before conftest freezes `settings` with `ENABLE_ACCESS_CONTROL` on (conftest's `environ.setdefault` runs too late) → every route 404s: a spike artefact, not a scoping failure. Import lazily in `pytest_configure`.
- The worktree created by EnterWorktree sat two commits behind origin/dev (stale fetch); `git merge --ff-only origin/dev` before editing.
- Pyright diagnostics on those files are pre-existing (lines shifted).

## Pending
- ~~Watch the Azure test step time~~ **Measured 2026-12-09**: step 22.8 / 24.1 min (builds 35661 / 35693, agent 002, 3,827 / 4,065 worker-s) → 17.6 min (35727, agent 002, pytest 17:24, 2,234 s tests at 228 ms + 657 s setup/teardown = 2,891 worker-s) and 17.8 (35728, agent 003); agent 001 still 21.2 / 19.5 min (35782 / 35789). −24 % worker-s, ~5-6 min, as the spike estimated. AC 15 min → ~450 worker-s left at 3 workers. qa / main promotion follows the usual release PRs.
- Remove the local worktree `.claude/worktrees/26147-request-scope-bases` from the main checkout.
- PR 1b: strategy fixtures (module-scoped started plan) for the remaining 119 s; PR 2: mechanical dedup (clones, legacy system file, satellites).

## Related
- [[Suite report - where the time goes and which tests prove the same outcome (Task 26144, PR 2813)]] — the report that found the family.
- [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]]
