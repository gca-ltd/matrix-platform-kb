# API Contracts — Edge Function API Surface

> Source: matrix-platform-foundation/openapi.yaml, supabase/functions/
>
> **For Lovable**: This document defines the API contracts for SSO Edge Functions
> that your app calls for authentication, permissions, and admin operations.

## Overview

The full OpenAPI specification lives in `matrix-platform-foundation/openapi.yaml` (1700+ lines). Use it for detailed request/response schemas, error codes, and examples. This document summarizes the catalog and governance.

## Edge Function Catalog

### OAuth (6 functions)

| Name | Path | Method(s) | Auth | Purpose |
|------|------|------------|------|---------|
| oauth-authorize | `/oauth-authorize` | GET | None | Initiate OAuth flow, redirect to login |
| oauth-token | `/oauth-token` | POST | None | Exchange auth code for JWT |
| oauth-callback | `/oauth-callback` | GET | None | OAuth callback handler |
| oauth-login | `/oauth-login` | POST | None | Direct login (username/password) |
| oauth-revoke | `/oauth-revoke` | POST | client_id + token (RFC 7009) | Revoke refresh token (`verify_jwt: false`; no SSO/Supabase JWT required) |
| oauth-userinfo | `/oauth-userinfo` | GET | Bearer | Fetch user info with JWT claims (**optional on login** — see note) |

**`oauth-token` PKCE contract.** Public clients normally MUST send a
`code_verifier` (PKCE). Apps flagged `sso_applications.server_managed_pkce = true`
are exempt: `oauth-token` authorizes the `authorization_code` exchange **without**
a `code_verifier`, relying on the single-use, short-TTL code bound to
`redirect_uri` + `client_id` + an authenticated SSO session. This **server-managed
PKCE** mode (default `false`, opt-in per app) exists so fresh logins survive
storage-stripping embedded browsers (e.g. the Cursor in-IDE webview). The
challenge-validation step stays conditional on a stored `code_challenge`, so the
change is backward compatible — a client that still sends challenge+verifier is
validated exactly as before. See [ADR-019](../architecture/decisions/ADR-019.md).

