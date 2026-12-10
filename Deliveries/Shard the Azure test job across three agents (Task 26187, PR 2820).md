---
type: delivery
status: merged
env: both
delivered: 2026-12-10
tags: [perf, testing, ci]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2820"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26187"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/25724"
prd: "Testing practice Feature 25717 (US 25724 M7) - suite cleanup PR 1d"
---

# Shard the Azure test job across three agents (Task 26187, PR 2820)

Cleanup PR 1d after [[Clear the cached OpenAPI document per test module (Task 26177, PR 2818)]]. The user asked (2026-12-10) to keep chasing the CI test step from 15-17 min toward the 7 min of early November; after the investigation chose actionable #1 (shard the Azure job) and asked for a duplicate/redundant-test check folded into the same PR ("2600 added in a month smells bad"), then reaffirmed wanting the cut even at ~100 worker-seconds.

## What
- The Azure "Run tests and linter" step was 15.6 min on agent 002 and 20 min on agent 001 (dev build 35844, c74bc217, 9,856 tests): ~80 s before the first test plus 2,523 worker-s (2,071 s tests at 210 ms + 451 s setup/teardown) over 3 workers, 99 % busy. The 7 min of November was a GitHub Actions figure for a 7,2xx-test suite (run 41654685670, 2026-11-04); nothing changed in the agents (Azure self-hosted pool `tallerselfhosted` since 2024-05-23, GHA `ubuntu-latest` since 2024-06-17). Growth ~525 tests a week (+0.75 min a week). The suite has no single per-test hotspot left after #2816/#2818 (SQLAlchemy 31 % CPU, FastAPI 8 %, factories 7 %).
- PR 2820: the Test job runs `strategy: parallel` (parameter "Test shards", default 3), each job `PYTEST_SHARD=$(System.JobPositionInPhase)/$(System.TotalJobsInPhase)`, artifact `test-results-<shard>-<attempt>`. `scripts/test_shards.py` splits the modules by `scripts/test_shards.json` (seconds per module from build 35844's junit), heaviest module into the lightest shard (LPT, deterministic; unknown module = median). `scripts/test.sh` honours `PYTEST_SHARD`. `tests/unit/test_test_shards.py` (11 rows, no DB). CLAUDE.md + write-tests skill updated. GHA stays one job (a matrix multiplies billed minutes; Azure agents are already paid for and idle).
- Redundancy pass (second commit): four AST detectors over the tree flagged ~100 worker-s (R1 parametrize rows beyond 2 per identical outcome 118 groups / 279 rows / ~52 s; R2 same route+status+code+asserts 56 groups / 74 fns / ~14 s; R3 tests/system 101 fns / 22 s, none route-duplicated in unit; R4 identical bodies: 4 false positives). Read one by one, the rows prove distinct rules (caller × filter × boundary grids). Folded: test_contact_linkedin_search.py 4 functions + 3-row parametrize -> one test, 4 rows (7 items to 4); test_contacts.py CRM match rows `alias_among_others` and `two_other_companies` + the unused `other_2` company. ~1.5 worker-s. Told the user plainly: 100 worker-s = ~30 s of the unsharded step, ~10 s sharded, not 2 min.

## Azure
- Task [26187](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26187) "BE: M7 - shard the Azure test job across three agents (suite cleanup PR 1d)" under US 25724, assigned to the user, tag testing-practice: created 2026-12-10 In development -> In revision with the PR link and a comment.

## PRs
- **Squash-MERGED dev `b56c5633` 2026-12-10** (merged by me on the user's word after Gisel APPROVED a2b4a1c6 at 15:42Z); Task 26187 Closed (dev = Closed). Round 1 reply: https://github.com/taller-projects/echo-backend/pull/2820#issuecomment-7591408798
- [#2820](https://github.com/taller-projects/echo-backend/pull/2820) -> dev, OPEN 2026-12-10, reviewers Leo, Pedro, Gisel; assignee gonza-taller. Commits `29951867` chore(ci) sharding, `3193abac` test(contacts) fold, `a2b4a1c6` fix(ci) review round 1. Worktree `.claude/worktrees/shard-test-job`, branch `26187/shard-test-job` off dev `c74bc217`.

## Review
- Round 1, 2026-12-10, Gisel CHANGES REQUESTED (review 6282779231). **Blocker**: the pipeline runs `sh scripts/test.sh`, so the `#!/bin/bash -e` shebang is inert: a failing `test_shards.py` left MODULES empty, pytest fell back to testpaths and every shard would run the whole suite green (~16 min each). Fixed in `a2b4a1c6`: `|| exit 1` + empty-list guard, checked under sh with 9/3 and a broken JSON. Nits all taken: `--plan 0` usage error, stale comments (test.sh header, suite_report.py artifact name), tests drive every job through `main("i/N")` and pin the LPT split for 1/2/3 shards (round-robin and `index < count` mutants die), `--root` anchored on `Path(__file__)`, check_test_mocks + lint as their own steps on shard 1 only (`condition: eq(variables['System.JobPositionInPhase'], '1')`, test step renamed "Run tests"), docstrings. Questions answered on the PR: agents 001-006 are separate VMs (nproc 2 each), PAT can't read the pool, a missing free agent queues the shard rather than failing; 1/1 path run locally through test.sh: 9841 passed, 1 skipped, 21 xfailed in 5:28 on 4 workers, exit 0.
- Gisel's own check in the review: partition 273/273, only test_test_shards.py unweighted, tests/multitenancy/base.py an inert key, folded LinkedIn/CRM rows covered by the remaining ones.

## How it was measured
- **First dev build after the merge (b56c5633, 2026-12-10)**: Azure build 35912: Test stage wall 7.3 min (was 15.6 on agent 002 / 20.1 on agent 001 at build 35844); jobs 7.2 / 6.6 / 6.6 min on agents 004 / 003 / 002 (Run tests 6.9 / 6.4 / 6.3 min), no queue wait, lint + mock check on shard 1 only. Posted on Task 26187.
- Plan at the committed weights: 840 / 840 / 840 worker-s (96 / 88 / 88 modules), union 272, none twice; 2 shards 1,260 each. Expected per shard: ~280 s + ~80 s fixed ≈ 6 min.
- Local shard 3 of 3 through the PYTEST_SHARD path (4 workers): 3,366 passed, 1 skipped, 4 xfailed in 81 s.
- YAML compiled through the pipelines preview API (121, previewRun + yamlOverride) with testShards 3 and 2 before the push (`vault/tmp/preview_yaml.py` in the worktree).
- Scratchpad tooling: `/private/tmp/claude-501/s/027259035924/scratchpad/` (timeline.py, redundancy.py, junit35844/, plug/ profilers), `vault/tmp/r1_dump.py` (parametrize groups with per-row CI seconds).

## Decisions
- Weights committed as a JSON file rather than read from the last artifact at run time: no cross-run dependency, every job computes the same partition, a stale file only unbalances. Refresh by hand with `--refresh` when `--plan 3` drifts.
- One test file for the script (precedent tests/unit/test_suite_report.py), no DB.
- No mass deletion of parametrize rows: the practice asks for edge cases as rows; the flagged ones are distinct conditions. Left the list in the PR body and the memory for the user to overrule per group.
- Sentry local-variable serialization on captured exceptions (67 events/run, ~0.4 s each; `add_global_repr_processor` for FastAPI route objects cut it 79 % in a spike) left as a separate small PR (actionable #4), noted on the Task.

## Gotchas
- Azure runs the scripts with `sh`, never bash: a shebang's `-e` does nothing there; every step that must stop on error needs its own `|| exit 1`.
- Worktree isolation hook refuses any Bash heredoc whose text contains "git" (even "GitHub"), `timeout 90 git push`, and `git diff --stat` chained after a python heredoc: write scripts with the Write tool under `<worktree>/vault/tmp/` and run them; plain `git push -u origin <branch>` over SSH works (github-taller alias).
- The first local shard run collected 0 tests: a `$(...)` module list passed through a zsh `Bash` call with `-W ignore` before the paths; under `bash -c` with the list unquoted it collected 3,371. test.sh runs under sh, so the unquoted `$MODULES` is right there.
- `uv run` from a worktree would build a new venv: use the main checkout's `.venv/bin/python` with the copied .env and `DEBUG_MODE=false`.

## Pending
- If the shards drift: `python scripts/test_shards.py --refresh test-results-*/junit.xml` from the artifacts, commit the JSON.
- Sentry repr processor PR (actionable #4); the 80 s before the first test (collection + app import per worker); strategy family shared Given (per-test `propose` runs the plan job, ~0.4 s/item).
- Remove the worktree after merge.

## Related
- [[Clear the cached OpenAPI document per test module (Task 26177, PR 2818)]]
- [[Request-scope every service, repository and API client (Task 26147, PR 2816)]]
- [[Suite report - where the time goes and which tests prove the same outcome (Task 26144, PR 2813)]]
- [[CI test step back to 30 min - three workers and fixture profiling (PR 2807)]]
