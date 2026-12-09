---
type: delivery
status: merged
env: both
delivered: 2026-12-09
tags: [perf, testing, ci]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2818"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26177"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26144"
prd: "Testing practice Feature 25717 (US 25724 M7) - suite cleanup PR 1c"
---

# Clear the cached OpenAPI document per test module (Task 26177, PR 2818)

Cleanup PR 1c after [[Request-scope every service, repository and API client (Task 26147, PR 2816)]]. The user asked me to queue the Azure Profile-fixtures run myself (2026-12-09) and then approved the PR ("Yes, go ahead").

## What
- After #2816 the Azure test step was 17.1-17.6 min (AC 15). The slowest setups were a module's first test at 8-15 s on both CIs, never locally. Profile build 35809 (queued by me via Chrome, Test stage only): ~405 worker-s (12.6 %) entering TestClients (`client` 249 s / 159, `internal_client` 75 s / 56, module-local clients ~82 s).
- Root cause: `fastapi_pagination.add_pagination` (app/main.py:181-184) wraps the root app's lifespan; every `with TestClient(app)` runs it, and `_add_pagination(parent)` regenerates the whole OpenAPI document whenever `parent.openapi_schema` is cached. tests/unit/test_app.py serves `/openapi.json`, so every later module on that worker paid 1.8-2.1 s locally per client enter (2 ms before), 12-15 s on CI. Only the root app matters (mounted sub-apps' lifespans don't run). Production unaffected: the lifespan runs once, before any document exists.
- Fix: autouse module fixture `openapi_schema_uncached` in tests/conftest.py (next to `init_db_state`), clears `app.openapi_schema` at the start of every module that uses the app.
- Same PR: Leo's 8 round-2 nits on scripts/suite_report.py ([#2813](https://github.com/taller-projects/echo-backend/pull/2813)): every `*_client` but `redis_client` counts as a test client (+116 readable outcomes, unread 1,962 -> 1,846, 10 new clusters eyeballed), `in` only on status (not `error.code`), `total or 1`, `--tests` missing -> parser.error, test.sh artifact name, SKILL wording, pins (class row, `--root .`, missing/malformed/xunit2 junit, zero-seconds junit), `# Given`. Leo's xunit2 question answered: a testcase without `file` is a parser.error naming `junit_family = "xunit1"`. #2813's body fixed too (artifact `test-results-<attempt>`).

## Azure
- Task [26177](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26177) "BE: M7 - clear the cached OpenAPI schema between test modules (suite cleanup PR 1c)" under US 25724, assigned to the user, tag testing-practice: created 2026-12-09 In development -> In revision (PR comment posted).
- Task [26144](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26144): comment that the nits ride on #2818; stays open until the top-3 cleanup PRs land.

