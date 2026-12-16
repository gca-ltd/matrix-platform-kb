# Security Model — Auth, Roles, Permissions, RLS

> Source: `matrix-platform-foundation` (SSO instance `xgubaguglsnokjyudgvc`)
> Implementation: `matrix-platform-foundation/SECURITY_MODEL.md`, `supabase/migrations/`, `supabase/functions/`
>
> **For Lovable**: This document defines how auth, roles, and permissions work.
> Every Matrix App must follow these patterns. See also [app-template.md](app-template.md) for how apps consume the security model.

## 5-Level Scope Hierarchy

```
self → team → global → org_admin → system_admin
```

Each higher scope includes the visibility of all lower scopes.

| Scope | Data Visibility | Typical Role | Example |
|-------|----------------|-------------|---------|
| `self` | Own records only | Broker, Staff | A broker sees only their own clients and listings |
| `team` | Own + team members' records | Team Leader, Manager | A sales manager sees all records for their team |
| `global` | All records in tenant | Director, C-suite | A sales director sees every listing and deal across all teams |
| `org_admin` | Full tenant access + admin functions | Organization Admin | Can manage users, roles, app configurations for the organization |
| `system_admin` | Cross-tenant access + tenant switching | System Admin | Platform-wide access across all organizations; can switch active tenant via `switch-tenant` |

### Tenant Switching (system_admin only)

Users with `system_admin` scope can switch their active tenant context via the `switch-tenant` Edge Function. This re-issues the JWT with updated `organization`/`uoi` claims pointing to the target tenant, while keeping the current role and scope unchanged. The switch is persisted in `user_metadata.tenant_id` so that token refresh and subsequent logins preserve the selected tenant.

This is analogous to role switching (`switch-role`) but operates on the organizational axis:
- **Role switching** changes *what you can do* (scope level + CRUD permissions)
- **Tenant switching** changes *which organization's data you see* (cross-tenant context)

Both produce a fresh JWT with new tokens. The frontend clears all cached data on tenant switch to prevent cross-tenant data leaks.

**Consequence for page access.** Page grants are looked up as `(active role, app, switched tenant)` in `sso_role_configurations`. A role that belongs to the home tenant normally has **no row** on the switched tenant, so a `self` or `team` scope sees "Page Not Available" even when that same role works at home. `system_admin`, `org_admin`, and `global` fall back to full access when the row is missing. To test as another tenant's user, assign **that tenant's role** (Acme Broker is `ac000003-…`, not Sharp SIR Broker `1852b335-…`). Do not copy a home-tenant grant onto the other tenant: Acme's `20260709160000` deletes non-Acme role ids from the Acme tenant on purpose. Roles are baked into the JWT (`available_roles`), so a new assignment appears only after sign-out and sign-in. The Acme individual-contributor role is named "Broker at Acme" (`20261005170000`) so the switcher does not show two entries both called Broker. The uuid is still what the grant lookup uses.

**Tenant roster + branding reads (post-login):** After the 2026-07-07 anon lockdown (C8/C9), apps must load the active-tenant roster (`TenantSwitcher`) and per-tenant branding (`useTenantBranding`, `OrgAdminPanel`) via the **authenticated** SSO client (`ssoAuthedClient` / `ssoClient` with `postgrestAccessToken`), not the anon key. The SSO project verifies the ES256 JWT via its GoTrue standby key; RLS policy `"Users can view own tenant"` (`has_rw_global_permission() OR id = get_my_tenant_id()`) covers system_admin roster reads and own-tenant branding. Pre-login branding is intentionally unavailable (apps fall back to defaults).

A page opened without sign-in, such as a client shortlist link, cannot read `tenants` at all. It uses the design saved with the record when a signed-in member of that office created or updated it (`collection_shares.share_config.brand` in Sales Automation). That copy is built only from the office's own `settings.branding`, including `settings.branding.share` when the office has a design of its own. Logo URLs on the way out are kept only when they are `https` on a `*.supabase.co` storage host and the path contains that office's own id, so a link cannot point at another office's public logo. An office with nothing saved gets a neutral page and its name, never another office's logo or colours.

### One Sharp production tenant (all countries)

Sharp SIR operates in **Cyprus, Hungary, and Kazakhstan**, but SSO uses **one production tenant** for all of them:

| Tenant | UUID | Role |
|--------|------|------|
| Sharp Sotheby's International Realty | `1d306081-79be-42cb-91bc-9f9d5f0fd7dd` | **Production** — all Sharp countries |
| Acme Corporation | `025a9ba8-2b99-42a1-b6aa-cc573cbef1b5` | **UAT only** — keep separate |

Legacy per-country stub tenants (Hungary / Kazakhstan / Russia) and Debug Test were soft-removed (`is_active = false`) in `20260709133000_soft_remove_legacy_tenants_rename_global_admin.sql`. They must not appear in `user_metadata.tenant_id`.

**Remediation (2026-08-03):** migration `20260803140000_migrate_sharp_user_metadata_tenant.sql` rewrote stale/null Sharp-user metadata onto Sharp SIR. `oauth-token` / `oauth-userinfo` `resolveDefaultTenant` now **ignores inactive metadata tenants**, prefers an active role tenant, and self-heals metadata. Country is a business attribute (office / team / listing country), not a separate SSO tenant.

Apps load `sso_role_configurations` filtered by JWT/`AuthContext` `tenantId` — a user stuck on an inactive country stub gets **no page grants** even when their role has correct Sharp SIR configs (this is what blocked Area Manager access for users with Hungary metadata).

## CRUD Permission Strings

Format: any combination of characters `c`, `r`, `u`, `d`.

| Value | Meaning | Typical Use |
|-------|---------|-------------|
| `r` | Read only | View-only roles, reports |
| `cr` | Create + Read | Data entry, content creators |
| `ru` | Read + Update | Editors, reviewers |
| `crud` | Full access | Managers, admins |
| `rud` | Read + Update + Delete | Moderators |

**In RLS policies**: `(SELECT get_crud()) LIKE '%r%'` checks for read permission.

**In app hooks**: `useActiveRole()` returns `canCreate`, `canRead`, `canUpdate`, `canDelete` booleans.

## Roles (23 Predefined)

### Staff Level (scope: self)

| Role Key | Name | CRUD | Description |
|----------|------|------|-------------|
| `broker` | Broker | r | Default role — view own records only |
| `staff` | Staff | ru | Read and update own records |
| `senior_broker` | Senior Broker | ru | Read and update own records |

### Team Level (scope: team)

| Role Key | Name | CRUD | Description |
|----------|------|------|-------------|
| `team_leader` | Team Leader | cru | View and manage team records |
| `sales_manager` | Sales Manager | crud | Full control of sales team records |
| `office_manager` | Office Manager | crud | Full control of office team records |
| `marketing_manager` | Marketing Manager | cru | Manage marketing team records |
| `operations_manager` | Operations Manager | crud | Manage operations team records |
| `hr_manager` | HR Manager | crud | Manage HR team records |
| `it_support` | IT Support | cru | IT support with team visibility |
| `finance_officer` | Finance Officer | cru | Finance team member with team visibility |
| `bu_ceo` | BU CEO | crud | Business unit CEO — manage BU teams |
| `bu_ceo_hr` | BU CEO HR | crud | BU CEO with HR oversight responsibilities |

### Director Level (scope: global)

| Role Key | Name | CRUD | Description |
|----------|------|------|-------------|
| `sales_director` | Sales Director | crud | Global sales oversight across all teams |
| `marketing_director` | Marketing Director | crud | Global marketing oversight across all teams |
| `operations_director` | Operations Director | crud | Global operations oversight |
| `hr_director` | HR Director | crud | Global HR oversight across all teams |
| `finance_director` | Finance Director | crud | Global finance oversight |
| `it_director` | IT Director | crud | Global IT oversight |

### C-Suite Level (scope: global)

| Role Key | Name | CRUD | Description |
|----------|------|------|-------------|
| `coo` | COO | crud | Chief Operating Officer — full operational access |
| `cfo` | CFO | crud | Chief Financial Officer — full financial access |
| `ceo` | CEO | crud | Chief Executive Officer — full access |

### Admin Level (scope: org_admin / system_admin)

| Role Key | Name | Scope | CRUD | Description |
|----------|------|-------|------|-------------|
| `org_admin` | Organization Admin | org_admin | crud | Organization-wide admin with full access |
| `system_admin` | System Admin | system_admin | crud | System administrator with full cross-tenant access |

## JWT Signing — ES256 (Target) + HS256 (Legacy)

> **Goal**: All SSO JWTs should be signed with **ES256 (ECDSA P-256)** asymmetric keys. HS256 (HMAC symmetric) is **deprecated** and retained only for backward compatibility during migration.

### Current State (April 2026)

The `oauth-token` and `switch-role` Edge Functions implement a **hybrid signing strategy**:

| Condition | Algorithm | Key Source | Used By |
|-----------|-----------|-----------|---------|
| App has **no** `jwt_secret_name` (own DB trusts SSO via TPA, or uses SSO PostgREST) | **ES256** | Vault secret `sso_es256_signing_key` (JWK with `kid`) | Apps verifying via the SSO JWKS (Pipeline / Atlas MLS, HRMS, **ITSM**, …) |
| App **has** `jwt_secret_name` (own Supabase project, not yet on TPA) | **HS256** | App-specific secret from vault, or SSO `JWT_SECRET` fallback | Remaining Domain-Specific apps not yet on TPA (e.g. FM, Meeting Hub) |
| ES256 key unavailable in vault (ES256 apps) | **fail closed `503`** | — | No silent HS256 downgrade — see ADR-011 (2026-05-31) |

**Why hybrid**: Each Supabase project's PostgREST only trusts keys registered in that project. The ES256 signing key (`dab1e43f`) is a standby key in the SSO project and is served at the SSO `/auth/v1/.well-known/jwks.json`. An **own-DB app** makes its PostgREST trust SSO ES256 tokens by registering **Supabase Third-Party Auth** against that JWKS + the SSO issuer URL (see [ADR-018](../architecture/decisions/ADR-018.md)) — no key import, no secret sharing. Apps not yet on TPA stay on HS256 (`jwt_secret_name` set), signed with their project's legacy secret.

> **Issuer (2026-05-31)**: SSO tokens set `iss = https://xgubaguglsnokjyudgvc.supabase.co/auth/v1` (was `"matrix-sso"`). Supabase TPA matches the token `iss` to a registered URL issuer, so the bare string could not be used. Nothing verifies the old value — see ADR-018's audit.

### Migration Path to Full ES256

