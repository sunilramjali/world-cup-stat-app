# Backend Architecture — World Cup Stat App

> Status: APPROVED design (Sunil, 2026-06-16). Phase 1 build = static JSON only. Phase 2 = FastAPI + Supabase, designed now, built later.
> Scope rule: all backend code lives in `backend/`. No frontend/ETL changes from here.

## Guiding principle — contract-first
The static JSON shipped in Week 1 has the **exact same shape** as the Phase-2 API response. The frontend is written once against this contract and does not change when the backend goes from "a file on a CDN" to "a real API." The migration is invisible to the UI.

## Data flow
```
Phase 1:  FBref ─ETL(Data Eng)─► players_2025_26.json ─CDN/static─► React (filter/sort/leaderboards client-side)
Phase 2:  FBref ─ETL─► Postgres(Supabase) ─FastAPI─► React (same JSON shape; filter/sort/leaderboards server-side)
```
The frontend talks to a "stats provider" interface: Phase 1 = `fetch()` static file; Phase 2 = call API. Identical payloads.

## LOCKED decisions (Sunil, 2026-06-16)
- **Phase 1 = static JSON, no server.** ~1,248 rows < ~1 MB; a DB+API would cost days for zero demo value.
- **Phase 2 stack = FastAPI + Supabase (managed Postgres).** Python shared with ETL; Supabase gives Postgres+auth+CDN-REST with near-zero ops and a free tier.
- **No auth in Week 1** — anonymous, read-only. Auth (watchlists) revisited in Phase 2 only if needed.
- **No bookmaker-odds ingestion yet** — deferred (significant compliance + schema impact).
- All derived math (per-90, accuracy, confidence) computed in **ETL** and frozen into the file; the serving layer never computes, only delivers.

## Phase 1 — canonical JSON contract (the Week-1 deliverable)
The backend's Week-1 job is owning this contract so data + frontend stay decoupled. One file, one record shape:

```jsonc
{
  "schema_version": "1.0",
  "source_season": "2025-26",
  "generated_at": "2026-06-16T00:00:00Z",
  "players": [
    {
      "player_id": "fbref:e342ad68",   // FBref id — same id space as squad list
      "player_name": "Player Name",
      "club_team": "Club",
      "national_team": "Country",
      "position": "FW",
      "age": 27,
      "matches_played": 31,
      "minutes_played": 2540,
      "goals_per90": 0.71,
      "assists_per90": 0.22,
      "shots_per90": 3.4,
      "shots_on_target_per90": 1.5,
      "fouls_committed_per90": 1.1,
      "yellow_per90": 0.18,            // cards split (locked default)
      "red_per90": 0.01,
      "tackles_per90": 0.6,
      "fouls_drawn_per90": 1.8,
      "shot_accuracy_pct": 44.1,       // null if shots == 0
      "goals_raw": 20,
      "assists_raw": 6,
      "sample_confidence": "high"      // low / med / high from minutes (<450 / 450–900 / >900)
    }
  ]
}
```
Envelope fields (`schema_version`, `source_season`, `generated_at`) are cheap now and prevent version/freshness guesswork later.

## Phase 2 — DB read model (mirrors the contract 1:1)
- `players_season_stats` — one row per player; columns = JSON fields above. **Build target for Phase 2.**
- `player_match_stats` — one row per player per match. **Unlocks the Over/Under hit-rate feature** (season averages cannot produce hit-rates). Future.
- `qualifier_season_stats` — parallel table, kept SEPARATE; never blended into club per-90. Future.

## Phase 2 — API contract (flat, frontend-shaped)
| Endpoint | Purpose |
|---|---|
| `GET /players?team=&position=&min_minutes=` | filtered list |
| `GET /players/{player_id}` | full profile |
| `GET /leaderboards/{metric}?limit=` | top-N by a per-90 metric |
| `GET /compare?ids=a,b` | 2-up compare payload |

Derived-metric ownership:
- per-90 / `shot_accuracy_pct` / `sample_confidence` → **ETL** (frozen in seed).
- filter / sort / leaderboards → client-side (Phase 1), server-side (Phase 2).
- Over/Under hit-rate → server-side only, requires `player_match_stats` (Phase 2+).

## Non-functional
Data is effectively static per season → **cache aggressively**: CDN/edge-cache the whole payload, long TTL keyed on `source_season`, invalidate only when a new ETL run bumps `generated_at`. No hot write path → minimal scaling work; read-only, cache-friendly by nature.

## Proposed `backend/` layout (Phase 2)
```
backend/
  ARCHITECTURE.md      # this file
  contract/            # JSON schema + example (shared w/ frontend + data eng)
  app/
    main.py            # FastAPI entry
    routers/           # players, leaderboards, compare
    models/            # Pydantic = single source of truth for the contract
    db/                # Supabase/Postgres access
  tests/
```
The `models/` Pydantic classes ARE the contract — generate the JSON schema from them so frontend + Data Engineer validate against one definition.

## Critical flags (post-mortem mindset)
- **The contract is the whole bet** — if static JSON and the future API ever diverge in shape, the frontend pays twice. Enforce with a shared schema, not discipline.
- **Over/Under is structurally absent in Phase 1** — season per-90 cannot produce hit-rates; don't let the demo promise it. Needs `player_match_stats`.
- **`player_id` provenance** — everything depends on FBref ids matching between squad list and stats. Stay single-source until forced off it; a second source = crosswalk problem.

## Remaining open (non-blocking)
- Phase-2 auth scope if/when watchlists are added.
- Whether `player_match_stats` lands in Phase 2 or Phase 3 (drives the Over/Under timeline).
