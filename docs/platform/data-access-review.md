# Data access review: reads, fan-out, retries and RLS cost

**Applies to:** every Matrix SPA (`matrix-*`), both app templates, and every
edge function or migration that serves a user path. **Audience:** AI coding
agents first (Cursor, Claude, Lovable), people second.
**Origin:** INC000731 (2026-11-29) and INC000757 (2026-12-07, requested by
Anton Bulakh), where Matrix Sales Automation stopped answering for everyone.

## Why this doc exists

Neither outage was one bad commit. Five agent sessions over five months each
made a locally reasonable "quick win" that made all the data appear, and
nobody asked what it cost at 3,000 rows, 30 users and a slow day:

| Change | Looked right because | What it cost by December |
|---|---|---|
| Generic `appList` with `select('*')` and an optional limit (scaffold) | The App DB was empty | Reused for every table, including a 3,024 x 268-column mirror |
| Catalogue cards read all App-DB listings, then attached photos | A few dozen listings | 13 MB per read, twice per view |
| Photo cap removed (`Infinity`) and `Promise.all` over every id chunk, to fix missing thumbnails | Thumbnails reappeared | ~200 parallel requests from one tab |
| Per-row `EXISTS` with `p.id::text` in `media_select` | Correct about who sees what | Not checked for cost |
| supabase-js upgrade enabling built-in retries under React Query's | Default | Each failed read tried up to 4 times during the overload |

Each change was judged on completeness, never on cost. The tests pinned
"nothing is truncated"; none counted requests or bytes. Staging shares the
production database, so the load only became visible when it took the
service down.

Measured after the fix (fake-backend reproduction, `matrix-sa-staging-main`
`docs/incidents/INC000757-reproduction.md`): opening Listings went from 213
requests (207 in flight at once, 26 MB) to 8 requests (3 at once, 2.2 MB).

## Hard stops

An agent must not ship any of these without the pushback protocol below:

1. A read on a user path with no `limit` / range, or `select('*')` on a wide
   table (more than 30 columns, or more than 5 KB per row).
2. Removing or raising a cap (`slice`, `limit`, `Infinity`, chunk count) to fix
   "data is missing". Narrow the work to the visible set, or page it.
3. One request per item over a list whose length depends on data:
   `Promise.all`, React Query `useQueries`, or a query hook per card. Use one
   batch read for the visible page, or a bounded queue (default 4 in flight per
   tab). MSA's stage-gate board still sends ~100 RPCs in 4 s through
   `useQueries` (audit DA-1, 2026-12-09).
4. Downloading everything and filtering or sorting in the browser, then showing
   a page of it (`slice` after load).
5. An RLS policy with a per-row subquery, a cast on an indexed key (`id::text`),
   or auth helpers not wrapped in `(select ...)`, merged without `EXPLAIN` as
   `authenticated` and a clean `get_advisors performance` run.
6. Adding or stacking retries (supabase-js built-in + React Query + custom), or
   retrying a 5xx / 52x / `57014` / network failure.
7. Raising the PostgREST pool, compute, Max Rows or `statement_timeout` as the
   fix for slowness.
