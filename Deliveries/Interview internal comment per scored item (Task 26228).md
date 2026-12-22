---
type: delivery
status: merged-dev
env: both
delivered: 2026-12-22
tags: [feature, interviews, interview-checks, assessment]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2898"
fe_prs:
  - "https://github.com/taller-projects/echo-frontend/pull/3895"
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26228"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26208"
prd: ""
---

# Interview internal comment per scored item (Task 26228)

Meli (FE US 26208, FE #3895) asked for an internal comment on each interview question, independent of the check flags (epic A). She decided the internal comment IS the flag explanation, reworded in the FE: one comment per item, editing replaces it, the old one goes to the change history. She confirmed every scored item gets one: skill questions, communication questions and the live / take-home challenge. Communication questions had no id, so they got one.

## Azure / docs
- [Task 26228](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26228), under FE [US 26208](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26208). **Closed** 2026-12-22 on merge; the shipped contract is in the Task description, and a comment on US 26208 points to it.
- Slack: Meli's thread https://taller-tech.slack.com/archives/C0BFCQQDZ2L/p1797877448356599. The ID option was chosen and posted there.

## PRs
- [#2898](https://github.com/taller-projects/echo-backend/pull/2898) → dev, opened 2026-12-21, **MERGED** (squash) 2026-12-22 as `2473a672`; reviewers Leo + Pedro. CI green on `897ff62e`. Merged on the user's go without a re-review: Pedro's last review was still CHANGES REQUESTED on `065c2d0e`, both blockers fixed in `897ff62e`. Single alembic head `pst8iaz4b1p6` checked against dev before merging.
  - Pedro round 1, CHANGES REQUESTED on `a1f10fac`. Three blockers:
    1. A deadlock in the flag PATCH (review lock taken without the interview lock, plus the history FK).
    2. A uuid drawn on every read of a communication question without an id.
    3. The recording-run path was untested.
  - All three fixed in `065c2d0e`, with the nits; PR reply issuecomment-7924492458, Slack reply in Pedro's thread (C0A6BRWN8UR p1797881028325959).
  - Pedro round 2, CHANGES REQUESTED on `065c2d0e`. Two blockers:
    1. Two alembic heads: #2899's `7udc9ewjnz1s` sits on the same parent `72uioujdykn1`.
    2. A communication question added on PATCH was stored without an id: the uuid came from `default_factory`, and `_merge` dumps with `exclude_unset`.
  - Fixed in `897ff62e`: merged origin/dev (no force push), re-parented on `7udc9ewjnz1s`, the uuid is now set in the validator's input, plus a new PATCH + 2 GETs + PUT test. PR reply issuecomment-7924748292, Slack thread p1797882933881749.
- FE [#3895](https://github.com/taller-projects/echo-frontend/pull/3895). Contract:
  - `GET /assessments/interviews/{id}/internal-comments`
  - `PUT` / `DELETE .../internal-comments/skill-questions/{skill_id}/{question_id}`
  - `PUT` / `DELETE .../communication-questions/{question_id}`
  - `PUT` / `DELETE .../live-challenge`
  - PUT body `{"comment"}`, max 2000, stripped; DELETE returns 204.
  - 404s: `interview_question_not_found` and `interview_internal_comment_not_found`.
  - Communication questions now carry `id`: `pos-<n>` when the list has none, a uuid for a question added to a list with ids. The FE sends it back on PATCH and encodes path segments, because skill fallbacks are `#n`.
  - A comment whose question left the assessment can still be PUT or DELETEd.
  - History action `INTERNAL_COMMENT_UPDATED` with `internal_comment` `{target, skill_id, question_id, question, previous, comment}`.

## How
- Table `assessment_interview_internal_comment` hangs off `assessment_interview_review`:
  - Composite FK `(review_id, tenant_id)`, RLS.
  - Unique `(review_id, target, skill_id, question_id)` with NULLS NOT DISTINCT.
  - Kept out of the interview's columns, so the client snapshot / PDF never see it (R1).
- `checks/service.py`:
  - `CommentTarget`, `flag_target`, `explain_with`, `explain_from_comments`.
  - `_write_comment` runs under the review lock: validate the item, upsert or delete, sync the item's flags, write the history row.
  - Check runs and recording runs apply the comment when they create or reopen a flag.
- `PATCH .../checks/flags/{id}` on a question flag or the challenge flag writes the item's comment. It tolerates an item gone since the last check (`from_flag`).
- Migrations:
  - `t73ta6o60avl`: table, RLS and `assessment_interview_history.internal_comment`. Backfills from the explained question / challenge flags (latest explanation per item) and aligns the other open flags.
  - `pst8iaz4b1p6`: `pos-<position>` ids on communication questions without one, in `assessment` and `assessment_interview`.

## Decisions
- One store per item. Flags mirror the comment rather than keeping two texts. Assessment-level flags (result, seniority, general feedback, recording) keep their own `explanation`.
- Communication ids: `with_question_ids` (assessment/schemas.py), applied by `CommunicationQuestions`' before-validator and by `stored_communication_questions`.
  - A list where no question has an id gets `pos-<n>`. This is stable on reads, and interviews copy the assessment's JSON, so the ids line up across both tables.
  - A list where some question has one gives the new question a uuid, so it never takes the id of a removed question.
  - The defaults are built from rows. Before, instances built at import drew one uuid per process.
- The history response strips the communication question `id`, because old snapshots would draw a random id on every read and the FE diffs rows with `isEqual`.

## Gotchas
- A pydantic `default_factory` value is not in `model_fields_set`, so `repo.update` → `_merge` (`model_dump(exclude_unset=True)`) never stores it. An id that must persist on PATCH has to be set in the input by a before-validator.
- `#` in an id breaks a path param: everything after it is a URL fragment, so the route answers a bare 404 `http_404`. That is why communication fallbacks are `pos-n`. Skill fallbacks stay `#n` (epic A flags store them); the FE must encodeURIComponent.
- Any lock taken before an INSERT into `assessment_interview_history` must come after the interview lock: the FK takes KEY SHARE on `assessment_interview`. Otherwise it can deadlock against Finish (Pedro).
- `assessment_role_id_idx` is unique: one assessment per role. A test fixture that builds a second assessment for the same role fails in setup.
- CI round 1 (GHA run 50878678241): 1 failed out of 10,689, `tests/system/test_relationship_type_on_read.py`. Two factory contacts drew the same faker email (`contact_tenant_email_uniq_idx`). `ModelFactory.seed_random(1)` seeds once per worker process, so a new module or field shifts the draws for every module after it on the same worker. Fixed with unique emails in that module's `_create_contact` (`ae2f5acb`).
- Migration round-trip recipe: `build_schema` needs `import app.main` first, otherwise `create_all` misses tables. The seed needs a real `tenant` row for the backfill's FK. Use `DB_URL` + `DB_ADMIN_ROLE=postgres`.

## Pending
- Not on qa / main yet: migrations `t73ta6o60avl` + `pst8iaz4b1p6` ride the next promotion.
- FE #3895 still open on 2026-12-22.
- Meli confirmed 2026-12-21 (Slack thread) that the assessment-level flags keep their own explanation.
- FE must render `INTERNAL_COMMENT_UPDATED` in the history.

## Related
- [[Screening questions per role - Interview Suite epic B (US 26219)]] · [[Interview assessment change history (US 22248)]]
