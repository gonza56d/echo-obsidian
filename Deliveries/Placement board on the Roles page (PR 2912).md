---
type: delivery
status: merged-dev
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
- [#2912](https://github.com/taller-projects/echo-backend/pull/2912) → dev **squash-MERGED** `ed8bab7b` 2026-12-23. Reviewers Leo, Pedro and the echo-backend team.
- Pedro round 1 (on `aa7beb23`): changes requested. Fixed in `c245e26f`: `/positions` now joins `Project` (client visibility), outer join on `Talent`, typed cutoffs, test nits. CI then failed on a random empty talent name in the new RLS test; pinned in `16575cd1`. Pedro approved `16575cd1`; the last two nits (typed `_Cutoffs`, `projects.view` stated) in `ef51c2a7`.

## Contract
- `GET /reporting/placement/summary`, `/actions?list=`, `/positions?role_id__in=` (1-100). The full contract is in the PR body.
- Feature `placement_board`, permission `roles.placement_board` (Admin only by default; the FE needs it in `ACCESS_LEVELS`). External vendors get 404.
- FE must accept a null `candidate.application_id` and a null `client.logo`.

## How
- Module `app/modules/reporting_placement`; migration `4jcqc5m5voqx` (parent `89lama8e6epn`) grants the permission to the Admin roles.
- Rules come from the Interview Suite POC (`06-placement-manager-board.md`, `fresh_server.py`).

## Measured (2026-12-23, synthetic data in a local Postgres, under RLS)
- 150k applications, 600k history rows, 6k interviews, 300 open roles. JIT off: every query < 50 ms, `/summary` 65 ms, `/actions` 80-416 ms, `/positions` ~30 ms.
- JIT on: 1.4-3.5 s of compile time per query (the RLS policies raise the estimated cost), `/summary` 2.8 s, `/actions` 3.6-3.7 s. Prod's `jit` setting is not checked.

## Decisions
- Buckets by `workflow_step.reporting_phase`, not by step name or order as in the POC.
- Thresholds are constants, no tenant config in v1. No placement manager has confirmed them.
- A role that is not open answers `stuck: null`; every seat filled answers `on_track`.
- `paginate(..., unique=False)`: the rows carry JSONB, which has no hash.

## Gotchas
- `role` has no RLS: any query on it must join `Project` to respect `visible_organizations` (`RoleRepository._scoped`). Prove it with `enforced_rls`; the suite is superuser otherwise.

## Pending
- Promote to qa / main; show Meli the contract.
- Run `SHOW jit` in prod before enabling the feature; if it is on, fix that first.
- Confirm: the thresholds, no age limit on unscheduled requests, "Selected by client" counted as offer.
- Enable the feature per tenant and assign `roles.placement_board` **and** `projects.view` to placement managers (without the second: 200 with zeros).
- Next for Meli: Ask + interviewer suggestions (FE #3927).

## Related
- [[Remind the interviewer of an overdue feedback (Task 26249)]]