**`oauth-token` enriched JWT / `oauth-userinfo` optional on login (2026).** The
access token minted by `oauth-token` now embeds the full consumed profile
(`email`, `email_verified`, `name`, `picture`, `sso_role`, `scope`, `crud`,
`available_roles`, `organization`, `teams`, `allowed_apps`, `tenant_id`, `uoi`,
`org_name`, `groups`, `permissions`, `member_type`, `act_as_roles`). First-party
apps (via the shared `matrix-apps-template-2-1`) decode these claims on login instead
of making a second `oauth-userinfo` round-trip, removing one Edge-Function hop from
the login critical path. **`oauth-userinfo`'s response shape is frozen and remains
the source of truth** — it is still called for background freshness and by apps
that have not synced the template, so this is fully backward compatible. See
[sso-edge-functions.md](sso-edge-functions.md) and
[performance.md](performance.md#sso-login-latency-auth-critical-path).

### Admin (8 functions)

| Name | Path | Method(s) | Auth | Purpose |
|------|------|------------|------|---------|
| admin-users | `/admin-users` | GET, POST, PATCH, DELETE | Bearer (admin) | User CRUD |
| admin-roles | `/admin-roles` | GET, POST, PATCH, DELETE | Bearer (admin) | Role management |
| admin-apps | `/admin-apps` | GET, POST, PATCH, DELETE | Bearer (admin) | App registration; PUT also accepts `server_managed_pkce` (ADR-019) and `client_id` (atomic rename via `sso_rename_client_id` RPC — 409 on collision, 404 on missing). Create/update accept `app_supabase_project_ref` (ADR-027) |
| admin-apps (TPA) | `/admin-apps/{id}/provision-tpa` (POST), `/admin-apps/{id}/tpa` (GET) | Bearer (admin) | Console-managed Third-Party Auth provisioning (ADR-027). POST body `{ project_ref?, reload? }` registers the SSO issuer/JWKS on the app's Supabase project via the Management API using the SSO Vault PAT `sso_supabase_management_pat`; idempotent, `reload` forces DELETE+POST. Sets `tpa_status`/`tpa_provisioned_at`/`tpa_integration_id`/`tpa_last_error` and nulls `jwt_secret_name` on success. Errors: `400 invalid_request` (no ref), `500 pat_not_configured`, `502 provisioning_failed` |
| admin-permissions | `/admin-permissions` | GET, POST, DELETE | Bearer (admin) | Permission grants |
| admin-groups | `/admin-groups` | GET, POST, PATCH, DELETE | Bearer (admin) | Group management |
| admin-dashboard | `/admin-dashboard` | GET | Bearer (admin) | Stats, activity feed |
| admin-microsoft-auth | `/admin-microsoft-auth` | POST | Bearer (admin) | Microsoft auth config |
| admin-ad-users | `/admin-ad-users` | GET | Bearer (admin) | Query Azure AD user directory |

### O365 Integration (4 functions)

| Name | Path | Method(s) | Auth | Purpose |
|------|------|------------|------|---------|
| email-messages | `/email-messages` | GET | Bearer | Read/search broker's Exchange emails via Graph API |
| email-attach | `/email-attach` | GET, POST, DELETE | Bearer | Attach/detach email snapshots to/from opportunities |
| calendar-events | `/calendar-events` | GET, POST, PATCH, DELETE | Bearer | CRUD on broker's Outlook calendar events |
| calendar-sync | `/calendar-sync` | POST | Bearer (admin) | Bidirectional sync between CRM showings/meetings and Outlook |

All O365 functions use the user's Microsoft `provider_token` (stored server-side) to call Microsoft Graph API with delegated permissions (`Mail.Read`, `Calendars.ReadWrite`). See [o365-exchange-integration.md](o365-exchange-integration.md) for full details.

### Utility (7 functions)

| Name | Path | Method(s) | Auth | Purpose |
|------|------|------------|------|---------|
| switch-role | `/switch-role` | POST | Bearer | Switch active role → re-issue JWT |
| switch-tenant | `/switch-tenant` | POST | Bearer (system_admin) | Switch active tenant → re-issue JWT with new org context |
| check-permissions | `/check-permissions` | POST | Bearer | Check page/action access |
| check-mls-duplicate | `/check-mls-duplicate` | POST | Bearer | MLS duplicate detection |
| register-app | `/register-app` | POST | Bearer (admin) | Register new OAuth app |
| sync-ad-users | `/sync-ad-users` | POST | Bearer (admin) | Sync Azure AD users |
| sync-azure-profile | `/sync-azure-profile` | POST | Bearer | Sync user profile from Azure |

### CDL Edge Functions (8 functions, project `ofzcokolkeejgqfjaszq`)

Deployed from `matrix-platform-foundation/supabase/cdl/functions/`.
All run with `verify_jwt: false` and verify SSO JWTs themselves
(HS256 / JWKS fallback). Required SSO scopes default to
`system_admin,org_admin` for admin/pipeline EFs and to
`self,team,global,org_admin,system_admin` for the read EF.

| Name | Path | Method(s) | Auth | Purpose |
|------|------|----------|------|---------|
| reso-import | `/reso-import` | POST | Bearer (admin) | RESO OData → `cdl_staging.listings_raw` (stage 1/5) |
| field-mapping-apply | `/field-mapping-apply` | POST | Bearer (admin) | `listings_raw` → `listings_mapped` via `public.field_mappings` (stage 2/5) |
| listing-merge | `/listing-merge` | POST | Bearer (admin) | `listings_mapped` → `public.properties` upsert + soft-delete (stage 3/5) |
| media-import | `/media-import` | POST | Bearer (admin) | RESO Media → `cdl_staging.media_staging` (page-capped via `pagesPerInvocation`, default 5). Looped by orchestrator (stage 4a/6) |
| media-merge | RPC `public.merge_media_from_staging(p_batch_id, p_source_id)` | n/a | service_role | Drains `cdl_staging.media_staging` for a batch into `public.property_media` (upsert + soft-prune). Called by orchestrator (stage 4b/6) |
| listing-publish | `/listing-publish` | POST | Bearer (admin) | `public.properties` (visible) → `public.properties_published` snapshot (stage 5/6) |
| mls-sync | `/mls-sync` | POST | Bearer (admin) | Admin/CRUD/read API. Action surface: `get-settings` / `save-settings` / `list-jobs` / `list-running-jobs` / `get-job` / `get-running-job` / `get-recent-job` / `has-previous-sync` / `start` (proxies to `mls-sync-orchestrator`) / `cancel` (cooperative) / `resume` / `test` / `sync-media` / `lock-field` / `unlock-field` / `run-side-resources` / `watchdog` plus per-resource CRUD/list/test |
| mls-sync-orchestrator | `/mls-sync-orchestrator` | POST | Bearer (admin) | **Sole sync engine.** Same action surface as `mls-sync`; `start` chains the 6 pipeline stages (`reso-import` → `field-mapping-apply` → `listing-merge` → `media-import` (looped) → `media-merge` RPC → `listing-publish`) plus `run-side-resources`, recording per-stage state in `public.mls_orchestrator_runs`. Defaults `incremental = true` when caller omits it. |
| listings-search | `/listings-search` | POST | Bearer | Filtered/paginated reads of `public.properties_published` with optional `includeMedia` |

`mls-sync-orchestrator` is the only sync engine for new work (Phase 1 Best-in-Class, Apr 2026). The legacy engine selector `mls_settings.sync_mode` was dropped in `20260426170000_cdl_drop_sync_mode.sql`. Atlas (`matrix-atlas-mls`) calls the orchestrator directly via `useMLSSettings.invokeSync()` and routes admin/CRUD actions to `mls-sync` via the separate `invokeMlsSyncAdmin()` helper. See [`docs/data-models/cdl-schema.md`](../data-models/cdl-schema.md) for full request/response contracts.

## Auth Requirements

All functions use `verify_jwt: false` and implement **custom JWT verification** internally. They accept:
- **SSO JWT tokens** (from `oauth-token`) — primary for Matrix Apps
- **Supabase auth tokens** — for compatibility where applicable

Apps send `Authorization: Bearer <token>` with the SSO JWT obtained from the OAuth flow.

## Chat agent → MCP ingestion contract (ADR-032)

> **Removed 2026-11-23.** The ITSM edge functions `mcp-server`, `mcp-oauth` and
> `mcp-admin`, their tables, and the chat-identity flow below are gone. The
> replacement is the Node server at `https://intranet.sharpsir.group/itsm/mcp`
> ([matrix-mcp-server.md](matrix-mcp-server.md)). Live service-key
> `on_behalf_of` resolves via legacy ITSM `profiles` then SSO
> [`resolve-person`](sso-edge-functions.md#resolve-person) (primary mailbox or
> Azure alias; no prior ITSM sign-in required). The steps below are historical.

Chat agents (e.g. Claude, Cursor) call the ITSM `mcp-server` MCP endpoint as a tool
while holding **no SSO tokens or per-user credentials**. The contract:

1. **Authenticate via OAuth 2.1 authorization-code + PKCE (HubSpot-style).** Each
   agent is registered as its own confidential client (Settings → MCP → Agents)
   with a `client_id` + `client_secret` + redirect URL(s). The connector runs the
   standard browser flow — `mcp-oauth/authorize` → `/oauth/consent` (operator signs
   in once via SSO and approves) → single-use `code` → token exchange with PKCE
   **and the client secret**:

   ```
   POST {SUPABASE_URL}/functions/v1/mcp-oauth/token
   Content-Type: application/x-www-form-urlencoded

   grant_type=authorization_code
   &code=<authorization-code>
   &code_verifier=<pkce-verifier>
   &redirect_uri=<registered-redirect>
   &client_id=<client_id>
   &client_secret=<client_secret>   # or HTTP Basic; omit for public clients
   ```

   Returns a **1h** `access_token` **+ 30d** `refresh_token`; refresh with
   `grant_type=refresh_token` (rotates the refresh token). Then call `mcp-server`
   with `Authorization: Bearer <access_token>`. Clients that auto-discover OAuth
   (Claude, Cursor, MCP Inspector) only need the MCP URL — they read
   `/.well-known/oauth-protected-resource` and run the flow. The signing key
   (`app_settings.mcp.jwt_secret`) is **server-only** — never a bearer.
2. **Assert the chat identity via request headers** (not LLM tool args):
   - `X-Chat-Platform`: `telegram` | `whatsapp` | `teams` | `web`
   - `X-Chat-Scope`: `direct` | `group` — `group` (or a missing identity proof) forces
     **public-only** execution mode (see tiering below).
   - `X-Chat-User-Id`: the platform's **permanent** user id (Telegram numeric
     `user_id`; Teams `aadObjectId`; WhatsApp `wa_id`; Web SSO user UUID = bearer `sub`).
     Never `@handle`/phone for TG.
   - `X-Chat-Aad-Oid` (+ optionally `X-Chat-Email`): for Teams auto-bind.
   - `X-Chat-User-Bearer`: for **web** — the logged-in user's SSO access token (verified
     on every request; this is the identity proof, not `X-Chat-Verified`).