1. **Done**: ES256 key pair generated and stored in SSO vault (`sso_es256_signing_key`)
2. **Done**: ES256 public key imported as standby key in SSO project (`xgubaguglsnokjyudgvc`)
3. **Done**: `oauth-token` / `switch-role` / `switch-tenant` sign ES256 (key cached + retried; **fail-closed `503`** for ES256 apps instead of HS256 downgrade — ADR-011)
4. **Done (2026-05-31)**: SSO mints `iss` = SSO issuer URL; **Third-Party Auth registered on the MLS app DB** (`wckwfbbqiupvallmhqbu`) so Pipeline / Atlas / Matrix MLS verify ES256 natively via PostgREST — [ADR-018](../architecture/decisions/ADR-018.md)
5. **Done (2026-07-02)**: **HRMS migrated to ES256** — TPA registered on the HRMS app DB (`wltuhltnwhudgkkdsvsr`, integration `82baa4cc`) + `jwt_secret_name` cleared, so HRMS mints ES256 and reads `sso_roles` / `sso_role_configurations` on the SSO project natively (fixes Settings > Permissions `PGRST301`). HRMS frontend sends the SSO token to SSO PostgREST via the `postgrestAccessToken` hook (no native token).
6. **Done (2026-06-09 TPA; hardened 2026-08-17)**: **ITSM migrated to ES256** — TPA provisioned on app DB `irjrcskfcyierdbefrpk` (`jwt_secret_name` null). Frontend rejects non-ES256 bearers (guards against sibling-app HS256 overwrite of shared `matrix_sso_*` localStorage). MCP access-token issuer rekeyed from HMAC to ES256 P-256 — [ADR-038](../architecture/decisions/ADR-038.md).
7. **Done (2026-09-07)**: **MSA Hungary migrated to ES256** — TPA had been provisioned on app DB `ykgyzqnuqpwasxvesxva` (integration `4575d23d`) on 2026-08-14, but an `admin-apps` PUT 16 s later restored `jwt_secret_name = 'jwt_secret_msa_hungary'`, so the client kept minting HS256. The app DB accepted those tokens (legacy secret still verifies) while the SSO project rejected every `sso_role_configurations` / `tenants` read with `401 PGRST301`, leaving the app stuck on "Checking permissions". Cleared by migration `20260907103000_msa_hungary_es256.sql`; the frontend also rotates a non-ES256 bearer once per page load.
8. **Next**: Register the same TPA on remaining own-DB app projects (FM, Meeting Hub, …), then drop their `jwt_secret_name` (ES256)
9. **Next**: Promote ES256 to "current" key in all projects, retire HS256 legacy keys
10. **Final**: Remove HS256 signing code from Edge Functions

> **`tpa_status = 'provisioned'` AND `jwt_secret_name IS NOT NULL` is an invalid
> combination.** `provision-tpa` clears `jwt_secret_name` as its last step, but a
> later Console `admin-apps` PUT can write the old value back — the app then mints
> HS256 that its own (TPA-only) DB and the SSO project both reject with
> `PGRST301`, while `oauth-userinfo` still accepts it via the HS256 fallback, so
> login looks healthy and only table reads fail. Audit with:
>
> ```sql
> SELECT client_id, app_title, jwt_secret_name, tpa_status
>   FROM sso_applications
>  WHERE tpa_status = 'provisioned' AND jwt_secret_name IS NOT NULL;
> ```
>
> Known remaining hit: **Matrix HRMS Sandbox 3.0** (`jwt_secret_smhrms_sandbox`,
> app DB `wltuhltnwhudgkkdsvsr`) — still HS256 despite the shared HRMS TPA.

### Token Verification Order (canonical — `_shared/verify-sso-jwt.ts`)

> **2026-07-09 (ADR-011):** every verifying SSO Edge Function delegates to one
> shared helper, `verifySsoJwt()`. Incoming bearer tokens are verified in this
> order:

1. **ES256 via the public JWKS** — `createRemoteJWKSet` against the `sso-jwks`
   endpoint (the **public** key). Canonical path. **Never** verified with the
   private vault key — WebCrypto refuses to verify with a private key.
2. **App-specific HS256** — via `get_vault_secret(app.jwt_secret_name)` (legacy `jwt_secret_name` app tokens)
3. **SSO HS256** — via `JWT_SECRET` env var (legacy SSO tokens)
4. **Opaque lookup** — match raw token string in `sso_access_tokens` (only when the caller passes `allowOpaque`)

The private vault key (`sso_es256_signing_key`) is used **only for signing**
(`oauth-token`, `switch-role`, `switch-tenant`, `mint-delegated-token`).

### ES256 Key Details

| Property | Value |
|----------|-------|
| Algorithm | ES256 (ECDSA with P-256 curve) |
| Key format | JWK (JSON Web Key) with `kid` header |
| Vault secret name | `sso_es256_signing_key` |
| Key operations | `["sign", "verify"]` |
| JWT header | `{ alg: "ES256", kid: "<uuid>", typ: "JWT" }` |

### Why ES256 over HS256

| Factor | HS256 (Symmetric) | ES256 (Asymmetric) |
|--------|-------------------|-------------------|
| Key sharing | Same secret for signing AND verification — must be shared with every PostgREST instance | Private key stays in vault; only public key distributed |
| Supabase native | Not the default since Supabase moved to ES256 | Supabase's default signing algorithm |
| Key rotation | Requires coordinated secret rotation across all services | Public key rotation via JWKS, no secret exposure |
| PostgREST compat | Requires legacy key in "Previously used" status | Native support as standby or current key |
| Security | Shared secret is a single point of compromise | Private key never leaves the vault |

## JWT Claims Structure

The `oauth-token` Edge Function produces this JWT payload, consumed by all Matrix Apps and all RLS policies:

```typescript
{
  sub: string;                     // User UUID (permanent ID across all apps)
  email: string;                   // User email

  // Role & Access
  sso_role: {                      // Active role
    id: string;                    //   Role UUID
    name: string;                  //   "Sales Manager"
  };
  scope: {                         // Access scope
    id: string;                    //   "team"
    name: string;                  //   "Team"
  };
  crud: string;                    // "crud" | "cr" | "r" | etc.

  // Organization & Teams
  uoi: string;                     // Tenant UUID (organization ID)
  organization: {
    id: string;                    // Tenant UUID
    name: string;                  // "Sharp Sotheby's"
  };
  teams: Array<{                   // Team memberships
    id: string;
    name: string;
  }>;
  team_ids: string[];              // Team UUIDs (flat array for RLS)

  // App Access
  allowed_apps: Array<{            // Apps this user can access
    id: string;
    name: string;
  }>;
  available_roles: Array<{         // All roles user can switch to
    uuid: string;
    name: string;
    scope: string;
    is_primary: boolean;
  }>;

  // Flat claims for RLS backward compat
  active_scope: string;            // Flat copy of scope.id for RLS helpers that read ->> 'active_scope'

  // Legacy (backward compat)
  permissions: string[];           // ["app_access", "org_admin"]
  groups: string[];                // Group names
  member_type: string;             // "Broker" | "Staff" | "OfficeManager" | etc.
}
```

## Portal app-tile visibility (`allowed_apps`)

`allowed_apps` is the union of `sso_roles.apps_allowed` across all of a user's assigned roles, resolved live by `oauth-userinfo` (and embedded in the JWT by `oauth-token`). Each entry's `id` is an application's OAuth `client_id`.

**Enforcement point — Agency Portal launcher.** `AppLauncher.tsx` renders a tile only when an app has `show_in_portal=true` **and** its `client_id` is in the signed-in user's `allowed_apps`:

```
visible tiles = (sso_applications WHERE show_in_portal = true) ∩ user.allowed_apps
```

This is a strict intersection with **no admin bypass** — a `system_admin` who lacks an app in `allowed_apps` does not see its tile. Granting/revoking a tile is pure configuration: edit the relevant role's `apps_allowed` (SSO Console → Roles) and the change takes effect on the user's next `oauth-userinfo` fetch (no redeploy).

**Scope of enforcement.** This controls **tile visibility**, not deep-link authorization. `oauth-authorize` still gates the actual app launch on the coarse `rw_*` / `app_access` permissions, so `allowed_apps` is the discoverability/visibility layer rather than a hard per-app launch gate. Apps requiring a hard block must enforce it inside their own `ProtectedRoute` / RLS.

**CORE-exclusive policy.** Eight apps (HRMS, Matrix FM, Management Console, Matrix Stardom, Matrix Comms, Nyx Monitoring, Matrix Analytics 2.0, IT Service & Asset Management / ITSM 2.1) are present only in the `CORE Team` role's `apps_allowed`. Portal and New Client Registration stay in every role. Appointment Reports was removed from all roles on 2026-12-16 (SR000772); the tile is hidden and new reports are rejected in the database. See [app-catalog.md — App Access Control](app-catalog.md#app-access-control-portal-tile-visibility) for the full `client_id` mapping.

**UAT exception (tenant-isolated).** There is no per-tenant/per-user `apps_allowed` override, so granting a CORE-exclusive app to a UAT tenant is done with **dedicated cloned roles**, never by editing a shared production role. The Acme UAT tenant (`025a9ba8-2b99-42a1-b6aa-cc573cbef1b5`) uses tenant-scoped roles (`sso_roles.tenant_id` = Acme, UUIDs `ac000001..ac000020`):

| Domain | Roles (scope) |
|--------|----------------|
| Admin | Organization Admin (`org_admin`), IT Staff (`org_admin`) |
| Sales | Area Manager (`team`), Senior Broker (`self`), Broker (`self`), Sales Director (`team`), Call Centre / Lead Qualifier (`team`), Listing Coordinator (`team`), Marketing Manager (`team`) |
| Executive / Ops | Managing Director (`global`), Operations Manager (`team`) |
| HR | HR Manager (`team`), HR Officer (`team`) |
| Finance | Finance Manager (`team`), Finance Officer (`team`) — FM page config in FM app (not `sso_role_configurations`) |
| ITSM | IT End User / Requester (`self`), Service Desk Agent (`team`), Service Desk Manager (`global`), Asset Manager (`team`), Change Approver (`team`) |

Per-app page/action access for HRMS, ITSM, Qobrix v1.0, and Qobrix RLS is seeded in `sso_role_configurations` (`20260709150000_acme_cross_domain_roles.sql`). **Financial Management (FM)** reachability is via `apps_allowed`; FM uses its own `role_configurations` store. Console disambiguates same-named global vs tenant roles via the **Organization** column. See `matrix-platform-foundation/supabase/sso/migrations/20260702220000_acme_uat_hrms_roles.sql` through `20260709150000_acme_cross_domain_roles.sql`. This keeps the CORE-exclusive policy intact for production Sharp SIR.

## RLS Helper Functions

All functions are `STABLE` with `SET search_path = public` for security and performance. Wrap calls in `(SELECT func())` in RLS policies for initPlan caching.

| Function | Returns | Purpose |
|----------|---------|---------|
| `get_current_tenant_id()` | `uuid` | Tenant UUID from JWT `uoi` claim — used in every RLS policy for tenant isolation |
| `get_active_scope()` | `text` | Scope string from JWT — defaults to `'self'` if missing. |
| `get_crud()` | `text` | CRUD permission string (e.g., `"crud"`, `"cr"`, `"r"`) from JWT. |
| `get_current_user_id()` | `uuid` | SSO User UUID from JWT `sub` claim |
| `get_current_team_ids()` | `uuid[]` | Array of team UUIDs from JWT. |
| `is_sso_admin_v2()` / `is_admin_scope()` | `boolean` | `true` if scope is `org_admin` or `system_admin` |
| `update_updated_at_column()` | trigger | Auto-sets `updated_at = now()` on UPDATE |

### CDL is JWT-only (no `app_metadata` fallback) — ADR-012

> **Updated Apr 2026 (ADR-012):** The Matrix CDL is a **separate
> Supabase project** (`ofzcokolkeejgqfjaszq`) configured with
> **Supabase Third-Party Auth** against the SSO JWKS URL + issuer. CDL
> PostgREST verifies SSO-issued ES256 tokens natively. All CDL RLS
> helpers read claims exclusively from `auth.jwt()` — no
> `auth.users.raw_app_meta_data` fallback, no
> `current_setting('request.jwt.*')` GUC dependency. Keeping the
> helpers JWT-only is what makes the shared CDL schema portable to
> Databricks Lakebase.
>
> Historically (before Apr 2026) the CDL lived inside the SSO project
> and CDL RLS helpers had an `app_metadata` fallback to support the
> "Supabase native token" path. That code is gone on the new CDL
> project. Per-app DBs may still read `app_metadata` if they choose,
> but this is not required and not the recommended pattern.
>
> **SSO-project helpers (`sso_get_active_scope`, `sso_get_crud`,
> `sso_get_current_team_ids`) — JWT-first, `app_metadata` fallback (2026).**
> Unlike the CDL helpers, the SSO project's own helpers retain a
> `raw_app_meta_data` fallback, but they read `request.jwt.claims` **first**
> (`scope.id` / `scope` / `crud` / `team_ids`) and only consult `app_metadata`
> when the claim is absent. Because every token minted by `oauth-token`,
> `switch-role`, and `switch-tenant` now carries those claims, the fallback is
> belt-and-suspenders for legacy/opaque tokens only. Consequently `oauth-token`
> persists `active_scope` / `active_crud` / `active_team_ids` to `app_metadata`
> **asynchronously** (`EdgeRuntime.waitUntil`) off the token-mint critical path —
> a deferred write cannot affect RLS for the freshly-minted token, since the
> helpers resolve those values from the JWT it already carries.