8. Serving a user path from a cache harvested under a service account
   ([`security-model.md`](security-model.md) § "Anti-pattern: a
   service-harvested cache on a user read path").
9. `create index` without `concurrently` on a table above ~100k rows, or a
   migration that rewrites a large table in business hours.
10. A sync job or edge function that deletes and re-inserts rows (or
    re-uploads files) without checking whether anything changed. MSA's listing
    mirror rewrote 20,022 of 50,118 photo rows in 24 hours this way (audit
    DA-12). Compare first; update or skip.
11. Switching a per-user bulkhead from shadow to enforce while normal use still
    trips it. Count `msa_bulkhead would_reject` in the Postgres log first: on
    2026-12-09 it was 703 in two hours, nearly all from DA-1.

## Required review

Answer each in the commit or PR body, **with numbers, not adjectives**:

- **Volume now and in 12 months:** rows x columns x bytes per row
  (`pg_column_size`), and what makes it grow (mirror, import, sync). "Small
  table" needs a number, and the number is re-checked.
- **Requests per user action:** open, filter change, remount, back-navigation;
  multiply by concurrent users (30) and tabs (2).
- **Database cost per request:** `pg_stat_statements` mean and max for this
  statement shape; `EXPLAIN` as `authenticated` with realistic claims shows the
  index for `where` and `order by`.
- **Failure mode:** what the code does on 522, 503, 429 and `57014`: retry
  storm, silent empty list, or one clear error?
- **Silent truncation:** PostgREST Max Rows is 1000; does any read assume it got
  everything? Client-side filters return short pages.
- **Blast radius:** does staging share the production database (MSA does)?
  Does one user's action use shared capacity?
- **Doc check:** cite the Supabase doc that covers the pattern (list below). A
  departure is written down using the KB escape hatch.

Corner cases to consider explicitly: empty and huge results; two ids per entity
(App id and Qobrix id); a mirror table that grows; RLS that hides rows and
leaves pages short; counts on large tables; filter chips firing one request per
click; React Query key churn; cache invalidation after a write; cron overlapping
user load; the cold start right after a restart.

## Pushback protocol: when the user asks for the fast, risky version

Grounded in Amazon's one-way / two-way doors, AWS Well-Architected REL05-BP02
(throttle requests), REL05-BP03 (limit retries), REL05-BP04 (fail fast, limit
queues), Google SRE "Handling overload" and the production readiness review,
and the pre-mortem.

1. **Name the risk with this repo's numbers.** "This loads all 3,024 listings and
   ~100 photo requests per view. On 29 Nov and 7 Dec this pattern took MSA down
   for everyone."
2. **Offer two or three options and recommend one:** a bounded quick fix (for
   example photos for the visible page only), the proper fix (for example
   server-side paging), and what was asked, with its blast radius. When the
   choice is the user's, ask with a structured question.
3. **Say which door it is.** Two-way (copy, a flag, a bounded read) can ship
   fast. One-way (schema, RLS, an unbounded user-path read on a shared database,
   retry policy) needs the review above first.
4. **Do not silently comply.** If the user still chooses a hard stop: ship it
   behind a bound or a kill switch (limit, feature flag, the per-user bulkhead),
   record it as named debt in `RELEASE_NOTES.md` or an ADR with the threshold
   that forces the follow-up ("revisit when `properties` > 5,000 rows or mean >
   200 ms"), and open the follow-up ticket.
5. **Never remove a safety bound to make a symptom disappear.** Fix the cause,
   or ask.

Wording: "I can make this appear today, but the quick way repeats the pattern
behind INC000757: <numbers>. Here is a version that is just as fast to ship and
stays bounded: <option>. Shall I do that?"

## Patterns to use instead

| Need | Pattern | Reference implementation (MSA) |
|---|---|---|
| A list of cards | Named card columns, `order` + `limit`/`range`, an index on the order column | `PROPERTY_CARD_COLUMNS`, `catalogRows` in `src/lib/sales/api.ts`; `idx_properties_tenant_created_at` |
| Several panels needing the same rows | One in-flight-deduped read with a short TTL, invalidated by the app's own writes | `src/lib/sales/catalogRowCache.ts` (30 s, keyed by `appWriteEpoch`) |
| Photos / children per card | Load for the visible page only, after the slice | `withHeroImages` |
| Many id chunks | A shared limiter, 4 in flight | `withMediaSlot` in `src/lib/sales/appMedia.ts` |
| A derived value per card (readiness, counts) | One RPC that takes the page's ids (`p_ids uuid[]`) and returns one row per id | Not built yet: MSA audit DA-1 |
| A sync that mirrors children (photos, units) | Diff against what is stored; update changed rows, skip unchanged, delete only what disappeared | Not built yet: MSA audit DA-12 |
| Retries | One layer: postgrest-js retry off; React Query retries an unknown error once, never overload, honours 429 `Retry-After` once | `src/lib/queryClientOptions.ts`, `disablePostgrestRetry` in `src/integrations/supabase/client.ts` |
| One user must not exhaust the pool | Per-user concurrency bulkhead in `db_pre_request` | [`performance.md`](performance.md) § Per-user Data API bulkhead |
| RLS that reads another table | Set-based `IN (select ...)`, helpers wrapped in `(select ...)`, no casts on indexed keys | `20261208200000_media_select_rls_perf.sql`; [`security-model.md`](security-model.md) § RLS performance |

## Enforcement, so it does not rely on goodwill

- `scripts/check_unbounded_reads.mjs` in `npm run guardrails` (the pre-push hook
  runs it): whole-table `select *` on big tables, list helpers without
  `columns`, `Promise.all(chunk(...))`, `uniqueNonEmpty(..., Infinity)`,
  `useQueries(`. The
  escape hatch `// unbounded-ok: <reason>` needs a reason a reviewer can check.
- Request-budget tests against a fake backend that counts requests, bytes and
  peak concurrency (`src/test/catalogLoad/`). Removing a bound fails CI the
  way removing data already did.
- Migrations touching RLS: `get_advisors performance` (no new
  `auth_rls_initplan`) and `EXPLAIN` as `authenticated` in a rolled-back
  transaction, before and after, recorded in the migration header.
- On demand: the `data-access-audit` Cursor skill reports existing offenders
  ranked against this checklist.

Copy the guardrail and the fake backend into other apps as they adopt this.

## Supabase docs to check the change against

Re-read with `search_docs` when a change touches these areas; defaults change
between versions (supabase-js turned on built-in retries in v2.102).

- [RLS performance recommendations](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Query optimization](https://supabase.com/docs/guides/database/query-optimization)
- [Automatic retries in supabase-js](https://supabase.com/docs/guides/api/automatic-retries-in-supabase-js)
- [Connection management](https://supabase.com/docs/guides/database/connection-management)
- [Timeouts](https://supabase.com/docs/guides/database/postgres/timeouts)
- [pg_plan_filter](https://supabase.com/docs/guides/database/extensions/pg_plan_filter)
- [Securing your API (db_pre_request)](https://supabase.com/docs/guides/api/securing-your-api)
- [Read replicas](https://supabase.com/docs/guides/platform/read-replicas)
- [Diagnose HTTP API issues](https://supabase.com/docs/guides/platform/troubleshooting)

Industry sources: Stripe, [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters);
AWS Builders' Library, [Fairness in multi-tenant systems](https://aws.amazon.com/builders-library/fairness-in-multi-tenant-systems/)
and [Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/);
Google SRE, [Handling overload](https://sre.google/sre-book/handling-overload/).

## Incident closure

A recurring outage closed by a restart alone (INC000731) is reopened as a
defect. An incident closes with a code fix or a named, ticketed follow-up.