3. **Verify the platform webhook signature BEFORE forwarding a chat id** (Telegram /
   WhatsApp / Teams only). The chat id is platform-asserted, never user-asserted:
   - Telegram: `X-Telegram-Bot-Api-Secret-Token` (+ IP pinning)
   - WhatsApp: `X-Hub-Signature-256` (app-secret HMAC)
   - Teams: Bot Framework JWT (Microsoft-signed)
   - Web: no third-party webhook — identity is the SSO bearer in `X-Chat-User-Bearer`.
4. **Public vs private tools (tiering).**
   - **Public** (`whoami`, `tool_guidance`, `search_kb`, `get_article`, `create_ticket`): executable with
     **just the agent access token** — no chat headers, no linkage, no SSO URL.
     Available in group chats and to unidentified users.
   - **Private** (`list_tickets`, `get_ticket`, `update_ticket`, `search_assets`, `get_asset`):
     executable only with a verified **1:1** identity and a linked SSO account
     (Telegram/WhatsApp/Teams via platform id + linkage; **web** via verified
     `X-Chat-User-Bearer` auto-bind).
   - **Link** (`link_account`): one-time SSO binding before private tools (Telegram/WhatsApp only; not web).
   - **`tools/list` always returns the full catalogue** for agent tokens (minus
     admin-disabled tools). Each tool includes an `annotations.tier` (`public` |
     `private` | `link`), HubSpot-style structured sections in `description`, and
     an `<availability>` suffix so the LLM knows what exists even when a call would
     be blocked. Call **`tool_guidance`** for deeper workflows. **Execution** is still
     gated at `tools/call` — listing does not grant access.
