# Codebase Blueprint: YotaLeague

> Auto-generated and maintained by **blublu**. Source code is the ultimate truth.
> Last verified against source commit: `4d56729` (+ uncommitted `.agents/` additions)

---

## 1. Project Overview

- **Name**: YotaLeague
- **Core Purpose**: Serverless PWA for running eFootball/FIFA tournaments: single/double elimination brackets, round-robin leagues with standings, face-detection club roulette, and shareable result posters.
- **Primary Tech Stack**: Vanilla HTML5, CSS3, ES2022 JavaScript; Supabase (PostgreSQL + PostgREST + Anonymous Auth); face-api.js 1.7.12; html2canvas 1.4.1; no build step.
- **Target Platform**: Modern mobile/desktop browsers as an installable PWA; static hosting on GitHub Pages (also Vercel-compatible).
- **Repository Pattern**: Single-repo, no-build static SPA served from the repository root.

---

## 2. Entry Points

| Entry Point | File Path | Type | Purpose / Trigger |
| :--- | :--- | :--- | :--- |
| SPA Shell | `index.html` | Static HTML | Loads Supabase (deferred)/config/app, renders setup and modals, registers the service worker. `html2canvas` is no longer loaded here. |
| Client App | `app.js` | Browser Script | All UI rendering, tournament domain logic, Supabase persistence, roulette, and poster export |
| Service Worker | `sw.js` | PWA Worker | Network-first caching of the app shell; bypasses non-GET requests |
| DB Bootstrap | `db.sql` | SQL Script | Creates tables, seeds `club_roulette`, enables RLS and public policies |
| Production Deploy | `.github/workflows/deploy.yml` | GitHub Actions | Injects Supabase secrets into `config.local.js` and publishes GitHub Pages |
| DB Keep-Alive | `.github/workflows/wake-supabase.yml` | GitHub Actions Cron | Inserts `SYSTEM_WAKEUP` rows daily at 06:00 UTC to prevent Supabase free-tier pause |
| Local Config Template | `config.local.example.js` | JS Template | Documents the `window.__APP_CONFIG__` contract for local development |

---

## 3. Directory Structure

```text
YotaLeague/
├── .agents/
│   ├── codebase-map.md        # This blueprint (blublu)
│   └── skills/                # blublu, antislop, antislop-ui, antislop-layoutmobile
├── anti-slop/                 # antislop audit reports (audit-NNN-YYYY-MM-DD.md)
├── .github/workflows/         # deploy.yml, wake-supabase.yml
├── docs/                      # Architecture, setup, security, roadmap, changelog
├── app.js                     # SPA controller + tournament engine (2,215 lines)
├── index.html                 # SPA shell, tournament setup, modals
├── style.css                  # Neo-brutalist arcade tokens, bracket/standings/roulette/poster styles
├── sw.js                      # PWA service worker (cache: yota-league-v6)
├── manifest.json              # PWA name, icons, standalone display
├── db.sql                     # Schema, club seed data, RLS policies
├── config.local.example.js    # Local credential template
├── vercel.json                # Static output config ("outputDirectory": ".")
└── README.md                  # Indonesian project overview
```

---

## 4. Architecture Overview

- **Architectural Style**: Serverless client-side monolith. All business logic runs in the browser; Supabase PostgREST is the only data boundary.
- **Layering & Separation of Concerns**:
  - **Presentation Layer**: `index.html` + `style.css` + `render()`, `renderRoundRobin()`, `renderEliminationBracket()`, `renderBlacklist()` in `app.js`.
  - **Domain / Business Layer**: bracket generators (`generateSingleElimination`, `generateDoubleElimination`, `generateRoundRobin`), `smartShuffle`, `advanceWinner`, `resetDependentMatches`, standings math.
  - **Data / Infrastructure Layer**: supabase-js client `db`, `saveState`/`loadState`, `saveStandings`/`loadStandings`, `checkExistingTournament`.
  - **Integration Layer**: face-api.js (lazy-loaded), html2canvas, GitHub Actions secret injection, service worker cache.
