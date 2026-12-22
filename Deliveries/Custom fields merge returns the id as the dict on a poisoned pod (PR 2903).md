---
type: delivery
status: in-review
env: both
delivered:
tags: [bugfix, custom-fields, sqlalchemy, sentry, reliability]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2903"
fe_prs: []
tickets: []
prd: ""
---

# Custom fields merge returns the id as the dict on a poisoned pod (PR 2903)

`PATCH /talents/{id}` and `PATCH /internal/talents/{id}` with `custom_fields` answered 500 (`AttributeError: 'UUID' object has no attribute 'get'`, `app/modules/custom_fields/service.py:279`) on one prod pod at a time, every call until the pod was replaced: 2026-11-20 06:10Z (release d22c1d8, pod 88j5z, the nightly TrackerRMS batch) and again 2026-12-22 13:10–13:22Z (release 4a6dc6a, pod ip 10.244.63.192: the batch's 9 talents, then two user PATCHes). Root cause is a SQLAlchemy 2.0.41 behaviour on ORM `UPDATE … RETURNING` with a session sync of `'fetch'`; the fix makes the merge run with `synchronize_session=False`, and a route test reproduces the poisoned cache.

## Azure / docs
- No ticket: found while triaging the 14-day Sentry list for the user on 2026-12-22. Sentry issues: https://taller-wn.sentry.io/issues/?project=4511593367207936&query=issue%3AECHO-BACKEND-1XJ (internal batch), `ECHO-BACKEND-1XM` (user PATCHes), the 2026-11-20 one is issue 7858067729.
- Mechanics are written down in the Claude memory note `reference_sqlalchemy_orm_update_returning_poisoned_getter` (echo-backend project memory).

## PRs
- [#2903](https://github.com/taller-projects/echo-backend/pull/2903) → dev — **OPEN** 2026-12-22, reviewers Leo, Pedro (Gisel's login `giselsoto-taller` is not a repo collaborator: 422). Pedro **APPROVED** `92a24b8` the same morning (verified the mutant himself, checked the other `update().returning()` sites: api_key, outbox are Python-evaluable WHEREs); his 3 nits in `6f8f16f3`: `forget_compiled_statements` listed in the write-tests skill's `db_faults` row, `_compiled_cache` access asserted not None + docstring says it is SQLAlchemy-internal, version/dates trimmed from the repository comment.

## How
- `CustomFieldDefinitionRepository.merge_entity_values` (`app/modules/custom_fields/repository.py`): the ORM `update(entity_model).where(id == previous.c.id).values(...).returning(custom_fields, previous, updates_metadata)` now carries `.execution_options(synchronize_session=False)`. The WHERE compares to a subquery column, so `'auto'` resolved to `'fetch'`, which prepends the PK to RETURNING (`RETURNING talent.id, talent.custom_fields, …`); ORM UPDATEs never set `_result_disable_adapt_to_context`, so on a compiled-cache hit the result metadata maps the requested columns by position and `custom_fields` lands on index 0, the id. The row getter is cached on the compiled statement the first time rows are processed: when that first time is a cache hit (first execution raised at the DB after compile, or two first executions ran concurrently) the wrong getter sticks for the life of the process. Without the PK in RETURNING the positions match on every run.
- `tests/boundaries/db.py`: `db_faults.forget_compiled_statements()` empties `engine._compiled_cache`, so a test can run a statement as a fresh pod does even when an earlier test of the module already compiled it.
- `tests/unit/test_custom_fields.py::test_patch_talent_merges_the_values_when_the_first_merge_of_the_process_failed`: cold cache → `fail_next(statement_containing="previous.previous")` on the first PATCH (raised as `OperationalError` out of the TestClient) → the second PATCH must store the value. Mutant run (fix reverted) fails with the exact prod error at service.py:279.

## Decisions
- `synchronize_session=False` over `update(entity_model.__table__)`: both were proven by the 2026-11-20 repro; the former is the smaller change and the team's precedent (contact, relationship, artifact repositories). The service already refreshes the instance with `set_committed_value`, so the ORM sync bought nothing.
- The cache reset lives in the DB boundary (`db_faults`), not in the test: it is engine state SQLAlchemy owns, documented as "what a fresh pod has".

## Gotchas
- The TestClient re-raises the injected `OperationalError` (no 500 to assert on): wrap the first call in `pytest.raises(OperationalError)`.
- `PATCH /talents/{id}` answers 202 with a null body; read the value back with `GET /talents/{id}`.
- Without the cold cache the test passes even with the bug, because `test_patch_talent_merges_the_values_sent_and_keeps_the_others` already warmed the statement's getter correctly.
- Sentry truncates the `unhandled_exception_in_request` traceback at 8 KB: the last line (the actual exception) is lost on deep stacks; the issue's `title`/`message` field or Loki has it.

## Pending
- Merge to dev once CI is green on `6f8f16f3` (user: squash-merge after green); promote with the next qa/main release (the 12-22 pod may still be poisoned until then: the nightly batch at ~02:00Z will say).
- Grafana tokens 401 since 2026-12-17: once a new viewer token is in `~/.zshrc`, confirm in Loki whether pod `10.244.63.192` restarted after 13:22Z.
- Other ORM `update(...).returning(...)` sites were checked on 2026-11-20 (outbox WHERE is Python-evaluable; application dismiss/restore already pass `synchronize_session=False`); re-check if a new one appears.

## Related
- [[Map - Observability & Reliability]] · [[Users is_contact_tracker filter times out on kforce-prod (Task 26194)]] · [[Supabase JWT signing keys and new API keys - incident 2026-12-17 (PR 2870)]]
