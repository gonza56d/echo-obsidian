---
type: delivery
status: in-review
env: both
delivered:
tags: [feature, reporting, roles, interviews]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2912"
fe_prs:
  - "https://github.com/taller-projects/echo-frontend/pull/3921"
tickets: []
prd: "https://app.notion.com/p/432aedca11f08176b55af215e76227b7"
---

# Placement board on the Roles page (PR 2912)

Backend for Meli's placement board ("What needs you today" and "Stuck on"), asked for on Slack on 2026-12-22. No Azure ticket.

## PRs
- [#2912](https://github.com/taller-projects/echo-backend/pull/2912) → dev **OPEN** 2026-12-23. Reviewers Leo, Pedro and the echo-backend team.
- Pedro round 1 (on `aa7beb23`): changes requested. Fixed in `c245e26f`: `/positions` now joins `Project` (client visibility), outer join on `Talent`, typed cutoffs, test nits. CI then failed on a random empty talent name in the new RLS test; pinned in `16575cd1`. Re-review pending.

## Contract
- `GET /reporting/placement/summary`, `/actions?list=`, `/positions?role_id__in=` (1-100). The full contract is in the PR body.
- Feature `placement_board`, permission `roles.placement_board` (Admin only by default; the FE needs it in `ACCESS_LEVELS`). External vendors get 404.
- FE must accept a null `candidate.application_id` and a null `client.logo`.

## How
- Module `app/modules/reporting_placement`; migration `4jcqc5m5voqx` (parent `89lama8e6epn`) grants the permission to the Admin roles.
- Rules come from the Interview Suite POC (`06-placement-manager-board.md`, `fresh_server.py`).

## Decisions
- Buckets by `workflow_step.reporting_phase`, not by step name or order as in the POC.
- Thresholds are constants, no tenant config in v1. No placement manager has confirmed them.
- A role that is not open answers `stuck: null`; every seat filled answers `on_track`.
- `paginate(..., unique=False)`: the rows carry JSONB, which has no hash.

## Gotchas
- `role` has no RLS: any query on it must join `Project` to respect `visible_organizations` (`RoleRepository._scoped`). Prove it with `enforced_rls`; the suite is superuser otherwise.

## Pending
- Review and merge; show Meli the contract.
- Confirm: the thresholds, no age limit on unscheduled requests, "Selected by client" counted as offer.
- Enable the feature per tenant and assign the permission to placement managers.
- `EXPLAIN` on production-size data before enabling it on a large tenant: not done.
- Next for Meli: Ask + interviewer suggestions (FE #3927).

## Related
- [[Remind the interviewer of an overdue feedback (Task 26249)]]
