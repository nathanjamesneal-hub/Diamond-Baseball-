# Diamond Baseball Engine Technical Audit

Audit date: 2026-06-23  
Source reviewed: `/Users/nathanedwards/Downloads/Diamond Baseball Engine.zip`  
Unpacked audit copy: `work/diamond_baseball_engine`  
Scope: architecture, forecasting model, database tables, APIs, and every Diamond Score calculation/use site. No application code was changed.

## 1. Executive Summary

Diamond Baseball Engine is a TanStack Start / React / TypeScript application for MLB scores, stats, odds, simulations, projections, calibration, and personal bet tracking.

The application has two distinct modeling systems:

1. **Persisted hitter projection engine**: `src/lib/engines/v0_1_0/engine.ts`
   - Deterministic baseline model.
   - Computes `diamond_score`, component scores, confidence, and per-stat probabilities.
   - Run by admin-only `runDiamondEngine` in `src/lib/ingest.functions.ts`.
   - Writes append-only rows into `public.projections`.

2. **On-demand Monte Carlo matchup simulator**: `src/lib/sim/engine.ts`
   - Pure TypeScript simulation engine.
   - Simulates full games from batter/pitcher rates, league rates, park factors, and lineup state.
   - Exposed through `simulateGame` in `src/lib/sim.functions.ts`.
   - Powers `/matchups/$gamePk`.
   - Does **not** write Diamond Scores.

The database is Supabase Postgres with row-level security. There are 14 public tables plus relationships to Supabase Auth. Public baseball/projection tables are readable by anonymous/authenticated users; admin writes are guarded by `has_role`. Personal bet/favorite/profile data is protected by user ownership RLS.

The current Diamond Score is a heuristic weighted blend, not a trained statistical/ML model. It uses player DNA, inferred opposing starter quality, batting order, and optional park HR factor. In the admin pipeline today, park HR factor is not passed, so it defaults to neutral.

## 2. High-Level Architecture

### Frontend / Runtime

- Framework: TanStack Start with file-based TanStack Router.
- UI: React 19, Tailwind CSS 4, Radix/shadcn-style components, Recharts.
- Data fetching: React Query loaders call TanStack server functions.
- Auth: Supabase Auth plus Lovable OAuth helper for Google sign-in.
- Database: Supabase Postgres.
- External APIs:
  - MLB Stats API for schedules, scores, rosters, standings, leaderboards, boxscores, player stats, and simulation input data.
  - The Odds API for sportsbook odds.

### Main Source Areas

- `src/routes/`: Page routes.
- `src/lib/*.functions.ts`: TanStack server functions used like backend APIs.
- `src/lib/engines/v0_1_0/engine.ts`: Diamond Score hitter projection model.
- `src/lib/sim/`: Pure Monte Carlo simulation logic.
- `src/integrations/supabase/`: Supabase client, server admin client, auth middleware, generated types.
- `supabase/migrations/`: Database schema and RLS policies.

### Request/Data Flow

1. Browser loads a route.
2. Route loader uses React Query to call a server function.
3. Server function either:
   - Fetches public MLB/Odds data directly, or
   - Reads/writes Supabase.
4. Protected functions use `requireSupabaseAuth`; admin functions additionally call `has_role`.

## 3. Page Routes

| Route | File | Purpose | Primary data/API |
|---|---|---|---|
| `/` | `src/routes/index.tsx` | Today's MLB slate and featured matchup preview | `getSchedule` |
| `/scores` | `src/routes/scores.tsx` | Scoreboard with date navigation | `getSchedule` |
| `/standings` | `src/routes/standings.tsx` | MLB standings | `getStandings` |
| `/leaderboards` | `src/routes/leaderboards.tsx` | MLB leaderboards | `getLeaderboards` |
| `/teams/$teamId` | `src/routes/teams.$teamId.tsx` | Team detail and roster | `getTeam` |
| `/players/$playerId` | `src/routes/players.$playerId.tsx` | Player profile/stats from MLB API | `getPlayer` |
| `/matchups/$gamePk` | `src/routes/matchups.$gamePk.tsx` | Monte Carlo game simulation | `simulateGame` |
| `/odds` | `src/routes/odds.tsx` | Sportsbook odds board | `getOdds` |
| `/slate` | `src/routes/slate.tsx` | Persisted Diamond projections | `getTodaysSlate` |
| `/calibration` | `src/routes/calibration.tsx` | Model calibration dashboard | `getCalibration` |
| `/auth` | `src/routes/auth.tsx` | Email/password and Google sign-in | Supabase Auth, Lovable OAuth |
| `/bets` | `src/routes/_authenticated/bets.tsx` | Personal bet tracker | `listBets`, `insertBet`, `settleBet`, `deleteBet` |
| `/admin` under authenticated/admin layout | `src/routes/_authenticated/_admin/admin.tsx` | Admin ingestion/model operations | ingest server functions |