- **Cross-Cutting Concerns**: Anonymous session identity, one mutable global `state` object, JSONB mirroring of tournament state, Indonesian UI copy, cache-busting via `?v=4`/`?v=5` and `CACHE_NAME = yota-league-v6`.

---

## 5. Module Registry

| Module | Path | Responsibility | Dependencies | Status |
| :--- | :--- | :--- | :--- | :--- |
| `AppShell` | `app.js` | SPA layout and DOM wiring (`index.html`, `style.css`), app status region, dialog controller (focus trap/Escape/focus return), setup-form wiring, bracket/standings/blacklist rendering, score and share modals (L13-141, L250-405, L885-1465) | `SetupAuth`, `TournamentEngine`, `Persistence` | [Verified] |
| `TournamentEngine` | `app.js` | Bracket and round-robin generation, BYE handling, winner propagation, score validation, standings updates, leg-2 activation (L407-884, L1466-1601, L1760-1801) | `AppShell` state, `Persistence` | [Verified] |
| `Persistence` | `app.js` | Load/save tournament state and standings to `state_turnamen`; hydrate latest tournament (L1602-1759) | `Supabase` PostgREST, `AppShell` state | [Verified] |
| `SetupAuth` | `app.js` | Anonymous sign-in, tournament creation, player batch insert, scoped tournament reset (L143-205, L260-405) | `Supabase` Auth/DB, `TournamentEngine`, `Persistence` | [Verified] |
| `ClubRoulette` | `app.js` | Category selection, camera stream, TinyFaceDetector loop, gacha spin and overlays (L1802-2144) | `Supabase` DB, face-api.js CDN | [Verified] |
| `SharePoster` | `app.js` | Populate result card, lazy `loadHtml2Canvas()`, Web Share API or PNG download (L2145-2280) | `AppShell`, html2canvas CDN | [Verified] |
| `PWAShell` | `sw.js` | Offline app-shell cache, installability, service-worker registration (`manifest.json`, `index.html` L241-253) | Browser Cache API | [Verified] |
| `DatabaseSchema` | `db.sql` | 5 tables, 51 seeded clubs, RLS enablement, public policies | Supabase PostgreSQL | [Verified] |
| `CICD` | `.github/workflows` | Secret injection and GitHub Pages deploy (`deploy.yml`), daily Supabase keep-alive (`wake-supabase.yml`) | GitHub Actions, GitHub Secrets | [Verified] |

---

## 6. Dependency Mapping

```mermaid
graph TD
    Index["index.html"] --> Config["config.local.js"]
    Index --> SupabaseSDK["@supabase/supabase-js@2 CDN"]
    Index --> Html2Canvas["html2canvas 1.4.1 CDN"]
    Index --> App["app.js"]
    Index --> SW["sw.js"]
    App --> SupabaseSDK
    App --> FaceAPI["face-api.js 1.7.12 CDN"]
    App --> Html2Canvas
    SupabaseSDK --> Auth["Supabase Anonymous Auth"]
    SupabaseSDK --> PostgREST["Supabase PostgREST"]
    PostgREST --> Postgres[("PostgreSQL")]
    SW --> Cache[("Browser Cache API")]
    Deploy["deploy.yml"] --> Secrets["GitHub Secrets"]
    Deploy --> Pages["GitHub Pages"]
    Wake["wake-supabase.yml"] --> PostgREST
```

- **Dependency Rules**:
  - `app.js` is a single first-party script; there are no ES module imports. New behavior must be grouped by section banner and must not create a second global state object.
  - All writes to tournament state go through `saveState()`; standings writes go through `saveStandings()`.
  - `config.local.js` is the only credential boundary and is gitignored/injected at deploy time. Never commit it.

---

## 7. Main Data Flows

### Flow 1: App Bootstrap & Session Restore
1. `index.html` loads `config.local.js`, supabase-js, html2canvas, then `app.js`.
2. `app.js` reads `window.__APP_CONFIG__` and creates the Supabase client `db`.
3. `DOMContentLoaded` calls `db.auth.getSession()`; if absent, `signInAnonymously()` and stores `state.userId`.
4. `checkExistingTournament()` selects the latest `tournaments` row for `user_id`, loads `tim`, `state_turnamen`, and standings.
5. `render()` shows the bracket section if matches exist, otherwise the setup section.