## PRs
- **Squash-MERGED dev `0c92a58b` 2026-12-09** (merged by the user after Leo's approval); Task 26177 Closed.
- 2026-12-09: CI green on 2df58fef (GHA 9786 passed, pytest 13:44, setup/teardown 266 s vs 459 s on dev's last green run). Leo APPROVED (review 6267910853) with follow-ups; addressed in `79de57ae`: error.code compared any way but `==` a string -> test unread (`unread_code`), module-constant codes read, `_outcomes` split in two branches, `*_client` / `NOT_TEST_CLIENTS` note in skill + docstring, fixture docstring (mounted apps stay cached on purpose), reversed / code-in / code-parametrized rows. Pedro's #2817 merged first and rewrote line 477 (manual set + try/finally) -> merge `47a7e0e0` keeps dev's version; #2818 no longer touches test_delegated_credentials.py. Reply posted on the PR (Spanish, matching Leo).
- 2026-12-09: dev red since Pedro's #2814 (`54a85539`, merged with its own CI red): check_test_mocks rejects tests/unit/test_delegated_credentials.py:477 (monkeypatch of settings.LEGACY_INTERNAL_TENANT_ID, no reason); Azure 35820 skipped the tests. User: "fix it in the same PR" → merged dev into the branch (`de64c075`) + `# noqa: TID251 <reason>` (`2df58fef`), pushed without a local suite run (user: CI runs it). #2814's tests had never run in CI.
- [#2818](https://github.com/taller-projects/echo-backend/pull/2818) -> dev, OPEN 2026-12-09, reviewers Leo, Pedro, Gisel; assignee gonza-taller. Commits `36a07d43` perf(tests) conftest fixture, `99ed629d` chore(tests) report follow-ups. Worktree `.claude/worktrees/26177-clear-openapi-schema`, branch `26177/clear-openapi-schema-per-module` off dev `ff533c71`.

## How it was measured
- Local, same machine, 3 workers like Azure, `-p fixture_timer`: dev ff533c71 vs branch. Wall 5:43 -> 4:28; tests' own 709.2 s (73 ms) -> 621.6 s (64 ms); setup+teardown 252.4 -> 140.3 s; `module:client` setup 54.7 s / 159 -> below the top 25 (< 1.4 s); `internal_client` 19.7 -> 3.5 s; 9733 -> 9743 passed, 0 failed. Tests' own seconds drop too: some tests open a TestClient themselves.
- Report pins checked against dev's script: module-client, code-substring, xunit2, tests-missing and the zero-seconds junit fail there; class / `--root .` / missing / malformed were fixed in round 1 and are now pinned.
- Run scripts: scratchpad runsuite.sh (`PYTHONPATH=tests ... -n 3 --dist loadfile -p fixture_timer --junitxml`).

## Decisions
- Clear at module setup (autouse, like the per-module DB reset) rather than patching add_pagination or the app: test-only cost, production path untouched; a module that serves /openapi.json still builds the document itself.
- No regression test for the timing (would be flaky); the fixture timer numbers in the PR are the proof.
- Leo's client rule over a skill note: module-local clients are TestClients in this tree; sub-app clients (test_residence_countries admin_sub_app) spell routes relative to their app, same "caller not compared" caveat.

## Gotchas
- Worktree-isolated session: heredocs with many steps or JSON payloads get refused as "too complex"; Write to the scratchpad is blocked by worktree-guard -> scripts under `<worktree>/.claude/worktrees/tmp/` (gitignored), run with python3.
- `uv run` from a worktree would build a new venv: call the main checkout's `.venv/bin/python -m pytest` directly with `env -u ENABLE_ACCESS_CONTROL DEBUG_MODE=false` and the copied .env.

## Pending
- **Measured 2026-12-09**: Azure, same agent (002), dev builds: 35808 (before, ff533c71) vs 35841 (#2818 merged, 0c92a58b). 'Run tests and linter' step 17.1 -> 15.7 min; pytest 16:51 -> 15:21; setup + teardown 685 -> 448 s (-35 %); tests' own 2,070 -> 2,086 s (212 ms each, ~100 more tests); worker-s 2,755 -> 2,534 (-8 %). Tests taking 8 s or more (a module's first-test setup spikes): 31 / 373 s -> 7 / 93 s; two of the seven are the OpenAPI docs test itself. 9814 passed. Still ~0.7 min over the 15-min AC on agent 002; agent 001 runs ~20 % slower (35836: 20.1 min before the fix).
- Follow-up with Pedro (Leo's suggestion): one `legacy_shim_armed` fixture in tests/conftest.py for the four sites that arm LEGACY_INTERNAL_TENANT_ID (test_internal_auth_shim.py:25, test_users.py:1718, test_public_api_endpoints.py:410, test_delegated_credentials.py), visible `noqa` instead of setattr that dodges the regex; set ECHO_INTERNAL_API_KEY in that row.
- First dev build after merge: Azure "Run tests and linter" step time + junit artifact report (expect 1.5-3 min less, ~15 min AC); post on Task 26177 and 26144.
- Smaller items found on the way: autouse `_no_jobs_left_from_earlier_tests` (test_strategy_plan) could delete leftover plan jobs instead of running them (~8 % of that module); per-request tenant memo (19 `SELECT tenant` per plan job); agent 001 ~20 % slower.
- 26144 stays open until the top-3 cleanup PRs (dedup PR 2: ~150-200 tests).
- Remove leftover worktrees from the main checkout (26147-request-scope-bases; this one after merge).

## Related
- [[Suite report - where the time goes and which tests prove the same outcome (Task 26144, PR 2813)]]
- [[Request-scope every service, repository and API client (Task 26147, PR 2816)]]
- [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]]
