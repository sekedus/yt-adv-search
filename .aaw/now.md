# NOW

> Primary current-state snapshot and navigation layer.
> Keep this short. Do not turn it into a chronological diary.

## Workflow Phase

IDLE (T-0017 privacy-enhanced embeds + Anonymz default on COMPLETE + HDT PASS + COMMITTED 2026-12-14; B-0002 COMPLETE; M-0003 COMPLETE; no milestone).

## State Integrity

CONSISTENT — T-0017 is closed in `.aaw/tasks/done/`; no active task or milestone; B-0002 is closed in `.aaw/bug-fixes/done/`. `main` (5b4cf3b) and `origin/main` (0495a20) diverge by one commit each: origin holds the user's earlier manual embed edit, which T-0017 now supersedes in the new local commit; nothing is pushed.

## Current Milestone

None — M-0003 COMPLETE (closed 2026-10-22 by explicit user instruction). See `.aaw/milestones/M-0003-filter-topbar-settings.md`.

## Current Task

None — T-0017 COMPLETE + HDT PASS + COMMITTED. Record:
`.aaw/tasks/done/T-0017-privacy-embeds-anonymz-default.md`.
Last completed: T-0017; before that B-0002 (`.aaw/bug-fixes/done/`) and T-0016
(`.aaw/tasks/done/`).

## Current Step

T-0017 is closed: YouTube embeds use the privacy-enhanced
`https://www.youtube-nocookie.com/embed/<id>?rel=0` player, and `ytas.anonymz`
defaults to on (first load, Save default, Reset). Web/Invidious targets and the
Worker are unchanged. No product task is in progress.

## Objective

Keep the shipped app stable. Start new product work only on the user's next request.

## Next Action

Await the user's next request. Do not start new work unprompted.

## Current Blocker

None. The `PAGE_TOKENS` namespace id remains configured in `wrangler.toml`; deploy with `npx wrangler deploy` when ready. Local `wrangler dev` uses local Miniflare KV.

## Relevant Files

- `.aaw/tasks/done/T-0017-privacy-embeds-anonymz-default.md`
- `.aaw/bug-fixes/done/B-0002-search-refresh-not-persisted.md`
- `worker.js`
- `ARCHITECTURE-MAP.md`
- `README.md`
- `.aaw/verification.md`
- `.aaw/constraints.md`
- `.aaw/tasks/done/T-0016-flexible-video-links.md`
- `.aaw/tasks/done/T-0015-page-url-kv-tokens.md`
- `wrangler.toml`
- `public/index.html`

## Constraints

- Read `.aaw/constraints.md` before compatibility/platform decisions.
- Keys server-only; enrichment OFF default; only /settings Save writes `ytas.enrich`.
- Keep `.container`/filter/topbar class contracts; keep `ytas.*` keys.
- Video links: `ytas.videoLink` web/embed/invidious (web default), `ytas.anonymz` 0/1 (**1 default**, YouTube embed only), `ytas.invidiousMode` auto/manual (auto default; auto reads `api.invidious.io`, manual uses `redirect.invidious.io`). YouTube embeds use `https://www.youtube-nocookie.com/embed/<id>?rel=0`; direct embed links use `rel="noopener"`; anonymz embeds and other external links keep `noreferrer`. Anonymz never wraps web or Invidious links.
- Cache contract (B-0002): `caches.default` is the only result cache; `?fresh=1` bypasses the read and rewrites the entry; stored copies keep `public, max-age=<ttl>`; client copies are `no-store`; non-200 responses never overwrite an entry.

## Verification Snapshot

Status: T-0017 COMPLETE + HDT PASS (user PASS 2026-12-14) and COMMITTED. B-0002 COMPLETE + HDT PASS (2026-12-13 automated; user PASS 2026-12-14) and COMMITTED. T-0016 COMPLETE + HDT PASS and COMMITTED; M-0003 COMPLETE; AAW 0.8.2 upgrade applied 2026-11-09 (control-plane only).