### Flow 2: Tournament Creation
1. Setup form validates player count (even ≥2 for elimination; ≥2 for round robin).
2. Inserts `tournaments` (`nama`, `sistem`, `user_id`) and batch-inserts `tim` rows with client-generated UUIDs.
3. Calls `generateBracket()` or `generateRoundRobin()`, then `saveState()`, then `render()`.

### Flow 3: Score Input & Propagation
1. Pending match opens `openScoreModal()`; scores are parsed and elimination draws are rejected.
2. Red-card inputs are split by comma into `redCardsA`/`redCardsB`.
3. Round robin: `revertRoundRobinStandings()` on edit, then `updateRoundRobinStandings()` and `saveStandings()`.
4. Elimination: set `winner`/`winnerId`; on winner change, `resetDependentMatches()` clears downstream results, then `advanceWinner()` routes the winner and, for double elimination, the loser.
5. `saveState()` persists the full match array; `render()` refreshes the UI; Leg 2 may be activated and completion checked.

### Flow 4: Persistence
1. `saveState()` selects the newest `state_turnamen` row by `tournaments_id`.
2. Existing row → `update(data_pertandingan, standings?, updated_at)`; otherwise → `insert` with `tournaments_id` and `user_id`.
3. `loadState()` restores `data_pertandingan` and reads up to 50 `log_activity` rows by tournament **name**.
4. `loadStandings()` restores the standings JSONB or initializes zeroed standings from players.

### Flow 5: AR Club Roulette
1. Category button loads `club_roulette` filtered by `kategori` (or all rows for `All`).
2. `getUserMedia` opens the front camera; face-api.js and TinyFaceDetector weights lazy-load from jsDelivr.
3. Detection runs every 200 ms; a 10-frame grace buffer keeps the last detections while a face briefly leaves frame.
4. Gacha performs 20 spins at 100 ms, then assigns unique random clubs per detected face and renders result overlays.

### Flow 6: Share Poster
1. Clicking a completed match populates the result card (stage, teams, players, score, optional two-leg aggregate).
2. `html2canvas` renders the card at scale 3.
3. Uses `navigator.share({ files })` when available, otherwise downloads `YotaLeague-Result.png`.

---

## 8. API Mapping

*No custom backend API. The client calls Supabase Auth and PostgREST directly.*

