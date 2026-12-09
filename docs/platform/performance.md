# Performance Requirements & Capacity Planning

> **For Lovable**: This document defines the performance contract Sharp Matrix
> apps must meet. The CDL is the shared read foundation for **all** channels
> (Atlas admin, public website, mobile, partner integrations, AI agents).
> Apps must respect the budgets, indexes, and read patterns documented here.

---

## Latency Targets (p99, in-region)

| Surface | Budget | Notes |
|---|---|---|
| **CDL single-property read** (`public.properties_published` by `listing_id` or `slug`) | **≤ 20 ms** | Core multi-channel hit path. Index-only scan via covering b-tree. |
| **CDL filtered search** (50 listings, ≤ 5 filters) | **≤ 30 ms** | Covering partial b-tree on `(source_id, status, published_at desc)` with `INCLUDE (id, listing_id, slug, title_en, price, bedrooms, ...)`. |
| **CDL fuzzy text search** ("modern villa near sea") | **≤ 30 ms** | GIN trigram on `(city || address || postal_code || district)`. |
| **CDL geo radius search** ("within 5 km of (lat,lng)") | **≤ 30 ms** | PostGIS GIST on a stored generated `geo geometry(Point, 4326)` column. |
| **CDL semantic search** (NL → embedding → ANN) | **≤ 50 ms** | pgvector HNSW on `properties_published.embedding vector(1024)`. Phase 2. |
| Edge Function compute path | < 100 ms | Includes auth + DB call + serialization. Most reads are direct PostgREST and skip this. |
| Atlas admin "MLS Data" tab list | < 500 ms | Larger result set + `count=exact`; not on the hot path. |
| App page load (any) | < 2 s | End-to-end including network and rendering. |
| Listing-detail full page | < 1 s | Includes media, open houses, agent. |
| CDC lag (Databricks → CDL) | < 15 min | Legacy ETL; being phased out as direct CDL writes scale. |

**p99 cross-region with CDN hit**: ≤ 20 ms. **CDN miss**: ~120 ms (acceptable on cold cache).

## Latency budget breakdown (single property, in-region)

| Hop | Budget |
|---|---|
| Client → Supabase API edge | 5-10 ms |
| PostgREST request parse + auth + RLS check | 1-3 ms |
| Postgres query (single-row by `listing_id`, index-only scan) | < 3 ms |
| Postgres query (filtered list, 50 rows, 5 filters, index-only scan) | < 12 ms |
| JSON serialization | 1-2 ms |
| **Total p99** | **≤ 20 ms** ✓ |

## SSO login latency (auth critical path)

The OAuth login chain is a separate hot path from CDL reads and now has its own budget. A single login traverses `oauth-authorize → oauth-token → (optional) oauth-userinfo`.

| Surface | Budget (p99, warm) | Notes |
|---|---|---|
| `oauth-token` exchange (`authorization_code`, warm instance) | **≤ 300 ms** | Mints + ES256-signs the JWT. Independent DB reads (permissions, groups, roles, teams, attributes) run in `Promise.all`; `getUserById` + `loadDefaultSettings` are fetched once each. |
| `oauth-token` refresh | **≤ 300 ms** | Same resolution path as the initial grant. |
| `oauth-userinfo` | **≤ 250 ms** | **No longer on the login critical path** — the enriched JWT carries the full profile, so first-party apps hydrate from claims and call userinfo only in the background / for not-yet-migrated apps. |
| **Code → first authenticated paint** | **≤ 800 ms** | From the client receiving `?code=` to rendering the authenticated shell. Dropping the blocking post-login `oauth-userinfo` round-trip removes one EF hop from this path. |

**What changed (2026):** the JWT issued by `oauth-token` now embeds the full consumed profile (`email`, `email_verified`, `name`, `picture`, `sso_role`, `scope`, `crud`, `available_roles`, `organization`, `teams`, `allowed_apps`, `tenant_id`, `uoi`, `org_name`, `groups`, `permissions`, `member_type`, `act_as_roles`). The shared `matrix-apps-template-2-1` decodes these claims (`decodeUserFromToken`) on login instead of blocking on `oauth-userinfo`. Non-critical metadata backfills (`tenant_id`, `azure_object_id`, `app_metadata` active-role claims) are deferred off the mint path via `EdgeRuntime.waitUntil` and are excluded from the budget above. `oauth-userinfo`'s response shape is **unchanged** and remains the source of truth (background refresh + apps that have not synced the template). See [sso-edge-functions.md](sso-edge-functions.md) and [api-contracts.md](api-contracts.md).

**Instrumentation:** quantify before/after by logging wall-clock around the `oauth-token` resolution block and the client's `code → setUser` span. Track `oauth-token` p99 via `histogram_quantile(0.99, …)` on the EF logs, the same way `listings-search` is monitored.

## Digital Employees turn latency

Digital Employees measures conversational latency separately from CDL read
latency. The primary user-facing metric is **time to first text delta (TTFT)**,
not total completion time:

| Turn shape | Target |
|---|---|
| No-tool turn | TTFT ≤ 1.5 s |
| Tool-calling turn | Record TTFT and `first_hop_ms`; do not gate release on the no-tool target |
| Optional follow-up chips | Best-effort deadline of 4 s; an expired deadline returns an empty chip list |

Follow-up chips and Agent Assist drafts use the light **helper** model path.
An unset employee follow-up / assist model field keeps
`google/gemini-3.1-flash-lite` (via `resolveHelperModel`). An explicit `auto`
resolves the workspace `auto_helper` platform role (same default). They must
not inherit `auto_chat`, which is sized for conversational replies and routinely
misses the chip deadline.
| Agent Assist drafts | Awaited in the assisted response, with a 20 s safety deadline; drafts are not optional chips |

