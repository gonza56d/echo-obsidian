---
type: delivery
status: in-review
env: both
delivered:
tags: [bugfix, tests, flaky, ci, dates]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2876"
fe_prs: []
tickets: []
prd: ""
---

# Test dates taken at import break runs that cross 00:00 UTC (PR 2876)

[Build 36908](https://dev.azure.com/TallerInternTools/Snapshot%20Exploration/_build/results?buildId=36908&view=logs&j=792982d5-3bb1-5d82-222e-228148b73448&t=fc15ba10-1f37-5f98-74ec-eef85306d410) is the `main` build for the internal-API-keys promotion [#2875](https://github.com/taller-projects/echo-backend/pull/2875). It failed in Test on 2026-12-17 with 8 failures, all off by exactly one day.

The job ran from 23:57 to 00:23 UTC on agent 002 (main has no shards yet, 25 min). Several test modules take "today" once, at import (`TODAY = datetime.now(UTC).date()`, `NOW` in `tests/strategy_givens.py`), while the app computes its date when the request runs. Once the run crossed midnight, the expected dates were a day behind.

Someone reran the failed job on attempt 2. [#2876](https://github.com/taller-projects/echo-backend/pull/2876) makes those modules read the clock when the test runs.

## Azure / docs
- No ticket.

## PRs
- [#2876](https://github.com/taller-projects/echo-backend/pull/2876) → dev: **OPEN** 2026-12-17, commit `62ad9e7b`, branch `fix/test_dates_across_utc_midnight`. Reviewers Leo and Pedro (+ team `echo-backend`).

## How
- `tests/strategy_givens.py`: `NOW` → `now()`. Its importers call it: `test_strategy_plan_decision`, `test_strategy_research`, `test_strategy_plan_choices`, `test_strategies`.
- `test_strategy_plan.py`, `test_strategy_outcomes.py`: `TODAY` → `now().date()`.
- `test_strategy_plan_decision.py`: `HOLD_UNTIL` → `_hold_until()`, and `_not_now(until=None)` resolves its default at call time.
- `test_talent_referrals.py`: `TODAY` → `_today()`. Its parametrize values were built at import:
  - `close_twice` / `rename_closed` → lambdas, called in the test.
  - The custody case takes `days_ago`.
- Local check: the 7 changed test modules, 422 passed. `check_test_mocks` clean.

## Decisions
- No `clock` freeze: Postgres' `now()` isn't frozen, and polyfactory `create_entity` fails under a frozen clock. Reading the wall clock per test leaves only a few-millisecond window.
- Left alone: module-level `NOW` in `test_strategy_network`, `test_strategy_extension`, `test_commercial_signals_*`, `test_contacts`, `test_role_placements` and `tests/system/test_last_relationship_type_trigger.py`. They only feed day offsets that are never compared to the app's "today".
- `ruff format` / isort were applied only to files that were already clean on dev. `tests/` isn't linted, and a blanket `ruff check --fix` removed fixture imports and reformatted unrelated code, so I reverted that.

## Gotchas
- Any run crossing 00:00 UTC (21:00 ART) could hit this; rerunning after midnight "fixes" it, so it looks like a flake.
- A parametrize value built from a date at import is stale in the same way. Use offsets or lambdas.
- 2026-12-17: the Azure PAT had expired (401 everywhere). The user supplied a new one, now on `~/.zshrc` line 202. Before that, the log was read through Chrome with a same-origin `fetch` to `_apis/build/...`.
- `giselsoto-taller` is **not a collaborator** of echo-backend any more: the review request answered 422, and the collaborator check answered 404.

## Pending
- Review + merge to dev. CI is running.
- Gisel's repo access: ask the user / org admin.
- Once merged, the fix reaches qa/main with the next release; until then main can still flake at midnight.

## Related
- [[Internal API keys per external service (Feature 26135)]] (the promotion whose main build failed)
- [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]] · [[Run the Azure test job as four shards (Task 26189, PR 2821)]]
- [[Map - Observability & Reliability]]
