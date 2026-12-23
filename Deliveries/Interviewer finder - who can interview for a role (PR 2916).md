---
type: delivery
status: in-review
env: taller
delivered:
tags: [feature, interviews, roles, notifications]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2916"
fe_prs:
  - "https://github.com/taller-projects/echo-frontend/pull/3927"
tickets: []
prd:
---

# Interviewer finder - who can interview for a role (PR 2916)

Backend of the Interview Suite's interviewer finder (epic G, board task #7). No Azure ticket.

## PRs
- [#2916](https://github.com/taller-projects/echo-backend/pull/2916) → dev **DRAFT** 2026-12-23, branch `interview-g/interviewer-finder`. Reviewers Leo and Pedro (Gisel is not a repo collaborator, GitHub refuses the request).
- Frontend: [#3927](https://github.com/taller-projects/echo-frontend/pull/3927).

## Contract
- `GET /roles/{role_id}/interviewer-suggestions?limit&interview_id`: ranking, shape taken from the FE PR.
- `POST /assessments/interviews/{id}/interviewer-asks` `{interviewer_id}` → `{asked_at}`. 409 `interview_not_pending`, 404 `interviewer_not_found`. Notification kind `interview_ask`, links to the slots page.
- Feature `interviewer_finder` (off everywhere), `projects.view` + `interviews.edit`. External vendors get 404.
- Removed the unused `GET /roles/{id}/inteviewers`.

## How
- Module `app/modules/assessment/interview/finder` (`ranking.py` is the model); table `assessment_interview_ask`, migration `7gwf468x0ekd` (parent `4jcqc5m5voqx` since #2912 merged).
- Fit = 50 track record + 40 skills + 10 recency, halved without proven evidence of the must-have the title names. Rules from the POC (`docs/echo-handover/07`).

## Decisions
- Role similarity = cosine of `Role.vector`, not the POC's tags + title.
- Skills only from the role's tags, not the JD text or the assessment.
- Placed people match by email, or by full name when only one interviewer has it. Only `Filled` seats exclude.
- `feedback` is null until `reporting.interviewers` exists.

- `SIMILARITY_FLOOR = 0.8`, from prod's 347 interviewed roles (2026-12-23): no shared skill = median cosine 0.73, p95 0.84; half or more shared = about 0.95.

## Gotchas
- The FE used to store score 0 for questions nobody asked: a bare 0 is not evidence.
- `func.jsonb_path_query(...).column_valued()` can't be an ORM join target: unnest in a subquery.

- `TalentFactory` can give a talent an empty name: pin it before asserting the name is absent from a text (CI failed on it).

## Pending
- Time the endpoint itself. Equivalents of its two heaviest queries took ~380 ms and ~17 ms on prod (2026-12-23, no RLS).
- Re-parent the migration if [#2914](https://github.com/taller-projects/echo-backend/pull/2914) merges first.
- Migration downgrade not exercised. Enable the feature for Taller.

## Related
- [[Placement board on the Roles page (PR 2912)]]
- [[Remind the interviewer of an overdue feedback (Task 26249)]]