Protected layout:

- `src/routes/_authenticated/route.tsx`: redirects unauthenticated users to `/auth`.
- `src/routes/_authenticated/_admin/route.tsx`: calls an internal `checkAdmin` server function and redirects non-admins to `/`.

## 4. Server Function API Inventory

These are TanStack server functions. They are not handwritten REST endpoints, but they are the app's backend API surface.

### MLB Data Functions: `src/lib/mlb.functions.ts`

| Function | Method | Input | Output | External calls |
|---|---:|---|---|---|
| `getSchedule` | GET | `{ date?: string }` | `{ date, games }` | `/schedule?sportId=1&date=...&hydrate=team,linescore,probablePitcher` |
| `getStandings` | GET | `{ season?: number }` | divisions and team standings | `/standings?leagueId=103,104&season=...` |
| `getTeam` | GET | `{ teamId: number }` | team detail and roster | `/teams/:teamId`, `/teams/:teamId/roster?rosterType=active` |
| `getPlayer` | GET | `{ playerId: number }` | biographical info and stats | `/people/:playerId?hydrate=stats(...)` |
| `getLeaderboards` | GET | `{ season?: number }` | stat leader categories | `/stats/leaders?...` |

### Odds Functions: `src/lib/odds.functions.ts`

| Function | Method | Input | Output | External calls |
|---|---:|---|---|---|
| `getOdds` | GET | none | rows, fetchedAt, configured | The Odds API `/v4/sports/baseball_mlb/odds` |

Notes:

- Uses `THE_ODDS_API_KEY`.
- Fetches US/US2 region odds for DraftKings, FanDuel, Fanatics, BetMGM, bet365, and Caesars/William Hill.
- Caches rows in memory for 10 minutes.

### Projection Read Functions: `src/lib/projections.functions.ts`

| Function | Method | Input | Tables | Purpose |
|---|---:|---|---|---|
| `getTodaysSlate` | GET | `{ date?: string }` | `model_versions`, `games`, `teams`, `lineups`, `projections`, `players` | Public slate sorted by latest Diamond Score |
| `getCalibration` | GET | none | `calibration_summary`, `model_versions` | Public calibration dashboard |
| `getPlayerProjection` | GET | `{ playerId: string }` | `players`, `teams`, `player_dna`, `projections`, `projection_results` | Player projection snapshot, but currently not wired into the player page |

### Simulation Functions: `src/lib/sim.functions.ts`

| Function | Method | Input | Output | External calls |
|---|---:|---|---|---|
| `simulateGame` | GET | `{ gamePk: number; iterations?: number }` | `{ meta, result }` | MLB schedule, rosters, player season stats |

Notes:

- Default `iterations`: 2,000.
- Seed: `gamePk`, so output is deterministic for a game unless iterations are supplied.
- Caches per `gamePk` in memory for 10 minutes when custom iterations are not supplied.

### Bet Tracker Functions: `src/lib/bets.functions.ts`

All require Supabase Auth.

| Function | Method | Input | Tables | Purpose |
|---|---:|---|---|---|
| `listBets` | GET | none | `bets` | List current user's bets |
| `insertBet` | POST | game/market/selection/line/odds/stake/book/notes | `bets` | Add a bet for current user |
| `settleBet` | POST | `{ id, status, closingOdds? }` | `bets` | Compute payout and settle |
| `deleteBet` | POST | `{ id }` | `bets` | Delete current user's bet |

### Admin Ingestion / Model Functions: `src/lib/ingest.functions.ts`

All require Supabase Auth and admin role.

