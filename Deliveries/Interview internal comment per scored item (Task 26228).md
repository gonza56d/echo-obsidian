---
type: delivery
status: in-review
env: both
delivered:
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
- [Task 26228](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26228), under FE [US 26208](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26208). In revision since 2026-12-21; the contract is in a Task comment.
- Slack: Meli's thread https://taller-tech.slack.com/archives/C0BFCQQDZ2L/p1797877448356599. The ID option was chosen and posted there.

## PRs
- [#2898](https://github.com/taller-projects/echo-backend/pull/2898) → dev, **OPEN** 2026-12-21; reviewers Leo + Pedro.
- FE [#3895](https://github.com/taller-projects/echo-frontend/pull/3895). Contract:
  - `GET /assessments/interviews/{id}/internal-comments`
  - `PUT` / `DELETE .../internal-comments/skill-questions/{skill_id}/{question_id}`
  - `PUT` / `DELETE .../communication-questions/{question_id}`
  - `PUT` / `DELETE .../live-challenge`
  - PUT body `{"comment"}`, max 2000, stripped; DELETE returns 204.
  - 404s: `interview_question_not_found` and `interview_internal_comment_not_found`.
  - Communication questions now carry `id`; the FE sends it back on PATCH.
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
  - `pst8iaz4b1p6`: `#<position>` ids on communication questions without one, in `assessment` and `assessment_interview`.

## Decisions
- One store per item. Flags mirror the comment rather than keeping two texts. Assessment-level flags (result, seniority, general feedback, recording) keep their own `explanation`.
- Communication ids:
  - Schema `default_factory` uuid4 for new questions; `#n` for stored ones.
  - Interviews copy the assessment's JSON at creation, so positional ids line up across both tables.
  - `stored_communication_questions` reads `#n` for any question still without an id.
- The history response strips the communication question `id`, because old snapshots would draw a random id on every read and the FE diffs rows with `isEqual`.

## Gotchas
- `assessment_role_id_idx` is unique: one assessment per role. A test fixture that builds a second assessment for the same role fails in setup.
- CI round 1 (GHA run 50878678241): 1 failed out of 10,689, `tests/system/test_relationship_type_on_read.py`. Two factory contacts drew the same faker email (`contact_tenant_email_uniq_idx`). `ModelFactory.seed_random(1)` seeds once per worker process, so a new module or field shifts the draws for every module after it on the same worker. Fixed with unique emails in that module's `_create_contact` (`ae2f5acb`).
- Migration round-trip recipe: `build_schema` needs `import app.main` first, otherwise `create_all` misses tables. The seed needs a real `tenant` row for the backfill's FK. Use `DB_URL` + `DB_ADMIN_ROLE=postgres`.

## Pending
- Review, CI, merge; then close Task 26228.
- Still open with Meli: confirm the assessment-level flags keep their own explanation in the FE.
- FE must render `INTERNAL_COMMENT_UPDATED` in the history.

## Related
- [[Screening questions per role - Interview Suite epic B (US 26219)]] · [[Interview assessment change history (US 22248)]]