The chip deadline is a transport contract, not permission to change the
response shape. Teams `suggestedActions`, WhatsApp interactive buttons, the
`/converse` response, A2A artifact metadata, and Playground SSE suggestions
remain inline surfaces. If chip generation misses the deadline, it continues behind
the response via `EdgeRuntime.waitUntil` and persists to `runs.suggestions` for
thread reopen. Assisted drafts remain in the response payload and use the safety
deadline above rather than the chip deadline.

The critical path ends after the assistant message is persisted, the run is
settled, and the conversation lock is released. Memory consolidation,
suggestion completion, and trace export are post-turn work and must run after
that boundary. Background work must be best-effort and must never make a
successful assistant reply fail.

**Preparation vs model time.** Before the first model token, the turn assembles
context (embedding, knowledge, memory, tools, caller profile). The `generate`
run-step checkpoint carries a `prep` object with step timings (`authMs`,
`employeeMs`, `quotaMs`, `historyMs`, `writesMs`, `embedMs`, `retrieveMs`,
`memoryMs`, `toolsMs`, `callerMs`, `gateMs`), `warm` (`memory` | `db` |
`cold`), top tool promotion scores, and top knowledge similarity /
`keywordHit`. Playground `usage.elapsedMs` ends when the answer is written, not
after optional suggestion chips. Target: preparation p50 ≤ 1.5 s cold; warm
≤ 0.5 s without RAG/memory, ≤ 1.0 s with them (embedding + recall still run per
message).

**Warm sessions** keep resolved identity/thread/participant ids and the thread
summary ready while a person or API caller stays in a thread (`thread_sessions`
+ per-isolate cache, validated by `tenant_config_epoch`). Warm-up calls
(`agent-chat` `mode: warm`, `POST /converse/warm`) are read-only. They refresh
the session only when that thread already exists, and they never create an
identity or a conversation, never route to another employee, and never call a
model or an embedding API. An unknown sender or a missing Playground thread is
a no-op and still returns 204. Caller directory profiles stay per user
(tenant + email), not per thread.

**Relevance floors.** Knowledge hits below cosine 0.3 are dropped unless
`keyword_hit` is true (keyword-only RPC rows report similarity 0). Tool
promotion loads a description when its score is at least 0.25
(`TOOL_PROMOTE_MIN_SCORE`). That floor comes from `prep.topToolScores` on
3–5 Oct 2026: useful tools clustered around 0.34–0.52, and the tail that
always filled the 12 slots sat at 0.14–0.18. Promotion also stops at the
first gap of 0.12 (`TOOL_SCORE_GAP`). Tools already used in the conversation
still load.

**Config epoch.** `tenant_config_epoch` bumps on real config edits (employees,
channels, MCP policies/tools/servers, platform prompts, insight catalogue,
model catalog). MCP rediscovery timestamp-only writes do not bump. Isolate
caches for policies, servers, catalogues, prompts, and reasoning options are
validated against the epoch; `mcp_principal_tokens` and recent
`mcp_tool_calls` are never cached.

Every run records `queue_ms`, `first_token_ms` from request receipt to the first text delta where streaming is available,
`first_hop_ms` for tool turns, `post_ms`, input/output token counts, and
`cached_input_tokens` / `reasoning_tokens`. Each `run_steps` checkpoint records
a real duration; each tool hop records its hop number, result byte count, and
`model_ms` / `exec_ms` so model time is not mixed with tool execution. Compare
p50/p95 over a rolling seven-day window, and report no-tool and tool turns
separately before changing model or prompt defaults.

A large catalogue does not all go into the model call. The turn ranks server
cards first (`rank_employee_servers`), then ranks tools only inside the
servers that clear the floor. It loads up to 5 tools already used in the
conversation, plus the closest tools that clear the floor and the score gap,
capped at 12. The ranking text is the latest user message, the head of the
previous reply, and the names of recently used tools. MSA Navigator
additionally loads `msa_create_opportunity`, `msa_update_opportunity`,
`msa_log_activity` and `msa_move_stage` ahead of that ranking: a missed
update tool produced a second card, and finding the tool was an extra
model step. A stated write from him also skips the user-guide search;
a how or where question still runs it. That embedding is
computed whenever knowledge, memory, or a deferred catalogue may be used,
including when retrieval itself is off. Until server cards exist, every
allowed server is ranked, which is the previous behaviour.

Compatible providers register every allowed tool and send only the loaded
set (`activeTools`). A `tool_search` hit is appended to that set for the
next step, so the model calls it directly. The native Messages API sends
every definition, marks the ones that are not loaded with `defer_loading`,
and expands `tool_reference` blocks from search without rewriting the cached
prefix. `tool_invoke` remains the fallback. JSON results accept an optional
`fields` list of dotted paths; a trimmed result says so.

`prep` records `selectionRecall` (executed MCP tools that were pre-loaded,
divided by all executed MCP tools), `discoveryHops`, and `schemaChars`.
Compare those, plus `cached_input_tokens` and `first_hop_ms`, before
changing the floor. See ADR-060.

Tool and server cards are embedded with `openai/text-embedding-3-small`
(1536 dimensions), the same model as knowledge, and stored on `mcp_tools`
and `mcp_servers` with a text hash. A server card is the name, instructions,
usage notes, and tool names. Ranking runs in SQL (`rank_employee_tools`,
`rank_employee_servers`, service role only). The RPC returns neighbours; the
turn still drops any tool the employee is not allowed to call. Writes of
`embedding` and `embedding_text_hash` do not bump `tenant_config_epoch`.
A cold isolate ranks from SQL. The in-memory map is only the fallback when
that RPC returns null. Discovery and turns fill missing embeddings after
the response, and skip rows whose text hash is unchanged.

