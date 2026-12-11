---
type: delivery
status: merged
env: taller
delivered: 2026-12-11
tags: [bugfix, roles, role-workflow, migration]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2828"
  - "https://github.com/taller-projects/echo-backend/pull/2827"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26193"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/25538"
prd: ""
---

# Default role workflow flagged per tenant (Bug 26193)

Pedro's bug (2026-12-11): a role created without `role_workflow_step_id` resolved the tenant's role workflow as "its only one" (count == 1). With two workflows nothing resolved, the NOT NULL column stayed empty and the insert failed as an unmapped 500. The FE never sends a step on create, so for such a tenant every role creation failed (FE, solution generation, ATS sync, internal API). Fix: `role_workflow.is_default` + one-default-per-tenant partial unique index, backfilled by migration, the first workflow takes the flag, PATCH moves it, 409s instead of the 500.

## Azure / docs
- [Bug 26193](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26193) — **Closed 2026-12-11** (merged to dev); comment 29534669 carries the prod check, rules and FE contract.
- [Bug 25538](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/25538) (FE, Flor, New since 2026-10-14): role status dropdown reads `items[0]` of GET /role-workflows; comment 29534670 points at the new `is_default`.

## PRs
- [#2828](https://github.com/taller-projects/echo-backend/pull/2828) → dev — **squash-MERGED `d5febb29` 2026-12-11 17:57Z** (Pedro approved, CI green, Bug 26193 Closed); opened as OPEN 2026-12-11, branch `26193/role_workflow_default`, reviewers Leo + Pedro + Gisel, assignee gonza-taller. Round 1 (Pedro, 2026-12-11 16:35Z, Changes requested: CI red, 53 setup errors in `test_candidate_email_templates.py`, the module fixture inserting a second default) fixed in `0b2f1e2c`. Round 2 (Pedro, 13:56, Changes requested: my new `delete_unless_default` deleted by id alone, role_workflow has no RLS → another tenant's plain workflow deletable; nit: unknown id 204 instead of 404) fixed in `88531929`. Round 3 (Pedro, 14:29: CI red, two alembic heads vs dev, `1jdj4myqdwqt` from Leo's chat artifacts #2824) fixed `a23f45bb` after merging origin/dev (`be6048ef`, no rebase: no force push). **Pedro APPROVED 2026-12-11 17:32Z** (no observations left; merge once `test and lint` is green on `a23f45bb`). Leo + Gisel still requested.
- [#2827](https://github.com/taller-projects/echo-backend/pull/2827) — CLOSED 2026-12-11, same commit: Pedro asked (Slack 13:17) to close it and open a new one to test a review automation; #2828 replaces it.
- FE contract: read-only `is_default` on every role workflow response (list, by id, with-steps); `PATCH /role-workflows/{id}` accepts `is_default: true` (moves the default); new `error.code`s `role_workflow_default_missing` (409 on role creation) and `role_workflow_default_required` (409 on PATCH `is_default: false` / DELETE of the default). No FE PR; 25538 stays the FE's.

## How
- Model: `RoleWorkflow.is_default` (server default false) + `Index("uq_role_workflow_default_per_tenant", "tenant_id", unique=True, postgresql_where=text("is_default"))`, mirroring `workflow.is_default` (Leo's #2181, 2026-09-01).
- Migration `2026_12_11_1200-y33nvfrnkntn_add_is_default_to_role_workflow.py` (revises `zvt37o1cab5q`): add column + index, then one UPDATE flags per tenant the workflow with `DISTINCT ON (tenant_id) ... ORDER BY count(role) DESC, created_at ASC`.
- `RoleWorkflowRepository.get_default_role_workflow_for_tenant()` / `has_default(tenant_id)`; the count query and the dead `get_auto_assign_role_workflow_id` are gone.
- `RoleWorkflowService`: `create` flags the row when the tenant has no default (seed and POST share it); `update` moves the flag (unflag current with `commit=False`, then the merge), refuses `is_default: false` on the default; `delete` refuses the default; `resolve_default_step_id_for_tenant` raises `RoleWorkflowDefaultMissingError` (new `app/modules/role_workflow/exceptions.py`) instead of returning None. `RoleService._create` just takes the id.
- Tests: `test_role_workflows.py` (+8 cases incl. the Eteam shape through `POST /projects/{id}/roles`), `test_migrations.py` (backfill + downgrade), conftest `mocked_role_workflow` flagged, factories' seed helper flags only when the tenant has no default, new `internal_client_for(tenant)` fixture.

## Decisions
- **Round 1 (Pedro)**: `mocked_role_workflow` idempotent (reuses the tenant's default when `create_entity(Role)` seeded it first); backfill ranks `has Draft step` first (his suggestion; keeps the user's most-roles rule after it); `is_default: null` → 422 via a field validator (partial_model makes the field Optional); race on the index → retryable 409 `role_workflow_default_conflict` (PATCH) / plain-workflow retry (create), untested; DELETE guard in the statement (`delete_unless_default`); `RoleWorkflowDefaultRequiredError(ConflictError)`; seed commits workflow + steps once; ProjectService gets `RoleWorkflowService` and resolves the step before `_delete_unlocked_roles` / the team builder (v1 + v3). Dropped: the internal first-workflow test + `internal_client_for`, the duplicate PATCH row. Left out: `is_default` filter (no caller).
- **Flag, not count** (Pedro's option 1) plus the **409 with a code** (option 2): both, because 27/54 dev tenants have zero workflows and a 500 there is as wrong as with two.
- **Backfill rule: most roles, oldest on tie** — user: "make the migration required for the fill, I don't want temporary errors". Prod (user ran the queries): only Eteam differs from one workflow (seeded "Default Role Workflow" 2026-06-09, 5 roles; "JobDiva Job Status" 2026-07-08, 30 roles) → JobDiva. Bug 25538 said Eteam + Experis in October; Experis is back to one.
- **First workflow becomes default, PATCH moves it** — user chose (a) + (b) after learning the FE has no role-workflow management UI (only three GETs in `src/services/roleWorkflows.ts`), so the PATCH is API-only for now.
- **No zero-workflow seeding** — prod has none; dev's 27 are test tenants (seed through `POST /internal/role-workflows/default` if ever needed).
- The default cannot be unset or deleted (409 `role_workflow_default_required`): a tenant with workflows always has one; replace = POST new → PATCH is_default → DELETE old.

## Gotchas
- Migration head clash the same day: Leo's #2823/#2824 landed on dev while #2828 was in review → two heads. Fix = merge origin/dev into the branch (never rebase a pushed branch) + `down_revision` to dev's head + `alembic heads`. Check `git log HEAD..origin/dev -- app/migrations/versions/` before every push of a PR with a migration.
- A repository method that writes by id alone is a cross-tenant hole on any table without RLS (`role_workflow` has none): copy the tenant filter `TenantScopedRepository.delete` applies, and route the "nothing happened" path through the tenant-scoped `get` so the 404 survives. Pedro caught it in round 2; the fix I wrote for his round-1 race nit introduced it.
- A module-scoped baseline fixture that inserts a row under a new partial unique index breaks every module whose `create_entity` seeded the same row first (setup order differs per module): make the fixture reuse what is there. CI showed it in one module; Pedro listed eight more where the order could flip.
- Sentry (90 d) has no NOT NULL hit on the route: the eight issues matching `role_workflow_step_id` are connection errors whose SQL text contains the column. Nobody created a role on Eteam through the API in that window.
- Prod psql blocked off-network (Supabase IP allow-list, see memory); the user ran the two prod queries.
- The full alembic chain does not run from an empty DB (an old revision renames `project_scope_enum`, which only exists on deployed DBs): local run = `tests.db_harness.build_schema(engine)` (create_all + DDL) and then `alembic stamp zvt37o1cab5q` / `upgrade head` / `downgrade -1` / `upgrade head` for this revision only. Migrations GRANT to `echo_backend`, `echo_worker`, `echo_dispatcher`, `authenticated`, `anon`, `postgres`: create them NOLOGIN first. `LEGACY_INTERNAL_TENANT_ID=` (empty) fails settings validation; leave it unset.
- Local HTTP run (30 checks, all green): `.claude/worktrees/tmp/local/` in the worktree (gitignored): `local.env.sh`, `local_setup.py` (schema + seed, prints api key + HS256 JWT), `local_http.py`.
- `tests/unit/test_role_workflows.py`: the POST test now requests `mocked_role_workflow_steps` so the seeded default exists before "Lifecycle" is created; otherwise the module's first POST would take the flag and the module fixture would hit the unique index later.
- In the migration test, read `jobdiva.id` before the session commits (expired instance → DetachedInstanceError) and `delete(...).where(a, b)` is an AND, not an OR.

## Pending
- (done 2026-12-11) dev deploy: Azure build 36075 green; dev + kforce-dev at `y33nvfrnkntn`, index present, 27 / 1 tenants with exactly one default each, every default has a Draft step; dev's Eteam → "JobDiva Job Status" (has a Draft step on dev).
- Not yet on qa / main: rides the next release PRs (merge commit, never squash).
- Prod check still pending (Pedro asked on the PR): does Eteam's "JobDiva Job Status" have a Draft step? With the Draft-first backfill the answer only decides WHICH workflow Eteam gets (JobDiva with a Draft step, the seeded one otherwise), never a 409. Post the result on #2828. The user ran it on kforce-prod by mistake (no rows): it must run on Taller prod (echo-prod). After the deploy: `SELECT name, is_default FROM role_workflow WHERE tenant_id = (SELECT id FROM tenant WHERE name = 'Eteam')`.
- FE toggle for the default: no FE ticket; API-only for now (Pedro asked). Product call.
- FE: Bug 25538 (per-role workflow in the status dropdown) still open; the FE may want a "default" toggle in a future role-workflow settings screen.

## Related
- [[Touchpoints Role filter offers every open-stage role (US 25567)]] · [[Create Role from Open Job (PRD 887e)]] · [[Testing practice - Given-When-Then tests through real entry points (Feature 25717)]]
