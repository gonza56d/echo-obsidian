---
type: delivery
status: merged-dev
env: both
delivered: 2026-12-22
tags: [feature, interviews, notifications]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2906"
fe_prs:
  - "https://github.com/taller-projects/echo-frontend/pull/3921"
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26249"
prd: ""
---

# Remind the interviewer of an overdue feedback (Task 26249)

Meli asked on Slack (DM, 2026-12-22, https://taller-tech.slack.com/archives/D0A6T6ADJ1K/p1797954699173569) for a "Remind interviewer" button on the placement board in Roles.

## PRs
- [#2906](https://github.com/taller-projects/echo-backend/pull/2906) → dev **MERGED** (squash) 2026-12-22 as `e61f0f9d`; Task 26249 Closed. Pedro approved `891d60dc`; nits fixed in `a9db9f80` (tenant-bounded update, downgrade `if_exists`, re-send and cross-tenant tests), not re-reviewed. Full alembic chain ran up / down / up with Supabase stubs.

## Contract
- `POST /assessments/interviews/{id}/feedback-reminder`, no body, 202, `projects.view`.
- 409 `interview_feedback_not_overdue`, 409 `interview_without_interviewer`, 404 `not_found`.
- Notification kind `interview_feedback_reminder` (for_you, bell + email sweep), email links to `/interviews/assessment/{id}/evaluate`.
- `feedback_reminded_at` on `InterviewResponse` only: not on `/internal`, dropped from the client's preview.
- Migration `89lama8e6epn` on `qquf51ghjqg4`.

## Decisions
- Overdue is `feedback_overdue` of #2868, so only tenants with `feedback_due_hours` (Taller, 12 h).
- Own timestamp: `interviewer_notified_at` dates the "Interview Needed" Slack message ([[Pending interview notifications (US 23321)]]).
- No re-send limit on the server, as in US 23321; the FE blocks 30 min. Re-sends stack in the bell and finishing does not clear them.

## Pending
- Not on kforce-dev until [#2905](https://github.com/taller-projects/echo-backend/pull/2905) merges (its parent migration fails there); then qa / main.
- Confirm the email sweep is on in prod (`EMAIL_NOTIFICATION_SWEEP_ENABLED` + tenant feature `email_notifications`): not checked.
- FE #3921 also needs `/reporting/placement/summary|actions|positions`, the `placement_board` feature and the `roles.placement_board` permission. In review: [#2912](https://github.com/taller-projects/echo-backend/pull/2912) → [[Placement board on the Roles page (PR 2912)]].