Evidence:

- T-0017 automated PASS (2026-12-14): `node --check worker.js`; 6/6 inline scripts compile; Playwright 1.60 / Chromium 1223 against a local mock server (mocked `/api/search`, `/api/categories`, Invidious list; no real YouTube calls) 22/22 — fresh defaults wrap the embed with Anonymz and use `https://www.youtube-nocookie.com/embed/vid1?rel=0` (`noopener noreferrer`), settings checkbox on + Save stores `ytas.anonymz=1` + reload keeps it, saved off yields the direct embed with `rel="noopener"`, embed default with unset Anonymz wraps the primary link, Reset restores Anonymz on + web default, Web/Invidious links unchanged, 0 console/page errors. HDT PASS (user report 2026-12-14: "pass, commit").

- B-0002 automated PASS (2026-12-13): `node --check worker.js`; focused cache-refresh harness 22/22 (page 2 MISS→HIT A, refresh calls upstream once → B on page 2, reload after refresh = B as a HIT with no upstream call, page-1 entry untouched, failed refresh keeps the good entry, legacy `pageToken` still works, client `no-store`); cache/page-token regression harness 20/20 (search TTL first-write/default 1800/`cacheTtl` out of key, `fresh=1` + `no-cache` rewrite, errors uncached, q `%20`/literal plus/whitespace/empty, page 1→2→3 tokens TTL 604800, unvisited fallback without walking, invalid token replaced + page-1 fallback, no/throwing KV, HIT = zero KV+upstream, playlist, enrich, channel-scoped Shorts, channel 7-day + refresh + `v=2`, categories 1-month/region/refresh, origin gate); real Chromium (Playwright 1.60 / Chromium 1223) against the Worker behind a local mock server: fixed build → reload after refresh shows B (`x-cache-status: HIT`, no extra search), `HEAD:worker.js` build → reload shows A again (bug reproduced); `npx wrangler dev` smoke (local Miniflare + local KV): `/` `/tools` `/settings` `/styles.css` 200, `/api/search` + `/api/channel` 400 without params, cross-origin 403, API headers `cache-control: no-store` + `x-cache-status`; no quota spent.
- B-0002 HDT — PASS (user report 2026-12-14: "pass, commit"; deployed Worker, page-2 reload/Refresh/reload keeps the refreshed results). Record COMPLETE and committed.

- T-0016 automated PASS (2026-11-12/22): `node --check worker.js`; 6/6 inline scripts; Playwright/Chromium 15/15 before the rel/Anonymz follow-ups + 8/8 focused after them with mocked search/categories/instances (settings defaults + save/reload/reset + dirty guard; web/embed/Invidious primary + the other two actions; Shorts `/shorts/`; channel/playlist unchanged; embed-only Anonymz; Invidious source reset/preserve; auto highest-uptime HTTPS + invalid-data/fetch fallback; direct embed `rel="noopener"` vs anonymz/other links `noopener noreferrer`; embed-only Anonymz (web/Invidious direct); 360px settings/results/paging; 0 console/page errors; all API calls carry `page`); live `api.invidious.io` auto smoke selected `https://yt.chocolatemoo53.com/watch?v=vid1`; screenshots at 360px/1280px reviewed. Original HDT PASS ("all test pass"); dirty-guard HDT PASS ("test pass"); source + Anonymz-scope HDT PASS ("pass, close & commit", 2026-11-22). Task COMPLETE and committed.

- AAW 0.8.2 upgrade (2026-11-09): workflow-owned files reconciled against the official 0.8.2 template (`AGENTS.md`, Copilot adapter, workflow spec/migration/installation docs, `.aaw` policies, task template, manifest); project state, tasks, milestones, bug records, and README preserved; manifest reports `AAW_VERSION: 0.8.2` / `AAW_SCHEMA: 2`; no live workflow reference points at the legacy `dev/` state layout or an older control-plane version (historical migration tables and version history remain intentionally); state integrity checked; no product task created or executed.

