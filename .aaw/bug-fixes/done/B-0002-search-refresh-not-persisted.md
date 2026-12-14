---
id: B-0002
type: bug
status: COMPLETE
created: "2026-12-13"
updated: "2026-12-14"
milestone: null
size: SMALL
hdt_requirement: REQUIRED
hdt_status: PASS
cancellation_reason: null
---

# B-0002 — A page-2 Refresh is lost on reload (stale cached results come back)

Frontmatter is the canonical source for record metadata. Do not add a second `Status` field in the body.

## Observed

User report (2026-12-13):

1. Search `deepseek` with sort by `date` and enrichment on.
2. Go to page 2; reload page 2 → cached content **A**.
3. Click **Refresh** on page 2 → content changes to **B**.
4. Reload page 2 again → cached content **A** returns.

Refresh worked for that one response, but the next reload showed the older cached page-2 body again.

## Expected

A manual **Refresh** replaces the cached result set. Reloading the same page afterwards should keep showing the refreshed content (B) until the cache time expires or another refresh runs.

## Reproduction

1. Search with `order=date` + enrichment (any query with more than one page).
2. Open page 2, reload (cache HIT), click **Refresh** (content changes), reload.
3. Reproduced deterministically with a mocked Worker (`worker.js` at `HEAD` = `295640f`) in real Chromium: page-2 flow ids `p2-first-0,p2-second-0` → refresh `p2-first-1,p2-second-1` → reload back to `p2-first-0,p2-second-0`.

## Impact

The Refresh button only produced a one-off view. Every later reload (and any page that reached the same URL) kept serving the older cached body for the full cache TTL (30 minutes by default, up to 1 hour), so a user could not make refreshed results stick. No security, quota, or data-loss impact.

## Root Cause (evidence-based)

Two independent cache layers both kept the pre-refresh body:

1. **Worker cache:** `/api/search` called `cachedApi(...)` without `writeOnBypass`, so `?fresh=1` skipped the cache read but never wrote the new body back. The stale `caches.default` entry stayed until its TTL expired. `/api/channel` and `/api/categories` already used `writeOnBypass: true`; search was the only inconsistent endpoint (T-0013 had recorded "search bypass remains read-only").
2. **Browser HTTP cache:** cache HITs were returned to the browser with the stored `cache-control: public, max-age=<ttl>`, so Chromium could satisfy later reloads of the same `/api/search?...&page=2` URL from its own HTTP cache without asking the Worker at all. A `fresh=1` request uses a different URL and therefore never repaired that browser entry.

Evidence: mocked Node harness (page-2 reload after refresh returned content A while the fresh request had returned B) and the Chromium run above, where the pre-fix HIT response carried `cache-control: public, max-age=1800`.

## Fix

`worker.js` only (no UI change needed):

- `/api/search` now passes `writeOnBypass: true`, so `?fresh=1` (and a `Cache-Control: no-cache/no-store` request) bypasses the read **and** rewrites the cache entry, matching channel/categories.
- `withCacheStatus()` now stamps every API response served to the client with `cache-control: no-store`. The Worker cache remains the single result cache (the stored copy still carries `public, max-age=<ttl>` for `caches.default`), so a browser or intermediary cannot replay an older body over a refreshed Worker entry.
- `ARCHITECTURE-MAP.md` and `README.md` updated; cache comment in `worker.js` corrected.

## Verification

Automated checks run by the agent (no YouTube quota spent):

- `node --check worker.js` — PASS.
- Focused reload-after-refresh harness (mocked `caches.default`, mocked upstream, mocked `PAGE_TOKENS`): 22/22 PASS — page 1 stores `:2`; page 2 MISS→HIT A; refresh `fresh=1` calls upstream once, returns B, stays on page 2; reload after refresh returns B as a HIT with no upstream call; page 1 entry untouched; failed refresh leaves the good entry intact; legacy `pageToken` still works; every response is `no-store`.
- Cache/page-token regression harness: 20/20 PASS — search TTL (first write wins, default 1800), `cacheTtl` out of the key, `fresh=1` and `no-cache` rewrite, errors not cached, q `%20`/literal plus/whitespace-only/empty, page 1→2→3 tokens (TTL 604800), unvisited-page fallback without walking, invalid token replaced and page-1 fallback, no/ throwing KV degradation, cache HIT = zero KV/upstream, playlist scope cache + refresh, enrichment cached, channel-scoped Shorts caching, channel 7-day HIT + fresh rewrite + `v=2`, categories 1-month/region/fresh, origin gate.
- Real Chromium (Playwright 1.60, Chromium 1223) against the Worker behind a local mock server: page 2 → reload (HIT A) → Refresh (B, `no-store`) → reload shows **B** as a HIT with no new upstream search. Same run against `HEAD:worker.js` shows **A** after refresh (bug reproduced).
- `npx wrangler dev` smoke (local Miniflare, local KV): `/` `/tools` `/settings` `/styles.css` 200; `/api/search` and `/api/channel` without required params 400; cross-origin `/api/search` 403 without upstream; API responses carry `cache-control: no-store` + `x-cache-status`. No quota spent.

HDT decision reason:

REQUIRED — the bug is only observable in a deployed Worker with a real YouTube key (cache HIT → Refresh → reload). The agent verified logic and browser-cache behavior with mocks, but the user's exact flow must be confirmed after `npx wrangler deploy`.

HDT steps (after deploy):

1. Search `deepseek`, set sort to **date**, turn enrichment on, open page 2.
2. Reload (status shows `(cached)`), then click **Refresh** (status shows `(fresh)`).
3. Reload again. Expected: the same refreshed results stay (status `(cached)`, no jump back to the old list). Previously the old list came back.

HDT result: **PASS** — user report 2026-12-14 ("pass, commit") after deploying the Worker, covering the deployed reload-after-refresh flow on page 2.

## Risk / Prevention

- Cache entries are still written with `public, max-age=<ttl>` for `caches.default`; only client-facing copies are `no-store`. A refresh that fails (non-200) still does not overwrite the cached entry.
- Requests to `/api/*` now always reach the Worker instead of being replayed by the browser HTTP cache. That is the intended architecture (the Worker cache absorbs repeat searches) and does not change quota use.
- Prevention: any endpoint that offers a manual Refresh must bypass **and** rewrite (same flag), and client responses must never advertise a shared max-age for data the Worker itself caches.

## Related

- Task: none (standalone bug fix; no milestone)
- Milestone: none
- ADR: none
- Commit: COMMITTED — `fix: persist search refresh in the result cache (B-0002)` (see `.aaw/now.md` Last Checkpoint)

## Commit Checkpoint

```text
fix: persist search refresh in the result cache (B-0002)
```

Commit status: `COMMITTED` (see `.aaw/now.md` Last Checkpoint).
