# Sub-Agent Handoffs

Shared log where I (Claude, working inline with Sunil) record what needs to be passed to the specialist sub-agents that Sunil drives from `.claude`.

**Purpose:** Sunil is the single point of contact for the agent team. He does NOT want me to spawn agents — instead I write context, decisions, and task briefs here, and Sunil feeds them to the relevant agent (Data Engineer, Frontend Developer, Backend Architect, etc.).

## How it works
- One file per agent role (e.g. `data-engineer.md`, `frontend-developer.md`).
- Each file is append-only-ish: newest brief at the top, dated.
- A brief contains: **Decision / Context → Task → Open questions → Acceptance**.
- When a decision changes, I update the relevant file and note the change.

## Files
- `data-engineer.md` — data scope, schema, source, ETL briefs
- `backend-architect.md` — API contract + data-serving design (Phase 1 static JSON, Phase 2 API)
- `frontend-developer.md` — Week-1 demo UI: KPIs, visualisations, StatsProvider abstraction
- (others added as work reaches them)

## Project decisions log (cross-cutting)
- **2026-06-16** — Data scope locked: **last completed season, per-90 only** + raw `minutes_played`/`matches_played` for confidence.
- **2026-06-16** — **Club-only for Week 1** (do NOT blend club + qualifiers). Qualifiers deferred to Phase 2 as separate labelled columns.
- **2026-06-16** — Week-1 demo data source leaning **FBref via `soccerdata`/`worldfootballR`** (prototype-only ToS), not API-Football free tier. Pending Sunil confirm.
- **2026-06-16** — Season = **2025-26**. Multi-club players = **combined 2025-26 season total**. WC squad source = **FBref 2026 WC squad page** (same id space as club stats → no crosswalk).
- **2026-06-16** — Data defaults: min-minutes = **include+flag**; cards = **split yellow/red**; GKs = **include w/ null attacking stats**.
- **2026-06-16** — Backend APPROVED: **Phase 1 = static JSON (no server)**, **Phase 2 = FastAPI + Supabase**, **no auth Week 1**, **no odds yet**. Design: `backend/ARCHITECTURE.md`; contract: `backend/contract/player_stats.example.json`.