5. **Handle MCP responses**:
   - `private_requires_dm` (code `-32003`): a private tool was called without a
     verified identity. `data` carries `cause` (`group_chat` | `no_user_id` |
     `no_verified_session` for web),
     `tool`, `tier`, `chat_scope`, `platform`, `remediation: ask_user_to_dm`,
     `agent_guidance`, and `available_here` (public tools still usable). For web,
     `remediation` is `ensure_signed_in` (no `link_url`). The agent should relay
     this in its own words — ask the user to re-send the request in a direct (1:1)
     message (or sign in for web) — and must **not** leak anyone's personal data.
   - `not_linked` (code `-32003`, returns `{ link_url }`): a 1:1, identified but
     unlinked user calling a private tool — show the one-time link.
   - `consent_required` (code `-32004`, returns `{ link_url }`): step-up
     confirmation for ticket close/resolve via `update_ticket`.
   - Linked private calls return user-scoped data under RLS.

The MCP mints a short-lived per-request SSO JWT (`mint-delegated-token`) and
never returns it to the agent. See ADR-032 and `sso-edge-functions.md`.

## Contract Governance

| Practice | Detail |
|----------|--------|
| **Documentation** | New endpoints: update `openapi.yaml` in matrix-platform-foundation |
| **Breaking changes** | ADR + changelog; notify app owners before deployment |
| **Versioning** | URL path versioning not used — all endpoints are v1 |

## Per-App API Dependency Map

