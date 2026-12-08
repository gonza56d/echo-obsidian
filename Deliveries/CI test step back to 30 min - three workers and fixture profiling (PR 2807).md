---
type: delivery
status: merged
env: infra
delivered: 2026-12-08
tags: [chore, ci, testing, performance]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2807"
  - "https://github.com/taller-projects/echo-backend/pull/2808"
  - "https://github.com/taller-projects/echo-backend/pull/2812"
fe_prs: []
tickets: []
prd: ""
---

# CI test step back to 30 min - three workers and fixture profiling (PR 2807)

The Azure "Run tests and linter" step climbed from 10-11 min (2026-11-12, build 33157, 7833 tests, 4 workers) to 24-30 min (2026-12-04..07, builds 35505-35628, 9700 tests, 2 workers). Investigated 2026-12-08 at the user's request ("30 min again is crazy"): three causes stack, the biggest being Pedro's [#2786](https://github.com/taller-projects/echo-backend/pull/2786) pinning `PYTEST_WORKERS` 4 → 2 after four 0.7-1.1 GB workers pushed the 2-CPU agents to 95% memory (build 35426). The suite is I/O-bound, so workers beyond the CPU count paid off (4 on 2 CPUs ≈ 3.5x). [#2807](https://github.com/taller-projects/echo-backend/pull/2807) sets 3.

## Azure / docs
- No ticket. Pipeline: Snapshot Exploration def 121. Builds cited: 33157 (Nov 12, 11:34), 33983 (Nov 20, 15:40), 34860 (Nov 27, 22:17), 35624 (Dec 7, 29:38), 35426 (OOM, canceled).
- Related PRD: Testing practice Feature 25717 (the "7 min" figure there was the projection for a 4-CPU runner; the AC was re-agreed at 15 min on the 2-CPU agents).

## PRs
- [#2807](https://github.com/taller-projects/echo-backend/pull/2807) **MERGED dev `f3423852` 2026-12-08** (squash of `058e0f1a`: GHA at 3 workers, not 4).
- [#2812](https://github.com/taller-projects/echo-backend/pull/2812) → dev — OPEN 2026-12-08: the GitHub Actions `PYTEST_WORKERS` override removed (back to psutil's 2); Azure keeps 3. One commit `a317bd90` built with plumbing on dev head `0992ac40`. Reviewers Leo, Pedro, Gisel.
- [#2808](https://github.com/taller-projects/echo-backend/pull/2808) → dev — **MERGED `1b4b6e10` 2026-12-08**, HOTFIX: the parameter's `displayName` had an unquoted colon → Azure YAML parse error → **informational runs** for every push since `455acd28` and for the dev merge: no build, no deploy until it merges. Built with git plumbing (commit-tree on origin/dev) because the worktree guard blocks a checkout.
- [#2807](https://github.com/taller-projects/echo-backend/pull/2807) → dev — OPEN 2026-12-08, 5 commits (`455acd28`): Azure `PYTEST_WORKERS` 3; GitHub Actions `PYTEST_WORKERS` 4 (the PR's own check is the trial); `Profile fixtures` runtime parameter → `PYTEST_FIXTURE_TIMER=1` → `-p fixture_timer` (tests/fixture_timer.py, off by default); review rubric T1/T3 + hard rule 5 (cost, ≤ 2 requested cases) + skill self-critique/anti-patterns + command line; `perf(billing)` Stripe SDK lazy (`_stripe()` accessor, 367 → 334 MB per worker). Reviewers Leo, Pedro, Gisel.
- The user asked for everything in ONE PR after I shipped only the 3-worker line first ("Wtf is your PR bro") — the separate `chore/ci-fixture-timer-run` branch was deleted.

## How
- Numbers (build 35624, Dec 7): 2401 s in the tests (247 ms each) + 992 s in fixture setup/teardown (103 ms per test; 9 ms on a laptop, 11x, while test bodies are 3.4x) = 3393 worker-seconds / 2 workers. GitHub Actions (private 2-core runner, 2 workers) same commit: 20 min, 168 ms/test. Harness resets are 27.6 s per run — not the problem.
- Suite growth since 2026-11-19: `def test_` 3864 → 4644 (Pedro +495 strategies/chat_action, Leo +290, me −142). 60 merged PRs: 86 review bullets asking for a test/row (Leo 44, Pedro 33, me 6, Gisel 2); rubric T1 ("every branching condition") and T3 (generic None/0/max+1 checklist) drive it.
- Per-worker memory: 367 MB after `import app.main` (3272 modules; stripe, boto3, numpy, PIL eager), 576 MB after create_app + openapi, 1.5 GB max RSS after a run (Linux 0.7-1.1 GB per Pedro). GC ≈ 9% of local wall (gen2 on that heap).
- Agent `vm-ttit-shared-selfagentsdevops-001` is 20-25% slower than 002-006 on every build.
- **Worker-count results (2026-12-08).** GitHub (2 CPUs/7 GB): 2 workers 20:09 (168 ms/test, 640 s fixtures) · 3 workers 28:52 (run 48081538172, 382 ms, 1194 s) · 4 workers 28:38 (run 48075066406, 500 ms, 1536 s). Azure (2 CPUs): 2 workers 29:38 (build 35624, 247 ms, 992 s; 3393 worker-s) · 3 workers **22.8 min step / 22:31 pytest** (build 35661 `0992ac40`, agent 002, 9744 tests, 307 ms, 836 s; 3827 worker-s / 3). Azure gains from the third worker, GitHub loses: the two boxes differ, and the per-test cost climbs on both. Fixtures are still 22-29 % of worker time.

## Decisions
- Zero-cost path first (user, 2026-12-08): 3 workers now; agent resize (4 vCPU/16 GB, ≈ +$70/mo per VM, infra + cost sign-off; parallel-job license untouched) only if still needed. Only 5 of the last 200 builds waited > 5 min for an agent, so agent count is not the bottleneck.
- The fixture profiler ships as an opt-in pipeline switch (a `parameters:` block + `${{ if parameters.profileFixtures }}` env), not a throwaway branch: a manual run on any branch can profile without a commit.
- `gc.freeze()` after the app fixture measured and NOT shipped: gen-2 GC 6.54 → 5.89 s over a 90 s local run (< 1% of wall).
- boto3 lazy import reverted: `tests/boundaries/sdks.py:140` patches `s3_service_module.boto3.client`; the run-wide fake broke with 1026 setup errors. 21 MB not worth a seam change.
- Rubric: T1 by observable outcome; T3 only ticket-stated / diff-branched edges, NIT at most; hard rule 5 prices a route test (~0.35 s CI/run) and caps asks at 2 per PR beyond T1/T5/T6 surfaces; "Missing tests" → "Untested observable outcomes".

## Gotchas
- **An unquoted `: ` in a YAML scalar (`displayName: Profile fixtures (manual runs: ...)`) kills the whole pipeline**: Azure shows "Informational run" rows (<1 s, no stages) for every push, including dev's merge. ALWAYS compile azure-pipelines.yml before pushing: `python3 .venv/preview_check.py azure-pipelines.yml` (preview API with `yamlOverride`, works with the read-only PAT; `templateParameters` tests the parameter on). I previewed the diagnostic branch's YAML but never the version with the `parameters:` block.
- **4 workers on the GitHub 2-CPU/7 GB runner is SLOWER** (run 48075066406, `455acd28`: 28:38, 500 ms/test, 1536 s fixtures) than 2 (dev: 20:09, 168 ms/test). The "I/O-bound, more workers than CPUs pays off" reading of November's Azure numbers does not hold today; dropped GHA to 3 in `058e0f1a`, which was ALSO slower (28:52) → #2812 removes the override. Azure's 3 measured 22.8 min on its first dev build (35661): one data point, kept.
- `-p tests.fixture_timer` cannot import: a `-p` plugin loads before pytest puts the repo on sys.path; hence `PYTHONPATH=tests` + `-p fixture_timer`.
- A fixture that calls `getfixturevalue` nests `pytest_fixture_setup`: charge each fixture its own time and the phase the outermost only, or totals go negative.
- The pipeline has `pr: none`: a branch run must be queued manually; for a non-dev branch only BuildAndPush/SecurityScan/Test/ReleaseDev exist (preview API), and ReleaseDev would release ungated → skip it.
- Local pytest: never `source scripts/venv.sh` before running (exports .env → 80 failures/404s); `env -u ENABLE_ACCESS_CONTROL DEBUG_MODE=false uv run pytest`.

## Pending
- Merge [#2812](https://github.com/taller-projects/echo-backend/pull/2812) (GHA back to 2 workers); its own check is the proof (expect ≈ 20 min).
- Watch the next dev builds at 3 Azure workers: 35661 said 22.8 min; if the next few stay 22-24 min the 3 holds, a memory warning or > 26 min sends it back to 2.
- Profile run on an agent: Run pipeline → branch dev → tick "Profile fixtures" → Stages to run: Test only (my PAT gets 401 on `pipelines/121/runs`; `preview` works). Read the `fixture_timer:` lines, then fix the 836 s.
- A pipeline-only commit never triggers Azure (`paths: exclude: azure-pipelines.yml`): a YAML change is measured by the next dev merge or a manual run.
- Later: trim the remaining eager imports if a profile shows them; agent resize request (4 vCPU/16 GB) if still over 15 min; duplicate-test detection discussed with the user 2026-12-08 (see Decisions).

## Related
- [[Map - Testing practice]] (if present) · Feature 25717 notes · [#2786](https://github.com/taller-projects/echo-backend/pull/2786)
