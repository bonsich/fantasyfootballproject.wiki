<html><head></head><body><h1>Cache Money Project Wiki</h1>
<p><strong>Figma designs:</strong> https://www.figma.com/design/TzIiS6zFhecrX62qqmp6qF</p>
<p><em>Last updated: 2026-10-29</em></p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#features">Features</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#data-model">Data Model</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#api-endpoints">API Endpoints</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#nfl-data-and-scoring">NFL Data and Scoring</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#design">Design</a></li>
<li><a href="https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#team-workflow">Team Workflow</a></li>
</ol>
<hr>
<h2>Overview</h2>
<p>Cache Money is our own version of fantasy football: users draft real NFL players into a team, and those players' weekly NFL stats become points that decide who wins the league. It is a class group project built and deployed as a web app.</p>
<p><strong>Goals</strong></p>
<ul>
<li>Let a group of friends create a league, draft teams, and compete week to week on real NFL performance.</li>
<li>Give every user the stats they need (players, teams, matchups) to make better lineup decisions.</li>
<li>Let the league creator choose the rules: scoring, roster slots, and whether standings use head-to-head record or total points.</li>
<li>Ship a deployed, working app with user accounts by the end of the term.</li>
</ul>
<p><strong>Team</strong></p>

Member | Email | Focus area
-- | -- | --
Daulton Reader | dtr48@drexel.edu | TBD
Prashastha Nirwan | pn386@drexel.edu | TBD
Christopher Bonsignore | cb3722@drexel.edu | TBD


