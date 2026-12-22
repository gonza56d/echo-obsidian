---
type: delivery
status: merged-dev
env: both
delivered:
tags: [security, bugfix, smart-search, incident-2026-12-17]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2894"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_git/taller_echo_smart_search/pullrequest/16825"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26239"
prd: ""
---

# Smart search runs its SQL as a read-only role (PR 2894)

Follow-up B / T11 of the 2026-12-17 incident tracker (Claude artifact "Echo backend: vulnerabilidades del 17/12, tareas", not ours). `GET /organizations?smart_search=` pasted the SQL from Data's LLM builder (`taller_echo_smart_search`) into the companies list with an f-string and ran it as `echo_backend`. That role reads every table and the 13 `mv_*` matviews that hold every tenant's smart-search rows, so the cross-tenant hole was live on dev, kforce-dev, prod and kforce-prod. `set_config('request.tenant_id', ...)` also defeated the views' tenant filter. Now the SQL is checked with sqlglot, regenerated, and run by a SECURITY DEFINER function owned by a NOLOGIN role that reads only the 11 views of Data's prompt.

## Azure / docs
- No Azure ticket for the PR. Data follow-up: Task [26239](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26239) (re-GRANT after view recreate). Tracker: Claude artifact HLjWHQjxHjDi1MYYQvGuGb (task T11 / item B).

