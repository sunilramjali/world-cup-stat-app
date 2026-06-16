# Handoff → Data Engineer

---

## Brief 001 — Seed the last-season per-90 dataset (2026-06-16)

### Decision / Context
- App goal: player stats that give **betting context** for World Cup 2026 (~48 teams × 26 ≈ 1,248 players).
- Data scope **LOCKED**: last completed season, **per-90 stats only**, plus raw `minutes_played` + `matches_played` (never per-90 alone — needed for small-sample confidence).
- Club-vs-qualifiers **LOCKED**: **club-only for Week 1.** Do NOT blend club + qualifier per-90 (different opponent strength + sample sizes = apples-to-oranges). Qualifiers come later as *separate labelled columns*, never merged into one number.
- Required metrics (project spec): matches played, minutes played, goals, assists, shots, shots on target, fouls committed, cards, tackles, fouls drawn.

### Task
Produce a **frozen, flat seed dataset** (one row per player) matching the schema below. Output as a static JSON/Parquet file for the prototype — no live DB yet.

**Recommended source (Week 1):** FBref via `soccerdata` (Python) or `worldfootballR` (R) — per-90 columns are native, ~1–2 dozen requests pulls whole-league player tables, then filter to WC squads. ToS = prototype/validation only, NOT commercial republishing.
**Alternative:** API-Football free tier — but ~100 req/day cap, restricts non-current seasons, and ~150–200 requests needed for 48 squads. Use only if FBref pull is blocked.

### Seed schema (one player row)
| Column | Type | Form | Meaning |
|---|---|---|---|
| `player_id` | string (PK) | identity | Stable source id (FBref or API-Football) |
| `player_name` | string | identity | Display name |
| `club_team` | string | identity | Club the per-90s were computed from |
| `national_team` | string | identity | WC 2026 country |
| `position` | string | identity | GK / DF / MF / FW |
| `age` | int | identity | Age at tournament |
| `matches_played` | int | **raw (KEEP)** | Appearances — small-sample flag |
| `minutes_played` | int | **raw (KEEP)** | Total minutes — denominator + reliability |
| `goals_per90` | float | per-90 | Goals per 90 |
| `assists_per90` | float | per-90 | Assists per 90 |
| `shots_per90` | float | per-90 | Shots per 90 |
| `shots_on_target_per90` | float | per-90 | SoT per 90 |
| `fouls_committed_per90` | float | per-90 | Fouls committed per 90 |
| `cards_per90` | float | per-90 | Yellow+red per 90 (split flagged in open Qs) |
| `tackles_per90` | float | per-90 | Tackles per 90 |
| `fouls_drawn_per90` | float | per-90 | Fouls drawn per 90 |
| `shot_accuracy_pct` | float | derived | shots_on_target/shots×100 (null if 0 shots) |
| `goals_raw` | int | raw (opt) | Season goal total — sanity/display |
| `assists_raw` | int | raw (opt) | Season assist total — sanity/display |
| `sample_confidence` | string | derived | low/med/high from minutes (<450 / 450–900 / >900) |
| `source_system` | string | audit | fbref / api_football |
| `source_season` | string | audit | e.g. "2025-26" |
| `ingested_at` | timestamp | audit | Pull time |

### Resolved (Sunil, 2026-06-16)
- **Season** = **2025-26** (`source_season = "2025-26"`).
- **Multi-club players** = **combined 2025-26 season total** (sum across every club played for that season).
- **WC squad source of truth** = **FBref 2026 World Cup squad page** (final 26-man rosters, now locked since tournament is live). Use FBref for BOTH squad list and club per-90 stats → same `player_id` space, zero crosswalk/dedup.

### Resolved defaults (Sunil, 2026-06-16)
1. **Minimum-minutes** = **include-and-flag** (never exclude — a fringe striker is still a prop bet). Use `sample_confidence`.
2. **Cards** = **split into `yellow_per90` + `red_per90`** (booking markets are core). NOTE: schema table above shows `cards_per90` — replace with `yellow_per90` + `red_per90` per `backend/contract/player_stats.example.json`.
3. **Goalkeepers** = **include with null/zero attacking stats** (no separate schema for Week 1).

> Canonical field shape now lives in `backend/contract/player_stats.example.json` — the seed file MUST match it.

### Acceptance
- One flat file, ~1,248 rows (or filtered subset), all schema columns present.
- `sample_confidence` populated; per-90 math validated against `*_raw` columns.
- Source + season stamped on every row.
- Lives in the data/ETL folder only (not backend, not frontend).
