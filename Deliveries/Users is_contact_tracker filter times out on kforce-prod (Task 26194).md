---
type: delivery
status: shipped-prod
env: kforce
delivered: 2026-12-11
tags: [bugfix, performance, users, contacts, kforce, migration, hotfix]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2829"
  - "https://github.com/taller-projects/echo-backend/pull/2879"
  - "https://github.com/taller-projects/echo-backend/pull/2880"
  - "https://github.com/taller-projects/echo-backend/pull/2881"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26194"
prd: ""
---

# Users is_contact_tracker filter times out on kforce-prod (Task 26194)

Pedro's ticket (2026-12-11, assigned to me): `UserFilterBase.is_contact_tracker` fell back to fastapi-filter's equality and rendered `(EXISTS (SELECT * FROM contact_tracker WHERE tracked_by_id = user.id)) = true`, which Postgres runs as a SubPlan per user row instead of a semi-join, and `contact_tracker` had no index leading on `tracked_by_id`. The investigation showed it was a **live incident**: on kforce-prod every `GET /users?is_contact_tracker=true` (the contacts list's "tracked by" picker, `useFilterConfig.tsx`) returned 500 at the 20 s statement timeout since **2026-11-16**, 100-170 failures a day, 91 distinct users in 7 days, Sentry issue [7832092232](https://taller-wn.sentry.io/issues/7832092232/). Taller prod: same shape, p50 558 ms, all 200.

## Azure / docs
- [Task 26194](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26194) — Pedro, 2026-12-11; **Closed 2026-12-11** (merged to dev); comment 29536086 carries the full investigation (Loki numbers, kforce-prod plans, the fix plan), a second comment the PR link. Title left as Pedro wrote it.
- Pedro's [#2826](https://github.com/taller-projects/echo-backend/pull/2826) (`chore/review-lessons`, OPEN) adds `docs/query-performance.md`, whose "Filters on EXISTS column properties" section is this exact pattern.

## PRs
- [#2829](https://github.com/taller-projects/echo-backend/pull/2829) → dev **SQUASH-MERGED 2026-12-11 `a2ace9b9`** (CI green on `428a0f36`) (branch `26194/users_exists_filter`, reviewers Leo + Pedro + Gisel): generic bare EXISTS branch + index migration + test rows. Round 1 **Pedro APPROVED** `8c3a8d50` (no blockers; follow-up: measure `has_contact_interaction`; nits: models.py comment, `is_project_owner` row, `/internal/users` in the body). Round-1 fixes `428a0f36`: **`has_contact_interaction` excluded from the rewrite** (measured regression, below), `is_project_owner` row + its own kept-shape test, docstring, body; **Pedro APPROVED again** `428a0f36` (round 2, all points resolved). Round-2 nits for a follow-up (not pushed, to keep the hotfix on this green CI): `SEMI_JOIN_PROBE` also matches the `= true` shape (the negative `EQUALITY_PROBE` assert is what distinguishes them) → drop it; the 47 s / 5.1 s measurement is duplicated in `filters.py` and `models.py` → keep it on `User.has_contact_interaction`, point from `_PROBED_PER_USER`. Hotfix: promote to qa and main after the dev check.

- **Hotfix promotion 2026-12-18** (user asked after Leandro's report, below): #2829 can't be cherry-picked alone. Its migration `na8g4sy9h9tu` → `y33nvfrnkntn` sits after 9 dev-only migrations (main head `fu33oxdsw33k`), so qa/main would fail "Can't locate revision". User chose a hotfix revision:
  - [#2879](https://github.com/taller-projects/echo-backend/pull/2879) → dev OPEN (branch `26194/tracker_index_hotfix_revision`, `16be3a67`). `3p2c2t7qlenl` = the same idempotent CONCURRENTLY build, parented on `fu33oxdsw33k`, downgrade no-op (na8g4sy9h9tu owns the index). `ubczvi97kkrt` = empty merge (`x4tq9nbe27wk`, `3p2c2t7qlenl`), dev only.
  - [#2880](https://github.com/taller-projects/echo-backend/pull/2880) → qa (`deploy/qa_2026-12-18_contact_tracker_index`) and [#2881](https://github.com/taller-projects/echo-backend/pull/2881) → main (`deploy/prod_2026-12-18_contact_tracker_index`), both OPEN. Two `-x` picks each: #2829 without `na8g4sy9h9tu`, #2879 without `ubczvi97kkrt`. Identical diffs; heads = `3p2c2t7qlenl`; merge with a merge commit.
  - Verified: ScriptDirectory plan from `3p2c2t7qlenl` runs all 10 dev-only migrations and no hotfix re-run. Throwaway PG16 run: builds valid, keeps existing, rebuilds INVALID, restores the 25 s timeout. Local tests skipped per user (CI). Gisel dropped from reviewers again (not a collaborator).

## How
- `app/user/filters.py`: `UserFilterBase.filter` loops `filtering_fields`; for every boolean whose `User` attribute's `expression.element` is a SQLAlchemy `Exists` (`_exists_probe`) it emits `where(exists)` / `where(~exists)` and clears the field so the default equality never renders. Covers `is_contact_tracker` and 8 siblings (`is_member`, `is_project_owner`, `has_contact_interaction`, `is_contact_follower`, `is_placement_manager`, `is_account_manager`, `is_assessment_coordinator`, `is_interviewer`); plain columns and `is_jazz_user` (a BinaryExpression) untouched.
- `contact_tracker` model: `Index("idx_contact_tracker_tracked_by", "tracked_by_id")` mirrored in `__table_args__`; migration `na8g4sy9h9tu` (parent `y33nvfrnkntn`) builds it `CONCURRENTLY` in an autocommit block with the 10 min / no-lock timeouts copied from `8u0t3gg6f4h1`, invalid-index guard, `ANALYZE contact_tracker`.
- Tests in `tests/unit/test_users.py`: `test_get_users_filters_by_is_contact_tracker` (true/false rows: listed users + the captured page and count SQL must match `SEMI_JOIN_PROBE` and never `EQUALITY_PROBE`) and `test_get_users_probes_every_exists_backed_criterion_as_a_semi_join` (6 sibling rows). `tracked_contacts_later` got a `tracked_by_id` argument.

## Decisions
- **Measured before coding** (read-only on kforce-prod, `[kforce-prod]` pg service added to `~/.pg_service.conf`, password in `~/.pgpass`; the kforce-prod pooler accepts this IP, unlike Taller prod): `contact_tracker` 1,467,273 rows / 437 MB / 681 distinct trackers, 11,510 users, `work_mem` 20 MB. Count query: current shape cancelled at 120 s; bare EXISTS 398 ms; NOT EXISTS 360 ms; current shape with `work_mem` 256 MB 415 ms (hashed SubPlan = the plan before 11-16). So the rewrite alone ends the incident; the index removes the remaining 437 MB seq scan.
- **Why 11-16**: nothing in release #2660 touched the query. The table grew +790k rows in October and +360k around 11-16; once the subquery no longer fit a 20 MB hash the planner fell back to the per-row SubPlan, probing the composite index on its non-leading column (cost 24k × 11,510 users).
- **One generic branch, not nine special cases**: detection by the mapped expression (`attr.expression` is an `AnnotatedLabel`; its `.element` is the `Exists`).
- **Plain btree, not partial**: `tracked_by_id` is nullable but the probe never matches NULL; kept it simple as Pedro asked.
- **`has_contact_interaction` stays on `(EXISTS …) = true`** (`_PROBED_PER_USER` in `filters.py`): Pedro asked for the measure before main; kforce-prod count query 2026-12-11: equality 5.1 s (SubPlan probing `contact_interaction_created_by_id_idx` then `contact_last_interaction_id_idx` per user, the Bug 23638 shape) vs bare EXISTS **47 s** (Merge Semi Join over the tenant's 3.3M `contact_interaction` rows). A bare EXISTS is not always the better plan: a nested EXISTS tuned for per-user probes can lose it. `is_project_owner` bare EXISTS: 1.7 ms. Comment on `User.has_contact_interaction` records it.
- Siblings' probed columns (`role.*_manager_id`, `contact_follower.follower_id`) left unindexed: no symptom, measure first.

## Gotchas
- The request's SQL wraps the probe as `AND (EXISTS (...))` / `AND (NOT (EXISTS (...)))`: grouping parens, still a semi-join to Postgres; the test regex allows them.
- A leftover `ContactTracker` row in the module breaks the `/users/me` contacts_count tests (they assert `== settings.SHARED_CONTACTS_COUNT_MIN` at baseline); seed trackers through the self-cleaning fixture.
- `docs/query-performance.md` is not on dev yet (only on Pedro's `chore/review-lessons`).
- A full `alembic upgrade head` from an empty Postgres dies early on the Supabase-only `auth.users` trigger; exercise a new migration by building the schema with `tests.db_harness.build_schema(engine)` **after `import app.main`** (else `contact_relationship` is missing), dropping the new object, `alembic stamp <parent>`, then `upgrade head` / `downgrade -1` / `upgrade head`.
- `DROP DATABASE; CREATE DATABASE` in one `psql -c` fails (transaction block): two calls.
- Taller prod psql still blocked by the IP allow-list off VPN (EADDRNOTALLOWED); kforce-prod is not.

- **A dev migration can't be cherry-picked to qa/main when its parent chain is dev-only.** Ship a new revision branched off main's head with the same idempotent DDL, and add an empty merge revision on dev. Never re-parent the original: alembic would treat the dev-only ancestors as applied on prod and skip them at the next release.

## Pending
- 2026-12-18 03:35Z, Maxi testing after the deploy: `/users?is_contact_tracker=true` errors 44/2h → 0 (fixed). `/contacts/dashboard/metrics` and `/contacts/dashboard?tracked_by_id__in=…` **still time out** on `3f9c424`: the index wasn't enough, and the per-tracked-contact work dominates. Next: EXPLAIN ANALYZE on kforce-prod (script in scratchpad; needs an allowed network or the SQL editor), then rewrite.
- 2026-12-18: Leandro (Slack 12-17 23:56) reported kforce-prod `GET /contacts/dashboard/metrics` 500s that slow the chat (5 retries × ~25 s). Sentry ECHO-BACKEND-10R/-1G0: 29 events, one user `777b9eac`, statement timeout, since 11-19. `/contacts/dashboard?tracked_by_id__in=` ECHO-BACKEND-11D/197: 48 events, ~20 users, since 11-18. Both filter `contact_tracker.tracked_by_id`. Unmeasured: kforce-prod refuses this IP since 12-17 and the Grafana tokens answer 401. Read-only EXPLAIN script compiled from the repo for the user to run. If the index isn't enough, the metrics query's per-contact `relationship_state` + lateral job needs a rewrite.
- 2026-12-18: #2879 merged to dev (`fead4e18`, merge commit), #2880 merged to qa (`8011805f`), #2881 merged to main (`3f9c424d`). Main build 36976 all green. Migration `fu33oxdsw33k -> 3p2c2t7qlenl` ran on prod (~1.5 s) and kforce-prod (03:28:12-03:28:17Z, ~4 s CONCURRENTLY). Left: Sentry check once kforce-prod has business-hours traffic (ECHO-BACKEND-10R/-1G0/-11D/-197 and the users-list issue 7832092232). If the metrics query still times out, rewrite its per-contact work.
- Next dev → main release must include `ubczvi97kkrt`, i.e. release dev at least up to `fead4e18`. A partial chain gives main two heads, and `alembic upgrade head` fails.
- Dev + kforce-dev deploy check (auto on green): `GET /users?is_contact_tracker=true` on kforce-dev answers 200.
- Round-2 nits → the next PR touching `app/user/filters.py` / `tests/unit/test_users.py`: drop `SEMI_JOIN_PROBE` (keep `_exists_probes` + the negative `EQUALITY_PROBE` assert), dedupe the has_contact_interaction measurement (models.py keeps it, filters.py points at it).
- `has_contact_interaction` count at 5.1 s on kforce-prod is its own problem (Bug 23638 shape), not in this PR.
- Promote to qa and main as a hotfix (merge commit, not squash); watch the kforce-prod migration (CONCURRENTLY build on 1.47M rows under the 10 min timeout).
- After deploy: Loki `{app="echo-backend-kforce-prod"} |= "app.access" |= "/users" |= "is_contact_tracker"` must show 200s; re-run the count-query EXPLAIN on kforce-prod with the index (the scratchpad script was `kforce_prod_26194_v2.sql`, gone with the session: plan B of the PR body).
- Siblings: EXPLAIN `is_placement_manager` / `is_account_manager` on Taller prod (`role` has no index on those columns) if their latency moves.

## Related
- [[Contact groups tracker filter hides child-only tracked contacts (Bug 25451)]] — flagged the missing `tracked_by_id` index in October.
- [[Map - Kforce]] · [[Map - Observability & Reliability]]
