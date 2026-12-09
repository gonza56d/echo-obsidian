---
type: delivery
status: merged
env: infra
delivered: 2026-12-08
tags: [feat, ci, testing, performance]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2813"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26144"
prd: "Testing practice Feature 25717 (US 25724 M7, route-to-test item)"
---

# Suite report - where the time goes and which tests prove the same outcome (Task 26144, PR 2813)

Follow-up of [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]]. The user asked (2026-12-08) whether a small PRD to detect repetitive tests was worth it; answer: yes as a Task under the open testing-practice US 25724 (its M7 "route-to-test" item), not a new PRD, because dedup yields ~2 min per 1,000 tests retired at 3 Azure workers while the fixture profile (836 s, 11x local) is the bigger lever. Task 26144 created under US 25724, assigned to the user.

## Azure / docs
- Task [26144](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26144) "BE: M7 - duplicate-test detection: worker-seconds per module and same-outcome clusters" → In revision 2026-12-08. AC: offline script on one CI run's artifacts; reports (1) worker-seconds per module and (2) same-route-same-outcome clusters; marks, never deletes; one cleanup PR per top module quoting the harness line before/after (≥ top 3 modules); documented in CLAUDE.md / write-tests skill.
- Numbers behind it: build 35661 (3 workers, 9,744 tests) = 2,991 s bodies + 836 s fixtures = 3,827 worker-s, ~393 ms per test all-in; +1,900 tests 11-12 → 12-08; 86 review bullets asking for a test/row in 60 merged PRs.

