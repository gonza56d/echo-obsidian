---
type: delivery
status: merged
env: both
delivered: 2026-12-10
tags: [perf, testing, ci]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2821"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26189"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/25724"
prd: "Testing practice Feature 25717 (US 25724 M7) - suite cleanup PR 1e"
---

# Run the Azure test job as four shards (Task 26189, PR 2821)

Follow-up of [[Shard the Azure test job across three agents (Task 26187, PR 2820)]]. After the first three-shard dev build (35912, Test stage 7.3 min) the user asked whether a fourth shard would raise the bill (2026-12-10); the answer was no, and the user said "Go with the fourth shard, open the PR".

## What
- `azure-pipelines.yml`: the `testShards` parameter defaults to 4; nothing else in the job changes (`scripts/test_shards.py` splits for any count, mock check + lint still once on shard 1). Docs that said three (CLAUDE.md example `PYTEST_SHARD=1/4`, write-tests skill `--plan 4`, the script's docstring) follow.
- Plan at the committed weights: 629 / 631 / 631 / 631 worker-s (65 / 66 / 67 / 75 modules). Expected ~210 s of tests + ~80 s fixed per shard: a Test stage near 5 min (from 7.3).

## Cost analysis (why it is free)
- The pool `tallerselfhosted` is six always-on VMs (`vm-ttit-shared-selfagentsdevops-001..006`): charged per hour idle or busy; self-hosted jobs consume no Microsoft-hosted minutes.
- Azure DevOps licenses self-hosted concurrency per parallel-job slot; the PAT cannot read Organization settings > Billing, so the count was bounded from the build timelines: `vault/tmp/ado_concurrency.py` (in the worktree) scans every build of the three projects (Snapshot Exploration, Agentic, Echo Core; 1,045 builds, 2,292 self-hosted jobs over 14 days) and found a peak of **6 concurrent self-hosted jobs** on 2026-11-27 16:02Z (two echo-frontend builds with two Build jobs each + two E-Learning-Platform PR validations), so the org holds at least six slots.
- Business-hours (Mon-Fri 11-23 UTC) time at N busy agents: 0 busy 79.1 %, <=1 90.8 %, <=2 96.3 %, <=3 98.4 %, <=4 99.5 %. Four shards need <=2 others busy (96 %), three need <=3 (98 %): about one run in 25 queues a shard behind a frontend build, for minutes, not money.

## Azure
- Task [26189](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26189) "BE: M7 - run the Azure test job as four shards (suite cleanup PR 1e)" under US 25724, assigned to the user, tag testing-practice: created 2026-12-10 In development -> In revision with the PR hyperlink and a comment.

## PRs
- **Squash-MERGED dev `433bb351` 2026-12-10** (Gisel + Leo APPROVED 9b02d708; merged by me on the user's word); Task 26189 Closed (dev = Closed). GHA test and lint green in 16m56s.
- [#2821](https://github.com/taller-projects/echo-backend/pull/2821) -> dev, OPEN 2026-12-10, reviewers Leo, Pedro, Gisel; assignee gonza-taller. Commit `9b02d708`. Worktree `.claude/worktrees/four-test-shards`, branch `26189/four-test-shards` off dev `b56c5633`.

## How it was checked
- **First dev build after the merge (433bb351, 2026-12-10)**: Azure build 35946: Test stage wall 5.6 min (7.3 with three shards at 35912; 15.6 / 20.1 on one agent at 35844); jobs 5.0 / 5.0 / 5.5 / 5.3 min on agents 003 / 002 / 004 / 005 (Run tests 4.7 / 4.8 / 5.3 / 5.0 min), no queue wait, lint + mock check on shard 1 only. Posted on Task 26189.
- YAML compiled through the pipelines preview API (121) with no parameter override (the new default) and with an explicit 4: `parallel: 4`.
- `tests/unit/test_test_shards.py` 12 passed; `scripts/test_shards.py --plan 4` and `4/4` (75 modules).
- To measure: the first dev build after the merge, Test stage's four jobs and agents (`vault/tmp/build_watch.py <sha>` in the worktree).

## Gotchas
- A new ticket needs its own worktree: the owner hook refuses `git checkout -b` inside an existing worktree and `git worktree add` from inside one (the target path is "in the shared checkout"); the route is ExitWorktree(keep) -> `git worktree add -b <ticket>/<name> .claude/worktrees/<dir> origin/dev` from the main checkout -> EnterWorktree(path).
- The Azure PAT gets 401 on `distributedtask/resourceusage` and `distributedtask/pools`; build timelines (`workerName` per Job record) are the only readable source of agent usage.

## Pending
- If the shards drift: `python scripts/test_shards.py --refresh test-results-*/junit.xml` from the four artifacts.
- Still open from the parent note: Sentry repr processor PR (actionable #4); the 80 s before the first test.

## Related
- [[Shard the Azure test job across three agents (Task 26187, PR 2820)]]
- [[Clear the cached OpenAPI document per test module (Task 26177, PR 2818)]]
