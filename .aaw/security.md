# Project Security Profile

This file maps the project's actual attack surface to the security workflows that should be used.
It is intentionally project-specific. Do not copy an entire security catalog into the project.

## 1. Project Security Classification

Mark only what applies:

- [x] Public web application (static search/tools/settings pages)
- [x] REST API (`GET /api/search`, `GET /api/channel` on Worker)
- [ ] GraphQL API
- [ ] Authentication / authorization / sessions
- [ ] OAuth 2.0 / OpenID Connect / SSO
- [ ] JWT
- [ ] Payments / financial data
- [ ] File upload / file processing
- [x] User-generated content / rich text / HTML (query text + API snippet titles rendered)
- [ ] Sensitive or regulated data
- [x] Secrets / API keys (`YOUTUBE_API_KEYS` server-only)
- [ ] Database exposed to untrusted input
- [x] Server-side network access / SSRF-sensitive features (proxy to googleapis — fixed host only; fixed YouTube `/c/` page GET for resolver custom URLs)
- [x] Cloud infrastructure (Cloudflare Worker)
- [x] Server-side persistent state: KV page tokens (`pt:v1:<sha256-16>:<n>`, 7-day TTL, no identity)
- [ ] Containers
- [ ] Kubernetes
- [ ] CI/CD or software supply chain
- [ ] Mobile application
- [ ] Desktop / endpoint application
- [ ] Network infrastructure
- [ ] LLM / AI application
- [ ] RAG / vector database
- [ ] MCP / agent tooling
- [ ] Cryptography / key management
- [x] Other: client-side third-party video-link targets (YouTube / Invidious / anonymz) and the public Invidious instance list; no server proxy or user data

## 2. Primary Attack Surface

- Untrusted users: search query text, operator prefixes, tools input (URL/handle/username), settings values.
- Public endpoints: `GET /`, `/tools`, `/settings` (static); `GET /api/search?...`, `GET /api/channel?...` (proxy). `/api/*` is gated to the Worker's own origin + localhost; headerless CLI/script requests still pass (abuse deterrence, not authentication).
- Authentication boundary: none in v1 (no login).
- Authorization boundary: none per user; the API origin gate blocks cross-site browser use of the proxy but is not an auth boundary.
- Sensitive data: `YOUTUBE_API_KEYS` — must never appear in responses, logs, or client JS.
- Server-side storage: `PAGE_TOKENS` KV entries for `?page=N`. Keys are a truncated SHA-256 of the effective upstream params; values are opaque YouTube page tokens; 7-day TTL; no raw query, IP, or user identity. Nothing is exposed back to clients beyond the existing `nextPageToken` fields.
- External services: `https://www.googleapis.com/youtube/v3/search`, `/channels`, `/videos`, `/playlistItems`, `/videoCategories`; `https://www.youtube.com/shorts/<videoId>` HEAD only for Shorts detection; `https://www.youtube.com/c/<encodedName>` GET only for resolver custom-URL canonical-ID lookup. Browser-side only: `https://api.invidious.io/instances.json` (public list, no key/user data), user-selected YouTube/Invidious link targets, privacy-enhanced `https://www.youtube-nocookie.com/embed/<id>?rel=0` embed links, and the `https://anonymz.github.io/?` wrapper for YouTube embed links (on by default).
- Files / parsing: query/operator parsing (`channel:`, `handle:`, `before:`/`after:`, `playlist:`); URL parsing for resolver; `UC…` → `UUSH…` channel-ID derivation for the API Shorts fallback; `/c/` HTML parsed only for canonical/externalId.
- Network egress: Worker → googleapis API + fixed `www.youtube.com/shorts` HEAD + fixed `www.youtube.com/c/<name>` GET (encoded slug, no cookies/API key, same-host redirects only, 3 MB parse cap); no open proxy. Browser → fixed public Invidious list endpoint (optional, only for video cards) and user-chosen external link targets; the Worker never proxies the instance list.
- Deployment/infrastructure: Cloudflare Worker secrets (prod) + local `.env` (never committed); `PAGE_TOKENS` KV namespace (pseudonymous page-token store, 7-day TTL).

## 3. Security Skill Routing

Selected for this surface only:

- Web/API: input validation + output encoding (XSS via video titles/descriptions), query allow-listing for `search.list` params, fixed-host egress.
- Secrets: server-only handling, no key reflection in errors, key-index status only (no values).
- Abuse: basic per-IP throttling consideration at Worker edge; quota-exhaustion messaging without oracle details; API origin gate for browser cross-site calls (same-origin + localhost; headerless clients still allowed by design).
- Storage: hash-only page-token keys, 7-day TTL, no raw query/IP/identity; writes are bounded by upstream search traffic (a search is needed to mint a token); KV failure degrades to page 1, never a 5xx.
- Third-party client data: Invidious instance JSON is untrusted; accept only plain `https:` origins with no credentials, never inject it as HTML, keep `redirect.invidious.io` as fallback, and never send keys or user search terms to it.

Do not invoke full pen-test, OAuth/JWT, mobile, container, or AI-security workflows for v1.

## 4. Selection Rule

```text
Public web + Worker REST proxy + server secrets
    -> trust boundaries (browser | worker | googleapis)
    -> attack surface (query input, resolver input, key handling, fixed egress)
    -> security domain (web app + API + secrets)
    -> primary assessment: targeted review (XSS/validation/egress/secrets)
    -> targeted tests + evidence
```

## 5. Security Gate Levels

- T-0001 (proxy/rotation): Level 1 — Security-Relevant → targeted secrets/egress/validation review + abuse tests.
- T-0002/T-0003/T-0004 (pages): Level 0/1 — normal verification + XSS/output-encoding check on rendered snippets.
- T-0015 (page-token KV): Level 1 — targeted storage review (hash-only keys, TTL, no identity, no query/key leakage) + failure-path test (missing/invalid token, KV unavailable).
- T-0016 (video links): Level 1 — targeted review of untrusted Invidious instance JSON (HTTPS origin validation), direct-embed referrer policy, external link `rel` scope, and no key/search data sent to third parties.

## 6. Evidence

Record per task:

```text
Security level:
Attack surface:
Skills/workflows used:
Tools/tests executed:
Findings:
Remaining uncertainty:
```