| App | OAuth | switch-role | switch-tenant | check-permissions | Admin | Other SSO Functions | App-Specific Edge Functions |
|-----|-------|-------------|---------------|-------------------|-------|--------------------|-----------------------------|
| All Matrix Apps | oauth-authorize, oauth-token, oauth-userinfo | ✓ | system_admin only | ✓ | — | — | — |
| SSO Console | All OAuth | ✓ | ✓ | ✓ | admin-* (all 8) | register-app | — |
| HRMS | All OAuth | ✓ | ✓ | ✓ | admin-roles | sync-ad-users | hrms-sync-permissions, hrms-ad-admin, hrms-auto-sync, employee-sync, vacation-reminders, holiday-auto-post |
| Matrix Pipeline (matrix-pipeline 2.0 — consolidates broker / manager / contact-center / listing-coordinator workflows) | All OAuth | ✓ | ✓ | ✓ | admin-roles | check-mls-duplicate | lead-webhook, mls-sync-orchestrator, mls-fetch, ms-graph-proxy (email-messages / email-attach / calendar-events / calendar-sync — broker role; team views — manager role), semantic-search, parse-opportunity-info, transcribe-audio, date-reminders, log-share-event, cdl-write, plus FR-AI-LQ / MX / SC / DM LLM-wrapper EFs (`ai-lead-qualification`, `ai-match-explanation`, `ai-showing-coach`, `ai-deal-margin-coach`) |
| ITSM | All OAuth | ✓ | ✓ | ✓ | admin-roles | — | service-desk-tickets, incident-webhook, vendor-logo, ms-graph-proxy, mls-fetch |
| Matrix FM | All OAuth | ✓ | ✓ | ✓ | admin-roles | — | read-financial-entries, save-financial-entries, submit-financial-data, submission-deadlines, get-submission-progress, get-audit-log, export-audit-log, get-recent-updates, generate-test-data, delete-test-data, sso-oauth |
| MLS (Atlas / `matrix-atlas-mls`) | All OAuth | ✓ | ✓ | ✓ | — | check-mls-duplicate | mls-sync, mls-sync-orchestrator, listings-search |
| Client Portal, etc. | All OAuth | ✓ | ✓ | ✓ | — | — | — |

**Common subset**: Every app calls `oauth-authorize`, `oauth-token`, `switch-role`, `check-permissions`. `switch-tenant` is available to all apps but only usable by `system_admin` users. Admin apps add `admin-*` functions. Apps with AD sync add `sync-ad-users`. Matrix Pipeline owns O365 integration via `ms-graph-proxy` (broker / manager role-filtered). Each app deploys its own Edge Functions to its app-specific Supabase instance (see app-catalog.md for project IDs). The previously-listed separate **Broker App** / **Manager App** rows are consolidated into the single **Matrix Pipeline** row above.

## MSA — `listing-shortlist-shares`

App DB project: `rpoeezssicpzexarmwqq`. `POST /functions/v1/listing-shortlist-shares`
is an authenticated, read-only proxy to `list_listing_shortlist_shares(text, text)`.
Gateway `verify_jwt` is `false` for SSO compatibility; the caller's bearer token is forwarded
to PostgREST and the RPC validates its Matrix claims.

Request:

```json
{ "listing_id": "<App UUID or Qobrix external id>", "viewer_scope": "self|team|global|org_admin|system_admin" }
```

`viewer_scope` is required and must equal the JWT's active scope. The caller must have read
CRUD and must be able to read the corresponding App-DB property under
the normal `properties_select` privacy policy. Failure is `400` for malformed input, `401` without bearer auth,
`403` for a scope/authorization mismatch, and `500` for an internal query failure.

Success:

```json
{
  "data": [{
    "broker_display_name": "Broker name",
    "client_first_name": "Client",
    "client_last_name": "Name",
    "date_added": "2026-09-09T06:20:00Z"
  }],
  "meta": { "pii_masked_fields": 0 }
}
```

No user/contact/collection IDs, email, phone, notes, budgets, or snapshots are permitted.
The Edge Function strips unexpected row keys and logs the `pii_masked_fields` tripwire.
Responses are `Cache-Control: private, no-store`. The function uses no service-role client
and no harvested cache. See
[ADR-056](../architecture/decisions/ADR-056.md).

## MSA — `qobrix-pipeline` board tabs (`saved_here_only`)

App DB project for staging: `rpoeezssicpzexarmwqq`. Auth: SSO JWT verified in-function (`verify_jwt: false` at the gateway). Board tabs share one engine (`runBoardQuery`).

| Tab | Purpose |
|-----|---------|
| `opportunities_board` | Table view — paged rows + `stage_counts` |
| `board_stages` | Kanban bootstrap — first page + count per column |
| `board_stage` | Kanban load-more for one column |

