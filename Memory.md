# Memory.md — NewsFeed-Google-AI-

## Port
3002

## Start command
```
node node_modules/tsx/dist/cli.mjs server.ts
```

## Key fixes applied (2026-08)
- PORT default changed from 3000 → 3002 in server.ts
- start.bat: replaced `node_modules\.bin\tsx.cmd` with `node node_modules\tsx\dist\cli.mjs`
- .env.local created with WATSONX + GEMINI keys
- test.mjs created

## Architecture
- Express + Vite (dev middleware mode)
- WatsonX inline helper (no shared module dependency)
- Google Gemini for news generation
- RSS feed parsing via rss-parser
- Google Sheets CSV for news data

## Security Audit — 28-Oct-2026
Created `risk.md`. **HIGH finding actioned:** `firebase-applet-config.json` (contains Firebase API key `AIzaSy...`) was NOT in `.gitignore` — **FIXED**: added to `.gitignore` in this session. Firebase project: `calcium-airlock-t83b3`. Recommend rotating the Firebase Web API key in Firebase Console if this repository was ever pushed to a remote. All WatsonX/Gemini keys are properly in `.env.local` (git-ignored). No exec/eval, no injection risks. Full findings in [`risk.md`](risk.md).

## Current Dependencies
- express 4.21, @google/genai 2.4, firebase 12.15, rss-parser 3.13, dotenv 17, React 19, Vite 6, tsx 4

## Phase 9–11 Audit Completion — 28-Oct-2026

### Phase 9: API/MCP Configuration
- `API_KEYS_CONFIG.md` created documenting: `WATSONX_API_KEY`, `WATSONX_PROJECT_ID`, `GEMINI_API_KEY`.
- Keys loaded via `shared/secrets.env` → `shared/load-env.js` (`loadSharedEnv()` wired into `server.ts`).
- **GEMINI_API_KEY is DEAD** (Google revoked it after it was accidentally exposed in a previous Memory.md commit). User must regenerate at https://aistudio.google.com/app/apikey.
- Model default updated in `server.ts`: `gemini-1.5-flash` → `gemini-2.0-flash`, `ibm/granite-3-8b-instruct` → `ibm/granite-4-h-small`.

### Phase 10: Dummy Data Removal
- No hardcoded dummy data found. All news content fetched from Google Sheets CSV and processed via RSS parser.
- `shared/dummy-ai.json` provides explicit offline fallback (labelled `provider: 'dummy'`) when both WatsonX and Gemini are unavailable — intentionally retained.

### Phase 11: Integration Status
- `firebase-applet-config.json` added to `.gitignore` (HIGH risk fix). Firebase key rotation recommended if repo was ever pushed to GitHub (project: `calcium-airlock-t83b3`).
- Shared env loader active: `shared/secrets.env` is the single source of truth for this project's AI keys.
- Remaining action: user must set new `GEMINI_API_KEY` in `shared/secrets.env` before AI news features work.
- Full findings: `risk.md`, `API_KEYS_CONFIG.md`.

## 08-Dec-2026 — Functional test pass (part of a MAHAKAL-wide testing sweep)

**Scope:** launched the standalone copy (`node node_modules/tsx/dist/cli.mjs server.ts`, :3002), tested every defined route, and the real frontend via headless-Edge Playwright.

**Tested and PASS:**
- `GET /api/config` — returns real `selectedSheetId`.
- `GET /api/public-sheet-info` — real Google Sheets metadata (title, tabs).
- `GET /api/public-sheet-news` — real news items from the published sheet CSV.
- `GET /api/news` — real live RSS hierarchy (`source: 'rss-live'`).
- `POST /api/generate-news` — end-to-end: WatsonX tier correctly reported unavailable, Gemini tier correctly attempted and failed, live-RSS fallback correctly engaged, final response still `success: true` with real (not fabricated) RSS content.
- Frontend (`/`) renders the actual news tree with real headline/source/date data, title "Daily Hierarchical News Reader" — no React render errors.

**Bug found and fixed:** `isFallback: false` was hardcoded on both fallback branches in `POST /api/generate-news` (the no-API-key branch at the old line ~553, and the Gemini-failed branch at the old line ~673) — i.e. the flag said "not a fallback" on the exact code paths that *are* the fallback. Confirmed live: current `GEMINI_API_KEY` is rejected by Google as **leaked** (`403 PERMISSION_DENIED: "Your API key was reported as leaked. Please use another API key."` — this is a different, more serious state than the earlier-documented "quota exhausted," and needs a fresh key from https://aistudio.google.com/app/apikey, not just a retry), and WatsonX's tier also failed, so every real request currently takes this exact fallback path. No frontend code reads `isFallback` today (dead field client-side), so this was never visibly wrong to a user, but it's still a real logic bug and matters for API correctness / any future UI that trusts the field. **Fixed:** both occurrences changed from `isFallback: false` to `isFallback: true` in `server.ts`. Re-tested after the fix: `POST /api/generate-news` now correctly returns `isFallback: true` on this path.

**Found, not fixed (flagged for the user):** the Gemini prompt in `/api/generate-news` instructs the model to produce "a spectacular, high-impact headline **as published on Moneycontrol, Reuters, or Bloomberg**" with "the real, realistic news link from that source" and "a numeric value matching the daily price/metric change" — i.e. it asks an LLM to *invent* attributed financial headlines/links/price-change numbers rather than ground them in real fetched data. This sits uncomfortably close to this workspace's standing no-fake-financial-data policy (any market/pricing data must flag `isLive:false`/`simulated:true` when not real) — the *output* schema has no such flag for AI-generated (as opposed to RSS-sourced) items, and a successful Gemini call would return these as indistinguishable from the real RSS items. Not touched in this pass since fixing it is a product-design decision (should this prompt exist at all, vs. requiring `googleSearch` grounding to be authoritative, vs. labeling AI-elaborated items distinctly) rather than a straightforward bug fix — flagging for the user to decide.

**Minor, not fixed:** `/favicon.ico` 404s (cosmetic, Vite dev-mode default, not worth a fix in this pass); the Vite HMR websocket (port 24678) failed to bind because another dev server in this workspace already held that port — dev-tooling noise, not a functional issue, no code change needed.

**Not tested:** Firebase auth path — no login UI/flow was found reachable from the frontend route tested; `firebase` is listed as a dependency but `risk.md`'s own LOW finding already flagged it may be unused dead code, consistent with what was observed.