### SQL Implementations

```sql
-- get_current_tenant_id() — reads JWT "uoi" claim
SELECT NULLIF(auth.jwt() ->> 'uoi', '')::uuid;

-- get_active_scope() — JWT-only, defaults to 'self'
SELECT coalesce(
  nullif(auth.jwt() -> 'scope' ->> 'id', ''),
  nullif(auth.jwt() ->> 'scope', ''),
  'self'
);

-- get_crud() — JWT-only, defaults to ''
SELECT coalesce(nullif(auth.jwt() ->> 'crud', ''), '');

-- get_current_user_id() — JWT "sub" claim
SELECT NULLIF(auth.jwt() ->> 'sub', '')::uuid;

-- get_current_team_ids() — JWT "team_ids" array, defaults to {}
SELECT coalesce(
  ARRAY(SELECT (value)::uuid FROM jsonb_array_elements_text(
    coalesce(auth.jwt() -> 'team_ids', '[]'::jsonb)
  )),
  '{}'::uuid[]
);

-- is_sso_admin_v2() — SECURITY DEFINER
SELECT COALESCE(
  (SELECT COALESCE(
    current_setting('request.jwt.claims', true)::json->'scope'->>'id',
    current_setting('request.jwt.claims', true)::json->>'scope'
  ) IN ('system_admin', 'org_admin')),
  false
);

-- is_in_my_teams(target_user_id) — CDL only, SECURITY DEFINER
SELECT EXISTS (
  SELECT 1 FROM sso_user_group_memberships m
  WHERE m.user_id = target_user_id
    AND m.group_id = ANY(get_current_team_ids())
);
```

> **App DB instances** use the simpler JWT-only versions (no `app_metadata` fallback) because they receive the SSO JWT directly via `accessToken` hook.

### Team-Scope Resolution

The `team` scope requires checking whether a record's owner is in the same team as the current user. Two resolver functions exist for different contexts:

| Function | Location | Resolution Method | Used By |
|----------|----------|------------------|---------|
| `is_my_direct_report_v2(target_id)` | App DB | Checks manager-subordinate hierarchy via app's manager table | HRMS (employees) |
| `is_in_my_teams(user_id)` | CDL | Checks shared team membership via `sso_user_group_memberships` | MLS (listings, contacts) |

Apps deploying tables to CDL should use `is_in_my_teams()`. Apps with their own DB should create an app-specific `get_my_record_id_v2()` and `is_my_direct_report_v2()` following the template in `001_sso_helper_functions.sql`.

### ITSM-specific ticket scope (matrix-itsm)

ITSM **diverges** from generic Pattern B for `service_desk_tickets`:

| Scope | Ticket visibility | Cross-tenant |
|-------|-----------------|--------------|
| `self` | Own tickets only (`created_by` or `assigned_to` = JWT `sub`, **or** `created_by_email` = verified JWT `email`) | Active tenant only |
| `team` | Own/assigned/requester-email **or** `requester_team_id` ∈ JWT `team_ids` | Active tenant only |
| `global` / `org_admin` | All tickets in active tenant | Active tenant only |
| `system_admin` | All tickets in **active tenant only** (`uoi`) | **No** cross-tenant read at RLS — use Switch Organization to change `uoi` |

- **`requester_team_id`** is stamped on ticket create from the requester's primary SSO team (`UnifiedTicketForm`).
- **`Broker`** role uses `scope=self`, `crud=cru` — requesters can create/read/update own tickets without global scope.
- UI queries use `scopeRead(query, tenantId)` as defense-in-depth alongside RLS.
- **Requester by email (SR000657, 2026-11-13).** Webhook/chat tickets carry `created_by = 00000000-…`, and changing the requester in the ticket card rewrites only `created_by_name` / `created_by_email`; `sync_ticket_requester_owner` can map an email to an id only through the near-empty ITSM `profiles` table. So `self` / `team` also match `lower(created_by_email) = get_current_user_email()` — the JWT `email` claim, honoured only when `email_verified = true`. `user_can_access_ticket()` (used by every `ticket_*` child table and the `ticket-attachments` bucket) = `user_can_access_ticket_by_role()` (the id/team rule) **or** that email match. Access reached only through the email path never includes internal comments: `ticket_comments` policies add `NOT is_internal OR user_can_access_ticket_by_role(ticket_id)`. `tickets_update` stays id-based; the requester's status flip on reply runs in the `SECURITY DEFINER` trigger `requester_reply_flip_status`.

Migrations: `matrix-itsm/supabase/migrations/20260619130000_p2_ticket_team_tenancy.sql`, `20261113110555_sr000657_requester_email_ticket_access.sql` (rollback: `supabase/rollbacks/20261113_sr000657_requester_email_access_rollback.sql`)

### Qobrix Sales Automation — `global` write-all (app-specific exception)

Canonical Pattern B treats `global` as tenant-wide **read** (writes of others'
rows reserved for `org_admin` / `system_admin`; see golden-principles S1 and
`003_data_model_template.sql`). **Qobrix Sales Automation**
(`matrix-qobrix-sales-automation-rls` / `matrix-sales-automation`,
app DB `ycbwgnihbrqammkgngum` / `rpoeezssicpzexarmwqq`)
**intentionally diverges**: UPDATE/DELETE on owned CRM tables include
`'global'`, so a sales director can mutate any tenant CRM row for oversight.

- **Justification:** sales-director oversight of broker pipeline/contacts/offers.
- **App doc:** `matrix-sales-automation/docs/supabase/app-owned-data.md` (repo `gca-ltd/matrix-sales-automation`)
  (three-toggle source-gating contract + Pattern B divergence).
- **Campaigns** use Pattern C tenant-shared SELECT; **notifications** INSERT
  binds `tenant_id` to JWT `uoi` —
  migration `20260709120000_campaigns_shared_read_and_notifications_tenant_check.sql`.
- **Related:** HRMS also documents app-specific `global` full-CRUD on many
  tables in `docs/data-models/hrms-data-access-matrix.md` — same class of
  exception (app matrix overrides platform default).

### Qobrix / App-DB source gating (v1.0 three toggles)

`matrix-sales-automation` (was `matrix-qobrix-sales-automation-v1-0`) exposes three independent client toggles
(Qobrix avatar menu + Setup). Contract:

| Toggle | OFF | ON |
|---|---|---|
| Write Qobrix | No write reaches Qobrix; **App-DB writes always allowed** (RLS) | Qobrix-sourced rows editable; writes route back to Qobrix |
| Read Qobrix | Non-listing readers App-DB only / empty | Merge Qobrix for everything except properties/projects |
| Read Qobrix Listings | Properties/projects App-DB only | Merge Qobrix listings (independent of Read Qobrix) |

Auth/session and explicit backfill/sync are exempt from the read gates. UI
edit-ability keys off `row_source` via `useCanEdit` / `isEditable(row, writeMode)`.
Canonical detail: `matrix-sales-automation/docs/supabase/app-owned-data.md`.


The CDL instance also has legacy helper functions used by older apps (`matrix-client-connect`, `matrix-meeting-hub`). These are kept for backward compatibility and should NOT be used by new apps:

| Legacy Function | New Equivalent |
|----------------|---------------|
| `get_my_tenant_id()` | `get_current_tenant_id()` (note: `get_my_tenant_id()` has a 4-step fallback and is still used by MLS for compatibility) |
| `is_admin()` / `has_rw_global_permission()` | `(SELECT get_active_scope()) IN ('org_admin', 'system_admin')` for admin ops; `get_crud() LIKE '%u%'` for write checks |
| `can_access_all_tenant_data()` | `get_active_scope() IN ('global', 'org_admin', 'system_admin')` |
| `is_manager_or_above()` | `get_active_scope() IN ('team', 'global', 'org_admin', 'system_admin')` |

## RLS Policy Patterns

From `matrix-apps-template-2-1/supabase/migrations/003_data_model_template.sql` (canonical starter kit; the old `matrix-apps-template` is obsolete):

| Pattern | Use Case | Logic Summary |
|---------|----------|---------------|
| **A** | Reference tables (lookups, types) | Tenant isolation + CRUD check; admin-only write |
| **B** | User-owned records (listings, contacts, deals) | Self: own records; Team: own + direct reports; Global+: all in tenant |
| **C** | Tenant-wide records (shared config, announcements) | All records in tenant for anyone with read access |
| **D** | Admin-only tables (audit, configuration) | Full CRUD restricted to `org_admin` / `system_admin` |
| **E** | System tables (cross-tenant) | Cross-tenant access for `system_admin` only |

### RLS performance rules (INC000757, 2026-12-09)

A policy is reviewed for cost as well as for who sees what. MSA's
`media_select` was correct about visibility but evaluated a per-row `EXISTS`
with `p.id::text` for every photo row; rebuilt set-based with identical
visibility (verified row-for-row: 48,344 photos for a broker, 49,988 for a
Global Admin) it went 20.4 → 10.8 ms (broker) and 37.4 → 11.0 ms (Global Admin)
per 56-id request. Rules:

- Wrap every helper in `(select ...)` — `(select get_current_tenant_id())` — so
  it is evaluated once per statement, not per row (advisor lint
  `auth_rls_initplan`).
- Prefer `col IN (select id from other where <visible>)` to a per-row `EXISTS`
  correlated on the outer row.
- Never cast an indexed key in a policy (`p.id::text = related_id`); cast the
  other side, or store the key in the matching type.
- Index every column the policy filters on.
- Before merging: `get_advisors performance` shows no new lint, and `EXPLAIN
  (ANALYZE)` of the main read runs as `authenticated` with real claims inside a
  rolled-back transaction, before and after, with a visibility-parity check.
  Record both numbers in the migration header.