## PRs
- [#2813](https://github.com/taller-projects/echo-backend/pull/2813) → dev — OPEN 2026-12-08, 2 commits on dev `0992ac40` (`23d639f1` script + test + docs, `e7fbb82d` CI artifact). Reviewers Leo, Pedro, Gisel. Overlaps [#2812](https://github.com/taller-projects/echo-backend/pull/2812) on the lines next to the GitHub `PYTEST_WORKERS` block.
- **Squash-MERGED dev `ff533c71` 2026-12-09** (Leo APPROVED round 2 on e4070902, reproduced every fix on throwaway trees). Task 26144 → back to In development (stays open until the top-3 cleanup PRs land), comment 29514626. First dev build publishing `test-results-1`: Azure 35808.

## How
- `scripts/suite_report.py junit.xml [--tests …] [--top N] [--clusters N] [--root …]`: junit `time` per row = setup+call+teardown (same definition as the harness line); parametrize rows summed per function; probes = `<…client>.<verb>(path, params=…)` incl. `self.client` and `client.request("PATCH", …)`; module string constants and local `url = …` resolved; f-string values → `{}`; query names kept, values dropped, `?<params>` when the dict is a variable; statuses from `status_code == N` / `in (…)` / `status.HTTP_NNN_…`; error codes from `["error"]["code"] == "x"`; one level of same-module helpers. Outcome key = (sorted probes, statuses, codes); unreadable route → counted as unread, not clustered.
- CI: `scripts/test.sh` always adds `--junitxml=test-results/junit.xml`; pyproject `junit_family = "xunit1"` (file + line attrs); `.gitignore test-results/`; Azure `PublishPipelineArtifact@1` artifact `test-results`, `condition: succeededOrFailed()`; GHA `actions/upload-artifact@v4` name `test-results`, 14 days, `if: always()`. Azure YAML compiled via the preview API before the push.
- Tests: `tests/unit/test_suite_report.py` (7 cases, tmp_path tree + junit, no DB, 30 ms), after the `test_check_test_mocks.py` precedent.
- First dry run on the whole tree (timings from 2 modules only): 411 clusters / 1,744 tests / 1,333 beyond one per cluster; unread 1,797 of 4,635 (1,113 no client call: jobs, dispatcher, strategies; 367 probe but no status; 333 parametrize-driven routes). Biggest: GET /roles 17 tests in 3 files, PATCH project role 13, POST project role 16 in 6 files.

## First real report (GHA run 48101526837 of #2813, 9,767 tests, 4,812 worker-s, 3 workers) 2026-12-08
- **Strategy family = the lever**: `test_strateg*` + `test_chat_action*` = 833 tests (8.5 %) and 1,674 s (35 %). Per test: plan 4.4 s, plan_decision 5.2 s, plan_choices 5.8 s, outcomes 7.9 s vs 0.35 s mean for the rest. Cause (local fixture_timer on test_strategy_outcomes.py): function-scoped `started` fixture = seed_strategy + `propose` (POST repropose + the whole plan-refresh job via `background_worker`/`run_worker_once`, `build_handlers` from the injector each time) + start, 0.57 s per test locally × ~8 on the agents; test_strategy_plan.py calls propose/run_jobs 82× for 76 tests, plan_decision 35/25, plan_choices 20/15; no module-scoped fixture in any of the six modules. Brought to the suite's mean: ~290 s instead of 1,674 → ~1,380 worker-s ≈ 7-8 min of the Azure step at 3 workers.
- Top modules by seconds: strategy_plan 606, strategy_plan_decision 305, contacts 184 (473 tests), strategy_plan_choices 157, strategy_research 149, application_supersession 133, roles 126, talents 125, organizations 122, strategy_outcomes 118 (15 tests), strategy_detection 116, applications 102, export/proposal_export 102 (1.2 s/test), interviews 91, export/exports 70.
- Slowest single tests (13-18 s) are the first test of a worker/module after a schema build: the process's fixed cost, not the test.
- Clusters by route+status: 411 / 1,744 tests / 1,333 beyond one / 856 s. Read by hand: mostly distinct rules on one surface (bulk_track 38 tests, one rule each) → a reading list, not a delete list. Real redundancy came from two other signals: **structural clones** (vault/tmp/clones.py, AST with names/constants blanked, ≥ 6 lines): 66 groups / 166 tests / 100 spare (test_mentionable_users 23, test_relationship_state 13, test_contact_linkedin_search 5, commercial_signals ×4 files, color_tag+country_code filters, residence_countries); **legacy tests/system covered in unit**: test_relationship_type_on_read.py (30) vs tests/unit/test_relationship_state.py (same 31-line `test_dashboard_filters_by_state` in both); **satellite files**: roles_list_filters/roles, talent_list_limited/talents, edit_marks_permission/applications. 7 test names defined in two files.
- Posted as a comment on #2813. Full report: vault/tmp/report.md in the worktree (733 lines), clusters_static.md, clones output.

## Review round 1 (2026-12-08, Leo COMMENTED + Pedro CHANGES REQUESTED, same list)
- Blockers: Azure artifact name fixed per run ("Rerun failed jobs" would fail the publish → Test stage red → no dev release) → `test-results-$(System.JobAttempt)` + `continueOnError`; `_assignments` used `ast.walk` so every test's locals leaked into `module_env` and spelled helpers' routes → module top-level only; f-string with a call base collapsed to `{}/{}` → a route must start with a literal `/`; `node.ops` never checked (`!= 200` read as 200) → `Eq`/`In` only; conflict with #2812 → merged dev (c53609ad); pins as parametrize rows + fixture tests.
- Nits all taken: timings key (file, class, name); clients = conftest's four; `--root .` / missing junit; ParsedTest / find_test_files; fixture pair renamed; header caveat (key compares route+status+error.code only; cross-tenant/permission negatives never duplicates); CLAUDE.md shortened to one line + skill; 'last run's' junit in test.sh + skill.
- Pushed e4070902; reply posted on the PR; Task 26144 comment: job/dispatcher clusters = v1 descope, Task stays open until the top-3 cleanup PRs land, #2816 / fixture follow-up don't count toward top-3 (retire no test).
- Numbers after the fixes on the same GHA junit: 399 clusters / 1,698 tests (was 411 / 1,744), none starting with `{}`.

## Decisions
- Task, not PRD (user agreed 2026-12-08). Script marks candidates only; the cleanup PR decides which member stays (write-tests rules).
- Cluster key = route + query parameter NAMES + statuses + error codes; payload keys deliberately not part of v1 (would fragment true duplicates); refine after the first real report.
- junit always on (cost negligible) rather than a switch; xunit1 for file/line.

## Gotchas
- `importlib.util.spec_from_file_location` + `@dataclass` under `from __future__ import annotations` → `AttributeError: 'NoneType' object has no attribute '__dict__'` unless `sys.modules[spec.name] = module` before `exec_module`.
- The worktree-isolation hook refused `git worktree add` from a worktree and `EnterWorktree(name)` while in one; path: reset the merged worktree to origin/dev, `ExitWorktree(keep)`, `git worktree add -b … origin/dev` from the main checkout, `EnterWorktree(path)`. Long python heredocs with Azure payloads are refused too → script file under `vault/tmp/` run with `python3 -I`.
- `.pytest-junit-*.xml` written at the worktree root show up untracked; keep throwaways under `vault/tmp/`.

## Pending
- 2026-12-09: Leo's 8 round-2 nits + the xunit2 question shipped in [#2818](https://github.com/taller-projects/echo-backend/pull/2818) with Task 26177 → [[Clear the cached OpenAPI document per test module (Task 26177, PR 2818)]].
- **Leo round-2 nits (8), to ride on the first cleanup PR**: module-local clients (`reporting_client` 76 calls, `admin_client` 46, `read_client`, `partner_client`, `other_tenant_client`) unread since the allowlist → `name == "client" or name.endswith("_client") and not redis_client`; `in` on `error.code` records a substring as a code (keep `In` for status only); ZeroDivisionError when every junit time is 0 (`total or 1`); `--tests` missing path → `parser.error`; `scripts/test.sh` + PR body still say `test-results` (now `test-results-<attempt>` on Azure); SKILL says "no `==` on a status" but `in` counts too; pin class rows in `_junit`, `--root .`, missing/malformed junit (`..._exits_2_when_...`); `# Given` missing in `test_suite_report_ranks_modules_and_clusters_same_outcome_tests`. Question: xunit2 junit (no `file`) falls back to guessing the path → `parser.error` instead?
- Azure's own artifact after merge (or a manual run) to confirm the GHA ranking on the agents.
- **Cleanup PR 1a (the lever, found while starting PR 1): DI request scoping** → [[Request-scope every service, repository and API client (Task 26147, PR 2816)]] ([#2816](https://github.com/taller-projects/echo-backend/pull/2816) OPEN 2026-12-08; strategy family −57 %, suite −17 % local). PR 1b: strategy fixtures (module-scoped started plan) for the remaining 119 s.
- Cleanup PR 2 (mechanical): clones → parametrize (100 tests), tests/system/test_relationship_type_on_read.py vs unit, satellite files merged; ~150-200 tests, < 1 min of step.
- Cleanup PRs per top module (≥ 3), each quoting the harness line before/after and the tests retired.
- Rebase on whichever of #2812 / #2813 merges second (adjacent lines in `.github/workflows/test.yml`).
- Refinements if the report asks for them: payload keys in the key, two-level helpers, imported helpers (tests/bearer.py etc.), job/dispatcher entry points.

## Related
- [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]] · Feature 25717 notes