| Function | Method | Input | Tables | Purpose |
|---|---:|---|---|---|
| `importSchedule` | POST | `{ date?: string }` | `teams`, `games` | Upsert teams/games from MLB schedule |
| `importLineups` | POST | `{ date?: string }` | `games`, `players`, `lineups`, `player_dna` | Pull boxscore batting orders, upsert players/lineups, seed default DNA |
| `importStartingPitchers` | POST | `{ date?: string }` | `games`, `players`, `starting_pitchers` | Upsert probable starters |
| `runDiamondEngine` | POST | `{ date?: string }` | `model_versions`, `games`, `lineups`, `starting_pitchers`, `player_dna`, `projections` | Compute and insert projections |
| `lockProjections` | POST | `{ date?: string }` | `games`, `lineups` | Set `locked_at` on lineups |
| `importResults` | POST | `{ date?: string }` | `games`, `players`, `projection_results` | Pull boxscore batting outcomes |
| `runCalibration` | POST | `{ modelVersion?: string }` | `model_versions`, `projections`, `projection_results`, `calibration_summary` | Aggregate calibration buckets |
| `createModelVersion` | POST | `{ version, notes?, activate? }` | `model_versions` | Create/activate model version |

### Inline Admin Check

`src/routes/_authenticated/_admin/route.tsx` defines `checkAdmin`, a GET server function using `requireSupabaseAuth` and Supabase RPC `has_role`.

## 5. External API Inventory

### MLB Stats API

Base: `https://statsapi.mlb.com/api/v1`

Used for:

- Daily schedules and scores.
- Team standings.
- Team roster.
- Player bio and stats.
- Leaderboards.
- Boxscores for lineups/results.
- Probable pitchers.
- Season hitting/pitching stat profiles for simulation.

### The Odds API

Base: `https://api.the-odds-api.com/v4`

Used for:

- MLB moneyline, totals, and runline odds.
- Converts American odds to implied probability.
- Does not yet compare odds against model outputs for edge.

### Supabase

Used for:

- Auth.
- Postgres tables.
- RLS enforcement.
- `has_role` RPC.
- Service role admin writes from trusted server functions.

## 6. Database Tables

The schema creates 14 public tables.

### `profiles`

Purpose: user profile extension of `auth.users`.

Columns:

- `id uuid primary key references auth.users(id)`
- `username text unique`
- `display_name text`
- `avatar_url text`
- `favorite_team_id integer`
- `default_unit_size numeric(10,2) default 10`
- `created_at timestamptz`
- `updated_at timestamptz`

RLS:

- Public select.
- Users insert/update own profile.

### `bets`

Purpose: personal wager log.

Columns:

- `id uuid primary key`
- `user_id uuid references auth.users(id)`
- `game_pk integer`
- `game_label text`
- `market text`
- `selection text`
- `line numeric(8,2)`
- `odds integer`
- `stake numeric(10,2)`
- `book text`
- `status text` with values `open`, `won`, `lost`, `push`, `void`
- `payout numeric(10,2)`
- `closing_odds integer`
- `notes text`
- `placed_at timestamptz`
- `settled_at timestamptz`
- `created_at timestamptz`
- `updated_at timestamptz`

Indexes:

- `(user_id, placed_at desc)`
- `(user_id, status)`

RLS:

- Users can select/insert/update/delete only their own bets.

### `favorites`

Purpose: user-favorited teams/players.

Columns:

- `id uuid primary key`
- `user_id uuid references auth.users(id)`
- `kind text` constrained to `team` or `player`
- `ref_id integer`
- `label text`
- `created_at timestamptz`
- unique `(user_id, kind, ref_id)`

RLS:

- Users manage only their own favorites.

### `user_roles`

Purpose: app-level roles.

Columns:

- `id uuid primary key`
- `user_id uuid references auth.users(id)`
- `role app_role`
- `created_at timestamptz`
- unique `(user_id, role)`

Enum:

- `app_role`: `admin`, `moderator`, `user`

RLS:

- Users can view own roles.
- Admins can view/manage roles.

### `teams`

Purpose: MLB team reference data.

Columns:

- `id uuid primary key`
- `mlb_team_id integer unique`
- `abbreviation text`
- `name text`
- `league text`
- `division text`
- `created_at timestamptz`
- `updated_at timestamptz`

Indexes:

- unique `mlb_team_id`

RLS:

- Public select.
- Admin writes.

### `players`

Purpose: MLB player reference data.

Columns:

- `id uuid primary key`
- `mlb_id integer unique`
- `team_id uuid references teams(id)`
- `name text`
- `position text`
- `bats text`
- `throws text`
- `active boolean`
- `created_at timestamptz`
- `updated_at timestamptz`

