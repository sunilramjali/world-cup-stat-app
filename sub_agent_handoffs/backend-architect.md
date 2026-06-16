# Handoff → Backend Architect

---

## Brief 001 — API + data-serving design for the player-stats betting app (2026-06-16)

### Decision / Context
- App goal: serve **last-season (2025-26) per-90 player stats** to a React frontend that shows KPIs + visualisations for **World Cup 2026 betting context**.
- Player pool ≈ 1,248 (48 squads × 26), **club-only stats for Week 1** (qualifiers = Phase 2).
- Data is a **frozen, read-only seed dataset** (no live updates in Week 1). The Data Engineer produces a flat file (JSON/Parquet) — schema in `data-engineer.md`.
- **Folder rule:** all backend work lives in the `backend/` folder only. Do NOT touch frontend or data/ETL folders.
- **Cost rule:** Week 1 optimises for speed-to-demo; avoid standing infra spend.

### Two-phase serving strategy (design BOTH, build only Phase 1 for Week 1)

**Phase 1 — Week 1 demo (recommended): no live server.**
- Serve the Data Engineer's seed file as a **static JSON asset** (shipped with the frontend / on a CDN). Frontend computes derived reads (filtering, sorting, leaderboards) client-side.
- Rationale: ~1,248 rows is tiny (well under ~1 MB JSON); a DB + API adds days of work for zero demo value. No auth, no DB, no server.
- Backend Architect deliverable here = **define the canonical JSON contract** (field names, types, nullability) that the static file MUST conform to, so frontend and data are decoupled.

**Phase 2 — productionise (design now, build later).**
- Real API over a managed Postgres (Supabase) or FastAPI service, when we add: live/current-season data, qualifier columns, match-by-match (for the Over/Under hit-rate feature), auth, and caching.

### Phase 2 deliverables to design (not build yet)
1. **Read model / DB schema** — mirror the seed schema (see `data-engineer.md`) as a `players_season_stats` table; plan for a future `player_match_stats` table (Phase 2, enables Over/Under distributions) and a `qualifier_season_stats` parallel table.
2. **API contract** — REST (or a thin GraphQL) endpoints, e.g.:
   - `GET /players?team=&position=&min_minutes=` — list/filter
   - `GET /players/{player_id}` — single profile (all per-90s + confidence)
   - `GET /leaderboards/{metric}?limit=` — top-N by a per-90 metric
   - `GET /compare?ids=a,b` — 2-up compare payload
   - Keep responses flat and frontend-shaped (no client-side joins).
3. **Derived-metric ownership** — DECIDE and document where each computation lives:
   - per-90 rates + `shot_accuracy_pct` + `sample_confidence` → computed in **ETL** (already in seed file), API just serves them.
   - filtering/sorting/leaderboards → Phase 1 client-side; Phase 2 server-side.
   - Over/Under hit-rate (Phase 2) → server-side, needs `player_match_stats`.
4. **Tech recommendation** — recommend ONE stack for Phase 2 (e.g. FastAPI + Supabase/Postgres, or Next.js API routes + Supabase) with a one-paragraph justification weighing speed, cost, and the team's React frontend.
5. **Non-functional notes** — caching strategy (data is mostly static → aggressive cache/CDN), rate considerations, and a clean migration path from Phase-1 static JSON to Phase-2 API **without changing the frontend contract** (i.e. the JSON shape served statically == the API response shape).

### Resolved (Sunil, 2026-06-16 — recommended options accepted)
1. **Phase 1 = static JSON, no server.** ✓
2. **Phase 2 stack = FastAPI + Supabase (managed Postgres).** ✓
3. **No auth in Week 1** — anonymous, read-only. Revisit in Phase 2 only if watchlists are added.
4. **No bookmaker-odds ingestion yet** — deferred (compliance + schema impact).

> Full approved design: `backend/ARCHITECTURE.md`. Canonical contract example: `backend/contract/player_stats.example.json`.

### Acceptance (Phase 1)
- A written **JSON contract doc** the static seed file must satisfy (field-by-field), living in `backend/`.
- A documented Phase-2 API + DB design that reuses the same field shape (zero-rework migration).
- No server code built for Week 1 unless Sunil overrides Q1.