<p><strong>Position badges:</strong> QB <code>#FF6B8A</code>, RB <code>#3DDC97</code>, WR <code>#4C82FF</code>, TE <code>#FFB84C</code>, K <code>#A770FF</code>, DEF <code>#8A91A5</code>, FLEX volt.</p>
<p><strong>Team colors:</strong> NFL players and player-named fantasy teams use official NFL team colors (for example Bills <code>#00338D</code> / <code>#C60C30</code>, Chiefs <code>#E31837</code> / <code>#FFB81C</code>, Bengals <code>#FB4F14</code> / <code>#000000</code>).</p>
<p><strong>Type:</strong> Barlow Condensed (ExtraBold/Black) for headlines and big numbers, Inter for UI text, JetBrains Mono for stats.</p>
<p><strong>Shared components:</strong> Sidebar, TopBar, Button (Primary, Ghost), Position Badge, PlayerRow, StatCard. Build these as React components first; every screen reuses them.</p>
<hr>
<h2>Team Workflow</h2>
<p>We work in one GitHub repo with short-lived branches, review each other's pull requests, and keep status in the group chat.</p>
<p><strong>Git conventions</strong></p>
<ul>
<li><code>main</code> is always deployable; nobody pushes to it directly.</li>
<li>Branch per task: <code>feat/draft-room</code>, <code>fix/lineup-lock</code>, <code>chore/seed-data</code>.</li>
<li>Every pull request gets one teammate's review before merge.</li>
<li>Secrets (NFL API keys, database URL, session secret) go in <code>.env</code>, which is git-ignored; <code>.env.example</code> lists the names.</li>
</ul>
<p><strong>Team agreement</strong></p>
<ul>
<li>Consistent communication in the group chat is how we check progress.</li>
<li>If someone has other commitments and falls behind, the others pick up more work or we adjust tasks.</li>
<li>If one person does no work, talking to the teacher or TA is the last resort.</li>
</ul>
<p><strong>LLM use (per the project contract)</strong></p>
<ul>
<li>Allowed: research, debugging, and code generation for HTML/CSS styling.</li>
<li>Everything else is written by us; anything generated gets reviewed and understood by the person committing it.</li>
</ul>
<p><strong>Milestones</strong></p>
<ul>
<li>[ ] Repo, database, and deployment pipeline set up</li>
<li>[ ] Accounts and login (feature 1)</li>
<li>[ ] Create and join leagues, league settings (features 2, 6)</li>
<li>[ ] NFL data sync and scoring engine (feature 8)</li>
<li>[ ] Live draft (feature 3)</li>
<li>[ ] Roster add, drop, move (feature 5)</li>
<li>[ ] Stats pages (feature 4)</li>
<li>[ ] Matchups and leaderboard (feature 7)</li>
<li>[ ] Final testing, deploy, and demo</li>
</ul>
<blockquote>
<p>Open question: due dates for each milestone and the final demo date from the course schedule.</p>
</blockquote></body></html># Cache Money Project Wiki

**Figma designs:** https://www.figma.com/design/TzIiS6zFhecrX62qqmp6qF

_Last updated: 2026-10-29_

---

## Table of Contents

1. [[Overview](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#overview)](#overview)
2. [[Features](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#features)](#features)
3. [[Architecture](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#architecture)](#architecture)
4. [[Data Model](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#data-model)](#data-model)
5. [[API Endpoints](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#api-endpoints)](#api-endpoints)
6. [[NFL Data and Scoring](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#nfl-data-and-scoring)](#nfl-data-and-scoring)
7. [[Design](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#design)](#design)
8. [[Team Workflow](https://claude.ai/chat/c7203d1d-1569-4568-ae92-0a94c11aa469?artifact=1fd48925-16cc-48cd-b10e-0d4ab35e38fc#team-workflow)](#team-workflow)

---

## Overview

Cache Money is our own version of fantasy football: users draft real NFL players into a team, and those players' weekly NFL stats become points that decide who wins the league. It is a class group project built and deployed as a web app.

**Goals**

- Let a group of friends create a league, draft teams, and compete week to week on real NFL performance.
- Give every user the stats they need (players, teams, matchups) to make better lineup decisions.
- Let the league creator choose the rules: scoring, roster slots, and whether standings use head-to-head record or total points.
- Ship a deployed, working app with user accounts by the end of the term.

**Team**

| Member | Email | Focus area |
| --- | --- | --- |
| Daulton Reader | dtr48@drexel.edu | TBD |
| Prashastha Nirwan | pn386@drexel.edu | TBD |
| Christopher Bonsignore | cb3722@drexel.edu | TBD |

> Open question: who owns frontend, backend, and data integration? Fill in the Focus area column once agreed.

---

## Features

Eight features make up the required checklist; each row says what "done" means and which screen covers it.

| # | Feature | Done when | Screen |
| --- | --- | --- | --- |
| 1 | Accounts and login | A user can sign up, log in, log out, and only sees their own leagues and team | Login / Sign Up |
| 2 | Leagues and weekly competition | A user can create a league, invite friends by link, set start date and deadlines, and is matched each week | Home Dashboard |
| 3 | Draft | All league members draft players in turn order with a pick timer; picks fill roster slots | Draft Room |
| 4 | Performance stats | Any user can view stats for any player, their own players, and any team in the league | Players & Stats |
| 5 | Roster management | A user can add, drop, and move players between starting slots and bench before lineup lock | My Roster |
| 6 | League rules | The commissioner can change scoring values, roster slots, and league rules | League Settings |
| 7 | Leaderboard | Standings rank teams by H2H record or total points, chosen when the league starts | Standings |
| 8 | NFL data | Weekly player stats and schedules are pulled from the NFL APIs and turned into points | Background job |

**Game flow (from the project contract)**

1. A user creates a game, invites friends, and sets the start date and deadlines.
2. At game start, each player drafts NFL players.
3. Stats are tracked weekly using sports data APIs.
4. The leaderboard shows the current ranking of players.
5. A winner is selected at game end (most wins or most points, per league rules).

---

## Architecture

The app is a browser client talking to one REST API; a scheduled job pulls NFL stats into the database and recomputes points, so pages never call the NFL APIs directly.

```mermaid
flowchart TB
    Client["Web client<br/>React screens from Figma<br/>Login, draft, roster, stats"]
    NFL["NFL data APIs<br/>External, free tier<br/>Keys stay on the server"]
    subgraph Backend["Backend server (Node + Express)"]
        API["REST API<br/>Routes under /api<br/>Auth, league rules, scoring"]
        Sync["Stats sync job<br/>Scheduled (cron)<br/>Polls during live games"]
    end
    DB[("PostgreSQL<br/>Users, leagues, rosters, picks,<br/>matchups, weekly stats")]

    Client -- "HTTPS JSON + draft WebSocket" --> API
    NFL -- "pulls stats, schedules" --> Sync
    API -- "reads, writes" --> DB
    Sync -- "stores stats, points" --> DB
```

**Proposed stack (not yet agreed; confirm as a team)**

| Layer | Proposal | Why |
| --- | --- | --- |
| Frontend | React + Vite, plain CSS from the Figma tokens | Fast dev server; components map to the Figma components |
| Backend | Node.js + Express REST API | One language across the stack |
| Database | PostgreSQL | Leagues, rosters, and matchups are relational |
| Auth | Email + password, bcrypt hashes, session cookie or JWT | Covers feature 1 without a third-party provider |
| Stats sync | Scheduled job (cron) inside the backend | Keeps API keys server-side and respects rate limits |
| Live draft | WebSockets (Socket.IO) or short polling | Every member sees picks as they happen |
| Deployment | One host for API + database, static host for the client | Deployment is a contract requirement |

**Rules that shape the design**

- NFL API keys live only on the server, in environment variables, never in the client or the repo.
- Points are computed on the server from stored stats and the league's scoring rules, so every user sees the same numbers.
- Lineups lock per player at that player's game kickoff.

---

## Data Model

Ten tables cover the app: a league holds teams, each team belongs to one user, and every point traces back to a stored NFL stat line.

| Table | Key columns | Notes |
| --- | --- | --- |
| `users` | id, email (unique), password_hash, display_name, created_at | Never store plain passwords |
| `leagues` | id, name, commissioner_id, season, start_date, end_date, standings_mode (h2h / points), invite_code, status | standings_mode is fixed after week 1 |
| `league_settings` | league_id, scoring_rules (JSON), roster_slots (JSON), max_teams, playoff_teams, trade_deadline_week | One row per league |
| `teams` | id, league_id, user_id, name, wins, losses, points_for, points_against | One team per user per league |
| `nfl_players` | id, external_id, full_name, position, nfl_team, bye_week, status | Synced from the NFL API |
| `roster_entries` | team_id, player_id, slot (QB, RB, WR, TE, FLEX, K, DEF, BN), acquired_via, acquired_at | A player is on at most one team per league |
| `drafts` | id, league_id, type (snake), pick_seconds, status, current_pick | One per league |
| `draft_picks` | draft_id, round, pick_number, team_id, player_id, picked_at | Order follows the snake |
| `matchups` | id, league_id, week, home_team_id, away_team_id, home_points, away_points | Only used in H2H leagues |
| `player_week_stats` | player_id, season, week, raw_stats (JSON), updated_at | Raw stats; points are computed per league |

> Open question: store each team's weekly lineup snapshot so past weeks don't change when a roster changes? Recommended yes (a `lineups` table keyed by team and week).

---

## API Endpoints

All routes sit under `/api`, return JSON, and require a logged-in user except signup and login; league routes also check that the user is a member.

| Method | Route | Purpose | Feature |
| --- | --- | --- | --- |
| POST | `/auth/signup` | Create account | 1 |
| POST | `/auth/login` | Start session | 1 |
| POST | `/auth/logout` | End session | 1 |
| GET | `/me` | Current user, their leagues and teams | 1 |
| POST | `/leagues` | Create league (caller becomes commissioner) | 2 |
| POST | `/leagues/join` | Join with invite code | 2 |
| GET | `/leagues/:id` | League overview, current week | 2 |
| PATCH | `/leagues/:id/settings` | Update scoring, slots, rules (commissioner only) | 6 |
| GET | `/leagues/:id/draft` | Draft state: order, picks, clock | 3 |
| POST | `/leagues/:id/draft/picks` | Make a pick when on the clock | 3 |
| GET | `/teams/:id/roster` | Roster with slots and week points | 5 |
| PATCH | `/teams/:id/lineup` | Move players between slots | 5 |
| POST | `/teams/:id/add` | Add a free agent (optional drop) | 5 |
| DELETE | `/teams/:id/players/:playerId` | Drop a player | 5 |
| GET | `/players?pos=&q=` | Search players | 4 |
| GET | `/players/:id/stats` | Season and weekly stats + points | 4 |
| GET | `/leagues/:id/matchups?week=` | Weekly matchups and scores | 2 |
| GET | `/leagues/:id/standings` | Leaderboard by the league's mode | 7 |

Errors use standard status codes (400 bad input, 401 not logged in, 403 not allowed, 409 conflict such as a player already rostered) with a `{ "error": "message" }` body.

---

## NFL Data and Scoring

A sync job copies NFL players, schedules, and weekly stat lines into our database; a scoring function then turns each stat line into fantasy points using that league's rules.

**Data sources (from the checklist)**

- Free NFL API: Stats, Schedules & Play-by-Play
- NFL Data API (docs)

> Open questions: which one is primary and which is the fallback, what the free-tier rate limits are, and whether each returns per-player weekly box scores. Check both docs before building the sync job.

**Sync schedule**

1. Daily: refresh the player list (team changes, injuries, bye weeks).
2. Weekly, before kickoff: refresh the schedule and set lineup lock times.
3. Game days, every few minutes while games are live: pull stat lines and recompute points.
4. Tuesday morning: final stats for the week, close matchups, update wins, losses, and standings.

**Default scoring (Half-PPR, editable in League Settings)**

| Stat | Default value |
| --- | --- |
| Passing yards | 1 point per 25 yards |
| Passing touchdown | 4 |
| Interception thrown | -2 |
| Rushing yards | 1 point per 10 yards |
| Receiving yards | 1 point per 10 yards |
| Rushing or receiving touchdown | 6 |
| Reception | 0.5 |
| Fumble lost | -2 |

A player's weekly points are the sum over every stat of the stat value times its rule value:

```
points = Σ (stat_value × rule_value)   for every stat in the league's scoring rules
```

Round to one decimal for display only; keep full precision when summing team totals.

---

## Design

The UI is a dark, sports-broadcast style with one volt-green accent. All seven screens and the shared components live in the [[Figma file](https://www.figma.com/design/TzIiS6zFhecrX62qqmp6qF)](https://www.figma.com/design/TzIiS6zFhecrX62qqmp6qF).

**Screens**

1. Login / Sign Up
2. Home Dashboard (weekly matchup, starters, mini standings)
3. Draft Room (clock, draft order, available players, my picks)
4. My Roster (lineup, bench, waiver wire)
5. Players & Stats (player profile, weekly chart, game log, team stats)
6. League Settings (leaderboard mode, scoring, roster slots)
7. Standings (top 3, league table, H2H / points toggle)

**Color tokens**

| Token | Hex | Use |
| --- | --- | --- |
| `bg` | `#0A0B0F` | Page background |
| `surface` | `#13151C` | Cards, sidebar |
| `surface2` | `#1B1E27` | Rows, inputs |
| `border` | `#262A35` | Card and input borders |
| `text` | `#F3F5F9` | Primary text |
| `muted` | `#8A91A5` | Secondary text, icons |
| `volt` | `#C6FF3D` | Accent, primary buttons, active nav |
| `red` | `#FF4D61` | Live badge, losses |
| `green` | `#3DDC97` | Wins, positive diffs |

**Position badges:** QB `#FF6B8A`, RB `#3DDC97`, WR `#4C82FF`, TE `#FFB84C`, K `#A770FF`, DEF `#8A91A5`, FLEX volt.

**Team colors:** NFL players and player-named fantasy teams use official NFL team colors (for example Bills `#00338D` / `#C60C30`, Chiefs `#E31837` / `#FFB81C`, Bengals `#FB4F14` / `#000000`).

**Type:** Barlow Condensed (ExtraBold/Black) for headlines and big numbers, Inter for UI text, JetBrains Mono for stats.

**Shared components:** Sidebar, TopBar, Button (Primary, Ghost), Position Badge, PlayerRow, StatCard. Build these as React components first; every screen reuses them.

---

## Team Workflow

We work in one GitHub repo with short-lived branches, review each other's pull requests, and keep status in the group chat.

**Git conventions**

- `main` is always deployable; nobody pushes to it directly.
- Branch per task: `feat/draft-room`, `fix/lineup-lock`, `chore/seed-data`.
- Every pull request gets one teammate's review before merge.
- Secrets (NFL API keys, database URL, session secret) go in `.env`, which is git-ignored; `.env.example` lists the names.

**Team agreement**

- Consistent communication in the group chat is how we check progress.
- If someone has other commitments and falls behind, the others pick up more work or we adjust tasks.
- If one person does no work, talking to the teacher or TA is the last resort.

**LLM use (per the project contract)**

- Allowed: research, debugging, and code generation for HTML/CSS styling.
- Everything else is written by us; anything generated gets reviewed and understood by the person committing it.

**Milestones**

- [ ] Repo, database, and deployment pipeline set up
- [ ] Accounts and login (feature 1)
- [ ] Create and join leagues, league settings (features 2, 6)
- [ ] NFL data sync and scoring engine (feature 8)
- [ ] Live draft (feature 3)
- [ ] Roster add, drop, move (feature 5)
- [ ] Stats pages (feature 4)
- [ ] Matchups and leaderboard (feature 7)
- [ ] Final testing, deploy, and demo

> Open question: due dates for each milestone and the final demo date from the course schedule.