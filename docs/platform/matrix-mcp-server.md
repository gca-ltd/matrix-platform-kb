# Matrix MCP servers

The contract is the [Matrix MCP Profile](mcp/README.md) ([ADR-059](../architecture/decisions/ADR-059.md)). This page is the inventory. The client pointer is [mcp-client.md](mcp-client.md).

## ITSM

Ticket MCP for the signed-in user. Reads and writes run in one Node process.
The database sees the user's own SSO token, so row-level security decides which
tickets they can reach. There is no service-role key.

`self` and `team` users are requesters: their own tickets (team also sees tickets
raised by their teams), title, description, a public comment, answering a
waiting-for-requester ticket, and closing a resolved one. `global`, `org_admin`
and `system_admin` users are service desk: every ticket in the tenant, any field,
and internal notes. UI page keys are not consulted.

The Supabase edge functions `mcp-server`, `mcp-oauth` and `mcp-admin`, and the
`mcp_*` tables, were removed on 2026-11-23. Do not deploy them.

| Property | Value |
|---|---|
| Repo | `gca-ltd/matrix-itsm` (`mcp/server`) |
| URL | `https://intranet.sharpsir.group/itsm/mcp` |
| Transport | Streamable HTTP |
| Auth | `oauth_user` (PKCE, dynamic registration), SSO token forward from ITSM and Digital Employees, and service API keys (`itsm_sk_…`) |
| Tools | `itsm_whoami`, `itsm_create_ticket`, `itsm_list_tickets` (counts via `group_by`), `itsm_get_ticket`, `itsm_update_ticket`, `itsm_list_catalog`, `itsm_list_systems` |
| Process | pm2 `matrix-itsm-mcp` on `127.0.0.1:3530` |
| Attachments | Optional `attachments` on create/update: up to 5 images (PNG/JPEG/GIF/WebP) via any HTTPS URL or `content_base64` ≤ 1 MB. SSRF-safe download (DNS pin, private-IP block, ≤2 redirects, 15 s, streamed size cap; no host allowlist). Magic-byte check + re-encode (EXIF stripped). Stored in private bucket `ticket-attachments` with sha256 dedupe. Response includes `attachments_result`. Per-key `allowAttachments` toggle. Internal-note files are hidden from requesters (`attachment_visible`). |
| `on_behalf_of` (API key) | Required on `itsm_create_ticket`. Requester is resolved from legacy ITSM `profiles`, else SSO [`resolve-person`](sso-edge-functions.md#resolve-person) (Matrix SSO account or active directory mailbox / Azure alias). Canonical primary email is stored on the ticket; alias rewrites are returned as a warning. The person does not need a prior ITSM sign-in. A directory outage refuses with "Could not check the company directory right now" (not "not found"). Manager approval for key calls uses `person.manager` from the same resolve-person response (API-key JWTs cannot read SSO `ad_users` directly). |
| Tool errors (2025-11-25) | Input validation (e.g. `form_data` sent as a string) returns `CallToolResult` with `isError: true` and plain text so the model can retry. Unknown tool names and server errors stay JSON-RPC protocol errors (`-32602` / `-32603`). |

Writes stay in this server, which is an exception to ADR-065 (MSA keeps writes on a separate edge function). The safety property is the same: the user's token under RLS, no service role.

## Qobrix CRM MCP

Reference server with a separate authorization server.

| Property | Value |
|---|---|
| Resource server | `gca-ltd/qobrix-crm-mcp` (Apache-2.0) |
| Authorization server | `gca-ltd/qobrix-crm-mcp-oauth` (proprietary) |
| URL | `https://intranet.sharpsir.group/qobrix-crm/mcp` |
| Issuer | `https://intranet.sharpsir.group/qobrix-crm/mcp-oauth` |
| Transport | Streamable HTTP |
| Tools | 64 read-only CRM and analytics tools |
| Auth | `api_key` and `oauth_user` on HTTP. stdio uses the process credential (`none` from the caller's point of view) |

Unauthenticated HTTP returns `401` with `WWW-Authenticate: Bearer resource_metadata=…`. The client finishes User OAuth 2.1 against the authorization server. Tokens are opaque and audience-bound. The resource server introspects with a shared secret and never forwards the bearer token to Qobrix.

Full install/user guides live in the two repos' `docs/`.

---

## Legacy: property-side `matrix-mcp` (MLS / CDL)

> **Status: legacy demo.** Do not use as a template for new remote MCP servers.
> Auth is a shared HS256 JWT (`SUPABASE_JWT_SECRET`) on `/mcp`, which is
> **non-compliant** with MCP remote authorization since 2025-03-26 and conflicts
> with ADR-011's ES256 direction.

| Property | Value |
|---|---|
| Repo | [`matrix-mcp`](https://github.com/sharpsir-group/matrix-mcp) |
| Role | Read-only MCP over CDL listings / brokers / geo |
| Public endpoint | `https://mls.sharpsir.group/matrix/mcp/` |
| Auth | Shared HS256 bearer (legacy) |

Tools include `search_listings`, `search_by_text`, `get_listing_details`, `geo_search`, `broker_directory`. Schema alignment follows [cdl-schema.md](../data-models/cdl-schema.md). Ops: `matrix-ops` → `runbooks/matrix-mcp.md`.

---

## Sharp SIR Charts

[`gca-ltd/sharpsir-charts-mcp-server`](https://github.com/gca-ltd/sharpsir-charts-mcp-server) is a
public MIT-licensed, local/server-side Chart.js rendering MCP. It is an
image-output utility rather than a data-resource server: callers supply JSON
data and receive PNG, SVG, PDF, or resolved JSON configuration plus an inline
preview.

| Property | Value |
|---|---|
| Repository | `gca-ltd/sharpsir-charts-mcp-server` |
| Transport | stdio; Streamable HTTP on the operator-managed port 3512 |
| Hosted endpoint | `https://intranet.sharpsir.group/charts/mcp` |
| Output path | `/charts/o/` static fallthrough for full-resolution images |
| Output URL configuration | `CHARTS_OUTPUT_DIR` and `CHARTS_PUBLIC_DIR` point to the same directory; `CHARTS_PUBLIC_URL` is its public URL prefix |
| Default design | `sothebys` — warm paper, SIR Blue, restrained gold, Playfair Display + Inter |
| Default canvas | 640×400 logical px at scale 3 (PNG 1920×1200); design tokens authored for this size and scaled proportionally when callers request other dimensions |
| Axis / label contract | Value vs category axes via `indexAxis`; direct labels cartesian `bar`/`line`/`area` only; subtitle/rule reserves without a title; footnote/watermark in the reserved bottom band; `grid.dash` / `legend.marker` live; radial charts colour **per slice** (not per dataset) with paper-coloured separators, single-dataset legends, optional cutout/centre/slice labels |
| Design state | Session-scoped, memory-only; server default → session base → per-call override |
| Tools | Render tools for series (incl. dot/lollipop/dumbbell/slope), part-to-whole, scatter, KPI card/row, waterfall, bullet, funnel and small multiples, plus design discovery/configuration tools |

The server follows the chart-selection and reduced-chrome guidance in the
Sharp SIR repository's design-system documentation. Agents should render
without configuration first; they may call `describe_design_schema`,
`get_design_reference`, `configure_design`, and `preview_design` when a
controlled variation is needed. JavaScript callbacks and inline styling are
stripped or warned.

### Digital Employees integration

Register the hosted server in Digital Employees with `auth_mode: api_key`
(the label is **API key**). Configure one header:
`Authorization: Bearer <CHARTS_API_TOKEN>`. Do not use the OAuth modes: this
utility does not publish OAuth metadata and has no per-user credential flow.
Discovery returns the render exhibit tools plus the design and font tools;
the discovered tools may be allowed for Neo because they render caller-supplied
data and do not access business records. The client-side registration and
governance contract is documented in [mcp-client.md](mcp-client.md#chart-rendering-utility).

### Source distribution and releases

The charts repository is a public source remote, but its `package.json` is
private: it is not an npm distribution and has no npm `bin` or `files`
publishing surface. There are no repository CI or release workflows. Local
clients clone the repository, install dependencies, run `npm run build`, and
launch `CHARTS_TRANSPORT=stdio node dist/index.js`; the hosted service runs the
same built entrypoint under the operator's process manager. Version bumps,
release notes, and tags remain manual and are cut with `scripts/release.sh`.

### Deliberate divergence from ADR-039

This utility does **not** implement the Qobrix data Resource Server /
Authorization Server split from [ADR-039](../architecture/decisions/ADR-039.md).
That architecture is normative for public MCP servers exposing protected
Matrix data. Sharp SIR Charts is a local rendering helper with no data access,
no per-user upstream credentials, and no private business-data tools. Stdio
uses process-local trust; hosted HTTP uses an operator-managed bearer token
behind loopback-bound Apache. If the service later gains protected data tools,
it must adopt ADR-039's OAuth Resource Server contract before that expansion.

---

## HU Property Listings MCP (public catalogue)

> Accepted pattern in [ADR-049](../architecture/decisions/ADR-049.md).
> Backend lives in the Storefront repo `gca-ltd/matrix-storefront-2.0-hungary` (`supabase/functions/`, runbook `docs/mcp/README.md`) on project `bpaxqtxaysolzaeguwvg`.

Two Edge Function tool servers co-located with HU website data. Auth type: `api_key`.

| Server | Endpoint | Auth |
|--------|----------|------|
| `hu-properties-mcp` (read) | `…/functions/v1/hu-properties-mcp` | `HU_PROPERTIES_MCP_TOKEN` |
| `hu-leads-mcp` (write) | `…/functions/v1/hu-leads-mcp` | `HU_LEADS_MCP_TOKEN` |

| Property | Value |
|---|---|
| Transport | Streamable HTTP (JSON-RPC 2.0) |
| Embeddings | Qwen3-Embedding-8B via HF Inference Providers (1024-dim); DashScope fallback |
| Retrieval | Hybrid HNSW + `simple`/`unaccent` FTS RRF; EUR-normalized hard filters; served slice `is_visible` + For Sale/For Rent |
| Addressing | Public `slug` URLs; `property_key` is Listing ID only |
| Write path | `lead_intents` table + MSA-HU adapter stub |

Read tools: `hu_search_properties`, `hu_get_property`, `hu_find_similar`, `hu_list_facets`, `hu_search_developments`, `hu_get_agent`.  
Write tools: `hu_capture_lead`, `hu_request_viewing` (Digital Employees policy = Require approval).

Operator guide: repo `docs/digital-employees-setup.md`. Eval: `scripts/eval-search.mjs`.

## MSA MCP

| Property | Value |
|---|---|
| Repo | `gca-ltd/matrix-sales-automation` (`mcp/server`) |
| URL | `https://intranet.sharpsir.group/msa/mcp` |
| Auth | Matrix SSO JWT from MSA or Digital Employees, or MCP OAuth for Claude and Cursor. Digital Employees uses `sso_forward` and falls back to the stored user token when nobody is signed in. |
| Data | MSA App DB as the signed-in user. No service role. Figures are `SECURITY INVOKER` `kpi_*` functions listed in `mcp/tools.yaml`. |

See [ADR-062](../architecture/decisions/ADR-062.md). ADR-058's separate repo and vendored contract are retired. ADR-059's four auth types still govern every other server.

What Mia may answer from these tools, and the evaluation set with a pass or fail for each question, is `docs/assistant/mia.md` in `gca-ltd/matrix-sales-automation`.

## MSA Actions MCP

> Accepted pattern in [ADR-065](../architecture/decisions/ADR-065.md). Same split as the HU pair above: read and write are different servers. Related: [ADR-049](../architecture/decisions/ADR-049.md), [ADR-062](../architecture/decisions/ADR-062.md).

| Property | Value |
|---|---|
| Repo | `gca-ltd/matrix-sales-automation` (`supabase/functions/msa-actions-mcp`) |
| URL | `https://rpoeezssicpzexarmwqq.supabase.co/functions/v1/msa-actions-mcp` |
| Auth | Matrix SSO JWT only, verified against the SSO JWKS (`iss`, `aud=authenticated`, `exp`) for the MSA and Digital Employees clients. No OAuth, so Claude and Cursor cannot call it. |
| Data | `assistant_*` functions on the MSA App DB, as the signed-in broker. No service role. `SECURITY INVOKER`, so row-level security still applies. Stage moves call the existing gate functions with gates enabled. |

The read server at `/msa/mcp` is unchanged. Digital Employees attaches this function to MSA Navigator as `msa_actions` (`sso_forward`). Mia is not given it. `msa_close_opportunity`, `msa_reassign_opportunity`, and `msa_reassign_contact` are Ask until the CRO decides otherwise. Navigator can read one Opportunity, change its client, add a note or a reminder, replace the team, and add a listing to the shortlist, each as the signed-in person. Invoices, files, and sending the shortlist stay on the screen.

The App DB is shared by MSA staging and production, so a record Navigator writes is a production record, and its link points at `/msa/pipeline/`.

Since 2026-11-20 the write contract is explicit:

- **Coded fields** (`enquiry_type`, `source`, `direct_source`, `reason_to_buy`, `client_presence`, `property_statuses`) are matched to the screen code regardless of case, spaces, `_` or `-`. A value that matches none is refused with SQLSTATE `22023` and the allowed values, and nothing is written. `msa_validate_opportunity_draft` reports the same as blocking `invalid_value`. `property_types` is only lowercased, because its vocabulary comes from Qobrix.
- **Create and update return** `saved` (each sent field as read back from the row, under row-level security) and `ignored` (each sent field that was not stored, and why). `msa_update_client` returns the same for the client fields.
- **Create is only for a new card.** `msa_create_opportunity` refuses with `use_update`, writing nothing, when its `idempotency_key` starts with update/edit/patch/change or contains an 8-hex or full id of an Opportunity the caller can see under row-level security (date tokens such as `20261120` are skipped). A client that defers tool loading may hold create without update; this is the server-side guard against a duplicate card.
- **A failed call returns** `{"error": {"code", "retryable", "message", "details"?}}`. `retryable` is true only when the same call, sent again unchanged, may succeed (`in_progress`, `temporary`). Every other code (`invalid_value`, `invalid_input`, `draft_blocked`, `stage_gate_blocked`, `not_permitted`, `not_found`, `internal_error`, …) needs a different input or a person.

What Navigator may do, and the checks, is `docs/assistant/navigator.md` in `gca-ltd/matrix-sales-automation`.
