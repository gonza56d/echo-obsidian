---
type: delivery
status: in-review
env: both
delivered:
tags: [feature, interviews, interview-suite, roles, applications, migration, rls]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2859"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26218"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26219"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26220"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26221"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26222"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26214"
prd: "https://app.notion.com/p/432aedca11f08176b55af215e76227b7"
---

# Screening questions per role - Interview Suite epic B (US 26219)

Pedro handed me the BE of **Screening questions** (epic B of the Interview Suite port, item #43 of Meli's FE PRD) on 2026-12-16 in #echo-backend ([Slack](https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797439433700949), his ficha B artifact https://claude.ai/artifact/VQQHgoGJgK3ciZBJM2Kv7j; contract agreed with Meli in #echo-back-front https://taller-tech.slack.com/archives/C0BFCQQDZ2L/p1797365123953549). A role only had the AI's suggestions in `role.screening_questions`, a JSONB every enhance overwrites: nothing a recruiter edits, nothing an application answer can point at. The epic makes screening explicit and traceable: a per-role list the recruiter curates (this note's PR 1), ok / not_ok answers per application with a feed entry (PR 2), read-only on the interview (PR 3). **It does not prevent the 0-of-12 incident** (a client knock-out doc loaded into the wrong roles through the interviewer-less "KO questions" skill workaround): I claimed that in my first summary and the user corrected it. All tenants, no TenantFeature.

## Azure / docs
- [Feature 26218](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26218) "Interview Suite: Screening questions per role and answers per application (epic B)" → [US 26219](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26219) (BE, contract + acceptance criteria, related to FE US 26214) → [Task 26220](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26220) role side (**In revision** 2026-12-16), [Task 26221](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26221) application answers + feed + permission, [Task 26222](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26222) `InterviewResponse` read side. All created by me 2026-12-16 (the Interview Suite port had no BE tickets; Pedro's #2851 / #2852 shipped without any).
- FE: [US 26214](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26214) (Meli, In development, UI stored in the browser behind `SCREENING_QUESTIONS_ENABLED` until the BE lands). FE PRD: [Interview Suite PRD](https://app.notion.com/p/432aedca11f08176b55af215e76227b7).

## PRs
- [#2859](https://github.com/taller-projects/echo-backend/pull/2859) → dev **OPEN 2026-12-16** (branch `26220/screening-questions-role`, reviewers Leo + Pedro; Gisel not requestable, see Gotchas): migration + role CRUD + the switch. Task 26220. Round 1 **Pedro CHANGES REQUESTED** 2026-12-16 on `0550bc1f` (2 blockers: `PATCH {text: null}` → 500; PATCH/DELETE on an unknown role answered `screening_question_not_found`; nits: no lock between count and insert, duplicate ids in `/order` = `validation_error`, switch accepted by the create schemas, seed from the old JSONB when the same PATCH changes it, seeded text over the max length, unused `commit=True`, hard-coded 10, dict into `repo.update`, three test names vs rows, no other-role-same-tenant row; question: the gate). All fixed + pushed `d37b2cb6`, reply posted on the PR, Pedro re-requested. Full suite 10,398 passed locally. Round 2 **Pedro APPROVED** `d37b2cb6` 2026-12-16 (Slack https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797448361866509) with 4 follow-up nits (switch gone from the change-history snapshot → old == new; `uses_screening_questions: null` → 500; `seed_from_suggestions` return type; constants module) → all fixed + pushed `ccda3905`, comment 7782728970. User: merge on upstream green. GHA on `ccda3905` **red**: `test_migrations_chain_into_one_head`, two heads (`2gnde4ekm237`, `fpwdlgd0z82x` from Leo's #2860 gong platform, merged to dev after the fork) → merged dev in + reparented on `fpwdlgd0z82x`, pushed `88633952`, comment 7783238201; merging on green.
- PR 2 (Task 26221) and PR 3 (Task 26222): not started.
- FE contract of PR 1 (for Meli): `GET/POST /roles/{role_id}/screening-questions`, `PATCH/DELETE .../{question_id}`, `PUT .../order` (`{"ids": [...]}`, every active id once); question shape `id, text, example_answer, source (ai|manual), position, created_at, updated_at`; `uses_screening_questions` on every role response and on the role PATCH (the only way to flip it); 422 codes `too_many_questions`, `question_order_mismatch`; 404 `role_not_found` / `screening_question_not_found`; reads `roles.view`, writes `roles.edit` or `projects.edit`.

## How
- Migration `2gnde4ekm237` (revises `fpwdlgd0z82x` since `88633952`; `gl1n9i8uoyye` before): `role.uses_screening_questions boolean NOT NULL DEFAULT false` + table `role_screening_question` (`id, tenant_id, role_id, text, example_answer, source, position, deleted_at`, timestamps; composite FK `(role_id, tenant_id) → role`; `uq_role_screening_question_id_tenant`; `ix_role_screening_question_tenant_role`; RLS enabled, policy "Allow tenant access to role screening questions" in Pedro's `request.tenant_id` style). Module constants `TABLE / POLICY / POLICY_EXPR` pinned to the model in `tests/unit/test_migrations.py`.
- New module `app/modules/role/screening_question/` (models, schemas, repository on `TenantScopedRepository`, service on `BaseService`, routers) mounted in `app/routers.py` at `/roles/{role_id}/screening-questions` with `Protected([RolesView])`; write routes add `Protected([ProjectsEdit | RolesEdit])` (same either-gate as role notes).
- `RoleService._update` (the single role-update path, reached only by `PATCH /projects/{project_id}/roles/{role_id}`): when `uses_screening_questions` is in the modifications and turns on, `RoleScreeningQuestionService.seed_from_suggestions(role, commit=False)` flushes up to 5 non-blank suggestions as `source: ai` (`example_answer` = the suggestion's `explanation`) before `super().update` commits. Nothing when the list already has active rows. Switch off: list untouched.
- Enhance untouched: it keeps writing the JSONB; the table never hears of it.
- Tests: `tests/unit/test_role_screening_questions.py` (every route through `client`, switch cases as parametrize rows, cap with a deleted row, permission gate under `act_as` with a `recruiting_member`-style caller, retry-enhancement leaves list + switch alone), `tests/multitenancy/test_role_screening_question_isolation.py` (`enforced_rls`), `..._rls_policies.py` (`rls_probe`).

## Decisions
- Reorder is a full-list `PUT /order`, not a `position` on PATCH: one request, no partial orders, 422 `question_order_mismatch` when the set differs from the active ids.
- The switch is written only through the role PATCH (no `/screening-questions/switch` endpoint). After round 1 it lives on `RoleUpdate` + `RoleListSummaryResponse`, not `RoleBase`: a create ignores it (nothing to seed yet), and it is no longer in the change-history snapshot (`serialize_role` dumps `RoleBase`).
- Gate (Pedro's question): the list takes `projects.edit | roles.edit` (the either-gate of retry-enhancement and the JD regeneration), the switch rides the role PATCH under `projects.edit` alone. Answered as intended: a roles.edit-only recruiter curates the list, a project editor turns the screening on. Pedro may still ask to align them.
- Lock: `ensure_role_exists(role_id, for_update=True)` takes the role row `FOR NO KEY UPDATE` (not FOR UPDATE: that would conflict with the KEY SHARE of every child insert) in `create` and in the seed, before the count.
- Seeding happens inside the role update's transaction (flush, committed by `super().update`): no half state where the flag is on and the seed failed.
- Soft delete keeps the row because Task 26221's answers reference `question_id` and show `question_deleted: true`.
- Switch-off keeps the list (open with Meli; cheapest to reverse). Which "feed" the answers write to (likely `ApplicationCommentService.create_system_comment`; `application_change_history` is source-only) is Task 26221's question.
- Seeded suggestions are cut to `MAX_TEXT_LENGTH` / `MAX_EXAMPLE_ANSWER_LENGTH` (not skipped), so a PATCH sending the same text back is accepted; the seed reads the suggestions the same PATCH sends when it changes them.
- Pyright's "list[ORM] is not list[Response]" in the worktree was ignored as the known worktree false positive.

## Gotchas
- A PR that sits for a few hours gets a second alembic head under it: #2860 (`fpwdlgd0z82x`) landed on dev at 12-16 while #2859 waited on review, and GHA failed `test_migrations_chain_into_one_head` 15 min into the run. Before the final push of a migration PR: `git fetch origin dev && git diff --name-only HEAD...origin/dev -- app/migrations/versions/` and reparent (`down_revision` + the `Revises:` docstring line).
- The first `count_active` / `next_position` wrapped `_active(role_id)` in `.subquery()` and the tenant / `deleted_at` filters silently vanished: positions came out off by the deleted rows. Fixed with `self._active(role_id).with_only_columns(func.count())`; the cap test with a deleted row is what caught it.
- Under `act_as` / `act_as_under_rls`, `roles.view` and `roles.edit` only survive the access-role ∩ tenant-modules intersection when the tenant's RECRUITING module is on: the caller fixture needs `recruiting_module` + `active_tenant` + `mocked_access_role_factory`, like `recruiting_member` in `tests/unit/test_roles.py`. With plain `mocked_user` the isolation test answered 404 everywhere for the wrong reason.
- Docker Desktop was not running: testcontainers fails with `ConnectionRefusedError` on the unix socket and `'PostgresContainer' object has no attribute '_container'`; `open -a Docker` and wait for `docker info`.
- A full `alembic upgrade head` on an empty pgvector container works once you scaffold Supabase: schema `auth` with a minimal `auth.users` (id, email, raw_app_meta_data, raw_user_meta_data), `auth.jwt()/uid()/role()`, roles `anon, authenticated, service_role, supabase_auth_admin, echo_backend, echo_worker, echo_dispatcher`, extensions `uuid-ossp` + `vector`. Then `downgrade -1` / `upgrade head` on the new revision only. (The build_schema + stamp trick of Task 26194 is the alternative.)
- `gh pr create --reviewer ...,giselsoto-taller` silently fell back to requesting the `echo-backend` **team** (Leo, Pedro, Flor, me) and the REST call answers 422 "not a collaborator" for Gisel since ~2026-12-15 (she reviewed #2832/#2835 on 12-14). Team request removed by hand; her access needs an org admin.
- Lock test pattern (from `tests/unit/test_subscription.py`): a holder on its own `NullPool` engine takes the row lock, the request runs in a `ThreadPoolExecutor`, and `SELECT query FROM pg_stat_activity WHERE :holder = ANY(pg_blocking_pids(pid))` says *which statement* queued, which is what proves the lock is ours and not the later `UPDATE role`.
- `tests/unit/test_roles.py::test_post_project_role_is_400_referenced_item_when_the_project_is_not_the_tenants` answered 409 `role_workflow_default_missing` under `-n 3` next to my modules and passes alone (329) and in the full `-n 4` run: a worker-order coupling in that module, not this PR.
- A pytest glob that matches nothing (`tests/unit/test_internal_roles*.py`) empties the whole file list in zsh (`no matches found` aborts the expansion), and `pytest -n 4` then runs the entire suite: 10,398 tests in 3:54.
- zsh does not word-split an unquoted `$VAR` holding several `KEY=value` pairs: `env $A cmd` passes one garbage assignment and alembic's output disappears behind the grep. Export the vars instead.

## Pending
- #2859: squash-merge to dev once GHA `test and lint` is green on `88633952` (Pedro approved; Leo pending; Gisel blocked on repo access); close Task 26220 on merge.
- Pedro's pre-existing exposure, out of this PR: `enabled_for_interviews` / `is_published_to_career_page` on `RoleUpdate` accept `null` under `@partial_model` and 500 on the NOT NULL column (same class as the `text: null` blocker). A follow-up could reject null on every `RoleUpdate` bool.
- If Pedro prefers the switch under the list's gate: a dedicated switch route or `roles.edit` on the role PATCH, with Meli.
- Tell Meli the shipped contract (routes, `PUT /order`, switch only via the role PATCH) and the two open questions (switch-off keeps the list; feed target).
- Task 26221 (**started 2026-12-16**, worktree `26221+screening-answers`, branch `26221/screening-answers` off `88633952`, to be rebased onto dev after the squash): `application_screening_answer`, `PUT/DELETE /applications/{id}/screening-answers/{question_id}` (422 `note_required`, `question_text` refreshed only when ok/not_ok changes, GET includes deleted with `question_deleted: true`), feed entry, new permission (e.g. `applications.screening_answer`) mirrored in FE `accessControl.ts`.
- Task 26222: read-only `screening_answers` on `InterviewResponse` by (talent_id, role_id), one query, not in snapshot / PDF; handoff note.
- Update the memory file `project_screening_questions_epic_b.md` as PRs move.

## Related
- Pedro's Interview Suite Foundations + A1: [#2851](https://github.com/taller-projects/echo-backend/pull/2851), [#2852](https://github.com/taller-projects/echo-backend/pull/2852) (no tickets, no vault notes).
- [[Interview assessment change history (US 22248)]] · [[Assessment creator v4 backend (US 25863)]]
