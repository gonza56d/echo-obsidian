---
type: delivery
status: in-review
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

## How
- `scripts/suite_report.py junit.xml [--tests …] [--top N] [--clusters N] [--root …]`: junit `time` per row = setup+call+teardown (same definition as the harness line); parametrize rows summed per function; probes = `<…client>.<verb>(path, params=…)` incl. `self.client` and `client.request("PATCH", …)`; module string constants and local `url = …` resolved; f-string values → `{}`; query names kept, values dropped, `?<params>` when the dict is a variable; statuses from `status_code == N` / `in (…)` / `status.HTTP_NNN_…`; error codes from `["error"]["code"] == "x"`; one level of same-module helpers. Outcome key = (sorted probes, statuses, codes); unreadable route → counted as unread, not clustered.
- CI: `scripts/test.sh` always adds `--junitxml=test-results/junit.xml`; pyproject `junit_family = "xunit1"` (file + line attrs); `.gitignore test-results/`; Azure `PublishPipelineArtifact@1` artifact `test-results`, `condition: succeededOrFailed()`; GHA `actions/upload-artifact@v4` name `test-results`, 14 days, `if: always()`. Azure YAML compiled via the preview API before the push.
- Tests: `tests/unit/test_suite_report.py` (7 cases, tmp_path tree + junit, no DB, 30 ms), after the `test_check_test_mocks.py` precedent.
- First dry run on the whole tree (timings from 2 modules only): 411 clusters / 1,744 tests / 1,333 beyond one per cluster; unread 1,797 of 4,635 (1,113 no client call: jobs, dispatcher, strategies; 367 probe but no status; 333 parametrize-driven routes). Biggest: GET /roles 17 tests in 3 files, PATCH project role 13, POST project role 16 in 6 files.

## Decisions
- Task, not PRD (user agreed 2026-12-08). Script marks candidates only; the cleanup PR decides which member stays (write-tests rules).
- Cluster key = route + query parameter NAMES + statuses + error codes; payload keys deliberately not part of v1 (would fragment true duplicates); refine after the first real report.
- junit always on (cost negligible) rather than a switch; xunit1 for file/line.

## Gotchas
- `importlib.util.spec_from_file_location` + `@dataclass` under `from __future__ import annotations` → `AttributeError: 'NoneType' object has no attribute '__dict__'` unless `sys.modules[spec.name] = module` before `exec_module`.
- The worktree-isolation hook refused `git worktree add` from a worktree and `EnterWorktree(name)` while in one; path: reset the merged worktree to origin/dev, `ExitWorktree(keep)`, `git worktree add -b … origin/dev` from the main checkout, `EnterWorktree(path)`. Long python heredocs with Azure payloads are refused too → script file under `vault/tmp/` run with `python3 -I`.
- `.pytest-junit-*.xml` written at the worktree root show up untracked; keep throwaways under `vault/tmp/`.

## Pending
- First real report from the PR's own GHA run (`gh run download <id> -n test-results`) → PR comment; Azure's artifact after merge (or a manual run).
- Cleanup PRs per top module (≥ 3), each quoting the harness line before/after and the tests retired.
- Rebase on whichever of #2812 / #2813 merges second (adjacent lines in `.github/workflows/test.yml`).
- Refinements if the report asks for them: payload keys in the key, two-level helpers, imported helpers (tests/bearer.py etc.), job/dispatcher entry points.

## Related
- [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]] · Feature 25717 notes