Checklist: [`data-access-review.md`](data-access-review.md). Supabase:
[RLS performance recommendations](https://supabase.com/docs/guides/database/postgres/row-level-security).

### Pattern B (most common) — scope-aware SELECT

This is the workhorse pattern used for any table where record ownership matters:

```sql
CASE (SELECT get_active_scope())
  WHEN 'system_admin' THEN true
  WHEN 'org_admin'    THEN tenant_id = (SELECT get_current_tenant_id())
  WHEN 'global'       THEN tenant_id = (SELECT get_current_tenant_id())
  WHEN 'team'         THEN tenant_id = (SELECT get_current_tenant_id())
                       AND (owner_id = (SELECT get_my_record_id_v2())
                            OR (SELECT is_my_direct_report_v2(owner_id)))
  WHEN 'self'         THEN tenant_id = (SELECT get_current_tenant_id())
                       AND owner_id = (SELECT get_my_record_id_v2())
  ELSE false
END
```

## `sso_role_configurations` (SSO, canonical)

One table on the SSO project (`xgubaguglsnokjyudgvc`), shared by every Matrix app. It maps an SSO role to the pages and actions that role may use **in one app, in one tenant**. Apps read it with the signed-in SSO token (`useRoleConfig`); they do not keep a copy in the App DB.

`public.role_configurations` is a compatibility view over this table. Write migrations against `sso_role_configurations`.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid PK | Auto-generated |
| `role_id` | **text** | SSO role UUID stored as text. `sso_roles.id` is uuid — join with `role_id = sso_roles.id::text` |
| `app_id` | text | OAuth `client_id` (`hrms`, `itsm`, or a client id such as `Dk4cIY3~…`) |
| `pages` | text[] | Page keys, or `{'*'}` |
| `actions` | text[] | Action keys, or `{'*'}` |
| `tenant_id` | uuid | The organization this grant applies to |
| `created_at` / `updated_at` | timestamptz | |

Unique on `(role_id, app_id, tenant_id)`. Upsert with `ON CONFLICT (role_id, app_id, tenant_id)`.

**Wildcard**: `pages: ['*']` or `actions: ['*']` grants full access.

**No row is not "still loading".** After a successful read:

- `system_admin`, `org_admin`, and `global` with no row for the active role fall back to `['*']` / `['*']`.
- Every other scope (`self`, `team`) falls through to `NO_ACCESS`: empty pages, and `ProtectedRoute` shows "Page Not Available".

A failed or pending read is a different screen ("Couldn't verify your permissions"). See [ADR-045](../architecture/decisions/ADR-045.md) and [new-app-auth-troubleshooting.md](new-app-auth-troubleshooting.md) § 6.

**Retired coarse keys.** Grants stored before 2026-09-16 may still say `home` or `management`. MSA expands those on read (`LEGACY_PAGE_KEY_COVERAGE` in `src/config/pages.ts`) and does not treat the coarse key itself as a page. `home` covers `my-day`, `calendar`, `email`, `follow-ups`, `offers`, `contacts`. It does **not** cover `pipeline` or `listings`. `management` covers `dashboard`, `agents`, `reports`, `lead-campaigns`. New grants should store the granular keys.

## Platform-Standard Page Keys

Apps use `role_configurations.pages` to control which pages each role can access. Apps may add domain-specific keys.

| Category | Keys |
|----------|------|
| **Account** (all apps) | `home`, `profile`, `settings`, `design-showcase` |
| **Real Estate** (CDL-Connected) | `listings`, `listing-detail`, `listing-create`, `listing-edit`, `properties`, `showings`, `open-houses` |
| **CRM** (CDL-Connected) | `contacts`, `contact-detail`, `leads`, `opportunities`, `pipeline`, `deals` |
| **Marketing** | `campaigns`, `analytics`, `reports`, `marketing-dashboard` |
| **Operations** | `team-dashboard`, `team-management`, `calendar`, `tasks` |
| **Admin** | `users`, `roles`, `permissions`, `tenants`, `applications`, `audit-log` |
| **HR** (HRMS) | `directory`, `org-structure`, `personnel`, `onboarding`, `offboarding`, `vacations`, `vacations-admin`, `performance`, `my-performance`, `compensation`, `documents`, `my-documents`, `changes`, `social`, `hr-dashboard` |
| **Finance** | `invoices`, `commissions`, `payments`, `finance-dashboard`, `finance-reports` |

## Platform-Standard Action Keys

| Action Key | Description |
|------------|-------------|
| `create` | Create new records |
| `edit` | Edit existing records |
| `delete` | Delete records |
| `export` | Export data (CSV, PDF) |
| `import` | Bulk data import |
| `approve` | Approve requests/workflows |
| `reject` | Reject requests/workflows |
| `assign` | Assign records to users/teams |
| `archive` | Archive records (soft delete) |

## App-Side Hooks

| Hook | Returns | Usage |
|------|---------|-------|
| `useAuth()` | user, roles, tenant, scope, crud, teams, isLoading | Global auth state |
| `useActiveRole()` | canCreate, canRead, canUpdate, canDelete, scope | Per-action permission checks |
| `useRoleConfig()` | canAccessPage(pageKey), canPerformAction(actionKey), permissionsLoading, permissionsError, retryPermissions | Page/route/action guards — **three-state** (loading / load-failed / denied); see [ADR-045](../architecture/decisions/ADR-045.md) |

### Permission-load contract (ADR-045)

Permission rows are **not** in the JWT. A failed or still-pending
`sso_role_configurations` read must never be treated as a real denial (or, for
legacy `app_permissions` apps, as a silent grant):

1. **Loading** → spinner only while the query is pending **and** there is no cached config.
2. **Load failed** → "Couldn't verify your permissions" with Retry / Sign in again when the query errored **with no cache** and the page is not already granted (admin fallback or cached `pages`); report to SSO `log-permission-failure`. A background refetch failure that leaves cached data in hand must not raise this screen.
3. **Denied** → only after a successful load with the page key absent from `pages`.

A signed-in session with no `tenantId` (apps that gate the query on tenant) is
load-failed, not loading. Query functions throw on missing access token or
PostgREST error (never `return null` / `return true`). Telemetry table:
`sso_permission_load_failures`.

## Role-to-Page Mapping Example (HRMS)

| Role | Scope | Pages | Actions |
|------|-------|-------|---------|
| System Admin | system_admin | `['*']` | `['*']` |
| Organization Admin | org_admin | `['*']` | `['*']` |
| HR Director | global | home, directory, profile, org-structure, onboarding, offboarding, vacations, vacations-admin, performance, compensation, documents, reports, settings | create, edit, delete, export |
| HR Manager | team | home, directory, profile, org-structure, onboarding, offboarding, vacations, vacations-admin, reports | create, edit, delete |
| Sales Director | global | home, directory, profile, org-structure, reports, settings | create, edit, delete, export |
| Broker | self | home, directory, profile | (none) |

## Role-to-Page Mapping Example (Qobrix Sales Automation)

App DB project: `ycbwgnihbrqammkgngum`. Config store: SSO `sso_role_configurations` with `app_id = yeBljGGVpyC96RljEDov8n-td2I52cgX`.

| Role | Scope | Pages | Actions |
|------|-------|-------|---------|
| Organization Admin | org_admin | `['*']` (admin fallback) | `['*']` |
| Managing Director / Sales Director | global/team | `['*']` | `['*']` |
| Area Manager | team | home, management, profile | create, edit, delete, export |
| Operations Manager | team | home, management, profile, properties | export |
| Listing Coordinator / Marketing Manager | team | home, profile, properties | create, edit, export |
| Call Centre / Lead Qualifier | team | home, profile | create, edit |
| Broker / Senior Broker | self | home, profile | create, edit |

This table is **Qobrix RLS** (`yeBljGGV…`). Matrix Sales Automation (`Dk4cIY3~…`, the same product at `/msa/`) stopped using these coarse keys on 2026-09-16. Its sidebar checks one key per page:

| Page key | Sidebar |
|----------|---------|
| `my-day`, `calendar`, `email`, `pipeline`, `follow-ups`, `offers`, `contacts`, `listings` | Agent View |
| `leads`, `lead-campaigns` | Marketing View |
| `dashboard`, `approvals`, `invoices`, `analytics`, `agents`, `reports` | Management View |
| `profile` | Preferences |
| `trash`, `settings` | Administration |
| `build-status`, `sales-methodology` | About — always visible, not gated |

A stored `home` still opens the Agent View pages listed under the retired-key note above, except Pipeline and Listings, which need their own keys. Sharp SIR sales roles on MSA hold `['*']` (see below), so the split does not change what they see.

**Acme Broker / Senior Broker differ by app.** On Qobrix RLS they stay `home, profile` / `create, edit` (the row above). On MSA they hold the granular daily set from `20261005160000`: `my-day`, `calendar`, `email`, `pipeline`, `follow-ups`, `offers`, `contacts`, `listings`, `leads`, `profile`, with `create` / `edit`. Campaigns and Administration stay off for those two roles. Area Manager (`ac000002`) holds that daily set plus Management View (`dashboard`, `approvals`, `invoices`, `analytics`, `agents`, `reports`), with `create` / `edit` / `export`. Organization Admin (`ac000001`) holds `*` / `*`. Both grants are `20261016120000`.

**Section-level page keys (2026-07-09, Qobrix RLS).** The sidebar is split into sections so
managers and individual contributors can be gated separately:

| Page key | Sidebar section / items |
|----------|-------------------------|
| `home` | **Agent Workspace** — My Day, Calendar, Pipeline, Follow-ups, Offers, Contacts, **Listings** (Properties and Projects pages retired 2026-09; bookmarks redirect to `/listings`) |
| `management` | **Management View** — Dashboard, Agents, Reports |
| `trash` | Trash / Restore |
| `properties` | MLS Properties (CDL catalog) |
| `ad-employees` | Employees |
| `design-showcase`, `settings`, `profile` | template / admin / account |

This coarse taxonomy is what **Qobrix RLS** still stores (`yeBljGGVpyC96RljEDov8n-td2I52cgX`). MSA (`Dk4cIY3~VvwYYgFIU.2gCdAfewWb34AZ`) reads the granular keys in the table above; a leftover `home` / `management` grant is expanded, not matched as a page. Only team-managing roles receive `management`; ICs keep Agent Workspace only. Listings catalog visibility is L2 (RLS), not L1 — see [ADR-036](../architecture/decisions/ADR-036.md). Migration: `20260709170000_qobrix_section_page_keys.sql`.

**Sharp SIR production (v1.0 / MSA staging).** Acme UAT keeps the stricter Area Manager
page list above. Sharp SIR sales roles match Broker on MSA
(`Dk4cIY3~VvwYYgFIU.2gCdAfewWb34AZ`): `pages = ['*']`, `actions = ['*']`, and
the client id in `apps_allowed` for Broker, Senior Broker, Area Manager,
Team Leader, Sales Manager, Sales Director, and CORE Team; Call Centre has
`apps_allowed` plus a narrower page set (leads/approvals/analytics). Portal
tile is enabled (`show_in_portal`, `app_url` → `/msa-staging-main/`) via
`20260824110000_msa_staging_main_portal_and_sales_access.sql` (Area Manager
wildcard originally from `20260803120000_sir_area_manager_qobrix_v10_wildcard.sql`).
Team-scope roles without a config row get `NO_ACCESS` in `useRoleConfig` — the
wildcard grant is required for those roles to pass `ProtectedRoute`.

**Sharp SIR MLS Coordinator (2026-11-23).** Role `c11c0001-0000-4000-8000-000000000001`,
tenant `1d306081-79be-42cb-91bc-9f9d5f0fd7dd`, scope `team`, create/read/update,
no delete. Atlas MLS client `jT7o-v2LSKtt9-37QsbOcOBtD8qw.HcV` is its only app.
Pages: Broker View (`home`, `inventory`, `projects`, `developers`,
`listing-requests`, `profile`) plus the MLS Coordinator View
(`listing-requests-queue`, `project-setup`), with the legacy `listings` key kept
for one release. Actions: `developer.create`, `project.create`. Nobody is
assigned yet. Brokers request a developer, a developer contact, a project (and
claim to own it) or another object; the coordinator enters the data. The request
tables live on the MLS App DB. Their select policy uses JWT scope, not the
`listing-requests-queue` page key, because this database cannot read
`sso_role_configurations`. A self-scope broker sees only rows they submitted. A
wider scope can read every request in the tenant through the API; the sidebar
still hides the queue. The Qobrix key holder stays a legacy owner source only.
Migration `20261120190000_sir_mls_coordinator_role.sql` and MLS
`20261123150000_listing_requests.sql`.

**Acme UAT Broker / Senior Broker on MSA** (`ac000003`, `ac000004`, tenant
`025a9ba8-2b99-42a1-b6aa-cc573cbef1b5`). `20260709160000` deleted their MSA
rows because those roles were entitled only to Qobrix RLS; a self-scoped role
with no row is `NO_ACCESS`, which is the "Page Not Available" wall.
`20261005160000_acme_broker_msa_access.sql` puts the client id back on
`apps_allowed` and grants the current granular broker pages
(`my-day`, `calendar`, `email`, `pipeline`, `follow-ups`, `offers`, `contacts`,
`listings`, `leads`, `profile`) with `create` / `edit`. Campaigns and
Administration stay off for brokers. `20261016120000_acme_manager_msa_access.sql`
adds the client id for Area Manager and Organization Admin: the area manager
also receives Management View, and the organisation administrator receives
every page. To try a grant, the signed-in account must hold that Acme role.
Switching the organization to Acme while the active role is still a Sharp SIR
role finds no row — that is the wall, not a missing MSA deploy.

**Team membership is required for management visibility (MSA / Qobrix).** Granting
a role + `apps_allowed` is not enough. JWT `team_ids` is built from
`sso_user_group_memberships` by `oauth-token` / `oauth-userinfo`. New MSA rows are
stamped `owner_team_id = get_primary_team_id()` (= `team_ids[1]`). Team-scoped RLS
(`can_read_scoped_row`) matches `owner_team_id = ANY(team_ids)`. A user with **no**
group membership stamps `owner_team_id = NULL`, and Team Leaders / Area Managers /
Sales Managers never see those rows — with no error.

**One group per broker; managers may cover one or many offices.** `resolveTeams`
returns memberships unordered, so a Broker in two groups gets a nondeterministic
primary team across sessions. Brokers / Senior Brokers must belong to **exactly
one** SSO group. Managers (team scope) may belong to many when they truly oversee
multiple offices (`= ANY(team_ids)`).

**Cyprus Sotheby's offices (ground-truth roster, 32 people).** Three offices, each
with one regional Area Manager lead. SSO groups (migration
`20260824130000_cy_roster_office_group_align.sql`):

| Office | Headcount | Lead (Area Manager) | SSO group |
|--------|----------:|---------------------|-----------|
| Paphos (Pafos) | 14 | Iness Karayianni | `CSIR Sales Paphos` (`cb453422-…`) |
| Limassol | 11 | Olga Khokhlova (AD: Olga McKibben) | `CSIR Sales Limassol` (`5b3996a5-…`) |
| Larnaca | 7 | Liza Kazares (AD: Liza Kazarez; CRM: Liza Kucere) | `CSIR Sales Larnaca` (`f85fb092-…`) |

Each roster member is in **exactly one** of those three groups (not the coarse
`CSIR Sales` bucket). Each lead's `team_ids` is only their own office, so
team-scoped RLS keeps Paphos / Limassol / Larnaca pipelines separate. Olga was
granted Area Manager (primary) + Broker to match Iness / Liza.

Two Paphos roster members are still AD-only (no `auth.users` yet) and must be
assigned to `CSIR Sales Paphos` after first SSO login: Alexand Siomin
(`siomin@` / `asiomin2@`) and Lilia Chrysostomou (`lchrysostomou@`) — see
`~/tmp/cy_roster_missing_auth_20260824.md`.

The coarse **CSIR Sales** group (`4d2bdfe9-…`) remains for non-roster Cyprus
accounts (shared mailboxes, back-office, etc.). Do **not** infer CY office
coverage from the Sharp SIR `Sales Manager` role alone — e.g. Elena Nedvetskaya
(`enedvetskaya@…`) is AD **Chief People Officer** / HR and belongs only in
`CORE HR` (fix: `20260824131000_remove_cpo_csir_sales_groups.sql`). HSIR /
RUSIR office groups are unchanged
(`20260824123000_msa_staging_team_membership_backfill.sql`).

Area Manager stays at scope `team` (not `global`), so Hungary/Kazakhstan leads stay
out of a CY manager's view unless that manager is also in the matching HSIR/Kaz
group. Dual-role users (Broker + Area Manager) switch via the avatar RoleSwitcher;
`oauth-token` honours `user_metadata.active_role_id` on both code exchange and
refresh so the chosen role survives re-login. With a single office group, the
`owner_team_id` stamp is stable when they act as Broker.

## Role-to-Page Mapping Example (ITSM)

App DB project: `irjrcskfcyierdbefrpk`. Config store: SSO `sso_role_configurations` with `app_id = itsm` (same shared model as HRMS / Qobrix; migrated from app-local `app_permissions` on 2026-07-09).

| Role archetype | Scope | Pages |
|----------------|-------|-------|
| Requester (Broker, Senior Broker) | self | dashboard, sd-catalog, kb, myrequests, sd-my-assets |
| Agent (Area Manager) | team | above + sd-my-queue, sd-team-queue, sd-approvals, sd-analytics |
| Organization Admin | org_admin | `['*']` (admin fallback) |

Ticket visibility is L2: self sees own tickets; team sees own/assigned + `requester_team_id ∈ team_ids`. See [tenant-role-configuration.md](tenant-role-configuration.md).

## How-To Guides

### Add a New Role

1. Insert into `sso_roles` via SSO Console or `admin-roles` Edge Function
2. Assign to users via `sso_user_role_assignments` (`user_role_assignments` is a view of it)
3. Configure page/action access in SSO `sso_role_configurations` for that role, app, and tenant

### Add a New Page Key

1. Add the page key to the app's `RoleConfigPanel.tsx` → `PAGE_GROUPS` array
2. Add matching `pageKey` to sidebar items in `AppSidebar.tsx`
3. Add `requiredPage` to the route's `ProtectedRoute` wrapper
4. Configure which roles see this page in SSO `sso_role_configurations`

### Add a New Action Key

1. Add the action key to the app's `RoleConfigPanel.tsx` → `ALL_ACTIONS` array
2. Use `canPerformAction('action-key')` in component logic
3. Configure which roles can perform this action in SSO `sso_role_configurations`

## Delegated minting for chat agents (ADR-032)

> **ITSM caller removed 2026-11-23.** The ITSM edge MCP no longer calls
> `mint-delegated-token`. The function stays available for any other caller.
> The paragraph below describes the retired ITSM chat-identity binding.

SSO is the **sole identity authority** — apps never store user credentials
(passwords, refresh tokens). For the ITSM MCP chat-identity binding, the
chat agent acts for a chat user **without holding any token**: the MCP calls
the SSO `mint-delegated-token` EF (service credential only) to mint a
**short-lived ES256 JWT per request** against a **revocable delegation grant**
(`sso_delegation_grants`), and runs tools through a per-user RLS-bound PostgREST
client (Third-Party Auth). No user credential is duplicated into the app; access
ends on grant revoke or 90-day inactivity. Agents authenticate with **OAuth 2.1
authorization-code + PKCE** (HubSpot-style): each agent is its own client with its
own `client_id` + `client_secret` + redirect URL(s); the operator
authorizes once in a browser via SSO, and the connector exchanges the code (PKCE +
client secret) at `mcp-oauth/token` for a 1h MCP access token + 30d refresh token.
The secret is kept as a **SHA-256 hash** (token-endpoint verification) **and**
AES-256-GCM-**encrypted at rest** (`client_secret_enc`) so an admin can **re-Show**
it from Settings → MCP → Agents → Manage; the encryption key (`MCP_SECRET_ENC_KEY`)
lives only in the `mcp-admin` EF env, and every reveal is **admin-only and audited**.
The signing key (`app_settings.mcp.jwt_secret`) is **server-only** — it signs
issued access tokens and is never a bearer, so a leaked signing key cannot be
replayed as an agent credential, and a leaked agent secret is rotated or the agent
permanently **deleted** **per-agent** (blast radius unchanged). Least privilege is
enforced by **tool tiering**: *public* tools (`whoami`, `tool_guidance`, `search_kb`, `get_article`,
`create_ticket`) need only the agent access token and run leak-safe (KB published-only,
write-only ticket creation), while *private* tools require a verified **1:1**
identity and a linked SSO account — Telegram/WhatsApp/Teams via platform id +
linkage; **web** via `X-Chat-User-Bearer` (SSO access token verified on every
request). Group chats and unidentified users are public-only and get a
`private_requires_dm` nudge (`no_verified_session` for web). **Step-up consent** still gates
ticket close/resolve via `update_ticket`. Binding assurance is per-platform:
Teams auto-binds (`aadObjectId` = `azure_oid`, high), Telegram/WhatsApp require a
one-time interactive login (interactive), web auto-binds via SSO bearer (interactive). See
[ADR-032](../architecture/decisions/ADR-032.md).

## OAuth 2.1 + PKCE posture

All Matrix Apps are **public OAuth clients** and authenticate with OAuth 2.1 +
PKCE (`code_challenge` S256). The `code_verifier` is the client-side defense
against authorization-code interception.

**Server-managed PKCE (opt-in per app — [ADR-019](../architecture/decisions/ADR-019.md)).**
Apps flagged `sso_applications.server_managed_pkce = true` exchange the
authorization code **without** a client `code_verifier`. This is required for
first-party apps that must log in inside **storage-stripping embedded browsers**
(e.g. the Cursor in-IDE webview), which drop `sessionStorage` *and* `localStorage`
across the cross-origin OAuth redirect and therefore cannot carry a verifier.

For opted-in apps the client-side PKCE code-interception protection is replaced by
the server-side protections that remain on `oauth-token`: **single-use** codes,
**short TTL** (10 min), strict **`redirect_uri` allowlist** match, **`client_id`
binding** (enforced in `oauth-token` as of 2026-06-01 — previously documented here
but not implemented; a spec/impl drift now closed), and a valid authenticated
**SSO session**.

The client-side CSRF `state` check, however, is **not** replaced by an equivalent
server-side `state` check: a sound `state` defense needs a client-held secret that
the storage-stripping webview cannot keep, so a server-side comparison of the
URL-supplied `state` would be a placebo. The loss is therefore an **accepted
residual risk for first-party public clients**, bounded by the bindings above plus
the authorize-step app-access gate (the attacker must be an *authorized* SSO user)
and an all-authenticated-employee population. The durable fix is the
[ADR-017](../architecture/decisions/ADR-017.md) BFF / HttpOnly-cookie direction.
This is the confidential-client/BFF posture for first-party clients only; the flag
defaults `false` and MUST stay `false` for any third-party / lower-trust client,
which keeps full client-side PKCE.

The app-side single-use guard in `AuthCallback.tsx` is **belt-and-suspenders**: the
SSO server's single-use enforcement is authoritative, and the client marks a code
"used" only **after a terminal outcome** (success or terminal failure), never before
the exchange. Burning pre-flight previously poisoned benign React remounts with a
false "this sign-in link has already been used" error.

**Bounded authorization-code replay window (2026-06-01 — [ADR-019](../architecture/decisions/ADR-019.md)).**
Strict single-use still broke fresh login in browsers that *reload* the callback and
**cancel** the winning exchange before its response is read (the Lovable preview's
`callback_lovable_sha` reload storm; React StrictMode / prefetch double-submits) —
the code is spent server-side but the tokens die with the torn-down fetch. `oauth-token`
now grants a **bounded same-client replay window** (`REPLAY_WINDOW_MS = 60_000`): on
first consumption it records `consumed_at` and caches the issued access + refresh token
on the code row, and a re-presentation of the **same** code by the **same** `client_id`
+ `redirect_uri` within the window **re-delivers the identical tokens** (no new session,
no refresh-token rotation, no new credential). All bindings above are still enforced on
the replay path; outside the window the code is fully spent and the cached tokens are
nulled (`sso_clear_expired_authcode_tokens()`). This is a bounded (≤60 s),
security-reviewed relaxation of strict single-use, risk-equivalent to the code's own
in-transit value extended by the window. Consumption is also now recorded **after** a
successful mint, so a transient signing/storage error no longer burns the code.

**Identity claims in the access token / PII-at-rest (2026).** To eliminate the
post-login `oauth-userinfo` round-trip, the `oauth-token` JWT now embeds identity
claims (`email`, `email_verified`, `name`, `picture`) alongside the role/scope
claims it already carried. Since apps persist the access token in `localStorage`,
this marginally increases PII-at-rest. **No new control is weakened**: the same
token already exposed role, tenant, team, and permission claims, and the exposure is
bounded by the *same* XSS threat already accepted under
[ADR-017](../architecture/decisions/ADR-017.md). The durable mitigation is the
same BFF / HttpOnly-cookie direction below.

**BFF intentionally deferred.** This change set (JWT enrichment + login-path
simplification) deliberately does **not** adopt the BFF / HttpOnly-cookie posture of
[ADR-017](../architecture/decisions/ADR-017.md). BFF is the only step that would
*raise* the security posture (removing tokens from `localStorage` entirely) and it
remains the tracked future security-upgrade initiative — it is out of scope here,
which keeps this change "same security level, faster + simpler."

## Anti-pattern: a service-harvested cache on a user read path

**Rule.** A table populated under a service account or a shared upstream login
carries the **harvester's** visibility, not the caller's. It may only be served to
viewers whose scope already entitles them to everything (`global`, `org_admin`,
`system_admin`). Restricted viewers (`self`, `team`) must read the authoritative
source **as themselves**. An MCP server on this path (ADR-058, MSA) holds no service-role key, keys its cache by user, and reads only RLS-protected tables — never `SECURITY DEFINER` functions or edge functions. The app's MCP contract records those policies so a later schema change cannot silently widen the read.

This applies to any read path where the upstream system owns the ACL — a mirror of
a third-party CRM, a denormalised cache, a materialised view, or a pre-joined
"fast path" table. `service_role`-only + RLS-enabled-with-no-policies protects the
table from the *anon/authenticated* client, but says nothing about an Edge Function
that reads it with the service key and returns the rows to whoever called.

**Matrix MLS `inventory_items` (2026-10-24).** User-facing inventory RPCs read a
trigger-maintained table derived 1:1 from `listings` / `developments`, whose SELECT
RLS is tenant-only (same as today). This is **not** harvested under a narrower or
broader identity — each row is recomputed from the authoritative source on write.
If `listings` ever gains per-user (`self` / `team`) visibility, `inventory_items`
must be redesigned in the same migration.

**Matrix MLS client contacts (ADR-002, 2026-10-26).** Client contact PII is **not**
stored in MLS. The loader scrubs nested contact objects to `{id, ref, kind}`; the
record UI reads seller/client details from MSA (`listing_seller_contacts`, `contacts`)
via `msaDb` under the user's SSO token. `qobrix-read` exposes `canSeeClientPii`
(admin or global/org/system scope) for live `contact` lookup and client name
resolution; developer category lookup is open to all authenticated users.
Developer companies and staff are
tenant-wide business data in `developers` / `developer_contacts`. CRM mirrors
(`qobrix_opportunities`, …) are admin-only via `qobrix_mirror_admin_visible()`.

**Datacore scores (ADR-057).** `datacore-score-api` does not list leads. A server caller posts keys it already holds and receives only `subject_key, p, algo, model_version_id, as_of` for those keys (at most 200). The bearer stays on the server. An MSA server function may call it after its own user-scoped read and decorate those rows. The MSA MCP server (ADR-058) does not call this function.

**How it ships undetected.** Where the permission guarantee is carried by the
*transport* — a per-user token on a live upstream call — replacing the transport
with a shared cache removes the guarantee while **deleting no permission code**.
The diff reads as a pure performance change and review passes.

MSA, 2026-08-28 → 2026-08-31: the Leads list was repointed from a live per-user
Qobrix read to `qobrix_opportunity_mirror` (harvested every 5 min by one shared
Qobrix account). Any Broker (`self` scope) could then read **45,901 opportunities
across 66 owners, 45,778 of them carrying a client phone or email**. It also
silently reverted an earlier deliberate fix that had removed an MSA-side
`owner==CURRENT_USER` filter, because that filter *under*-shows rows to users with
legitimate team or delegated access — the upstream ACL is richer than any flag MSA
can reconstruct.

**MSA status (2026-09-02).** [ADR-051](../architecture/decisions/ADR-051.md)
supersedes the ADR-050 App-DB-only **list** read: Leads and Pipeline lists call
live Qobrix under the caller's token for all scopes; the mirror stays dropped.
App DB remains the write/copy overlay. The historical incident and the controls
below remain the platform template for **any other** service-harvested cache.

**MSA merge contract (ADR-052).** On per-user-isolated surfaces the App DB may
decorate or correct a row the caller's own Qobrix read returned, and may
introduce only app-authored rows (`external_qobrix_id IS NULL`). It must never
re-introduce a Qobrix-sourced row the caller did not see — including via a
"local-only" board leg or additive aggregates. See
[ADR-052](../architecture/decisions/ADR-052.md).

**MSA materialised board mode (ADR-054).** When the broker opts to hide
Qobrix-only deals, `qobrix-pipeline` pages App-DB `opportunities` under a
**required** viewer-scope predicate (`fetchMaterializedOpportunities`). That
set includes promoted Qobrix copies the viewer owns — still a privileged
cache relative to live Qobrix ACLs — so the helper must not compile without
`viewer`, and restricted scopes filter on `x_assigned_user_id` /
`owner_team_id`. See [ADR-054](../architecture/decisions/ADR-054.md).

### Deliberate cross-broker disclosure: listing shortlist membership

MSA's listing detail may answer one tenant-wide coordination question that normal
`collections` RLS cannot answer for a `self` broker: **who already added this listing to a
client shortlist?** [ADR-056](../architecture/decisions/ADR-056.md) permits this only through
`list_listing_shortlist_shares`, a narrow `SECURITY DEFINER` RPC over authoritative rows.
It is not a precedent for client-side collection access or a harvested cache.

The RPC derives tenant, actor, CRUD, and active scope from the JWT; requires the caller to
pass that viewer scope explicitly; rejects a mismatch; and first proves that the caller may
read the requested listing under the normal `properties_select` privacy policy. Result rows are limited to broker
display name, client first/last name, and date added. The thin Edge Function never uses
`service_role`, allow-lists those result keys, and emits a `pii_masked_fields` counter on
every request. Any non-zero counter is a contract breach. Email, phone, contact IDs,
collection IDs, notes, budgets, and snapshots must never enter this response.

**Required controls** (all three — docs alone did not hold) when a privileged
cache still exists:

1. **Type-level.** Make the viewer scope a **required** parameter of the cache
   query helper, and throw for restricted callers. Omitting it must be a compile
   error, not a review comment.
2. **Guardrail in CI.** Static check that every call site passes it
   (historical MSA: `scripts/check_mirror_viewer_scope.mjs`).
3. **Fail-safe + signal.** Strip PII from rows the viewer does not own on
   restricted paths, and **count** the maskings. A non-zero counter means the
   upstream is not filtering per user and only the fail-safe is holding —
   escalate rather than silence it.

Also report which path served the response (`source: 'upstream' | 'mirror'`) so
the guarantee is observable in UAT rather than inferred.

Contract for MSA after cutover: [ADR-050](../architecture/decisions/ADR-050.md).
Historical D3c/D3d wording lives under
[ADR-044](../architecture/decisions/ADR-044.md). Performance framing:
[`performance.md`](performance.md) § "Safety properties carried by transport".

## Anti-pattern: unique key vs per-agent visibility

A tenant-global unique key on an upstream id (`(tenant_id, external_qobrix_id)`)
combined with **owner-scoped** SELECT RLS creates a silent trap: agent B
legitimately authorised upstream cannot INSERT a second copy of a contact or
deal that agent A already holds, and the `23505` error itself leaks that
another agent owns the row — while B still cannot SELECT it.

**Required shape.** One shared row per upstream id; a second authorised agent's
write raises a **claim** (`mirror_claim_state = 'pending'`, …) via a
`SECURITY DEFINER` admission RPC so B gains read immediately, and an admin
adjudicates *ownership*. Do not invent per-agent duplicate rows or drop the
unique key.

## Anti-pattern: `created_by` as an accidental permanent grant

INSERT policies that force `created_by = get_current_user_id()` look like
provenance hygiene. On a **caller-harvested** cache they are a privilege
escalation: whoever first refreshes a colleague's row keeps durable MSA read
via the creator branch of `can_read_scoped_row`, even after their upstream
visibility narrows. Same leak class as a service-harvested mirror, with a
person as harvester (especially call-centre / team-lead roles with broad
upstream visibility and restricted MSA scope).

**Required shape.** Cache/admission writes set `created_by` to the **resolved
owner** (via the identity map), never the refresher. Prefer a single
`SECURITY DEFINER` write path; block direct client INSERTs on those tables.
See [ADR-050](../architecture/decisions/ADR-050.md) D4.

## Security Hardening Backlog

> Tracked findings from Supabase security linter and platform audit (April 2026).
> Items are ordered by priority. Resolve before promoting ES256 to "current" key.

### Immediate (Security)

| # | Finding | Severity | Detail | Remediation |
|---|---------|----------|--------|-------------|
| S1 | **CDL multi-tenancy on `public.properties` / `properties_published` / `property_media`** | HIGH | The canonical listing tables are not tenant-scoped today (single CDL-wide dataset keyed by `source_id`). Multi-tenant scoping for distinct tenants pulling distinct MLS feeds is an open item. | Decide between (a) adding `tenant_id` to `properties`/`property_media` and tenant-scoped RLS, or (b) keeping `source_id` as the tenancy key and enforcing per-tenant `source_id` allow-lists at the EF layer. Resolve before more than one tenant ingests via `mls-sync`. (The MLS Sync control plane — `mls_settings`, `mls_sync_jobs`, `mls_sync_state`, `mls_orchestrator_runs` — is already per-tenant.) |
| ~~S2~~ | ~~**4 SECURITY DEFINER views on SSO tables**~~ | RESOLVED (2026-08-25) | Compatibility views (`tenants`, `user_role_assignments`, `role_configurations`, `app_permissions`) ran as owner and skipped caller RLS. | `20260825153000_s2_views_security_invoker.sql`: `ALTER VIEW … SET (security_invoker = true)`. Advisors ERROR `security_definer_view` cleared (SSO 0 ERROR). Login/OAuth EFs remain `service_role`. |
| S3 | **`app_settings` allows anonymous INSERT/UPDATE** | RESOLVED (2026-08-19) | Wave 2C (`20260819163000_sso_wave2c_anon_revoke_business.sql`): `REVOKE ALL … FROM anon` on all SSO public tables; `app_settings` policies now `TO authenticated` only. Browser apps already executed as `authz_role=authenticated`. |
| S4 | **Leaked password protection disabled** | MEDIUM | Supabase Auth's HaveIBeenPwned integration is off. Confirmed still off (`password_hibp_enabled=false`) on all 18 reachable standing-contour projects in **2026-11-17** (same set on 2026-10-27, 2026-09-29, and on SSO, CY website, CDL, and HU Storefront in 2026-08-25, 2026-09-01, 2026-09-15, 2026-09-16). Anonymous sign-ins were also off on all 18. | Enable in Dashboard → Auth → Security → "Leaked password protection". |
| ~~S5~~ | ~~**`sso_scope_levels` RLS disabled**~~ | RESOLVED (2026-08-19) | Migration `20260819151000_sso_enable_rls_category_b.sql`: RLS enabled + `sso_scope_levels_authed_read` (authenticated SELECT). EFs continue via `service_role`. |
| S6 | **TRUNCATE on MSA Hungary (HRMS portion closed)** | HIGH | **HRMS RESOLVED 2026-09-01** (holds **2026-11-17**, full SQL). MSA Hungary re-measured **2026-11-17**: still **66/66**. Deferred while the app is in active testing. Other projects: see **S10**. | Apply Wave 2F on MSA Hungary after test freeze; remaining S10 projects separately. See [security-audits/2026-11-17.md](security-audits/2026-11-17.md). |
| ~~S7~~ | ~~**Comms: RLS disabled on operational tables**~~ | RESOLVED (2026-08-25) | Migration `matrix-comms/supabase/migrations/20260825140000_s7_rls_ops_tables.sql`. Remaining Comms ERROR is `conversations_enriched` SECURITY DEFINER view — deferred; still the only ERROR on **2026-11-17**. |
| S8 | **CY Web Site: anon EXECUTE on admin SECURITY DEFINER RPCs** | HIGH | Anon can call `update_user_role`, `remove_user_role`, `update_user_permission`, `handle_new_user_admin`, etc. via `/rest/v1/rpc/…`. Re-measured **2026-11-17**: still **16** anon SECDEF EXECUTE (0 ERROR / 34 WARN). | `REVOKE EXECUTE … FROM PUBLIC, anon` (and tighten `authenticated` where needed); leave only intentional public RPCs. Proposed migration in audit `proposed/s8_cy_website_revoke_admin_rpc.sql`. |
| ~~S9~~ | ~~**CDL anon DML grants remain on ~30 tables**~~ | RESOLVED (2026-08-25) | Migration `matrix-platform-foundation/supabase/cdl/migrations/20260825142000_s9_anon_revoke_dml.sql`. Holds in **2026-09-01**, **2026-09-15**, **2026-09-16**, and **2026-10-27** (0 anon DML; 0 anon SECDEF EXECUTE). |
| S10 | **Wave 2F TRUNCATE drift (remaining standing-contour projects)** | HIGH | Audit **2026-11-17** (full SQL): lead-generator **25** (was 24 on 2026-10-27), Vacations **17**, Comms **17**, FM **11**, Analytics+Stardom **50**. The new lead-generator table is `contacts_archive_dmitrii` (103 rows; name, profile URL, headline, company, raw profile). RLS is on and the only policy is `service_role`. Anon has TRUNCATE and not SELECT. `schema_migrations` did not move, so the table was created outside the migration history. HU + Career Connect TRUNCATE hold. Atlas MLS is **S23** (56). | Per-project Wave 2F after owners agree. Template: audit `proposed/s10_wave2f_template.sql`. Lead-generator slice proposed in the 2026-11-17 collector `proposed/s10_lead_truncate.sql` (not applied). |
| ~~S11~~ | ~~**MSA CY: SECURITY DEFINER view `opportunity_field_mismatches`**~~ | RESOLVED (2026-10-27) | Advisor `security_definer_view` is **0** (was the only ERROR on 2026-09-29). The view has `security_invoker=true`. WARN grew 194 → **302** for unrelated new functions and tables. | — |
| S12 | **Pipeline 2.0: anon DML on 9 CRM tables** | MEDIUM | TRUNCATE fixed 2026-08-25 but anon INSERT/UPDATE/DELETE remain. Re-measured **2026-11-17**: still **27** privileges on `activities`, `broker_compensation`, `commission_estimate`, `commission_rule`, `cost_rate_card`, `deal_cost_event`, `opportunity`, `opportunity_link`, `role_configurations`. Deferred. | Wave 2 anon DML revoke (S9 pattern). |
| ~~S13~~ | ~~**SSO: anon DML on `sso_permission_load_failures`**~~ | RESOLVED (2026-09-01) | Holds **2026-09-15** / **2026-09-16** (0 anon DML). | `20260901122000_sso_anon_hygiene.sql`. |
| ~~S14~~ | ~~**HU Storefront: anon write hole on admin tables**~~ | RESOLVED (2026-09-01) | Holds **2026-09-15** / **2026-09-16**. Prod `sothebys-realty.hu` since 2026-09-09. | `20260901124000_s14_hu_anon_write_hole.sql`. |
| S15 | **HU Storefront: anon can UPDATE any `shared_collections` row** | HIGH | Policy `Anyone can update view count` is `UPDATE … USING (true) WITH CHECK (true)` for role `public`, and `anon` retains UPDATE. Still open **2026-11-17**. | Move counter behind SECDEF RPC / column-scoped policy; revoke anon UPDATE. |
| ~~S16~~ | ~~**HU Storefront: default privileges grant anon write on future tables**~~ | RESOLVED (2026-09-16) | Holds **2026-10-27**: `postgres` table default ACL is `anon=rxtm`. Existing form grants unchanged. | `gca-ltd/matrix-storefront-2.0-hungary` migration `20260916140000_s18_s16_conversion_sync_log.sql`. |
| S17 | **HU Storefront: any authenticated user can forge `audit_log` rows** | MEDIUM | Policy `Service role can insert audit logs` still `{public}` / `WITH CHECK (true)`. Open **2026-11-17**. | Scope policy to `service_role`; revoke authenticated INSERT once confirmed no client writes. |
| ~~S18~~ | ~~**HU Storefront (prod): `conversion_sync_log` RLS off + anon DML**~~ | RESOLVED (2026-09-16) | Holds **2026-10-27**: RLS is on, the table is gone from anon DML, anon GET returns **401** / `42501`. | Same migration as S16. Rollback: `supabase/rollback/20260916140000_s18_s16_conversion_sync_log.sql`. |
| S19 | **HRMS: anon can execute SECURITY DEFINER org-sync mutators** | HIGH | Confirmed still open **2026-11-17** (18 anon SECDEF; the same 4 mutators, `anon` EXECUTE, none reference `auth.uid()` or `auth.jwt()`). Table grants hold (0 anon DML, 0 TRUNCATE). | `REVOKE EXECUTE … FROM PUBLIC, anon` on the mutators. |
| S20 | **HU Storefront: anon can run `cleanup_observability_events()`** | HIGH | Still open **2026-11-17**. SECURITY DEFINER, `anon` EXECUTE, deletes old `system_events` and `email_events` with no auth check. Anon SECDEF 20 → **24**. The new unauthenticated read is **S25**. `get_fx_rate` and `get_partner_translations` are granted to anon on purpose. `is_my_partner_listing` checks `auth.uid()`. Sibling `set_system_event_status` checks `has_elevated_access(auth.uid())` and stays WARN. | `REVOKE EXECUTE ON FUNCTION public.cleanup_observability_events() FROM PUBLIC, anon, authenticated`. Proposal only — not applied. |
| S21 | **SSO: `register-app` no longer requires a gateway JWT** | HIGH | Still open **2026-11-17**. `verify_jwt` remains false (version 11, ACTIVE). The function inserts `sso_applications` and returns `client_secret` with no in-code auth check. No commit since 2026-10-27 touched it. | Restore gateway JWT verification, or require an admin check before insert. |
| S22 | **MSA CY: anon DML moved off invoices onto contracts and new tables** | MEDIUM | **2026-11-17**: privileges 81 → **99**. `contracts` policies require `get_current_user_id()` and a tenant. Tables with RLS and no policy stay default-deny. An anon read was not shown. | `REVOKE` the anon privileges. Proposal only — not applied. The unauthenticated assignee backfill is **S24**. The new share mutator is **S26**. |
| S23 | **Atlas MLS: anon TRUNCATE and unauthenticated inventory writers** | HIGH | Re-measured **2026-11-17**: 79 WARN, anon TRUNCATE **56** (authenticated **64**), anon DML **221**. The ten writers from 2026-10-27 are still anon-executable. New table `unit_installments` (migration `20261028110000`) has RLS and authenticated policies, and anon TRUNCATE from default privileges. `developer_has_valid_contact(uuid)` is a new anon SECURITY DEFINER boolean and does not return the contact. Latest migration `20261030141809`. | `REVOKE EXECUTE` on the ten writers from `PUBLIC, anon, authenticated`, `REVOKE EXECUTE` on `developer_has_valid_contact(uuid)` from `anon` only, and `REVOKE TRUNCATE` on the 56 tables. Proposal only — collector `proposed/s23_atlas_revoke.sql`, not applied. See [security-audits/2026-11-17.md](security-audits/2026-11-17.md). |
| S24 | **MSA CY: anon can backfill opportunity assignees** | HIGH | Still open **2026-11-17**. `backfill_opportunity_assignees_from_qobrix_map(uuid)` is SECURITY DEFINER, `anon` EXECUTE, and updates `opportunities.x_assigned_user_id` for the tenant id argument. The body rejects a null argument and does not check the caller. | `REVOKE EXECUTE ON FUNCTION public.backfill_opportunity_assignees_from_qobrix_map(uuid) FROM PUBLIC, anon, authenticated`. Proposal only — not applied. |
| S25 | **HU Storefront: anon can read unstripped partner listing text** | HIGH | New **2026-11-17**. `partner_translation_queue(text[], int)` is SECURITY DEFINER and returns `title_en` and `description_en` for up to 100 visible listings. Migration `20261029170000_partner_translations.sql` revokes `PUBLIC` and grants `service_role` only. Default privileges left anon EXECUTE, so `REVOKE FROM PUBLIC` did not remove the anon grant. The site strips phone, email, and links before translation; this function returns the text before that strip. `is_my_partner_listing(uuid)` has the same leftover anon grant and checks `auth.uid()`. | `REVOKE EXECUTE ON FUNCTION public.partner_translation_queue(text[], int) FROM anon` (and from `authenticated` unless a signed-in caller needs it). Same revoke from `anon` on `is_my_partner_listing(uuid)`. Proposal only — not applied. |
| S26 | **MSA CY: anon can rekey a public share** | MEDIUM | New **2026-11-17**. `share_rekey_items(uuid)` is SECURITY DEFINER, anon EXECUTE, and does not check the caller. It rewrites `item_key` on that share's events and reactions. `share_item_identity(uuid, text)` returns kind, entity id, and label, and looks through other shares of the same tenant when the key is not on the given share. Share ids are in the public link. Migration `20261111120000_share_events_remember_the_listing.sql`. | `REVOKE EXECUTE` on both from `PUBLIC, anon`. Add a caller check before leaving them executable by `authenticated`. Proposal only — not applied. |
| S27 | **Digital Employees: anon SELECT on secret and message tables; public signup on** | MEDIUM | New **2026-11-17**, external probe (Management API still 403). The publishable key is anon. Email signup is on (`disable_signup=false`, autoconfirm off, anonymous sign-in off). HEAD `count=exact` returned 200 and 0 rows on 58 tables, including `messages`, `api_keys`, `mcp_server_secrets`, `mcp_principal_tokens`, `mcp_service_tokens`, `ms_graph_tokens`, and `tool_oauth_tokens`. Six tables returned 401. Repo policies sampled are `TO authenticated`, so the zero is RLS hiding rows, not a demonstrated read. The SELECT grant remains. TRUNCATE and `pg_default_acl` were not visible from outside. | Turn signup off. `REVOKE` anon SELECT on tables that are not a public catalog. Confirm with Management SQL once the second org is reachable. |
| S28 | **MSA CY: `ui_event_catalog` has RLS off** | LOW | New **2026-11-17**. Advisor ERROR `rls_disabled_in_public`. Columns are `event`, `meaning`, `props`. `authenticated` has SELECT. Anon has no grant. The typed text lives in `ui_event_texts` (RLS on, INSERT only, dropped after 30 days by `ui-events-maintain`). ADR-067. | `ENABLE ROW LEVEL SECURITY` and a SELECT policy for `authenticated`. Proposal only — not applied. |
| S29 | **ITSM: email-only requester can read and replace every ticket file** | MEDIUM | New **2026-11-17**, measured with SR000657 (`20261113110555`, commit `64022116`). `get_current_user_email()` honours `email_verified`. Internal comments stay behind `user_can_access_ticket_by_role()`. Storage policies `ticket_attach_*` call `user_can_access_ticket()`, which now includes the email match, and `ticket_attach_update` does not check the crud string. | Point update and delete at `user_can_access_ticket_by_role()`, and add the crud check on update. Select and insert can stay on the email path if requesters must attach files to a reply. Proposal only — not applied. |

**Durability caveat on Wave 2F (S6/S10):** on SSO, CDL, HRMS, ITSM and HU Storefront the
`supabase_admin`-owned default ACL still reads `anon=arwdDxtm`, TRUNCATE included. Wave 2F
holds for tables created by `postgres` (the normal path) but not for ones created by
`supabase_admin`. Do not state the invariant more strongly than that.

### Medium-Term (Hardening)

| # | Finding | Severity | Detail | Remediation |
|---|---------|----------|--------|-------------|
| H1 | **ES256 is the in-use SSO signing key; HS256 fallback remains for apps with their own secret** | MEDIUM | **2026-11-17**: an ES256 key is `in_use`. HS256 is `previously_used`. A second ES256 key (created 2026-04-09) remains `standby`. Source check: `oauth-token`, `switch-role`, `switch-tenant`, and `mint-delegated-token` sign HS256 only when `app.jwt_secret_name` is set. Apps without that secret fail closed if the ES256 key is missing. They do not silently downgrade. | Remove the HS256 path after every consumer verifies ES256. Do not rotate the standby key in an audit pass. |
| H2 | **5 functions with mutable `search_path`** | LOW | `match_kb_embeddings`, `create_jwt_secret`, `mask_secret`, `update_ad_users_updated_at`, `audit_sso_applications` lack `SET search_path = public`. | Add `SET search_path = public` to each function definition. |
| H3 | **`pg_trgm` extension in public schema** | LOW | Should be in a dedicated `extensions` schema. | `ALTER EXTENSION pg_trgm SET SCHEMA extensions;` (create schema first if needed). |
| ~~H4~~ | ~~`oauth-userinfo` not updated for ES256~~ | RESOLVED (2026-07-09) | `oauth-userinfo` now delegates to the shared `verifySsoJwt()` helper — ES256 via public JWKS first, then HS256, then opaque lookup. See [ADR-011 §Verification consolidation](../architecture/decisions/ADR-011.md). |
| H5 | **`developer_projects` / `developers` permissive INSERT/UPDATE** | PARTIAL (2026-08-19) | Wave 2C replaced `{public} USING(true)` policies with `TO authenticated` only — **anon can no longer read/write** developer rows. Cross-tenant `USING(true)` for `authenticated` remains (separate Phase 3 ticket). | Add tenant_id checks to INSERT/UPDATE/SELECT policies for `authenticated`. |
| H6 | **HU public HSTS max-age is 0** | MEDIUM | **2026-11-17** passive HEAD of `https://sothebys-realty.hu/` still returned `strict-transport-security: max-age=0` (`nosniff` and `SAMEORIGIN` are present). The live Cyprus host `www.cyprus-sothebysrealty.com` still returned no HSTS, CSP, or `X-Frame-Options`. Its certificate now expires **2027-02-07** (renewed 2026-11-09). The apex redirects there and itself has the header set. | Set a non-zero HSTS max-age on the HU zone. Add the same header set on the live Cyprus host. |
| H7 | **Intranet and MLS API responses omit browser security headers** | MEDIUM | **2026-11-17** HEAD of `https://intranet.sharpsir.group/` and `https://mls.sharpsir.group/` returned `Server: Apache` and none of HSTS, `X-Frame-Options`, `X-Content-Type-Options`, or CSP. The intranet certificate presented now expires **2027-01-20**. The Nyx redirect response did not include `nosniff` or `X-Frame-Options` on this HEAD. | Add HSTS, `nosniff`, and a frame policy on both vhosts. |
| H8 | **HU `refresh-fx-rates` has no caller check** | LOW | New **2026-11-17**. `verify_jwt=false` and the function does not check a scheduler secret. It upserts `fx_rates` with the service role. The rate comes from the ECB file, not from the request body. `translate-partner-listings` does check `verifyScheduler`. | Require the same scheduler secret the translation function uses. |

### Completed

| # | Finding | Date | Resolution |
|---|---------|------|------------|
| ~~C1~~ | sso_roles CRUD flags wrong (Broker=cru, Staff=cru) | 2026-04-09 | Migration 041: Broker→r, Staff→ru, Senior Broker→ru |
| ~~C2~~ | sso_user_permissions RLS uses stale `active_scope` claim | 2026-04-09 | Migration 041: replaced with `get_active_scope()` helper |
| ~~C3~~ | sso_role_configurations not readable by native tokens | 2026-04-09 | Migration 041: added `auth.uid()` tenant fallback |
| ~~C4~~ | sso_applications anonymous read exposes all columns | 2026-04-09 | Migration 041: restricted anon to display columns only |
| ~~C5~~ | ES256 JWT signing for SSO instance | 2026-04-09 | ADR-011: ES256 key generated, vault stored, standby imported, Edge Functions updated |
| ~~C7~~ | SSO/CDL/MSA/ITSM anon GRANT + `USING(true)` bypass | 2026-08-19 | Wave 2 (`20260819162000`–`20260819165000`): revoked anon DML on SSO token/permission/business tables, MSA app DB, ITSM, Qobrix RLS, CY Web Site; CDL anon SELECT removed from `properties`/`property_media`/`mls_sources` after app repos switched to `cdlClient`. Rollback SQL in `matrix-platform-foundation/supabase/*/rollback/20260819_wave2_*.sql`. |
| ~~C8~~ | `TRUNCATE` granted to anon/authenticated on every public table (RLS does not apply) | 2026-08-19 | Wave 2F (`20260819170000_wave2f_revoke_truncate.sql`, all six projects): revoked `TRUNCATE` from `anon` + `authenticated`; `service_role` keeps it. Default privileges for role `postgres` also revoked so new tables no longer inherit it. |
| ~~C9~~ | Comms RLS-off ops tables (S7) | 2026-08-25 | `20260825140000_s7_rls_ops_tables.sql` on `ujowkipnqgtazmtdsnlm` |
| ~~C10~~ | Pipeline 2.0 TRUNCATE (S6 slice) | 2026-08-25 | `20260825141000_wave2f_revoke_truncate.sql` on `kzvhqgpedapzqmwgikrw` |
| ~~C11~~ | CDL anon DML (S9) | 2026-08-25 | `20260825142000_s9_anon_revoke_dml.sql` on `ofzcokolkeejgqfjaszq` |
| ~~C12~~ | SSO SECURITY DEFINER compatibility views (S2) | 2026-08-25 | `20260825153000_s2_views_security_invoker.sql` on `xgubaguglsnokjyudgvc` |
| ~~C13~~ | HU `conversion_sync_log` RLS off + anon DML (S18) + default ACL anon write (S16) | 2026-09-16 | `20260916140000_s18_s16_conversion_sync_log.sql` on `bpaxqtxaysolzaeguwvg`; Advisors ERROR cleared; forms grants unchanged |

### Anon GRANT vs RLS (defect class)

Supabase security linter flags **RLS disabled** tables. A separate class — not caught by that alert — is **RLS enabled + anon still holds GRANT + policy `USING(true)` / `WITH CHECK(true)` for role `{public}` or `{anon}`**. PostgREST then executes as `authenticated` when the client sends a valid JWT (normal browser path), but anyone with the **publishable anon key alone** can still read/write every row the policy allows. Wave 1 (Aug 2026) enabled RLS on CDL/SSO tables missing it; Wave 2 closed the remaining anon GRANT holes project-wide. **Remediation pattern:** `REVOKE` anon DML (and sensitive SELECT) + narrow policies to `TO authenticated` or `service_role` as appropriate; never rely on "apps always send JWT" without revoking anon grants.

### TRUNCATE bypasses RLS (defect class)

`TRUNCATE` is **not** subject to row security — Postgres checks only the table-level privilege, so no `USING` / `WITH CHECK` clause can restrict it. A role holding `TRUNCATE` can empty a table regardless of how carefully its policies are scoped. Supabase's default grants hand `arwdDxtm` to `anon` and `authenticated` on every new table in `public`, and `D` is `TRUNCATE`.

Wave 2F revoked it from both roles across all six projects (253 `authenticated` + 30 `anon` table privileges) and left `service_role` untouched, since Edge Functions and ingestion legitimately truncate staging tables. Because the grant comes from *default privileges*, a one-off revoke drifts back on the next table: the migration therefore also runs `ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public REVOKE TRUNCATE ON TABLES FROM anon, authenticated`.

**Residual:** the `supabase_admin` default ACL still carries `D` and cannot be altered without superuser. Tables created by that role would re-acquire `TRUNCATE`; Matrix migrations and Lovable both create tables as `postgres`, so this is latent rather than active. Re-check with:

```sql
SELECT grantee, count(*) FROM information_schema.role_table_grants
WHERE table_schema='public' AND privilege_type='TRUNCATE'
  AND grantee IN ('anon','authenticated') GROUP BY grantee;
```

| ~~C7~~ | Fresh login looped in storage-stripping embedded browsers (Cursor webview) — orphaned PKCE verifier | 2026-05-31 | ADR-019: server-managed PKCE opt-in (`sso_applications.server_managed_pkce`); `oauth-token` requires `code_verifier` only when not flagged. Enabled for Matrix Pipeline 2.0. |

## Cross-Reference

| For | See |
|-----|-----|
| How apps consume auth/permissions | [app-template.md](app-template.md) |
| Weekly infosec audit runbook + dated reports | [security-audit-runbook.md](security-audit-runbook.md), [security-audits/](security-audits/) |
| ES256 migration decision and progress | [ADR-011](../architecture/decisions/ADR-011.md) |
| App catalog with per-app RESO resource access | [app-catalog.md](app-catalog.md) |
| Full ecosystem architecture | [ecosystem-architecture.md](ecosystem-architecture.md) |
| Compliance and data protection | [compliance.md](compliance.md) |
| Signed in, but a page or the app is blocked | [new-app-auth-troubleshooting.md](new-app-auth-troubleshooting.md) § 6 |

### SSO tables an agent should query

Live project `xgubaguglsnokjyudgvc`. Write the base table. The short name is a compatibility view.

| Need | Base table | Do not treat as the store |
|------|------------|---------------------------|
| Page and action grants | `sso_role_configurations` | `role_configurations` (view) |
| Who holds a role | `sso_user_role_assignments` | `user_role_assignments` (view) |
| Teams | `sso_user_groups`, `sso_user_group_memberships` (`is_home_team` marks the home team — leave it unless the task is to change home team) | — |
| The person | `auth.users` (email). There is no `sso_users` | — |

`sso_role_configurations.role_id` is **text**. `sso_roles.id` and `sso_user_role_assignments.role_id` are **uuid**. Join with `::text` or the query fails with `operator does not exist: text = uuid`.

**Applying an SSO migration.** `supabase db push` from this host will also try every local file the ledger does not list, including unrelated drafts. Apply the one file through the management query endpoint, then record it:

```bash
export SUPABASE_ACCESS_TOKEN=$(cat ~/.supabase/access-token)
# POST the migration SQL to
# https://api.supabase.com/v1/projects/xgubaguglsnokjyudgvc/database/query
# body: {"query":"<sql>"}
```

Then insert `supabase_migrations.schema_migrations` (`version`, `name`, `statements`) for that version, SELECT the rows you meant to change, and commit the file under `matrix-platform-foundation/supabase/sso/migrations/`. The live database is the source of truth if the file and the ledger disagree.