Indexes:

- `players_team_idx(team_id)`

RLS:

- Public select.
- Admin writes.

### `games`

Purpose: game schedule and metadata.

Columns:

- `id uuid primary key`
- `mlb_game_id integer unique`
- `date date`
- `home_team_id uuid references teams(id)`
- `away_team_id uuid references teams(id)`
- `ballpark text`
- `weather jsonb`
- `game_status text`
- `first_pitch_at timestamptz`
- `created_at timestamptz`
- `updated_at timestamptz`

Indexes:

- `games_date_idx(date)`
- `games_home_idx(home_team_id)`
- `games_away_idx(away_team_id)`

RLS:

- Public select.
- Admin writes.

### `starting_pitchers`

Purpose: starting pitcher assignments per game/team.

Columns:

- `game_id uuid references games(id)`
- `team_id uuid references teams(id)`
- `player_id uuid references players(id)`
- `confirmed boolean`
- `created_at timestamptz`
- `updated_at timestamptz`
- primary key `(game_id, team_id)`

Indexes:

- `sp_player_idx(player_id)`

RLS:

- Public select.
- Admin writes.

### `lineups`

Purpose: batting order per game/player.

Columns:

- `game_id uuid references games(id)`
- `player_id uuid references players(id)`
- `team_id uuid references teams(id)`
- `batting_order integer` constrained 1-9
- `confirmed boolean`
- `locked_at timestamptz`
- `created_at timestamptz`
- `updated_at timestamptz`
- primary key `(game_id, player_id)`

Indexes:

- `lineups_game_idx(game_id)`
- `lineups_player_idx(player_id)`

RLS:

- Public select.
- Admin writes.

### `player_dna`

Purpose: player skill inputs used by the Diamond engine.

Columns:

- `player_id uuid primary key references players(id)`
- `contact numeric default 50`
- `power numeric default 50`
- `speed numeric default 50`
- `discipline numeric default 50`
- `consistency numeric default 50`
- `last_recomputed_at timestamptz`
- `created_at timestamptz`
- `updated_at timestamptz`

RLS:

- Public select.
- Admin writes.

### `model_versions`

Purpose: model version registry.

Columns:

- `version text primary key`
- `release_date date default current_date`
- `notes text`
- `active boolean default false`
- `created_at timestamptz`

Indexes:

- unique partial `model_versions_one_active` on `active` where `active`

Seed:

- `0.1.0`, notes `Baseline log5-style hitter projection engine.`, active `true`

RLS:

- Public select.
- Admin writes.

### `projections`

Purpose: append-only model outputs.

Columns:

- `id uuid primary key`
- `player_id uuid references players(id)`
- `game_id uuid references games(id)`
- `model_version text references model_versions(version)`
- `diamond_score numeric`
- `contact_score numeric`
- `power_score numeric`
- `speed_score numeric`
- `pitcher_grade numeric`
- `matchup_grade numeric`
- `confidence numeric`
- `hit_probability numeric`
- `total_base_probability numeric`
- `hr_probability numeric`
- `rbi_probability numeric`
- `sb_probability numeric`
- `inputs jsonb`
- `created_at timestamptz`

Indexes:

- `projections_game_version_idx(game_id, model_version)`
- `projections_player_idx(player_id)`
- `projections_created_idx(created_at desc)`

RLS:

- Public select.
- Admin insert only.
- No update/delete policy by design.

### `projection_results`

Purpose: actual player results for calibration.

Columns:

- `id uuid primary key`
- `player_id uuid references players(id)`
- `game_id uuid references games(id)`
- `hits integer`
- `total_bases integer`
- `home_runs integer`
- `rbis integer`
- `stolen_bases integer`
- `walks integer`
- `strikeouts integer`
- `plate_appearances integer`
- `ingested_at timestamptz`
- unique `(player_id, game_id)`

Indexes:

- `results_game_idx(game_id)`

RLS:

- Public select.
- Admin writes.

### `calibration_summary`

Purpose: aggregated predicted-vs-observed calibration by model/stat/confidence bucket.

Columns:

- `id uuid primary key`
- `model_version text references model_versions(version)`
- `stat text`
- `confidence_bucket text`
- `predicted_mean numeric`
- `observed_mean numeric`
- `brier_score numeric`
- `log_loss numeric`
- `sample_size integer`
- `computed_at timestamptz`
- unique `(model_version, stat, confidence_bucket)`

