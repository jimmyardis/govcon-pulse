# GovCon Pulse

## Meta
| Field | Value |
| --- | --- |
| Last Active | 2026-12-08 |
| Status | shipping |
| Repo | jimmyardis/govcon-pulse (public) |
| Live | https://jimmyardis.github.io/govcon-pulse/ |

## Current State
Single self-contained `index.html` (Tailwind CDN + Chart.js), now owned and edited in this repo (no longer overwritten from outside deliveries). Keyword-only search works in both views: USAspending takes comma-separated keywords without NAICS, and the Opportunity Radar runs a SAM.gov title search per keyword when NAICS is blank. Live on GitHub Pages from `main` root.

## Next Action
Run one real Radar scan in a browser with a SAM.gov key to confirm the title search and browser access work against the live API.

## Blockers
None.

## Open Questions
- Should this get a custom domain or a link from another site?
- Shared SAM.gov access: proxy with the key server-side, or a scheduled fetch that publishes static JSON?
- The sample preview opportunities carry invented contracting-officer names and agency email addresses; keep, or genericise?

## Session Log
### 2026-12-08 (later)
- Decision: the project is owned here from now on; edit `index.html` directly.
- Keyword-only search: spending keywords split on commas (terms under 3 characters dropped, API limit); Radar sends each keyword as a SAM.gov `title` search when NAICS is blank (max 4, one call each), page size 50 to 100, duplicate notices merged; Grants.gov searched once per keyword.
- Tested: live keyword-only USAspending query; Radar flow in headless Chromium against a stubbed SAM.gov. Not tested against the real SAM.gov API (no key here).
- Still open: full-text SOW search needs the server-side index/proxy; sample-data contact names.

### 2026-12-08
- Replaced `index.html` with the newer delivery (`govcon_pulse_federal_market_intelligence_opportunity_radar.html`), unmodified: adds the Opportunity Radar (SAM.gov Opportunities v2 + Grants.gov search2), triage save/hide, SOW dossier.
- Checked before publishing: no hardcoded key; the SAM.gov key lives only in visitor localStorage.
- Decision pending: the owner wants recipients to use the tool without their own SAM.gov key. Advised against committing the key (quota burn, key tied to the personal account); recommended a server-side proxy.
- Not tested: live SAM.gov / Grants.gov calls from the browser (CORS unconfirmed).
### 2026-11-28
- Created public repo jimmyardis/govcon-pulse from the downloaded `federal_market_intelligence_govcon_pattern_explorer.html`, renamed to `index.html`, added a README.
- Enabled GitHub Pages (branch `main`, root); live URL returned 200 and matched the local file.
- Checked the file before publishing: no keys or private data, only calls to the public USAspending API.
- Not tested: the in-browser API calls themselves (no browser run this session).