The chat reply follows Reasoning effort. `auto` sends nothing. Any other
level is sent for every model; the request shape comes from that model's
catalog entry (`model_catalog.capabilities`), not from the model name.
The entry is the workspace row for that model, or the built-in row
(`tenant_id` null) when the workspace has none. Unknown means neither
exists. Inside an entry, a key set on the row wins over `capabilities.feed`,
and a missing key uses the feed. The feed is the OpenRouter model list
(input types and supported parameters), written daily by `pricing-sync` and
by Refresh prices, and it never overwrites those hand-set keys.
The feed is rewritten only when a value changes, so a sync with no changes
leaves the config epoch alone.
`reasoning_style` `effort` (the default, including a model that is not in
the catalog) sends camelCase `reasoningEffort` at the chosen level.
`thinking_toggle` sends `thinking` on with the level, or disabled for
`none` and no effort. On uses `thinking_on` when the row sets it
(`adaptive` for Claude's compatible endpoint) and `enabled` otherwise.
`reasoning_levels` maps a level before it is sent
(for example medium to high); a level that is not in the map passes through.
A model that cannot switch thinking off maps `none` to its lowest accepted
level (`reasoning_levels.none`), so tool steps and Reasoning effort None send
that level.
`reasoning_replay` is what makes a tool-carrying request send earlier turns'
`reasoning_content` back. A model that is not in the catalog still gets the
effort, and a 400 that names reasoning, effort, or thinking is retried once
without those fields. A 400 that names neither reasoning nor temperature is
logged as `provider_bad_request` (the response text, plus the request shape:
reasoning effort, whether token usage was requested, the tool count, and the
tool choice) and is not retried. There is no model-name branch on this path.

Tool selection and the written reply are separate steps on the employee
turn (Playground and channel replies) whenever that employee has tools.
Crews and the stateless API turn keep a single phase. Each step is its own
model call, and the two steps send different thinking options. **Think while
choosing tools** sets the tool steps: off (the default) sends the catalog's
thinking-off shape (`thinking` disabled, `reasoningEffort: none`, or the
lowest mapped level), and on sends the same Reasoning effort as the answer.
Reasoning effort sets the answer step, including None and Auto. A provider
whose base URL host is `api.anthropic.com` uses the native Messages API.
Its answer sends thinking on with `display: summarized` and the Reasoning
effort as `effort`. Auto sends the summarized display and leaves the effort
at the provider default. Tool steps with Think while choosing tools off send
thinking disabled. When the catalog says `thinking_scope` is `turn` and
those two option sets differ, the answer step starts a new turn: the request
appends a short assistant line and a short user line from the platform
prompts, so a thinking change is not dropped as a mid-turn toggle. Compatible
providers keep the previous wire shape, and every compatible stream asks for
token usage. The model
ends the tool phase by calling an internal `answer_ready` tool, which the
user never sees, or the loop forces the answer on the last allowed step.
The same answer step is also forced when the last three tool steps made the
same call with the same arguments, so a repeated lookup answers instead of
looping. The answer step offers no tools. An employee's max output tokens
is lowered to the model's maximum completion tokens from the catalog feed
(`capabilities.feed.max_output`, refreshed by `pricing-sync`) before the
request is sent. A provider error of the form `max_tokens: X > Y` retries
that request once at Y. DeepSeek's published guide says `reasoning_content`
is ignored when a request has no tools, but a no-tools answer that follows a
tool call is rejected unless those earlier turns still send it, so the
placeholders stay when `reasoning_replay` is set. That answer request can
still return no reasoning tokens. A reply with no tools offered, or a model
whose catalog says it does not reason, stays a single phase. The phase is
fixed when the reply starts and is stored
on the handover checkpoint, so a worker that continues the turn uses the same
split. `answer_ready` is left out of the tools line, the step count, run
steps, and the transcript. Its model time is stored as `answerReadyMs` on the
generate checkpoint and is not counted as a tool hop.

`temperature: false` drops temperature, top_p and the penalty fields before
the request is sent. A 400 that names temperature or top_p is retried once
without them. Anything else still sends the employee's temperature.
Vision and documents use the same entry, for Playground and channel turns
alike. The model is handed the image only when the entry says it can see
one, and a PDF only when `documents` is true. When `documents` is absent it
follows vision. Otherwise the file is described first and the model sees
the text.

The deferred catalogue tells the model to call independent lookups in the
same step. `parallel_tool_calls` is left at the provider default. Each tool
hop records `output_tokens` and `reasoning_tokens` next to `model_ms` and
`exec_ms`. Tool-turn latency is model time per hop. Preparation stays inside
the budgets above; the number to watch on a tool turn is `model_ms` per hop.
`none` is the level that records no reasoning tokens.

`prep.quotaMs` is the duration of the quota check itself. After the answer
is written, the conversation timestamp, run settle, usage, and respond
checkpoint run together. The thread lock is released after those finish.

Prompt assembly keeps a cacheable prefix: job, policy, channel, the stable
deferred-catalogue description, and tool-guidance in the system prompt, then
older history in order. Volatile runtime, caller, memory, retrieval, and the
per-message line that names tools already loaded for this turn sit on the
latest user message, so a changing promotion list does not bust the prefix.
The trailing channel contract stays last. Tool definitions are emitted in
deterministic name order. On multi-hop turns, cached input tokens should be
at least 60% of input tokens. History is trimmed before the latest user
message is dropped; memory and cumulative tool results have explicit ceilings
and report truncation. An attachment must keep that assembled latest-message
text; replacing it with the raw composer text drops memory and retrieval.

Insight blocks are built after the answer is written, on the platform chat
model, and do not sit inside the tool loop. A refusal does not generate
them. Playground visual cards are saved after the assistant message and may
arrive on the stream up to the follow-up chip deadline; they must not delay
`persisted`. Channel turns still return insights with the reply, bounded at
6 seconds so a slow insights model cannot hold delivery. This follows the
same instrument-before/after discipline and `EdgeRuntime.waitUntil`
stale-while-revalidate boundary used by the read paths below.

## Index strategy on `public.properties_published`

The hot read table is `properties_published`. The index strategy that achieves the budget above is documented in
`matrix-platform-foundation/supabase/cdl/migrations/20260426140000_cdl_properties_published_perf_indexes.sql`:

| Query pattern | Index |
|---|---|
| "Get listing by ID" (mobile, deep link) | `idx_pp_listing_id_covering` (covering partial b-tree) |
| "Get listing by slug" (public website SEO URLs) | `idx_pp_slug` (partial b-tree) |
| "Active listings, sorted recent" (default landing) | `idx_pp_active_search` (covering partial b-tree) |
| "Active in price range $X-Y" | `idx_pp_price_active` (partial b-tree) |
| "Active in city Limassol, sorted by price" | `idx_pp_city_active` + bitmap-AND |
| "By property type" (Villa, Apartment, ...) | `idx_pp_type_active` (partial b-tree) |
| "Recent updates" (admin, cache invalidation) | `idx_pp_recent` |
| "Free-text search 'beach Paphos'" | `gin_pp_text_search` (GIN trigram, `pg_trgm`) |
| "Within 5 km of (lat,lng)" | `gist_pp_geo` (PostGIS GIST on generated `geo` column) |
| "Updated since timestamp" (large window) | `brin_pp_published_at` (BRIN, `pages_per_range=32`) |

**Reading the Supabase performance advisor:** it is a generic linter and its
`unindexed_foreign_keys` findings are row-count blind. On the MSA App DB every
table it flagged held 0-360 live rows (`leads`: 7 rows with 18 indexes already),
where a sequential scan beats an index probe and each added index is pure write
amplification on the sync path. Check `pg_stat_user_tables.n_live_tup` before
acting. `duplicate_index` and `auth_rls_initplan` are worth taking regardless —
the former is free, the latter is a `(SELECT current_setting(...))` wrap that
preserves semantics exactly.

**Index design principles:**
- **Covering** — list the columns the search EF returns in `INCLUDE (...)` so Postgres never visits the heap.
- **Partial** — `WHERE is_visible AND NOT is_deleted AND status IN ('Active', ...)` keeps indexes small (30-50% of full-table size).
- **Trigram + Geo + BRIN** — handle fuzzy text, radius search, and large time-range scans without falling back to seq scans.
- **Statistics targets bumped to 1000** on `city`, `postal_code`, `property_type`, `listing_agent_key` for accurate planner estimates.
- **Per-table autovacuum tuning** — hot tables vacuum at 5% dead tuples (vs default 20%); event tables at 10%.

## Read EF (`listings-search`) optimizations

| Optimization | Effect |
|---|---|
| `Cache-Control: public, max-age=30, s-maxage=300, stale-while-revalidate=60` for anonymous queries | CDN edge serves popular searches in ~5 ms |
| `ETag` + `304 Not Modified` handling | Saves payload + DB hit on repeat requests |
| Keyset (cursor) pagination on `(published_at desc, id desc)` | O(log n) at any depth (vs O(n) for `offset N`) |
| `Prefer: count=estimated` (PostgREST) | Facet counts cost ~1 ms via `pg_class.reltuples` (vs 50-200 ms for `count(*) over()`) |
| Module-scope `supabase-js` client | Eliminates per-request construction cold-start tax |
| Field projection via explicit `select=` | Never `select *` — only return what the channel asks for |

## Client transport & bundle (all Matrix SPAs)

The SPAs reach Edge Functions over `supabase.functions.invoke` (POST), so the HTTP
cache rules above do not apply. Two things still dominate what the user waits for.

| Rule | Why |
|---|---|
| **Set `Access-Control-Max-Age` on the preflight response.** | A cross-origin POST with an `Authorization` header is never a simple request, so the browser must preflight it. `corsHeaders` from `npm:@supabase/supabase-js@2/cors` does **not** include a max-age, and Chrome then caches the preflight for ~5s — measured on MSA: 1,282 `OPTIONS` in 8 hours at 138-721 ms each, every one a blocking round trip to the function region ahead of the real request. `7200` is Chrome's ceiling; larger values are clamped. Own this in a single `_shared/cors.ts` rather than importing the SDK object in every function. |
| **A slow `OPTIONS` is almost never cold start.** | Edge Function boot on this platform measures 20-34 ms. When a preflight costs hundreds of ms it is network to the function region, so caching the preflight is the only lever — there is no boot to optimise away. |
| **Code-split by route.** | Statically importing every page into `App.tsx` compiles the whole app into one chunk: MSA shipped 5.9 MB / 1.57 MB gzipped to every user on every first load, including `mapbox-gl` and `recharts` for users who never opened a map or a report. Lazy routes took the initial payload to 403 KB gzipped. Put the `Suspense` boundary *inside* `SidebarLayout` so the shell stays mounted while a chunk loads. |
| **Keep auth-path routes eager.** | Lazy-loading `Auth` / `AuthCallback` adds a chunk fetch to the OAuth redirect and eats into the ≤800 ms code → first-authenticated-paint budget above. |
| **Do NOT name a route-only library in `manualChunks`.** | Naming it makes Rollup hoist the chunk into the entry's static imports and Vite then emits a `modulepreload` for it, so the "split out" library is downloaded by everyone on first paint anyway. Verify by grepping the built `index.html` for the chunk name. Pin only genuinely global libraries (`react`, `react-dom`, `react-router-dom`, `@tanstack/react-query`) — there the separate chunk is what survives in cache across a several-deploys-a-day cadence, since `index.html` is `no-store` while hashed assets are `immutable`. |

**Status (2026-08-31):** only `matrix-sales-automation` sets a preflight max-age.
`matrix-itsm`, `matrix-digital-employees`, `matrix-hrms`, `matrix-pipeline-2-0`,
`matrix-qobrix-sales-automation-rls`, `matrix-atlas-mls` and
`matrix-apps-template-2-1` all still import the SDK `corsHeaders` unchanged and
pay a preflight per call. Fixing the template first stops new apps inheriting it.

## Multi-channel capacity (RPS to Postgres)

| Channel | Peak RPS | To Postgres |
|---|---|---|
| Public website (anon, CDN-cached) | 50-200 | ~5-20 |
| Mobile app (auth) | 20-50 | 20-50 |
| Atlas admin (auth) | 5-10 | 5-10 |
| Partner integrations (auth) | 10-30 | 10-30 |
| **Total to Postgres** | **40-110 RPS sustained** | Within Supabase Pro PgBouncer transaction-mode pool (60 connections) |

**Exit ramps if load grows beyond the Pro tier:**
1. Supabase **read replicas** (Team / Enterprise) — 1-2 read-only replicas; `listings-search` routes anon queries there.
2. **Materialized views** for top-N searches with hourly `REFRESH ... CONCURRENTLY`.
3. **Redis tier** in front of the read EF for sub-1ms repeated-query hits.

## Anti-patterns (do not ship)

- `select *` from `properties_published` — always project the columns the channel actually needs.
- `offset N` for deep pagination — always use keyset cursors.
- `count(*) over()` per page — always use estimated counts unless explicitly requested.
- `%text%` ILIKE without trigram — always go through the GIN trigram index.
- Constructing `supabase-js` per-request — module-scope only.
- Joining roster tables to listings at query time — denormalize hot fields onto `properties_published`.
- Holding raw `pg` connections in Edge Functions — Supabase PgBouncer handles pooling.
- Returning the full `raw jsonb` payload to public channels — `raw` is admin/audit-only.
- `select *` of a whole App-DB table on a user path, `Promise.all` over id chunks, or removing a cap to fix "missing data" — see § Client read budget and overload (INC000757).
- Stacked retries (supabase-js built-in + React Query), or retrying 5xx / 52x / `57014`.

## Performance regression test

`matrix-testing-suite/tests/apps_atlas/test_atlas_listings_search_perf.sh`:
1. Issues 100 sequential single-property GETs; computes p50/p95/p99.
2. Issues 100 sequential filtered-list GETs (active + city + price range); computes p50/p95/p99.
3. Asserts: p99 ≤ 50 ms (test env, with extra-region network) / p50 ≤ 15 ms.
4. Output tracked over time to detect regressions.

The 50ms test budget is laxer than the 20ms production budget because the test runs from outside the Supabase region. Production p99 is monitored via `histogram_quantile(0.99, …)` on the live `listings-search` EF.

## Concurrent users (current)

| User Type | Total | Peak Concurrent |
|---|---|---|
| Agents (brokers, managers, contact center) | ~200 across 3 markets | 80 |
| Portal clients | ~500 | 50 |
| Anonymous website visitors | (varies, CDN-mediated) | n/a (CDN-served) |

## Data volume (current → 2028 target)

| Metric | Current | Scale Target (2028) |
|---|---|---|
| Active listings | ~2,000 | 10,000 across 5 markets |
| Total `properties` rows (all sources, incl. soft-deleted) | ~16,000 | 50,000+ |
| Contacts | ~10,000 | — |
| Transactions / year | ~500 | — |
| `internet_tracking_events` (when populated) | — | ~10⁵-10⁶ / year |
| `history_transactional` | — | ~10⁵ / year |

## Load testing approach

- **Tools**: k6 or Artillery against staging instance.
- **Key scenarios**: Single-property hot path, filtered search hot path, fuzzy text, geo radius, deep cursor pagination, semantic search (Phase 2).
- **CI gating**: `test_atlas_listings_search_perf.sh` runs on PR; production p99 monitored via Supabase logs / Grafana.

## MSA / Qobrix read path (legacy CRM bridge)

Matrix Sales Automation bridges the legacy Qobrix CRM via Supabase Edge
Functions. After [ADR-050](../architecture/decisions/ADR-050.md), CRM screens
(**Leads, Pipeline, contacts**) read **App DB under MSA RLS**; Qobrix is
reached only on explicit per-user refresh / first materialise (caller token).
**Inventory search** remains a live caller-token Qobrix read (documented
exception). This path is **not** the CDL `listings-search` contract above.

**Preview-first materialize (CRM).** Opening a Qobrix-only lead / opportunity /
contact / contract is a single authenticated Qobrix GET via
`qobrix-materialize` `preview` — no App DB write. Explicit `copy` / refresh
admission goes through the `SECURITY DEFINER` RPC (owner from identity map,
never the refresher as `created_by`). Listings materialise on first open;
do not share the CRM refresh prune semantics with listing remirror.

| Rule | Rationale |
|---|---|
| **CRM lists are live Qobrix reads (ADR-051)** | Leads and Pipeline list/board tabs call Qobrix `/opportunities` under the caller's browser session for **all** scopes. Qobrix ACL is the row filter; MSA does not push down owner scope on the live fetch. App DB is the write/copy overlay (MSA stage, contracts, app-authored rows). No mirror, no App-DB list fallback — missing Qobrix session → hard fail. Header Refresh invalidates queries; admin "Sync all" walks the copy store. |
| **Two-source merge uses bounded-overfetch (ADR-052)** | Keep small legs (app-authored + overlay corrections) fully in memory; page only the Qobrix leg with window `[max(0, o − nSmall), o + s)`. Overfetch ≤ `s + nSmall`. Total order `(created, id)`. Never prefetch a board with `BOARD_MAX_ROWS` and slice in memory. Contract-derived columns (`contracting`/`payment`) invert who pages but still gate visibility through Qobrix `id in [...]`. |
| **Batch id lookup uses `field in [...]` only (chunk ≤ 100)** | NEVER build `(id=="a" or id=="b" …)`. Measured 2026-09-02 on `/properties`: OR of 10 ids succeeds; OR of 20+ returns **HTTP 504** (even with `fields=['id']`, no media). Native `id in ['…']` returns 30 and 100 ids in one fast page, including with `media=true`. Same `in` form works on `/opportunities`, `/contacts`, `/agents`, `/projects`. Helper: MSA `idInClause` / `ID_IN_CHUNK=100` in `supabase/functions/_shared/qobrix-search.ts` (client twin in `src/lib/sales/qobrixDsl.ts`). **Only for identifiers and codes** matching `[A-Za-z0-9_-]{1,64}` — the sanitizer silently drops anything else (spaces, punctuation), which would shrink lead buckets like Disqualified (`Invalid Request`) and reroute (`For distribution`). Free-text / human-label lists must use a normal string quoter (`dslQuote` → `"…"`); inside `in [...]` both quote styles work, while `==` requires double quotes. Aligns ADR-050/052 id-hydration chunks (was ≤40/≤50; native `in` supports 100). |
| **Every Qobrix fetch uses the caller's token** | Browser-held session only; no `QOBRIX_SHARE_*` on reads. |
| **RLS policies must inline row predicates; scalar-subquery wrap parameterless helpers only** | Wrapping `(SELECT can_read_claimed_row(row_cols…))` does **not** hoist an InitPlan when the helper takes row columns — Postgres builds a per-row `SubPlan`. Worse: `can_read_claimed_row` is `SECURITY DEFINER`, so it cannot be inlined at all. After Phase 4 promotion (~43k leads, ~46k contacts), a global-admin `count(*)` on `leads where status='new'` measured **10,028 ms** (`SubPlan 2 … loops=43359`) against an **8 s** `authenticated` `statement_timeout`. **Fix:** inline the predicate into the policy — caller identity as `(SELECT get_current_user_id())` / `(SELECT get_active_scope())` (InitPlan, once); row terms as bare column comparisons so indexes apply. Same query after inlining: **2.4 ms**. Parameterless helpers (`get_current_tenant_id`, `_is_call_center_or_admin`) still benefit from `(SELECT …)`. Confirm with `EXPLAIN ANALYZE` before/after. **A plain SQL helper is no escape either:** any `SET search_path` clause, or a sub-select in its body, stops Postgres inlining it, so a policy calling `opportunity_readable(tenant_id, assignee, team)` re-read the token and `role_data_access` for every row. MSA SR000626 (2026-10-27): an Area Manager's 707-deal Pipeline board took **8.9 s** and timed out. Fix: a pure rule function that takes the caller's side as arguments, `_opportunity_read_rule(row cols…, (SELECT data_access_level(…)), (SELECT get_current_tenant_id()), …)`, and a once-per-query set for per-row `SECURITY DEFINER` checks (`id IN (SELECT _contacts_of_my_readable_deals())` in place of `can_read_contact_row(id)`). The same board: **75 ms**. |
| **Upstream fan-out is the dominant cost on live legs** | Inventory search and refresh walks: parallelise paginated upstream reads (bounded concurrency, preserve page order); cooldown + single-flight + global concurrency cap. |
| **Named safety ceilings must report truncation honestly** | Prefer named budgets over hard-coded silent slices. Return upstream `total` + `truncated` / `has_next_page` where a live page still exists. |
| **Best-effort upstream enrichment must not gate the response** | Optional id-batch enrichment (`id in [...]`) sits behind a soft deadline. On expiry return what is resolved; never `catch {}` a fan-out of 12s `qFetch` aborts. |
| **Never issue a second full-collection fetch to resolve one record** | Detail pages and pickers use a single-row action or capped search. |
| **Tenant-global lookups may be cached in Postgres** | Display names, reference vocab — identical for every viewer (`qobrix_user_cache`, `qobrix_reference_cache`). Not opportunity/contact lists. |
| **Per-agent-scoped payloads must NOT be shared across viewers without RLS** | Shared *storage* of CRM rows is fine only when SELECT RLS is owner-scoped (ADR-050). Never serve a service-role harvested table to restricted scopes. |
| **POST-invoked EFs cannot use HTTP `Cache-Control`** | The SPA calls EFs via `supabase.functions.invoke` (POST). CDN/ETag caching does not apply. |
| **Instrument before/after** | Emit one structured JSON timing line per request (`ef`, `tab`, `ms_total`, `phases`). |
| **A phase that wraps concurrent work only reports the slowest member** | Wrap each `Promise.all` member in its own `timing.run`. |
| **Bound every per-id fallback on width, timeout AND total budget** | Cap concurrency, shorten per-request timeout, add a wall-clock budget, return what resolved. |

### Measured: MSA read paths

**Pre-ADR-050 (2026-08-31)** — dual-leg + mirror era. Before/after on the same
tenant; "before" is p50 over 115 `qobrix-pipeline` and 130 `qobrix-crm-mirror`
requests in an 8-hour window.

| Surface | Before (p50) | After | What it was |
|---|---|---|---|
| `qobrix-pipeline` `opportunities_board` | 8,000 ms | **2,004 ms** | `campaign_names` 5,133-7,293 ms → 186 ms once the campaign map moved to the Postgres tier |
| `qobrix-crm-mirror` `leads` | 4,189 ms | **1,062 ms** | same campaign sweep, plus serial owner/campaign hydration |
| `qobrix-pipeline` `board_stages` | 8,689 ms | instrumented | `getCampaignsMap` sat outside any `timing.run`, so ~8s of an 8.7s request was invisible |
| `qobrix-pipeline` `opportunity_board_row` | 6,569 ms | instrumented | same untimed campaign lookup on the single-deal path |
| `qobrix-pipeline` `agenda` | 13,174 ms | fallback bounded | `enrich_contacts` was 200 concurrent per-id GETs timing out at 12s |

**Post-promotion (ADR-050).** After CRM rows land in App DB and lists stop
hitting live Qobrix / the service mirror, re-measure Leads list and Pipeline
board p50/p99 under RLS with scalar-subquery policies at full promoted scale
(~46k opportunities). Record the new numbers here; until then treat the
2026-08-31 table as historical only. Gate: board open must not depend on a
Qobrix round-trip except the inventory-search exception.

Two lessons worth generalising: an `ms_total` far larger than the sum of its
`phases` means the expensive call is not wrapped in a span, and a phase duration
that matches the upstream client's abort timeout means concurrent timeouts rather
than a slow dependency.


### Safety properties carried by transport

If a permission guarantee depends on **who** the upstream call authenticates as
(per-user bearer token), switching the read to a shared cache harvested under a
service account removes that guarantee without a visible “permission” diff.
The MSA Leads list did this on 2026-08-28 (mirror cutover) after `98dc263b`
correctly deferred to Qobrix — brokers then saw ~46k leads / 66 owners with
contact phone and email. Mitigations that stick when a privileged cache still
exists: (1) refuse it for restricted scopes at the API boundary, (2) fail
closed on PII for unowned rows, (3) a CI guardrail on call sites. Prefer
eliminating the shared harvester ([ADR-050](../architecture/decisions/ADR-050.md))
over living with those controls forever.

### Cache discipline for tenant-global Postgres mirrors

A Postgres mirror that is never re-synced is a **frozen cache**: it serves confidently
wrong data forever. `_shared/qobrix-users.ts` is the reference implementation — any new
tenant-global lookup cache (`qobrix_reference_cache`, …) must satisfy all seven rules.
Do **not** apply this pattern to owner-scoped CRM rows — those use per-user refresh
into RLS-protected App tables (ADR-050), not a service-role mirror.

| Rule | Why |
|---|---|
| **Write `synced_at` and read it.** Rows older than a TTL (6h for user names) trigger a refresh. | Without this a renamed or newly hired user renders a raw UUID indefinitely. A `synced_at` column that is only ever written is a latent bug. |
| **Stale-while-revalidate — never block a user on a refresh.** Serve the cached row, then refresh behind the response with `EdgeRuntime.waitUntil`. | Refreshing inline turns one unlucky request into the slowest of the hour. Use the **oldest** `synced_at` of the rows read as the staleness signal, not the newest. |
| **Re-enter the Qobrix session explicitly for background work** via `runInSession(currentQobrixSession(), …)`, captured synchronously during the request. | A task that outlives its request loses the AsyncLocalStorage session and every `qFetch` inside it fails 401. |
| **Negatively cache ids the upstream has no record of.** | Deactivated users still own open records. Without a negative cache a single unresolvable id re-sweeps the entire upstream directory on *every* request — the cache silently stops working while still looking correct. |
| **Cooldown + single-flight on the expensive refresh.** One sweep per isolate per window (failures start the cooldown too), and concurrent callers share the in-flight promise. | Bounds worst-case upstream load and stops a stampede on cold start or upstream outage. |
| **Every call site must pass the tenant scope.** Omitting `tenantId` skips the Postgres tier and buckets the memory map under a shared `__global__` key. | The Calendar agenda tab shipped this way — it paid for a full `/users` directory sweep on every cold isolate while the board sat on a warm Postgres mirror. Latent cross-tenant name mixing too. |
| **A stale hot tier refreshes from the next tier down, never straight from upstream.** Memory TTL (5 min) ≪ Postgres TTL (6 h). Stale memory → background `readPgCache` + re-stamp; escalate to a directory sweep only when Postgres itself is past TTL. | Otherwise a busy isolate sweeps upstream every cooldown window forever and the middle tier is decorative. |

Emit per-tier hit counters (`owner_cache:{mem,pg,upstream,negative,unresolved,swept}`) in the
timing line. A cache whose hit rate cannot be read from logs cannot be trusted to work.

### Read-only overlays must never gate primary render

Optional overlays (Outlook calendar via Microsoft Graph, ICS subscription status, …)
may stream in after the primary Qobrix / App-DB data. **Do not** fold overlay
`isLoading` into the page-level skeleton gate — Graph status latency then blocks
every user, including those who never connected the overlay. Pattern: render as
soon as primary queries resolve; merge overlay events reactively; use
`placeholderData: keepPreviousData` so range navigation does not blank the grid.

## Client read budget and overload (INC000757, 2026-12-09)

MSA stopped answering on 29 Nov and 7 Dec 2026 because one catalogue view sent
~200 concurrent Data API requests (two `select *` reads of a 3,024 x 268-column
mirror, then one `media` request per 60 ids, all at once), and stacked retries
multiplied them while the pool was full. Review checklist and pushback protocol:
[`data-access-review.md`](data-access-review.md).

**Client read budget (user paths, every Matrix SPA):**

| Action | Budget |
|---|---|
| One list / catalogue page | ≤ 1 read per table, named columns, `limit`/`range`, index on the `order by` column |
| Children per card (photos, counts) | Visible page only, ≤ 2 × page size ids per request |
| Concurrency per tab, per child table | ≤ 4 in flight (shared limiter, not `Promise.all` over chunks) |
| The same rows for several panels | One in-flight-deduped read, short TTL (MSA: 30 s), invalidated by the app's own writes |

Measured in MSA's fake-backend reproduction (`src/test/catalogLoad/`): opening
Listings 213 → 8 requests, peak in flight 207 → 3, 26 MB → 2.2 MB.

**One retry layer.** supabase-js ≥ 2.102 retries GET/HEAD on network errors and
520/503 up to 3 times by itself; with React Query's 3 retries on top, one failed
read becomes up to 16 attempts during an overload. Turn the postgrest-js retry
off (`client.rest.retry = false`; supabase-js does not forward a `db.retry`
option) and give React Query a predicate: never retry network failures, 5xx,
52x or `57014`; retry an unknown error once; on 429 wait for `Retry-After`,
then retry once.

**Per-user Data API bulkhead.** Supabase has no per-user Data API limit (its rate
limits cover Auth only), so one browser can take the whole PostgREST pool (40
on MSA). Pattern: `public.check_request()` as `pgrst.db_pre_request` takes one
of K transaction-scoped advisory-lock slots keyed on the JWT `sub`
(`pg_try_advisory_xact_lock(hashtext('<app>-bulkhead:'||sub), slot)`). No slot:
shadow mode logs `WARNING <app>_bulkhead would_reject`; enforce mode raises
`SQLSTATE 'PGRST'` with HTTP 429 and `Retry-After`. No `sub` (cron, service
role) is never throttled; the function fails open on any error. Live cost on
MSA ≈ 0.7 ms per request; slots release at commit, nothing is written. Roll out
in shadow mode, read the would-reject counts per user from the Postgres log,
set K above the legitimate peak, then enforce. A per-user override table lets
support brake one user instead of signing them out. Reference:
`matrix-sa-staging-main/supabase/migrations/20261208200200_request_bulkhead.sql`
(Stripe concurrent-requests limiter; AWS "Fairness in multi-tenant systems";
Google SRE "Handling overload").

**`pg_plan_filter` is not a per-request tool on Supabase.** Measured 2026-12-08:
`set_config('plan_filter.statement_cost_limit')` is refused even in a
`SECURITY DEFINER` function owned by `postgres`, and a role-level setting on
`authenticated` breaks every PostgREST request (superuser-context GUC). The
incident's planner costs (520–905) also matched normal catalogue reads, so a
cost ceiling could not have told them apart.

**Timeouts.** `statement_timeout` caps execution, not time queued for a
connection, so it does not protect the pool; the bulkhead does. MSA keeps
`authenticated` at 8 s and adds `idle_in_transaction_session_timeout = 15s`.

**Do not** raise the pool, compute, Max Rows or `statement_timeout` as the fix
for slowness (Supabase "Connection management": keep the PostgREST pool ≤ 40 %
of `max_connections`); fix the queries first.

## Matrix MLS inventory — trigger-maintained table (2026-10-24)

`matrix-mls` Inventory no longer loads the full listing/project set into the
browser. Reads go through `SECURITY INVOKER` RPCs on table
**`inventory_items`** (AFTER triggers on `listings` / `developments` refresh
changed rows; `v_inventory_items` is refresh source only). RLS on
`listings` / `developments` unchanged — `inventory_items` carries the same
tenant-only SELECT policy.

Indexes (App DB `wckwfbbqiupvallmhqbu`): GIN trigram on `search_text`;
`(tenant_id, kind, is_off_market, updated_at desc, id)`; price and created_at
variants; `(project_id)`, `(lat, lng)`, `(tenant_id, lower(city))`.

Measured targets (tenant JWT, ~21k rows): unfiltered count, text (`limassol`),
price range, polygon, `dash=missing` — each **≤ 50 ms** p99 on
`inventory_search` / `inventory_stats`.

| RPC | Role |
|---|---|
| `inventory_search(…)` | Keyset pages; exact `total` capped at 10,001. Sort includes `units_*`, `sold_*`, `remaining_*`. One thumbnail per row. |
| `inventory_stats(…)` | Header counts, volume by currency, **`type_counts jsonb`** for filter panel. |
| `inventory_pins(…)` | Map pins only (~80 B each). |
| `inventory_quick_search(…)` | GlobalSearch / attach picker; returns **price + currency**; debounced, min 2 chars. |
| `listing_status_counts()` | My Day status tiles (standalone properties). |
| `inventory_nearby(…)` | Nearby / Similar candidate prefilter. |

Filter JSON mirrors `toRpcFilters()` (`src/lib/inventoryQuery.ts`). Search tokens
use `search_text ILIKE` (trigram index). Sort keyset on `(sort_key, id)`;
`relevance` = `updated_at desc`. Board view caps at 500 rows with truncation banner.
CSV export walks cursor ids then fetches full `listings` rows in 500-id chunks.

Photos: RPC returns one thumbnail path or Qobrix id; full record pages still
fetch by id. Derived 1:1 from authoritative tables under caller RLS — not a
service-harvested cache (see [security-model.md](security-model.md)).

## Cross-Reference

| For | See |
|---|---|
| CDL schema (`properties_published` and 8 RESO resource tables) | [data-models/cdl-schema.md](../data-models/cdl-schema.md) |
| Read-path indexes + perf migration source | `matrix-platform-foundation/supabase/cdl/migrations/20260426140000_cdl_properties_published_perf_indexes.sql` |
| Phase-2 intelligence layer (semantic search, recsys, MCP, syndication) | [architecture/intelligence-layer.md](../architecture/intelligence-layer.md) |
| Personalization + recommendation engine spec | [product-specs/personalization.md](../product-specs/personalization.md) |
| Deployment, monitoring, DR | [operations.md](operations.md) |
| MLS 2.0 pipeline | [mls-datamart.md](mls-datamart.md) |