RLS:

- Public select.
- Admin writes.

## 7. Database Functions and Triggers

### Functions

- `handle_new_user()`: after signup, inserts into `profiles`.
- `touch_updated_at()`: sets `updated_at = now()`.
- `has_role(_user_id uuid, _role app_role)`: security-definer role check used by app and policies.

### Triggers

- `on_auth_user_created` on `auth.users`
- `profiles_touch_updated_at`
- `bets_touch_updated_at`
- `teams_touch`
- `players_touch`
- `games_touch`
- `sp_touch`
- `lineups_touch`
- `dna_touch`

## 8. Current Forecasting Model

### Model Version

Current code version: `MODEL_VERSION = "0.1.0"` in `src/lib/engines/v0_1_0/engine.ts`.

Database seed says model `0.1.0` is active by default. `runDiamondEngine` queries `model_versions` for the active version and falls back to the code constant if no active row exists.

### Inputs

The `project()` function accepts:

- `dna.contact`
- `dna.power`
- `dna.speed`
- `dna.discipline`
- `dna.consistency`
- `pitcherQuality`
- optional `parkHr`, default `100`
- optional `battingOrder`, default `5`

Admin pipeline source of inputs:

- Lineup rows come from `lineups`.
- Player DNA comes from `player_dna`.
- Missing DNA defaults to all 50.
- Opposing starter is resolved from `starting_pitchers`.
- Pitcher quality is inferred as `100 - opposing_pitcher_dna.contact` if opposing pitcher DNA exists, otherwise 50.
- `parkHr` is currently not passed by `runDiamondEngine`, so it stays neutral at 100.

### Component Calculations

From `src/lib/engines/v0_1_0/engine.ts`:

- `paFactor = max(0.7, 1.2 - (battingOrder - 1) * 0.05)`
- `expectedPa = 4.2 * paFactor`
- `matchupBoost = clamp(100 - pitcherQuality)`
- `matchup_grade = clamp((matchupBoost + dna.contact) / 2)`
- `contact_score = clamp(0.65 * dna.contact + 0.35 * matchupBoost)`
- `power_score = clamp(0.6 * dna.power + 0.25 * matchupBoost + 0.15 * (parkHr - 100 + 50))`
- `speed_score = clamp(dna.speed)`
- `pitcher_grade = clamp(pitcherQuality)`

Base per-PA rates:

- Hit: `0.235`
- HR: `0.032`
- SB: `0.005`

Per-PA modeled rates:

- `perPaHit = clamp(0.235 * (0.6 + contact_score / 100), 0, 0.6)`
- `perPaHr = clamp(0.032 * (0.4 + power_score / 70), 0, 0.15)`
- `perPaSb = clamp(0.005 * (0.3 + speed_score / 60), 0, 0.05)`

Game probabilities:

- `hit_probability = 1 - (1 - perPaHit) ^ expectedPa`
- `hr_probability = 1 - (1 - perPaHr) ^ expectedPa`
- `sb_probability = 1 - (1 - perPaSb) ^ expectedPa`
- `total_base_probability = 1 - (1 - (perPaHit + perPaHr * 1.5) * 0.6) ^ expectedPa`
- `rbi_probability = clamp(1 - (1 - (perPaHit * 0.35 + perPaHr * 0.9)) ^ expectedPa, 0, 0.95)`

### Diamond Score Formula

The actual Diamond Score formula is:

```text
diamond_score =
  clamp(round(
    contact_score * 0.30 +
    power_score * 0.30 +
    matchup_grade * 0.25 +
    dna.consistency * 0.10 +
    speed_score * 0.05
  ))
```

Confidence:

```text
confidence =
  clamp(round(dna.consistency * 0.5 + abs(matchupBoost - 50) + 25))
```

Outputs are rounded:

- Component scores: integer.
- Probabilities: three decimals.
- Diamond Score: integer 0-100.

### Important Model Interpretation

This is a transparent heuristic baseline, not a fitted ML model:

- No training step exists.
- No learned coefficients exist.
- `discipline` is collected in DNA but not used in the current scoring formula.
- Pitcher quality is a placeholder derived from pitcher DNA contact, and pitcher DNA usually appears to be absent/default.
- Park HR factor support exists in the engine but is not currently wired through the admin run.

## 9. Monte Carlo Simulator

