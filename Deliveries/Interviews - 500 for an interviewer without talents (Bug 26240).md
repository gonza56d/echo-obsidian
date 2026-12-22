---
type: delivery
status: merged-dev
env: both
delivered: 2026-12-22
tags: [bugfix, interviews, interview-suite, rls, permissions]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2904"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26240"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26219"
---

# Interviews - 500 for an interviewer without talents (Bug 26240)

`GET /assessments/interviews` and `/{id}` answer 500 to an interviewer with `interviews.view` and not `talents`: the interview RLS lets them in, the `talent` RLS hides the candidate, and `InterviewResponse.talent` is required. Found while closing #2869 ([[Screening questions per role - Interview Suite epic B (US 26219)]]).

## Azure
- [Bug 26240](https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26240): child of Feature 26218, related to US 26219. **Closed** 2026-12-22.

## PRs
- [#2904](https://github.com/taller-projects/echo-backend/pull/2904) -> dev, **MERGED** 2026-12-22, squash `c846625d` (CI green on `ed8b91b6`). Branch `26240/interview-candidate-without-talents`, worktree `.claude/worktrees/26240+interview-candidate-without-talents`. Reviewers Leo, Pedro (Gisel: 422, not a collaborator).
- **Review round 1 (Pedro, CHANGES REQUESTED, 2026-12-22)**: 2 test blockers (server-wide roles racing xdist workers; `projects.view` and cross-tenant callers untested) + nits, all fixed in `3f425b39`; replied on the PR, Pedro re-requested. Open question: should a vendor-scoped `projects.view` member see other vendors' candidates here and in `/slots`? No ticket.
- **Round 2: Pedro APPROVED `3f425b39`**; 3 nits fixed in `ed8b91b6` (sorted role order, test name, type hints) before the merge.
- Migration `qquf51ghjqg4` after `aaxoeh0u8k4y`.

## How
- `public.interview_candidate(uuid)` (`app/modules/assessment/interview/candidate_sql.py`): `SECURITY DEFINER`, user from `auth.jwt()`, answers only the interview's interviewer or `projects.view`, same tenant (the interview policy's own rule).
- `Interview.talent` and `Interview.talent_name` = `coalesce(<row under RLS>, <function>)`. Covers every route answering `InterviewResponse` and the event payloads (no-show, reschedule, cancel request).
- Returns id, name, availability; `ats_external_ids` for the scheduler, never in a response. Phone, LinkedIn, ATS URL, source, referral, owner = null.
- FE contract: same shape, no FE change.

## Decisions
- Not a nullable `talent`: the FE types it non-null and reads `talent.full_name`.
- Not a wider `talent` policy: it would expose the whole row and cost KForce reads.
- Not `DisableRLS` on the routes: the list would need the interview policy rewritten by hand.

## Gotchas
- Postgres checks EXECUTE on every read of a column naming the function, even when it never runs: `echo_backend`, `echo_worker` and `echo_dispatcher` all need the grant.
- Test roles `echo_backend` / `echo_worker` / `echo_dispatcher` / `anon` / `authenticated` are shared by every xdist worker: `postgrest_roles.ensure` creates them, nobody drops them.
- Name filter or sort with no assessment calls the function per row: 138 / 157 ms over 5,000 interviews (44 / 58 ms with `talents`).
- Reproduced in tests only (`enforced_rls` with `Interview` + `Talent`); no matching event in the Sentry sample checked.
- List, page of 50: 5.1 ms with every candidate hidden, 4.7 ms with `talents` (function never executed).

## Pending
- [x] Merged, Bug 26240 closed.
- [ ] Dev / kforce-dev deploy not verified. qa / main with the next release.
- [ ] `talent_email` stays null for these callers (only the scheduling flow reads it).

## Related
[[Screening questions per role - Interview Suite epic B (US 26219)]]