**`saved_here_only` (ADR-054, default `false`).** When `true`, skip the live Qobrix merge and page App-DB `opportunities` the viewer may see (app-authored and promoted). Totals are exact (`totalExact: true`). Restricted viewers require a scope predicate on `x_assigned_user_id` / `owner_team_id` — see [security-model.md](security-model.md) § service-harvested cache and [ADR-054](../architecture/decisions/ADR-054.md). Older clients omit the flag and keep the ADR-052 merge path.

Accepted body aliases: `saved_here_only` / `savedHereOnly` (boolean).

## MSA Hungary — App-DB pipeline board (no Qobrix EF)

App DB project: `ykgyzqnuqpwasxvesxva`. Hungary permanently excludes Qobrix session /
mirror / `qobrix-pipeline`. The Pipeline table and kanban read **App-DB
`opportunities` only** via the client helpers in
`matrix-sales-automation-hungary`:

| Helper | Purpose |
|--------|---------|
| `listOpportunitiesForBoard` | Filtered board (stage / buyRent / search / date range), App-DB owner enrichment, client page+sort for the table |
| `usePipelineBoard` | React Query wrapper for the table |
| `usePipelineBoardStages` | Same board rows bucketed into stage columns with per-column reveal windows |

Search uses the shared `tokensMatchHaystack` matcher. When search is active the
UI clears the creation-date range so long-nurtured deals remain findable.
Viewer scope is the signed-in SSO JWT on the App DB (RLS) — there is no
service-harvested cache on this path. See [security-model.md](security-model.md)
§ service-harvested cache.

### MSA App-DB RPC — `demote_opportunity_to_lead`

Postgres `SECURITY DEFINER` on App DB `rpoeezssicpzexarmwqq`. Archives an active
opportunity and returns (or recreates) its lead in `nurturing`.

| Arg | Type | Default | Notes |
|-----|------|---------|-------|
| `p_opp` | uuid | — | Opportunity id |
| `p_reason` | text | — | Required free-text reason |
| `p_keep_owner` | boolean | `true` | `true` = keep broker; `false` = release to marketing pool |
| `p_nurture_next_touch_at` | timestamptz | null | Follow-up reminder; ignored when releasing |
| `p_marketing_consent` | boolean | null | Written to `contacts.marketing_consent` when not null; **required true** when releasing |

Release path sets `leads.assigned_reason = released_to_marketing` (enum value).
Prior 2-arg callers remain valid via defaults. See [ADR-044](../architecture/decisions/ADR-044.md) § D5.

## Digital Employees — Conversations public API (`converse`)

App DB project `mihslqjjclbrqelnjjpb`. Auth: `Authorization: Bearer mxde_…` (channel-bound API key; SHA-256 hashed in `api_keys`). Live OpenAPI: `GET /functions/v1/converse/openapi.json` (version **1.2.0**).

| Path | Method | Purpose |
|------|--------|---------|
| `/converse` | POST | Stateful turn (default) or `stateless: true` one-shot (no memory / knowledge / persistence); stateful assist attaches preceding `operatorReplies` to the visitor turn |
| `/converse/warm` | POST | Read-only warm-up of an **existing** thread: `{ user: { externalId, … }, threadId? }`. Returns **204** with an empty body. Does not create an identity or a conversation, does not call a model, and is a no-op for an unknown sender or an archived thread. |
| `/converse` | GET | Thread history for `externalId` + optional `threadId` |
| `/converse/transcribe` | POST | Audio → transcript + language detection; optional `reply: true` runs a stateful turn |
| `/converse/suggest` | POST | Up to 3 broker-voice draft replies over a caller-owned transcript |
| `/converse/translate` | POST | Deterministic translation (`translated`, `detectedLanguage`) |
| `/converse/openapi.json` | GET | Public OpenAPI 3.1 spec (no key) |
| `/converse/widget.js` | GET | Embeddable chat widget |

**SR000518 (2026-08-28).** Extends `converse` so Matrix Comms can replace the external HumaticAI RAGChat PaaS for voice-note STT, tap-to-translate, and broker reply coaching. Integration map: `matrix-digital-employees/docs/public-api-comms-integration.md`. Comms client rewiring is a follow-up in `matrix-comms`. Transcription usage writes an estimated `cost_usd` (from audio duration) so tenant **cost** ceilings apply; token ceilings still only count chat tokens.

**Agent-assist ownership (v1.2).** Conversations have two public operating modes:

