---
type: delivery
status: merged
env: both
delivered: 2026-12-17
tags: [security, hotfix, auth, supabase, incident, dependencies]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2870"
  - "https://github.com/taller-projects/echo-backend/pull/2871"
  - "https://github.com/taller-projects/echo-backend/pull/2872"
  - "https://github.com/taller-projects/echo-backend/pull/2873"
fe_prs: []
tickets: []
prd: ""
---

# Supabase JWT signing keys and new API keys - incident 2026-12-17 (PR 2870)

Security incident of 2026-12-17 (company-wide: Vault read, 18 Postgres admin passwords, ArgoCD cluster-admin, Echo prod data downloaded; Flor's first report on the GitHub `zzzdbg.yml` secret dumps https://taller-tech.slack.com/archives/C0CTGGNFH4N/p1797510924902569, the incident closure plan artifact https://claude.ai/artifact/1kihJgNPzi3oAJwgG9Zvrk). Every Supabase key of every Echo project is considered leaked: `AUTH_JWT_SECRET` (legacy HS256 JWT secret), the `service_role` key in `SUPABASE_PRIVATE_KEY`, the FE's `anon` key. Supabase refuses to rotate the legacy secret until the project migrates to **JWT signing keys**, after which tokens are ES256 and the backend (HS256 only) would 401 everything. Pedro planned the PR in #echo-backend (https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797526370783399) and handed it to me ("queres atacar eso?" / "dale!!"). This note's PR makes the backend accept both, so the rotation is config only.

## Azure / docs
- No ticket (incident work). Plan thread: https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797526370783399. Rotation order and what the backend accepts: `docs/supabase-jwt-signing-keys.md` (in the PR; `docs/` is gitignored, added with `git add -f`).

## PRs
- [#2870](https://github.com/taller-projects/echo-backend/pull/2870) → dev **OPEN 2026-12-17** (branch `fix/supabase-new-api-keys`, worktree `supabase-new-api-keys`, commit `189a4971`; reviewers Leo + Pedro + Gisel, assignee gonza-taller). Full local suite 10,409 passed; 11 failed + 1 error in `tests/unit/test_email_config.py` (revalidation job) reproduce on dev `b7c4ba9d` with the old deps, not mine.
- Round 1 **Pedro CHANGES REQUESTED** 2026-12-17 on `189a4971` (Slack https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797528107115339): blocker = `jwks.py` refetched the JWKS on every unknown `kid` with no cooldown, under the lock every ES256 request takes (unauthenticated amplification + pod stall on 40 parked threads; `{"keys": []}` before rotation refetches per request). Nits: `except (PyJWTError, AttributeError)` turned a malformed JWKS into a 401; unverifiable CVE id; test name; `forget()` docstring; PR body on the lock. **Fixed + pushed `c48fa4e2`**: 30 s refetch cooldown while keys are cached, re-check after the lock, lock-free warm read (state tuple), last-good keys on a failed refresh (warning log), JWKS shape validated in `_fetch`, `http_auth is None` guard + `PyJWTError`-only catch, CVE id dropped, 2 tests added (cooldown over two made-up kids; outage past the TTL keeps answering), Entra row `its_key_is_not_published` now 1 fetch. Reply posted, Pedro re-requested.
- Round 2 **Pedro APPROVED** `c48fa4e2` 2026-12-17 (Slack https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797528810586889), nits as follow-ups: in-flight fetch still blocks stale / unknown-kid readers (up to 5 s per 30 s if Auth is down); docstring "malformed JWKS" overstated (bad key material under a published kid is a `PyJWKError` → 401, Entra relies on it); rotation doc should say to keep the standby key published > 1 h before rotating; optional: cold-cache negative cooldown, `from None` instead of `noqa: B904`, reuse `_could_not_validate()` in the liveness check. User: fix the fetch nit, then merge. **Pushed `650e097d`**: non-blocking lock acquire for readers that have keys (only a cold cache waits), test with `on_next_call` holding the fetch in flight (second request 200 without waiting), docstring + rotation doc line. Left for a follow-up: cold-cache negative cooldown, the two optional `auth.py` cleanups. Merge on CI green (GHA ~25 min per run).
- #2870 **SQUASH-MERGED dev `ce7fa3a7`** 2026-12-17 (CI green on `650e097d`, 15 min; Pedro APPROVED). Next: Azure build → dev + kforce-dev deploy, then the dashboard / Vault / FE rotation on dev, promotion PRs to qa and main for prod + kforce-prod.
- Promotion PRs opened 2026-12-17 (user asked): [#2871](https://github.com/taller-projects/echo-backend/pull/2871) → qa (`deploy/qa_2026-12-17_supabase_jwt_signing_keys`, pick `77b7942c`) and [#2872](https://github.com/taller-projects/echo-backend/pull/2872) → main (`deploy/prod_2026-12-17_supabase_jwt_signing_keys`, pick `bb0f6a7e`), both `cherry-pick -x ce7fa3a7`, one conflict in CLAUDE.md's docs list (qa/main lack `query-performance` + `internal-api-keys` entries) resolved keeping this PR's entry; identical trees; auth + users + workspace-setup 179 passed, ruff / mock check / process imports clean. Merge with a merge commit; prod deploy behind the Azure approvals. **#2871 MERGED qa `94a0b800`** 2026-12-17 (merge commit, CI green 24 min, user: merge on green then check prod); qa deploys ungated.
- Release review of #2872 (**Pedro CHANGES REQUESTED** `bb0f6a7e` 2026-12-17, Slack https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797531982670789; then an empty APPROVED 18 min later on the same head; #2871 APPROVED): **real blocker the dev review missed**: supabase_auth 2.34 runs `validate_uuid(id)` (= `uuid.UUID(id)`) in `admin.delete_user` / `update_user_by_id` / `get_user_by_id` → `AttributeError: 'UUID' object has no attribute 'replace'` on a `uuid.UUID`; `UserService.delete` (commits, then raises → DELETE /users 500, Supabase account orphaned) and `WorkspaceSetupService._update_supabase_metadata` (swallowed → 201 without `user_metadata.tenant_id`). Suite blind: `fake_supabase` replaces the SDK methods. Not a branch difference: same code on dev. Nits: cold-cache cooldown (deferred), PyJWKError → 401 (round 2 called it fine), Entra malformed JWKS ValueError → raw 500 (was KeyError before), docs: revoked key accepted up to 1 h, only ES256 keys (standby key must be ECC P-256, not RSA).
- Fix [#2873](https://github.com/taller-projects/echo-backend/pull/2873) → dev **OPEN 2026-12-17** (branch `fix/supabase-admin-user-ids-as-str`, worktree `supabase-admin-user-ids`, `73d8d41b`, reviewers Leo + Pedro): `str(user.id)` / `str(user_id)` at both SDK calls, `uuid.UUID` typing on the workspace-setup routes + service, `fake_supabase` runs the SDK's own `validate_uuid` (dev's code fails 6 tests with the exact AttributeError); 287 passed across every fake_supabase module. Cherry-picked (`-x`, `f4c9396b`) onto the qa release branch of #2871 (user: "bring the change to our qa PR"). **Pedro APPROVED #2873** `73d8d41b` 2026-12-17 (Slack https://taller-tech.slack.com/archives/C0A6BRWN8UR/p1797533685564219; follow-up nits: `_to_uuid` in workspace_setup is dead, fake's comment on one method only). User: merge + bring to both promotion PRs → picked onto #2872's main branch too (`898fa048`, tree identical to qa's, 212 passed); **#2873 SQUASH-MERGED dev `998b9ccc`** 2026-12-17 (CI green 15 min).
- FE: none in this PR. The FE switches `NEXT_PUBLIC_SUPABASE_ANON_KEY` to the `sb_publishable_…` key and rebuilds (rollout step 4); no contract change.

## How
- `app/core/permissions/auth.py`: `_verification_key(token)` reads the unverified header; `ES256` → JWK by `kid` from the project's JWKS `{SUPABASE_URL}/auth/v1/.well-known/jwks.json` (returned as `jwt.PyJWK`); `HS256` → `AUTH_JWT_SECRET` only while non-empty; else `InvalidTokenError` → 401. `jwt.decode(..., algorithms=[the key's own])`; audience / `verify_iat=False` / liveness unchanged.
- `app/core/permissions/jwks.py` (new): `PublishedKeys(url_of)` = the fetch + cache (httpx, 1 h TTL, one refetch on unknown kid) extracted from `entra.py`, which now uses it too (`_published_keys`). URL read lazily so test settings apply.
- supabase-py 2.15.2 → 2.34.3 (`sb_secret_…` accepted by `create_client`); `gotrue` package gone → `supabase_auth.errors` in `app/user/service.py`, `tests/unit/test_users.py`, `tests/unit/test_workspace_setup.py`. Lock re-done with `uv lock -P supabase -P pydantic==2.11.7` to keep pydantic at the smallest bump (the SDK needs >=2.11.7; a plain `-P supabase` jumped pydantic to 2.14.4). aiohttp/attrs/frozenlist/strenum/pytest-mock left the lock (old transitive deps), nothing in app/ imports them.
- Tests: `fake_supabase_jwks` in `tests/boundaries/supabase.py` (P-256 key, JWKS published under `SIGNING_KEY_ID`, `token(claims, kid=)`), seam `httpx.get` through the new shared `httpx_get_answered_by` in `tests/boundaries/http.py` (fake_entra uses it too). Cases in `tests/unit/test_auth.py`: ES256 valid (JWKS fetched once for two requests), other key / unknown kid (refetched once) / no kid → 401, legacy secret revoked (ES256 200, HS256 401), JWKS outage → 500 + Sentry.

## Decisions
- Cold cache keeps trying on every request (no cooldown): the pod cannot serve anyone until the first fetch succeeds, so fail-fast there only saves network, and Pedro did not ask for it.
- Shared JWKS helper (entra.py's pattern) instead of PyJWT's `PyJWKClient` (urllib, no test seam, and we already had the cache). Pedro's plan said PyJWKClient; same behavior.
- JWKS fetch failure stays a 500, never a 401: the FE sends a 401 on `/users/me` to `/account-deactivated` with no retry (PR 2444 lesson).
- No stale-key serving on a failed refresh (parity with the old Entra code); keys are cached an hour so this only bites at pod start or rotation.

## Gotchas
- The suite never exercises the Supabase SDK (`fake_supabase` replaces `create_client`): the 2.34 upgrade is only proven by the dev smoke (password login, invite, Teams exchange on kforce-dev, logout + liveness).
- `tests/unit/test_email_config.py` revalidation tests fail locally on dev too (11 + 1 error): environment or a dev regression, not touched here.
- Dev's JWKS answered `{"keys": []}` on 2026-12-17 (no signing key yet): the ES256 path cannot be smoke-tested until rollout step 2.
- GitHub still accepted `gh` (OAuth token) and SSH after the company revoked every PAT; nothing else external was needed.

## Pending
- Review + merge #2870, deploy dev.
- Rollout per environment (dev → prod → kforce-prod; then qa / staging / playground / kforce-dev): migrate JWT secret, create sb_secret + sb_publishable, Vault `SUPABASE_PRIVATE_KEY`, FE key + rebuild, disable legacy keys after Last used, Rotate keys, revoke legacy + empty `AUTH_JWT_SECRET`. Who runs the Supabase dashboard vs Vault: open with Pedro (I offered Vault).
- Dev smoke after step 6 and before prod.
- `tests/golden_snapshots/mint_jwt.py` stops working against a target past step 7 (HS256 only); README says so.

## Related
- [[Replace python-jose with PyJWT and transitive CVE bumps (PR 2444)]] · [[Internal API keys per external service (Feature 26135)]]
