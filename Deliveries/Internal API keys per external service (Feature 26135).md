---
type: delivery
status: merged
env: both
delivered: 2026-12-08
tags: [security, feature, config, api-keys, vault]
prs:
  - "https://github.com/taller-projects/echo-backend/pull/2811"
fe_prs: []
tickets:
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26135"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26136"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26137"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26138"
  - "https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26139"
prd: ""
---

# Internal API keys per external service (Feature 26135)

Nico's analysis (2026-12-08, Claude doc https://claude.ai/artifact/Vtw2NCxvFAetKi2fDew1vy): 15 outbound HTTP clients of echo-backend sent the same `ECHO_INTERNAL_API_KEY` to 15 external services (smart-search runs SQL against Echo's DB; echo-assistant-chat hands out session tokens), so one leak opened everything. The backend now reads one key setting per service, with the shared key as fallback, so each service's key can be issued and rotated on its own.

## Azure / docs
- Feature [26135](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26135>) — child of pentest Epic [23008](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/23008>) (Willian's; he left the company, the user and I own infra PRs now). Carries the setting table, the rollout and the open infra questions.
- Task [26136](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26136>) — settings + fallback + every client, one PR (this note's PR). Closed 2026-12-08.
- Task [26137](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26137>) — entity-resolution is retired, so the push goes instead of getting a key → [[Remove entity-resolution and the Echo-to-JazzHR push (Task 26137)]] ([#2815](https://github.com/taller-projects/echo-backend/pull/2815) **MERGED dev `43601d10` 2026-12-08**, 26137 Closed). Key set = 14 from there.
- Task [26138](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26138>) — Vault: load the 14 variables in the 7 backend secrets with the shared value. **In development 2026-12-08**: the user has `vault-echo` access and loaded dev himself; comment 29507609 carries the procedure and the dev evidence.
- Task [26139](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/26139>) — remove the fallback and the outbound `ECHO_INTERNAL_API_KEY`.
- Backend doc: `docs/internal-api-keys.md` (added in #2811 with `git add -f`).

## PRs
- [#2811](https://github.com/taller-projects/echo-backend/pull/2811) → dev — **MERGED 2026-12-08** `1fa5169f` (Gisel approved). Full unit + multitenancy: 9609 passed. Deploys inert (fallback) to dev + kforce-dev; rides the next qa/main releases.

## How
- `CredentialsSettings` (`app/core/config.py`): 15 `<X>_API_KEY` fields named after the `<X>_API_URL` they pair with, listed in `SERVICE_API_KEY_SETTINGS`; a `model_validator(mode="after")` fills an empty one from `ECHO_INTERNAL_API_KEY`.
- 14 `ExternalApiService` subclasses + the 2 outbox `jazz_hr` handlers read their own setting (one-token swaps). Header names unchanged (`X-Echo-internal`; `X-API-Key` on profiles-api / companies-api; `ECHO-API-Key` on github-candidate-analyzer).
- `tests/conftest.py` sets a distinct sentinel per key (`environ.setdefault`) so the 4 existing header assertions (contacts track, organizations bulk trackers, JazzHR apply_to / change_stage) prove the per-service wiring; 2 fallback tests in `test_app.py` next to the `CORSSettings` ones.

## Decisions
- **Backend + Vault only** (user, 2026-12-08): no data-team services, tickets or FE; no per-service rotation tasks. Rotating a service's value is a later Vault-only change once that service accepts it.
- Keys live in Vault env vars, never in Postgres (user asked; "15-row table" in the Feature was the HTML table in its description).
- Keys stay `str` like `ECHO_INTERNAL_API_KEY` (not `SecretStr`): byte-identical behaviour, scope is the split.
- One PR for the whole backend change (inert with the fallback), not one per service.
- The Kforce inbound shim (`check_internal_auth`, `LEGACY_INTERNAL_TENANT_ID`) keeps `ECHO_INTERNAL_API_KEY`; retiring it needs the Kforce-side callers on per-tenant `X-Echo-Api-Key` → out of the Feature.
- Dispatcher kept its `or ""` after the rename (dead now; left out of a rename PR).

## Gotchas
- **Keys are not issued anywhere**: each service compares the header to its own env var, so a key is `openssl rand -hex 32` shared through Vault (never Slack). Loading a NEW value before the service accepts two keys 403s within ~15 s (ExternalSecret + reloader), so 26138 loads the current shared value only; rotation per service waits for the service owners (out of this Feature).
- **entity-resolution is retired in the infra repo** (2026-10-12, `f74359bc1`, `applications/_retired/taller-echo-entity-resolution`) and neither its dev nor prod host answers, yet the JazzHR push handlers + `TalentService.sync_data` still call it and Task 24057 (enablement) is Closed. If `tenant_integrations.jazz_hr` is enabled in prod, Taller application events are dead-lettering → Task 26137 first.
- Infra verified in `taller-ttit-kubernetes`: all 7 backend deployments take the whole Vault secret via `envFrom: secretRef`; ExternalSecret `dataFrom.extract` per env (`secret-echo-backend-<env>`, store `vault-echo`), `refreshInterval: 15s`, stakater reloader `auto: true`. Adding vars = Vault only, no Helm PR; a Vault change restarts pods in seconds (load a NEW value only after the service accepts it).
- Ticket [20769](<https://dev.azure.com/TallerInternTools/Echo%20Core/_workitems/edit/20769>) "[Vault] Consolidate common secrets" (Willian, stale since 2026-06) pulls the opposite way.
- No Azure tickets existed for this before 2026-12-08 (title + description searches).
- `headers` on the `ExternalApiService` subclasses is a class attribute evaluated at import: monkeypatching a setting at test time does nothing, hence the conftest sentinels.

## Pending
- Task 26138: dev done 2026-12-08 (secret-echo-backend-dev; reloader rolled api/worker/dispatcher at 20:05Z, 0 restarts, 0 × 401/403 in logs). Left: qa, staging, playground, prod, kforce-prod (prod Prometheus for the check). The user administers `vault-echo`.
- While in Vault: does Kforce's `ECHO_INTERNAL_API_KEY` equal Taller's; which services' own validation vars (`UNIFIED_API_KEY`, `URN_DISCOVERY_API_KEY`, `COMPANIES_API_KEY`, tracker-rms `API_KEY`) already differ from the shared value.
- Task 26139 after 26138.
- Open for infra: Kforce secrets sharing the shared-key value with Taller's; which services' own vars already differ; 20769 close or re-own.

## Related
- [[Remove entity-resolution and the Echo-to-JazzHR push (Task 26137)]] · [[Map - Pentest 2026]] · [[Push Applications Echo to JazzHR (Feature 24051)]] · [[Audit log on internal via IntegrationAuditMiddleware (Task 25058)]] · [[Kforce-main code unification (PRD 3b2aedca)]]