- **`autonomous`** — the digital employee answers the visitor and may return visitor-voice follow-up chips in `suggestions`.
- **`assisted`** — the digital employee does not answer the visitor; it returns operator-voice drafts in `drafts`. The contact-centre sends the visitor's new message to the same stateful `POST /converse` route and attaches any operator replies that occurred since the previous visitor turn in `operatorReplies`. Those operator replies are stored before the visitor message, so the backend remains the source of conversational context; the client never sends a transcript.

The modes are reversible on the stateful `POST /converse` route with the
optional request field `mode`: send `"assisted"` to arm the handover before the
first operator reply, and `"autonomous"` to hand the conversation back. When
omitted, the current ownership remains sticky. `suggestions` and `drafts` are
deliberately separate fields because they have different voices and item
shapes. `/converse/suggest` remains the stateless caller-owned-transcript
fallback.

**Reply formatting.** Channel turns inject a `channel_format` system-env block with surface-specific rules (`channels.config.format_rules`, or the platform default). For the public API (`kind: api`) the default is full GitHub Flavored Markdown — the integrator renders the reply. A2A replies are **plain text**: the Digital Employees agent card advertises `defaultOutputModes: ["text/plain"]` and outbound parts are `{ kind: "text" }` with no `mediaType`, so Markdown syntax would arrive as literal characters. Advertising `text/markdown` would be a separate protocol-contract change. See [teams-channel.md](teams-channel.md) § Output format contract.

## Digital Employees — hosted Playground module

The public contract for other apps remains `converse` (`mxde_` keys) and the MCP servers. The Playground is a different surface: the signed-in person's own inbox, training, approvals, and insights. Those exist only on the SSO-authenticated edge functions (`agent-chat`, `runs-api`, `employees-api`, `platform-api`, `evals-api`, `agent-media`, `agent-render`, `agent-voice-stream`). A host that needs that surface vendors `src/features/de-playground` (see [ADR-061](../architecture/decisions/ADR-061.md)) and sends the user's Matrix SSO JWT. It does not call PostgREST from the page.

Matrix Sales Automation is the first host (`/playground`, Digital Workforce group, on `/msa-staging-main/` and `/msa-staging-cdto/`). The menu and the page require the `playground` page key, which every MSA role has by default and an administrator can remove. The Digital Employees client in `allowed_apps` is not a gate: that claim is the union of every role the person holds and does not change on role switch. Training is shown only to admin scopes (`global`, `org_admin`, `system_admin`). The page gate is in the host UI. The edge functions still accept any valid Matrix SSO JWT; a server check of an admin scope for training and employee-config apply is a follow-up.

The realtime topic `runs:<tenantId>` is a public broadcast of refresh pings. It does not carry messages.

## Matrix MLS App DB — inventory RPCs (`wckwfbbqiupvallmhqbu`)

All functions are `SECURITY INVOKER` (tenant RLS on `listings` / `developments`).
Source: `matrix-mls/supabase/migrations/20261024230000_inventory_items_table.sql`.

```sql
inventory_search(
  p_filters jsonb DEFAULT '{}',
  p_sort text DEFAULT 'relevance',  -- + units_asc|units_desc|sold_*|remaining_*
  p_cursor jsonb DEFAULT NULL,    -- {"sort_key","id","sort"}
  p_limit int DEFAULT 25,
  p_collapse bool DEFAULT false,
  p_development_id uuid DEFAULT NULL
) → rows + next_cursor + total (exact, capped at 10001)

inventory_stats(p_filters jsonb, p_projects bool) → property_count, project_count, volume jsonb, type_counts jsonb
inventory_pins(p_filters jsonb, p_projects bool) → key, title, lat, lng, kind
inventory_quick_search(q text, p_limit int DEFAULT 20, p_unattached bool DEFAULT false) → incl. price, currency
listing_status_counts() → status, count
inventory_nearby(p_listing_id uuid, p_radius_km numeric DEFAULT 5, p_limit int DEFAULT 200)
```

`inventory_nearby` reads the source listing's effective coordinates from
`inventory_items` (unit inherits project lat/lng). When none exist, it returns up
to `p_limit` same-city rows with `distance_km = NULL` instead of an empty set.

