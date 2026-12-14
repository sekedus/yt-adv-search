---
id: T-0017
type: feature # feature | fix | chore | research
status: COMPLETE # PLANNED | IN_PROGRESS | AWAITING_USER_DECISION | AWAITING_HDT | AWAITING_USER_REVIEW | BLOCKED | COMPLETE | CANCELLED
milestone: null # standalone task; no milestone
size: SMALL # SMALL | MEDIUM | LARGE
created: "2026-12-14"
updated: "2026-12-14"
hdt_requirement: REQUIRED # UNDECIDED | NOT_REQUIRED | REQUIRED
hdt_status: PASS # NOT_STARTED | AWAITING_USER | PASS | FAIL | DECLINED | NOT_APPLICABLE
cancellation_reason: null # Required text when status is CANCELLED; otherwise null
---

# T-0017 — Privacy-enhanced embeds + Anonymz on by default

## Objective

Make every YouTube embed link use the privacy-enhanced player
`https://www.youtube-nocookie.com/embed/<id>?rel=0` and turn the Anonymz wrapper
on by default.

## Size / Scope

SMALL — two browser pages plus docs/state. No Worker change, no quota change, no
server-side storage.

### In Scope

- `public/index.html`:
  - Embed URL target becomes
    `https://www.youtube-nocookie.com/embed/<id>?rel=0`.
  - `anonymzOn()` defaults to on when `ytas.anonymz` is unset.
  - `relForUrl()` recognises the new embed prefix (direct embed keeps
    `rel="noopener"`; Anonymz-wrapped embeds keep `noopener noreferrer`).
  - Comments describe the privacy-enhanced host and the new default.
- `public/settings.html`:
  - `ytas.anonymz` default becomes `1` (initial read, Save, Reset, defaults map).
  - The Anonymz hint says it is on by default.
- Docs/state: README, CONTEXT, ARCHITECTURE-MAP, project/constraints/security,
  roadmap, now.

### Out of Scope

- Web links (`youtube.com/watch?v=`, `/shorts/`) and Invidious links are
  unchanged.
- Invidious source behavior is unchanged.
- No Worker or API change.

## Acceptance Criteria

- [x] Embed target (default embed link and Embed action) is
      `https://www.youtube-nocookie.com/embed/<id>?rel=0`.
- [x] Anonymz is on with no saved value and after **Reset all to defaults**; it
      still wraps YouTube embeds only.
- [x] A direct (unwrapped) embed keeps `rel="noopener"`; an Anonymz-wrapped
      embed and every other external card link keep `noopener noreferrer`.
- [x] Web and Invidious links are unchanged; a saved `ytas.anonymz=0` stays off.

## Verification

Automated checks and expected results:

```text
node --check worker.js                      # PASS (worker untouched)
inline script compilation (public/*.html)   # PASS (6/6)
Playwright/Chromium with mocked /api/*      # PASS (22/22)
```

HDT decision reason: the change is browser-visible behavior (rendered card
links, settings defaults, Save/Reset persistence), and `.aaw/verification.md`
marks UI interaction HDT REQUIRED.

HDT steps (2026-12-14):

1. Open the app (deployed site, or `npx wrangler dev` for the local Worker).
2. Search for anything and find a video result. Click **Embed ↗**. Expect the
   address to start with `anonymz.github.io/?https://www.youtube-nocookie.com/embed/...?rel=0`
   and the embed to open with no related-video grid.
3. Open **Settings**. On a browser that never changed this setting, **Anonymz** is
   checked. Untick it, click **Save**, return to the results, and click
   **Embed ↗**: it should open `https://www.youtube-nocookie.com/embed/...?rel=0`
   directly. Tick it again and **Save** to restore the wrapper.
4. On Settings, click **Reset all to defaults** and confirm: **Anonymz** is
   checked again and the default link returns to YouTube web.
5. On a result card, the **Web ↗** and **Invidious ↗** buttons still open
   `youtube.com/watch?v=...` and the Invidious site (no wrapper).

Report PASS/FAIL and any unexpected link, or the browser console text if a page
misbehaves.

## Pending Decision

None.

## Notes / Evidence

Implementation:

- `public/index.html`: embed target
  `https://www.youtube-nocookie.com/embed/<id>?rel=0`; `anonymzOn()` fallback
  `1`; `relForUrl()` prefix updated.
- `public/settings.html`: `DEFAULTS`, initial checkbox read, and Reset use
  `ytas.anonymz=1`; hint says "On by default."

Automated evidence (2026-12-14): `node --check worker.js` PASS; all 6 inline
scripts compile; Playwright 1.60 / Chromium 1223 against a local mock server
(mocked `/api/search`, `/api/categories`, Invidious list; no real YouTube calls)
22/22 PASS — fresh defaults (Anonymz on, wrapper URL, `noopener noreferrer`),
settings checkbox on + Save stores `1` + reload keeps it, saved off
(`noopener` direct embed, Web/Invidious unchanged), embed default with unset
Anonymz wraps the primary link, Reset restores Anonymz on + web default, and
0 console/page errors.

HDT PASS (user report 2026-12-14: "pass, commit"). Task COMPLETE.

## Affected Durable Artifacts

- `README.md`, `CONTEXT.md`, `ARCHITECTURE-MAP.md`
- `.aaw/project.md`, `.aaw/constraints.md`, `.aaw/security.md`
- `.aaw/roadmap.md`, `.aaw/now.md`

## Commit Checkpoint

Suggested commit message:

```text
feat: privacy-enhanced embeds and anonymz on by default
```

Commit status: `COMMITTED 2026-12-14`

## Handoff

COMPLETE 2026-12-14. Automated checks PASS (22/22 focused Playwright) and HDT
PASS. Task record moved to `.aaw/tasks/done/` and committed. No Worker change.