- T-0014 automated PASS (2026-10-22): README structure check 0 prose lines >100 chars, 12 fences balanced, `<details>` 1/1, `<picture>` 2/2, 26 headings, 16 links / 0 broken anchors or relative targets, 27/27 required topic keywords; Chromium line-width probe (GitHub-like 16px) 138 lines measured, widest 665.9px (< ~900px target); diff vs `HEAD:README.md` 0 URLs added/removed, no numeric facts lost, commands unchanged (only Project layout descriptions shortened); GitHub-API render + 4 Chromium screenshots at 1280px reviewed. Fixed stale `#add-your-api-key-all-methods` anchor to `#add-your-api-key`.

- T-0013 automated PASS (2026-10-20): `node --check worker.js`; 6/6 inline scripts compile; Node harness with mocked upstream 16/16 (origin helper 8/8, cross-origin 403 without upstream call, same-origin/headerless 200, `Sec-Fetch-Site` 403, HEAD 200 = Short, HEAD 303 `/watch` = video, 1-day positive/negative cache + cache hit skips HEAD/API, HEAD canary failure → API fallback, single ambiguous HEAD → one API fallback, missing-playlist 404 caches false, non-scoped no checks, UUSH playlist direct, normal playlist HEAD, 40-video cap + `shortsDetectionLimited`, probe failure non-fatal/uncached, static not gated); real workerd HEAD smoke (`GAH8Je1kZ-A` → short, `82CX6WULNA0` → video; actual `shortCacheGet`/`shortCachePut` first request miss→true, second request hit); wrangler smoke (live cross-origin 403, static 200); Playwright/Chromium (mocked `/api/*`, no quota) tools channel image/title links + Invidious at 360px with no overflow, nav backdrop/outside close on all three pages, hamburger toggle, resize >700px close, desktop nav unchanged, exactly one Shorts badge with duration/playlist badges intact, 0 console errors. Found/fixed: missing `id="result"` on the Tools result section had disabled the existing ≤640px card row; mobile image now 140px and linked.
- T-0013 follow-up automated PASS (2026-10-22): `node --check worker.js` + 6/6 inline scripts; cache harness 7/7 (channel 7-day TTL + fresh rewrite; categories 1-month TTL + assignable filter + region key + fresh rewrite; search TTL key/read-only fresh; search default `max-age=1800`; q `%20` whitespace/space, literal plus, and empty-q rejection); T-0013 harness 16/16 regression; t0015 channel multi harness 15/15 (bare android/tensorflow 2, chrome/firebase 1; `/c/`, `/user/`, `/@`, `/channel/` exact forms; dedupe; cache/refresh); Playwright/Chromium 9/9 (mocked `/api/*`, no quota) includes bare-name multi cards/status/Refresh; live resolver checks confirm the same counts and `/c/chrome` 200, `/user/chrome` + `/@chrome` 404, `/@GoogleChrome` 200. Tools actions `Use in search` + `Invidious ↗`; status/cache/Refresh behavior; Shorts links; categories; 30-minute default; q encoding; clear-button aria/focus; 0 console/page errors.
- T-0013 HDT — PASS (user report 2026-10-22: "all test pass"; covers resolver links/Invidious, bare-name multi-check + exact URL forms, 403 gate, Shorts links/badges, nav, category/region, cache default, q encoding, clear ×). Task COMPLETE and committed.
- Doc audit (2026-10-19, user request): search.list / videos.list / videoCategories.list conformance re-checked — params + enum values match the reference; video-only filters are sent only with `type=video` (auto-coerced); `location` is always paired with a valid `locationRadius`; Category ids come from live `videoCategories.list`; dates are RFC 3339; exclude words use the `-` NOT operator; videos.list `id` batches ≤50 and never combines with maxResults; categories call uses `part=snippet` + `regionCode` only. No violations found; hardening ideas PL-0001..PL-0004.
- T-0012 automated (rev 8): static checks PASS (rev 8 section: More rows flex + wrap ≤720px, compact controls may stay next to the label, text-input + Category controls take the full row, qinfo/hint + clear wrapper span the row, flex rules scoped to ≤720px, desktop `.advrow` grid 200px/1fr/28px unchanged); Playwright/Chromium layout pass (360px: checkboxes + Channel type inline with label/?; Category label row + full-width select; Topic/Location/Radius label row + full-width input 252/280px; help info full width; ✕ still works in the More fields; 700px ≤720px flexible rows, no overlap/overflow; 900px + 1500px desktop grid restored; 0 console errors).
- T-0012 automated (rev 7): static checks PASS (rev 6 checks unchanged + input-clear.js compiles and never sets type=search; all 9 text inputs stay type="text"; all pages load `/input-clear.js`; sync calls in index + settings; `.inputclear`/`.clrbtn` CSS incl. `[hidden]` display none, Advanced 300px cap, resolve-row 280px, settings 6em; zero inline styles); wrangler smoke 200; Playwright/Chromium functional pass (6/6 index inputs wrapped + type=text; ✕ hidden→shown→clears+refocuses+hides; Reset + URL restore re-sync the ✕; #f-scope wrapper 300px, #region 6em, tools resolver fills; tools/settings ✕ work; search form one row desktop / stacked 360px; 0 console errors; mocked /api/search, no quota).
- B-0001 automated (fix): Playwright/Chromium with 3 mocked cards — Arabic, Latin+digit, plain Latin channel names all measure in screen order (channel → ` · ` → time; e.g. Arabic a 29→75, separator 75→85, time 85→147); legacy probe without isolation still breaks (separator 40→52, time fragments 31→176); `dir="auto"` + `unicode-bidi: isolate` on all rows; 0 console errors; light + dark screenshots.
- T-0012 automated (rev 6): static checks PASS (inline scripts compile; id refs + setRadio names + input names resolve; removed ids incl. qh-after/qh-before/qh-ex absent; Features + Video quality legends gone; Type value `episode` + legacy `type=show` read; full-word quality names definition/caption/license/dimension; Dates panel before Definitions with linked labels, aligned full-width After/Before inputs, `?` in the legend and a short combined info at the bottom; broadcast label defaults Disabled and flips Enabled/Disabled; exclude words input in the search form between keyword and Search (hidden label, placeholder `exclude words`), old Advanced row gone; search form wraps/stacks with a right-aligned submit; Advanced full-width rule lives outside the 1200px media query; 10 top-level fieldsets before Advanced; no qualgrid/qgroup; zero inline styles); wrangler smoke 200; Playwright/Chromium functional pass (exclude via Enter → q `-spoiler -clickbait` + `ex` URL key + "(exclusions)" note + reload/reset; Dates help toggle + row alignment + range round-trip/reload; submit hidden while Filters open and visible when closed; Episode/search + broadcast/quality regression; URL round-trip; 1500px/900px/360px search-form rows + Advanced width == filtergrid width; no overflow; 0 console errors) — upstream mocked, no quota spent.
- T-0012 HDT REQUIRED — PASS (user report 2026-10-19 "all pass"; covers the rev 6/7/8 steps incl. clear ✕ and the More layout).
- B-0001 HDT REQUIRED — PASS (user report 2026-10-19 "all pass"; RTL channel names keep the `channel · date` order).
- T-0011 automated + HDT REQUIRED — PASS (user report 2026-10-15).
- T-0010 automated PASS; T-0010 HDT REQUIRED — PASS (user report 2026-10-16).
- T-0008 COMPLETE (HDT PASS 2026-10-16).
- T-0009 COMPLETE (HDT PASS 2026-10-16).

## Commit Policy

Initial: ASK
Planning: ASK
Task: ASK

See `.aaw/commit-policy.md`.

## Last Checkpoint

`feat: privacy-enhanced embeds and anonymz on by default (T-0017)` — created 2026-12-14.
Earlier checkpoint: `fix: persist search refresh in the result cache (B-0002)` as
5b4cf3b (local) / 0495a20 (origin). The two B-0002 commits differ only in
`public/index.html`: the origin copy carries the user's earlier manual
`youtube-nocookie` embed edit; local does not. T-0017 supersedes that edit and is
not pushed yet.

## README Status

README rewritten in T-0014 for beginners: short one-idea paragraphs, prose wrapped at ≤100 chars (widest rendered line 665.9px), troubleshooting converted from a wide table to a scannable list, same topics/facts/links preserved (features, shortcuts, tools, settings, how it works, setup A/B/C, key setup, everyday use, quotas, troubleshooting, layout, contributors, notes, disclaimer, license); stale `#add-your-api-key-all-methods` anchor fixed. T-0015 updated the share/bookmark lines to mention the result page (`?page=`) and unvisited pages. T-0016 added video-link settings (default target, embed-only anonymz, Invidious auto/manual and source reset/preserve) and the direct-embed referrer note. B-0002 added the Refresh-persists lines ("How it works" + a Refresh bullet under Everyday use). T-0017 notes the privacy-enhanced `youtube-nocookie.com` embed player and states that Anonymz is on by default. Earlier T-0013 details remain accurate.

## Important Context

- M-0001 COMPLETE (T-0001..T-0004 in `.aaw/tasks/done/`).
- M-0002 COMPLETE (T-0005..T-0007 in `.aaw/tasks/done/`).
- M-0003 COMPLETE (closed 2026-10-22; T-0008..T-0013 + B-0001 COMPLETE and HDT PASS).
- T-0014 COMPLETE (standalone docs; README beginner rewrite; no milestone).
- B-0001 COMPLETE in `.aaw/bug-fixes/done/` (results-card meta RTL order; fixed in the same review as T-0012 rev 7; HDT PASS 2026-10-19).
- B-0002 COMPLETE in `.aaw/bug-fixes/done/` (search Refresh not persisted across reload; Worker cache now rewrites on bypass and client API responses are `no-store`; automated PASS + HDT PASS 2026-12-14).
- AAW migrated 0.7.4 -> 0.8.0 on 2026-10-22: AAW-managed state/policies moved from `dev/` to `.aaw/`; manifest schema 2; no product task created.
- AAW upgraded 0.8.0 -> 0.8.2 on 2026-11-09: routine control-plane upgrade; `.aaw/` layout and schema 2 preserved; lifecycle now requires `AWAITING_USER_REVIEW` before closing any task; no product task created.
- T-0015 COMPLETE: pseudonymous server-side storage (param hash + opaque page token, 7-day TTL, no identity/IP); `.aaw/constraints.md` and `.aaw/security.md` are updated. The real `PAGE_TOKENS` namespace id is in `wrangler.toml`.
- T-0016 COMPLETE: flexible video links in `public/settings.html` + `public/index.html`; no Worker change. All HDT gates passed; task moved to `.aaw/tasks/done/` and committed. The `.aaw` state files were reconciled after a repository reset on 2026-11-22.
- T-0017 COMPLETE: privacy-enhanced embeds (`www.youtube-nocookie.com/embed/...?rel=0`) and Anonymz default on; automated PASS 22/22 and HDT PASS 2026-12-14; supersedes the earlier manual edit preserved on `origin/main`.
- All product work through T-0016 is committed. The AAW 0.8.2 upgrade is a control-plane checkpoint only (ignored local `.env`, `data/`, and `.wrangler/` state remain).

## Do Not Change

- M-0003 is COMPLETE (closed 2026-10-22); do not reopen it without explicit user instruction.

## Resume Instruction

Read this snapshot first. Then inspect the active milestone/task and only the other durable artifacts relevant to the current request.
