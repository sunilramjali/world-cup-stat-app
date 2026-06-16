# Handoff → Frontend Developer

---

## Brief 001 — Week-1 demo UI: KPIs + visualisations for betting context (2026-06-16)

### Decision / Context
- App goal: turn last-season (2025-26) per-90 player stats into **betting context** for World Cup 2026.
- Data is a **static JSON file**, shape LOCKED in `backend/contract/player_stats.example.json` (envelope + `players[]`). NO live API in Week 1.
- **Folder rule:** all frontend work lives in `frontend/` only. Do NOT touch backend/ or data/ETL folders.
- **Build the demo to answer one question fast:** "Is this player likely to do X tonight?"

### Critical architectural requirement — the stats-provider abstraction
Write ALL data access behind a single `StatsProvider` interface. In Week 1 it `fetch()`es the static JSON; in Phase 2 it calls the FastAPI endpoints. The component tree must NOT know which. Same payload shape both ways (that's why the contract is fixed). This makes the Phase-1→Phase-2 swap a one-file change.

```ts
interface StatsProvider {
  getAllPlayers(): Promise<Player[]>;
  getPlayer(id: string): Promise<Player>;
  // Phase 1: all derived client-side from getAllPlayers()
  getLeaderboard(metric: Metric, limit: number): Promise<Player[]>;
  compare(ids: string[]): Promise<Player[]>;
}
```
Generate the `Player` TS type FROM the contract (`player_stats.example.json`) — single source of truth, no hand-typed drift.

### Tech stack (locked recommendation)
- **React + Vite + TypeScript**, **Tailwind + shadcn/ui**.
- **Recharts** for visualisations (fastest to wire; swap to visx only if a chart needs it).
- **TanStack Table** (leaderboards), **TanStack Query** (data fetching/caching — works for static file too).
- No router complexity needed for Week 1; 2–3 views.

### Week-1 MVP scope (build in this order)
1. **Player search + profile view** — search by name/team; profile shows all per-90 KPIs as number-cards.
2. **Per-90 vs raw toggle** — non-negotiable; raw totals mislead when minutes differ.
3. **Betting context card** — goals/90, shots/90, shots-on-target %, (yellow+red)/90, fouls drawn/90, with the **`sample_confidence` badge** shown prominently (low/med/high).
4. **Leaderboards** — sortable top-N table for 2–3 metrics (goals/90, shots/90, fouls drawn/90).
5. **Compare (2-up)** — two players side by side, stat bars.
6. **Filters** — team + position; min-minutes slider (uses `minutes_played`).

### KPI → visualisation mapping
| KPI | Viz |
|---|---|
| goals/90, assists/90 | big number-cards |
| shots/90 + shot_accuracy_pct | horizontal bar + accuracy gauge |
| sample_confidence | colored badge (red/amber/green) — ALWAYS visible next to any rate |
| discipline (yellow+red/90) | colored gauge |
| fouls drawn/90 | bar vs positional benchmark |
| minutes reliability | minutes_played bar |
| player vs player | grouped/diverging bars |
| tackles/90, fouls/90 (defenders) | radar (use sparingly — unscaled axes mislead) |

### Honest constraints to respect
- **No Over/Under hit-rate feature in Week 1** — season per-90 averages cannot produce "covers 2.5 shots X% of time." Show the average only; mark hit-rate as "coming soon." Do NOT fake it.
- **Always surface `sample_confidence`** — a 3.0 goals/90 off 200 minutes is noise; the UI must say so or it misleads bettors.
- **GKs** appear with null/zero attacking stats — handle null `shot_accuracy_pct` gracefully (no NaN, no divide-by-zero in charts).
- **Responsible-gambling line** — add a small "informational, not betting advice" footer disclaimer.

### Open questions for Sunil
1. Mobile-first or desktop-first for the demo? (TikTok/growth angle suggests mobile.)
2. Brand/theme (colors, name) for Week 1, or neutral shadcn defaults?
3. Single-page (everything on one screen) vs lightweight routing (search / profile / compare)?

### Acceptance (Week 1)
- All data access behind `StatsProvider`; swapping static-JSON → API is a one-file change.
- `Player` type generated from the contract; app renders the example JSON with zero schema edits.
- Profile + leaderboard + compare + filters working against the seed file.
- `sample_confidence` visible everywhere a rate is shown; null-safe charts; disclaimer present.
- All code in `frontend/` only.