| Method | Route / Endpoint | Module | Auth Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/v1/signup` (`signInAnonymously`) | `SetupAuth` | Anon key | Creates/restores an anonymous Supabase session |
| `POST` | `/rest/v1/tournaments` | `SetupAuth` | Anon JWT | Creates a tournament row |
| `GET` | `/rest/v1/tournaments?user_id=eq.{id}&order=created_at.desc&limit=1` | `Persistence` | Anon JWT | Finds the latest tournament for the current user |
| `POST` | `/rest/v1/tim` | `SetupAuth` | Anon JWT | Batch-inserts players/teams |
| `GET` | `/rest/v1/tim?tournaments_id=eq.{id}` | `Persistence` | Anon JWT | Loads players for a tournament |
| `GET` | `/rest/v1/state_turnamen?tournaments_id=eq.{id}&order=updated_at.desc&limit=1` | `Persistence` | Anon JWT | Loads matches/standings |
| `PATCH` | `/rest/v1/state_turnamen?id=eq.{id}` | `Persistence` | Anon JWT | Updates matches/standings |
| `POST` | `/rest/v1/state_turnamen` | `Persistence` | Anon JWT | Creates the first state row |
| `GET` | `/rest/v1/log_activity?tournaments_nama=eq.{name}&order=timestamp.desc&limit=50` | `Persistence` | Anon JWT | Loads activity history (read-only in app) |
| `GET` | `/rest/v1/club_roulette?kategori=eq.{category}` | `ClubRoulette` | Anon JWT | Loads clubs for the roulette |
| `DELETE` | `/rest/v1/{log_activity,state_turnamen,tim,tournaments}` | `SetupAuth` | Anon JWT | Scoped delete of the active tournament on "Akhiri" (`tournaments_id` / `id` + `user_id`, `tournaments_nama`) |

---

## 9. Database Mapping

- **Database Engine**: PostgreSQL (Supabase managed).
- **ORM / Query Builder**: `@supabase/supabase-js@2` PostgREST query builder; no ORM.
- **Migration System**: Manual execution of `db.sql` in the Supabase SQL editor; no migration runner.
- **Core Entities & Tables**:
  - `tournaments`: `id` uuid PK, `nama`, `sistem` (`single`/`double`/`round_robin`), `rr_type` nullable, `user_id` uuid nullable, `created_at`.
  - `tim`: `id` uuid PK (client-generated), `tournaments_id` FK → `tournaments` cascade, `nama_pemain`, `nama_tim`, `user_id`, `created_at`.
  - `state_turnamen`: `id` uuid PK, `tournaments_id` FK cascade, `data_pertandingan` jsonb, `standings` jsonb, `user_id`, `updated_at`.
  - `log_activity`: `id` uuid PK, `tournaments_nama`, `deskripsi`, `skor`, `pemenang`, `timestamp`.
  - `club_roulette`: `id` serial PK, `nama`, `logo_url`, `kategori` (8 categories, 51 seeded rows).
- **Security**: RLS is enabled on all 5 tables, but each has a `"Public Access"` policy using `true`/`true` for all operations. `user_id` is stored but not enforced by policies.
- **Seed Behavior**: `db.sql` runs `delete from club_roulette` before inserting, so re-running it replaces the club catalog.

---

## 10. External Integrations

| Service / Client | Integration Point | Credentials / Env Var | Purpose |
| :--- | :--- | :--- | :--- |
| Supabase | `app.js` L3-11 | `window.__APP_CONFIG__.supabaseUrl`, `supabaseAnonKey` (CI: `SUPABASE_URL`, `SUPABASE_ANON_KEY`) | Auth + PostgREST persistence |
| supabase-js 2.x | `index.html` L14 (`defer`) | Public jsDelivr CDN | Browser data/auth client |
| face-api.js 1.7.12 | `app.js` L1721-1740 | Public jsDelivr CDN + TinyFaceDetector weights | Face detection for Club Roulette |
| html2canvas 1.4.1 | `app.js` `loadHtml2Canvas()` | Public cdnjs CDN | Result-card screenshot export; injected on first export, not at page load |
| Wikimedia / Wikipedia | `db.sql` seed `logo_url` values | Public URLs | Club and national-team crests |
| GitHub Pages + Actions | `.github/workflows/*.yml` | `SUPABASE_PROJECTS_JSON` (keep-alive) | Static hosting, secret injection, DB wake-up |
| Web Share API | `app.js` L2039-2054 | Browser capability | Native share sheet on supported devices |

---

## 11. Project Conventions

- **Build Model**: No package manifest, bundler, transpiler, linter, or test runner. Edit static files directly.
- **Cache Busting**: Bump `?v=N` on `style.css`, `app.js`, and `manifest.json` references, and bump `CACHE_NAME` in `sw.js`.
- **State Contract**: One mutable global `state` (`userId`, `turnamenId`, `nama`, `sistem`, `rrType`, `players`, `matches`, `logs`, `standings`). Mutate then persist, then re-render.
- **Match Contract**: `id`, `round`, `roundName?`, `matchIndex`, `playerA/B`, `scoreA/B`, `winner`, `winnerId`, `status` (`pending`/`waiting`/`completed`), `nextMatchId/Slot`, `nextLoserMatchId/Slot`, `isBye`, `isLoserBracket`, `isGrandFinal`, `leg`, `redCardsA/B`.
- **Identifiers**: Client IDs use `crypto.randomUUID()`; teams/players are persisted with their client ID.
- **UI Language**: Indonesian labels and alerts; code identifiers and comments mix Indonesian and English.
- **DOM Style**: `getElementById` + template-literal `innerHTML`, section banner comments (`// =====`). Any user-supplied string interpolated into `innerHTML` must pass through `escapeHtml()`. Clickable match cards are real `<button type="button">` elements; non-clickable (`waiting`) cards stay `div`.
- **Dialog Contract**: All modals open/close through `openDialog()` / `closeDialog()` (focus moves in, Tab is trapped, Escape closes, focus returns to the trigger). Never toggle `.hidden` on a modal directly.
- **App Status Contract**: `setStatus(kind, message, actionLabel?, action?)` / `clearStatus()` drive the single `#app-status` live region; kinds are `loading` and `error`.
- **Accessibility Baseline**: no `maximum-scale`/`user-scalable` in the viewport, visible `:focus-visible` ring on every control, 44 px minimum target height, labelled form fields, heading order `h1 → h2 → h3`, `prefers-reduced-motion` honored.
- **Secrets**: Only via `config.local.js` / CI secrets; placeholder values in examples. Never index or print real keys.
- **Styling**: CSS custom properties on `:root`; neo-brutalist arcade system (pitch ink `--ink`, chalk `--chalk`, one signal amber `--signal`, pitch green `--pitch`, one alert red for destructive controls only), 2 px hard rules, 0/2 px radii, 8/16/32 spacing, `clamp()` display type, press/sheet/once-spin motion; responsive layout with mobile camera support. Contrast pairs must clear WCAG AA 4.5:1 (signal actions use `--signal-ink` text).

---

## 12. Important Business Rules

1. Single/double elimination require an even player count ≥2; round robin accepts any count ≥2.
2. Double elimination is hardcoded for 2, 4, or 8 players; 2 players use the single-elimination path, and other even counts show an alert then fall back to single elimination.
3. Draws are rejected in elimination matches; draws are allowed and worth 1 point in round robin.
4. Single elimination pads to the next power of two, places BYEs last in round 1, and auto-completes/advances them.
5. Double elimination routes winners via `nextMatchId`/`nextSlot` and losers via `nextLoserMatchId`/`nextLoserSlot`; elimination occurs on the second loss, ending at the Grand Final.
6. Round robin pairs every player once (single) or twice with reversed home/away (double); Leg 2 stays `waiting` until every Leg 1 match is `completed`.
7. Round-robin points are 3 for a win, 1 for a draw, 0 for a loss; standings sort by points, then goal difference (GF is not a tiebreaker in code).
8. Double-leg round-robin Leg 2 displays and shares the aggregate score of Leg 1 + Leg 2.
9. Editing a completed elimination match resets downstream matches only when the winner changes.
10. On page load, the latest tournament for the current anonymous user is resumed automatically.
11. Red cards are accumulated per team across matches and rendered in the blacklist panel with a `BANNED` badge.

---

## 13. Known Limitations & Technical Debt

- [x] ~~**[High] Global destructive reset**~~: fixed 2026-12-14, "Akhiri" deletes only the active tournament (`tournaments_id`, `tournaments_nama`, `id` + `user_id`) instead of wiping every user's rows.
- [ ] **[High] Open RLS**: `"Public Access"` policies allow any anon-key client to read/write all data; `user_id` is recorded but never enforced.
- [x] ~~**[High] Stored XSS surface**~~: fixed 2026-12-12, every user string interpolated into `innerHTML` now passes through `escapeHtml()`.
- [x] ~~**[Medium] `rr_type` not persisted**~~: fixed 2026-12-14, tournament creation now inserts `rr_type: state.rrType` so double round-robin survives reload.
- [ ] **[Medium] Activity log unused by app**: `log_activity` is read on load but never inserted after scores; only the wake-up workflow writes `SYSTEM_WAKEUP` rows.
- [ ] **[Medium] Docs drift**: `docs/ARCHITECTURE.md` refers to a `turnamen` table and claims realtime subscriptions/log inserts that the source does not implement.
- [x] ~~**[Medium] 8-player double-elim bracket**~~: fixed 2026-12-14, `m12` renamed from `"Lower Bracket Final"` to `"Upper Bracket Final"`; `m13` (`isLoserBracket: true`) remains `"Lower Bracket Final"` feeding the Grand Final.
- [x] ~~**[Medium] Reset loses session identity**~~: fixed 2026-12-14, "Akhiri" preserves `state.userId` and hides `#round-robin-options` so new tournaments can be created immediately without reloading.
- [ ] **[Medium] No automated quality gates**: No tests, linting, type checking, or build validation.
- [ ] **[Low] Round-robin generation**: Uses all-pairs enumeration plus `smartShuffle` with a deadlock fallback, not the circle method; O(n²) memory and biased `Math.random()` sorting.
- [ ] **[Low] Completion check**: `checkTournamentComplete()` computes an unused champion and only alerts the user to check standings.
- [ ] **[Low] Name-keyed logs**: `loadState()` filters logs by tournament name, so duplicate/renamed tournaments collide.
- [ ] **[Low] Broad deploy artifact**: GitHub Pages uploads the whole repository, including `db.sql`, `docs/`, and `.agents/`.
- [ ] **[Low] No realtime sync**: State changes require a manual reload to appear on other devices despite the README claim.

---

## 14. Recent Architectural Changes

- **2026-12-14 (Logic & Persistence Fixes)**: Fixed A-01 (`btnKembali` / "Akhiri" now deletes only the active tournament scoped by `turnamenId`/`userId`/`nama`, checks Supabase delete errors, preserves `state.userId`, and hides `#round-robin-options`), A-02 (`rr_type: state.rrType` persisted on `tournaments` insert), and 8-player double-elimination `m12` round name (`"Upper Bracket Final"` instead of duplicate `"Lower Bracket Final"`). `app.js` bumped to `?v=5`, `CACHE_NAME` to `yota-league-v6`.
- **2026-12-14**: antislop Pass 2 (F-17..F-32) applied. `style.css` rewritten as a neo-brutalist arcade system (ink/chalk/amber/pitch green + one alert red for destructive controls only), wallpaper grid and glow removed, flat 2 px hard-rule surfaces, one offset block shadow on primary actions, hard radii, 4/8/16/32 spacing, `clamp()` type scale, single press/sheet/once-spin motion language, ink poster without blur/orbs/gradient text, status in match borders and labels instead of stripes, lead mode card + compact list, category rows, roulette moved outside the setup form, all UI emoji replaced by text or CSS marks. No contract, route, schema, or dependency changes; assets bumped to `?v=4`, `CACHE_NAME` to `yota-league-v5`.
- **2026-12-12**: antislop v4.1.0 installed (`.agents/skills/antislop*`); audit `anti-slop/audit-001-2026-12-12.md` written, HIGH findings F-01..F-16 fixed: zoomable viewport, keyboard-operable match buttons, shared dialog controller (focus trap + Escape + focus return), visible `:focus-visible` ring, AA contrast fixes, scrollable sheet modals, mobile standings cards, fluid bracket columns, 44 px targets, labelled fields, `#app-status` loading/error region, heading order + live region, reduced-motion support, disabled button state, lazy `html2canvas`, `escapeHtml()` for all user strings. Assets bumped to `?v=3`, `CACHE_NAME` to `yota-league-v4`.
- **2026-12-12**: Installed blublu v2.0.0 under `.agents/skills/blublu/` and generated this initial blueprint.
- **2026-07-13** (`4d56729`): Added `user_id` columns to `tournaments`, `tim`, and `state_turnamen`.
- **2026-07-13** (`bcae4f1`): Aligned all queries to the `tournaments` table and `tournaments_id` foreign keys.
- **2026-07-13** (`ecb8c56`): Added animation/design skills and refined motion styles.
- **2026-06**: Established the `docs/` architecture and setup documentation baseline.

---

## 15. Mapping Health

- **Last Updated**: 2026-12-14 08:25 UTC
- **Agent / Tool**: blublu v2.0.0 (OpenCode / Big Pickle)
- **Blueprint Mode**: Single-file (9 modules, below the 40-module threshold)
- **Health Status**: Healthy
- **Total Tracked Modules**: 9
- **Verification Ratio**: 100% (9/9 verified against source)
- **Source Commit**: `4d56729` + uncommitted `.agents/` skill and blueprint