`p_filters` keys mirror `src/lib/inventoryQuery.ts` `toRpcFilters()` (tab, types,
statuses, places, search_tokens, predicates[], radius, polygon, dash,
`created_after`, `properties_only`, …). Reads scan table **`inventory_items`**
(trigger-maintained; `v_inventory_items` is refresh source only). Rows include
`attrs jsonb` for dynamic field predicates (whitelist = `REGISTRY_KEY_TO_LISTING` values).

Performance contract: [performance.md](performance.md) § Matrix MLS inventory.

## Matrix MLS App DB — `listing-intake` edge function (`wckwfbbqiupvallmhqbu`)

SSO JWT required (`verify_jwt: false` at the gateway; the function verifies the Matrix SSO token itself). Writes nothing to the database; returns AI output for the client to merge.

| Mode | Request | Response | Notes |
|---|---|---|---|
| `parse_seller_lead` | `{ mode, text }` | `{ fields: { city, property_type, … } }` | Text-only seller lead parse (Add page). New seller **Read with AI** still uses this for a first pass, then creates the opportunity, attaches files and runs `read_checklist`. |
| `read_checklist` | `{ mode, entityType, entityId, files: InFile[], notes, text, attrs, sellerName?, listingForm? }` | `{ fields: [{ field, value, confidence, source_file, page }], documents: [{ media_id, doc_type, confidence, page, label, facts }], skipped }` | Reads PDFs (≤ 15 MB) and images owned by the entity. `source_file` is the exact file name, `Broker note N`, or one of `Form` / `MSA` / `Broker sources` / `Broker notes` (matching the `[section]` headings in `text`). `MSA` is allowed only when an `[MSA]` section is present; otherwise the server rewrites it to `Form`. Also classifies every file (`title_deed`, `contract_of_sale`, …, `supporting`, `media`, `other`) with optional facts (`owner_matches_seller`, `shows_building`, `deposited_at_land_registry`, `encumbrance_present`, …). Word and other unsupported mime types are classified by file name at low confidence and listed in `skipped` for content. The client stamps `listing_media.x_doc_*`, merges YES/NO into `x_checklist`, and links files onto `qualification_documents`. |
| `read_url` | `{ mode, url }` | `{ url, title, note, images, facts, files: [{url,name}], shares }` or `{ error }` | Reads a public HTTPS page (SSRF-guarded). `files` are anchors to PDF / Office / video (≤ 40). `shares` are Drive / Dropbox / OneDrive URLs found on the page (≤ 40). Does not crawl further pages. |
| `import_urls` | `{ mode, entityType\|kind, entityId, urls }` | `{ saved, skipped, failed, media, documents }` or `{ error }` (HTTP 200 on error) | Downloads public HTTPS files into `listing_media` with `source_ref = url:<href>` (deduped). Accepts images, PDF, Office, video. Rewrites Dropbox (`dl=1`) and OneDrive (`download=1`). Pool of 4; 25 MB each; ≤ 40 URLs. `import_images` remains as an images-only alias. |
| `import_drive` | `{ mode, entityType, entityId, url }` | `{ saved, skipped, failed, media, documents }` or `{ error }` (errors return HTTP 200 so the client can show them) | Imports files from a Google Drive file or public folder into `listing_media` with `source_ref = gdrive:<fileId>` (deduped). Images → `photos` / videos → `videos` (`x_doc_type = media`); other files → `presentations` for Artifacts / Read with AI. Google Docs / Sheets / Slides are exported as PDF (public `docs.google.com/.../export` URLs, then Drive API). Folder listing tries Drive API v3 with `GOOGLE_API_KEY`, then falls back to the keyless public `embeddedfolderview` page (folder must be shared as Anyone with the link); private folders return a share-as-Anyone message. One level of subfolders is walked. Downloads run 4 at a time. Caps: 120 files, 25 MB each. |
| (default file read) | `{ kind, entityId, files, notes }` | Studio suggestion object + `skipped` | Standalone Studio path; writes suggestions onto the intake row via the client. |

## Cross-Reference

| For | See |
|-----|-----|
| JWT structure and RLS | [security-model.md](security-model.md) |
| Deployment and CI/CD | [operations.md](operations.md) |
| App integration patterns | [app-template.md](app-template.md) |
| O365 email & calendar integration | [o365-exchange-integration.md](o365-exchange-integration.md) |
| Digital Employees Conversations API (Comms cutover) | `gca-ltd/matrix-digital-employees` → `docs/public-api-comms-integration.md` |