## PRs
- [#2894](https://github.com/taller-projects/echo-backend/pull/2894) → dev — **MERGED** 2026-12-22 `06a8fc2f` (opened 2026-12-21). Reviewers Leo + Pedro + team; Gisel dropped (not a collaborator).
  - Pedro round 1 (on `4cf006d4`): CHANGES REQUESTED, 2 blockers.
    - CTE scope bypass: a CTE's own name or a later sibling's reads the real relation; `WITH pg_proc AS (SELECT … FROM pg_proc)` was a catalog oracle.
    - No kforce-prod EXPLAIN.
    - Plus 5 nits.
  - Fixed in `70f5332d`; merged dev in `dc8b0d22`; migration re-chained in `e3d07941`. Replied inline plus a summary comment; awaiting re-review.
  - 2026-12-22: CI red on `e3d07941` (two xdist workers "crashed"). Fixed in `00a59dc5`; merged dev in `97bf4167`; migration re-chained after `pst8iaz4b1p6` (#2898) in `f7941b67`.
- Data's repo `taller_echo_smart_search` [16825](https://dev.azure.com/TallerInternTools/Echo%20Core/_git/taller_echo_smart_search/pullrequest/16825) → dev — **MERGED** 2026-12-22 `17adfb57`, Leo APPROVED (nits fixed in `6877c8d8`), Task 26239 Closed. Re-GRANT block in `recreate_all_views_multitenant.sql`, `patch_recreate_contacts_info_multitenant.sql` and `patch_open_job_engagement_class.sql`; four old open-jobs scripts and the two single-tenant ones marked `-- OBSOLETE`; a test checks every `.sql`. Single-tenant views don't filter by tenant: never grant them. PRs to that repo's dev run no CI; its suite has 9 failures on dev.

## How
- `app/services/smart_search_sql_guard.py`: `checked_smart_search_sql`, the `AfterValidator` of `SearchSQLResponse.sql_query`. Rules:
  - one SELECT, no writes, `INTO` or locks;
  - relations: `SMART_SEARCH_VIEWS` (11 names) or in-scope CTEs;
  - no schema-qualified function calls; sqlglot-untyped functions only from `UNTYPED_FUNCTIONS`.
  - It returns `tree.sql(dialect="postgres", normalize_functions=False, comments=False)`, and that regenerated SQL is what runs.
  - A refusal raises `SmartSearchQueryRefusedError`: 422 `smart_search_query_refused`, `context.reason`.
- `app/modules/organization/smart_search_sql.py` (DDL shared by migration `894kgyiuno7i` and `tests/db_harness.py`):
  - role `echo_smart_search` (NOLOGIN, NOBYPASSRLS);
  - function `echo.smart_search_company_ids(text)`, which returns `(company_id uuid, smart_search_order bigint)` and raises if `request.tenant_id` changed;
  - `grant_smart_search_views_sql(views)` grants only the views that exist in the DB;
  - EXECUTE revoked from PUBLIC, anon, authenticated and service_role; granted to `echo_backend`, which also gets USAGE on schema `echo`.
- `OrganizationRepository._smart_search_page`: `func.echo.smart_search_company_ids(sql).table_valued(...)` joined to the base query (bind param, no f-string). `statement_timeout` is set to `SMART_SEARCH_STATEMENT_TIMEOUT_MS` (20 s, the same as `DB_STATEMENT_TIMEOUT_MS`) and restored after. SQLSTATE 57014 → `SmartSearchTimeoutError`, 503 `smart_search_timeout`.
- Migration `894kgyiuno7i` is chained after `pst8iaz4b1p6` (`f7941b67`). It first merged dev's two heads, then #2896 chained those, so it was re-pointed in `e3d07941`. Its DDL is frozen inside the migration, checked identical to `smart_search_sql.py`.

## Decisions
- **SECURITY DEFINER function, not `SET LOCAL ROLE`.** The LLM SQL is a subquery of the list query, which reads other tables. The user approved it over two-step ids.
- **Run the regenerated SQL**, not the builder's text, so a parser difference can't hide a call. Probing showed sqlglot treats backslashes in standard strings like Postgres, but regenerating removes the class of attack.
- **Function allow-list, not a deny-list.** `public` holds functions PUBLIC can run (kforce-prod: `kill_idle_transactions`, `refresh_smart_search_views`, `nmz`, …), and `pgsodium` has PUBLIC USAGE with 55 functions.
- **Explicit list of 11 views, not the `view_smart_search_%` prefix.** On kforce, `placements_snapshot` and `roles_positions` aren't tenant-filtered over tenant data, and every qa view is old and unfiltered. Prod's unfiltered `companies_employees` and `companies_open_jobs` read only global tables (`organization*` have no `tenant_id`).
- **Timeout 20 s, the request's own, not shortened yet.** It was first pushed as 10 s (`4cf006d4`). The user pointed out that's too low for kforce: the statement is the plain list plus the LLM SQL, and the plain list alone has peaked at 17.9 s on kforce-prod. Changed in `c156cf11`, PR body updated. Lower it once Loki `process_time_ms` is measured; the security comes from the role and the check, not the number.
- **Schema `echo`**: PUBLIC has no USAGE there (ACL null, owner postgres, all 5 envs), so `/rest/v1/rpc` can't reach it.

## Gotchas
- **`node down: keyboard-interrupt` in CI is the harness's `pytest.exit`, not a crash.** The DDL revoked from `anon, authenticated, service_role` if any of them existed; the test server only ever has the first two (`tests/postgrest_roles.py`), so a schema rebuild after a module that creates them failed. It now revokes per existing role. To see the hidden error, run the modules serially in one process: `test_contact_rls_policies.py` then `test_custom_fields_rls.py`.
- **CTE scope:** in a non-recursive WITH, a CTE body sees only the CTEs declared before it. A table named like the CTE itself, or like a later sibling, resolves to the real relation. `WITH RECURSIVE` sees all of them. The first guard counted every CTE of the enclosing WITH (Pedro's blocker).
- **kforce-prod EXPLAIN (emulated, read-only), page/count:**

  | Search | Today (inline) | PR (function shape) |
  |---|---|---|
  | revenue 10–50M, 7 rows | 0.25/0.19 s | 0.68/0.66 s |
  | Client contacts, 2,103 rows | 9.2/4.5 s | 3.9/4.2 s |
  | jobs last 7 days, LIMIT 100 | 9.1/2.2 s | 0.9/1.8 s |

  - `ROWS 100` changes nothing, so it wasn't added.
  - The emulation technique is in Claude memory `reference_explain_function_scan_read_only`.
- `ALTER FUNCTION ... OWNER TO <role>` needs the new owner to have CREATE on the schema when migrating as non-superuser `postgres` (Supabase). The harness is superuser and never sees it; a throwaway pg16 run did. The DDL grants CREATE, changes the owner, then revokes CREATE.
- `test_delegated_credential_routes` runs requests as its own role (`tests/delegated_credentials.access_control_on`), which needs `USAGE ON SCHEMA echo` + EXECUTE, mirroring prod's `echo_backend`.
- Data's view-recreate scripts DROP and CREATE the views, which drops the role's grants. Smart search then returns 500 `permission denied` (Sentry) until the GRANT is re-run.
- The SQL check needs the password URLs in `~/.pgpass`; scratchpad `run_check.sh` reads them without printing (earlier in the session an awk diagnostic leaked all 5 DB passwords into the transcript; rotation recommended for prod + kforce-prod).

## Pending
- Promotion to qa/main follows the usual flow. Pedro approved `f7941b67` on 2026-12-22; CI green (10,742 passed).
- Data: `dev` → `master` in `taller_echo_smart_search` before views are recreated on prod/kforce-prod with #2894 there. `scripts/recreate_contacts_mvs.py` still builds from the single-tenant file with no tenancy guard (told Rodrigo in the PR thread). Tell Data that qa runs the old unfiltered views, and that their service and echo_chat run the same SQL with the same `set_config` exposure.
- Separate findings to raise, not in this PR:
  - SECURITY DEFINER `custom_access_token_hook` (kforce-prod), `authorize` and `user_vendor` are executable by anon via `/rest/v1/rpc`. The hook shows a user's `access_role_id` for a given uuid; revoke it from anon, authenticated and PUBLIC.
  - `echo_backend` still reads every `mv_*` directly.
- Measure smart search `process_time_ms` in Loki once a Grafana token works, then lower the 20 s. Rerun the EXPLAIN against the real function on kforce-prod after deploy.
- Rotate the prod / kforce-prod DB passwords (leaked in this session's transcript).

## Related
- [[Supabase JWT signing keys and new API keys - incident 2026-12-17 (PR 2870)]] · [[Pentest 4.1.8 public OpenAPI docs (23019)]] (item A of the same tracker: prod docs were already behind the VPN, nothing built) · [[Map - Pentest 2026]]