The Monte Carlo engine is independent from the persisted Diamond Score engine.

Core file: `src/lib/sim/engine.ts`

It models plate appearances with outcomes:

- K
- BB
- HBP
- HR
- 1B
- 2B
- 3B
- OUT

Rates are produced by log5 blending:

- batter rate
- pitcher rate
- league rate

Then adjusted by park factors:

- HR adjusted by park HR factor.
- Hits adjusted by park hit factor.

It includes:

- Seeded RNG (`mulberry32`)
- Baserunner state machine
- Starter/bullpen split
- 9-inning game flow
- Simplified extras
- NRFI/YRFI
- Win probabilities
- fair moneyline conversion
- run distributions
- batter prop distributions
- starter pitcher distributions

`simulateGame` builds profiles from MLB API season data and uses league-average fallbacks when data is unavailable.

## 10. Every Place Diamond Scores Are Calculated or Used

### Calculation Sites

1. `src/lib/engines/v0_1_0/engine.ts`
   - Function: `project(input)`
   - The only direct Diamond Score calculation in the codebase.
   - Formula lines are the weighted blend of `contact_score`, `power_score`, `matchup_grade`, `consistency`, and `speed_score`.

2. `src/lib/ingest.functions.ts`
   - Function: `runDiamondEngine`
   - Calls `project(...)`.
   - Inserts `out.diamond_score` into `public.projections`.
   - This is the only production pipeline that persists Diamond Scores.

### Persistence Sites

1. `public.projections.diamond_score`
   - Created by migration `20260623145521_b3fe70b0-db36-4a13-a928-d7a7287c4112.sql`.
   - Append-only model output table.

2. `src/integrations/supabase/types.ts`
   - Generated Supabase type includes `diamond_score` in `projections`.

### Read / Display / Sort Sites

1. `src/lib/projections.functions.ts`
   - `getTodaysSlate` selects `diamond_score`.
   - Keeps latest projection per `(player_id, game_id)` by sorting `created_at desc`.
   - Sorts slate rows descending by `diamond_score`.

2. `src/routes/slate.tsx`
   - Displays `Diamond` column.

3. `src/lib/projections.functions.ts`
   - `getPlayerProjection` selects projection history containing `diamond_score`.
   - This function is present but the current player route does not use it.

4. `src/routes/matchups.$gamePk.tsx`
   - Displays phrase "Diamond win probability" for Monte Carlo win probability.
   - This is branding, not a `diamond_score` calculation.

5. `src/routes/index.tsx`
   - Displays phrase "Diamond win probability" and hardcoded/seeded preview win percentages in `FeaturedMatchup`.
   - This is not the persisted `diamond_score` calculation.

## 11. Data Lifecycle for Projections

Typical admin workflow:

1. `importSchedule`
   - MLB schedule -> upsert `teams`, `games`.

2. `importLineups`
   - MLB boxscore batting order -> upsert `players`, `lineups`.
   - Seeds `player_dna` with defaults for new players.

3. `importStartingPitchers`
   - MLB probable pitcher data -> upsert `players`, `starting_pitchers`.

4. `runDiamondEngine`
   - Reads games, lineups, starters, DNA.
   - Calls `project()`.
   - Inserts append-only rows into `projections`.

5. `lockProjections`
   - Sets `lineups.locked_at`.

6. `importResults`
   - MLB boxscore batting results -> upsert `projection_results`.

7. `runCalibration`
   - Joins projections/results.
   - Aggregates by stat and confidence bucket.
   - Upserts `calibration_summary`.

## 12. Calibration Model

`runCalibration` evaluates five event predictions:

| Stat key | Prediction column | Result column | Threshold |
|---|---|---|---:|
| `hit` | `hit_probability` | `hits` | >= 1 |
| `tb` | `total_base_probability` | `total_bases` | >= 2 |
| `hr` | `hr_probability` | `home_runs` | >= 1 |
| `rbi` | `rbi_probability` | `rbis` | >= 1 |
| `sb` | `sb_probability` | `stolen_bases` | >= 1 |

Confidence buckets:

- `high`: confidence >= 75
- `med`: confidence >= 50 and < 75
- `low`: confidence < 50

For each bucket it computes:

- predicted mean
- observed mean
- Brier score
- sample size

`log_loss` exists in the table but is currently written as `null`.

## 13. Security and Access Control

### Strengths

- RLS is enabled on every public app table.
- Personal data tables (`bets`, `favorites`, `profiles`) restrict writes/reads to owners.
- Admin writes require `has_role(auth.uid(), 'admin')`.
- Admin server functions also call `assertAdmin`.
- Service role client is imported dynamically inside server handlers.
- `projections` is append-only at policy level.

### Risks / Gaps

1. `profiles` select policy is public.
   - This may be intentional, but profile fields like display name/avatar/default unit size are readable by anyone.

2. Public projection data is anonymous-readable.
   - This is likely intended for public dashboards but should be explicitly accepted as product behavior.

3. Admin pipeline uses service role after app-level role check.
   - That is common, but any bug in role validation or server-function exposure would be high impact.

4. Generated Supabase client is lazy/proxied and throws if env vars are missing.
   - Good failure mode, but SSR/client env mismatches can break whole pages.

## 14. Architectural Observations

### Strengths

- Clear separation between public read functions, admin ingestion functions, bet tracking, odds, and simulation.
- Append-only projections provide model auditability.
- `model_versions` table supports versioned outputs and calibration comparison.
- Monte Carlo engine is pure TypeScript with I/O isolated in `sim.functions.ts`.
- RLS policies are explicit and mostly narrow.

### Notable Gaps

1. No automated tests found.
   - The core formula and admin pipeline deserve focused tests.

2. Diamond Score is heuristic.
   - Good for v0.1.0, but the product language should avoid implying a trained model unless one is added.

3. `discipline` is unused.
   - It exists in DNA but has no effect on Diamond Score or probabilities.

4. `parkHr` is supported but not wired in the admin engine run.
   - `project()` accepts it, but `runDiamondEngine` does not pass ballpark/park factors.

5. Pitcher quality is placeholder-like.
   - It is derived from opposing pitcher `player_dna.contact`, otherwise defaults to 50.
   - Since `player_dna` is hitter-oriented, pitcher skill modeling is thin.

6. Latest projection selection is query-level.
   - `getTodaysSlate` sorts projections by `created_at desc` and picks first per `(player, game)`.
   - There is no DB-level uniqueness or current/latest marker.

7. Player page projection UI is stubbed.
   - `getPlayerProjection` exists but `players.$playerId.tsx` displays placeholder projections from MLB API page, not persisted Diamond projections.

8. Home page featured matchup uses seeded fake percentages.
   - `FeaturedMatchup` computes preview win percentages from `gamePk`, not from `simulateGame`.

9. No scheduled/background ingestion.
   - Admin panel manually runs the data pipeline.

10. Odds board is not joined to simulations/projections.
   - It shows best price/implied probability, but edge ranking is still future work.

## 15. Suggested Next Steps

1. Add unit tests for `project()`:
   - default DNA baseline
   - batting-order sensitivity
   - pitcher-quality sensitivity
   - park-HR sensitivity
   - clamp behavior

2. Add integration tests or mocked Supabase tests for `runDiamondEngine`.

3. Decide and document whether `player_dna` is manually curated, computed, or both.

4. Wire park factors into persisted Diamond projections or remove `parkHr` from the engine until supported.

5. Add a pitcher-specific quality model rather than using pitcher DNA contact.

6. Expose persisted projection history on `/players/$playerId` by wiring `getPlayerProjection`.

7. Replace home page seeded win probability preview with `simulateGame` or persisted precomputed simulations.

8. Consider a `latest_projections` view or materialized/current flag to make "latest per player/game/model" explicit.

9. Add scheduled jobs for ingestion, engine run, lock, results, and calibration.

10. Implement model-vs-odds edge calculation once simulations and odds can be matched reliably by game/team/market.

## 16. Source Reference Highlights

- Diamond Score model: `src/lib/engines/v0_1_0/engine.ts`
- Diamond Score admin run/persistence: `src/lib/ingest.functions.ts`
- Public slate read/sort by Diamond Score: `src/lib/projections.functions.ts`
- Monte Carlo engine: `src/lib/sim/engine.ts`
- Monte Carlo data wrapper: `src/lib/sim.functions.ts`
- Odds API integration: `src/lib/odds.functions.ts`
- MLB API functions: `src/lib/mlb.functions.ts`
- Supabase auth middleware: `src/integrations/supabase/auth-middleware.ts`
- Admin Supabase client: `src/integrations/supabase/client.server.ts`
- Database migrations: `supabase/migrations/*.sql`
