# API

OpenAPI document is available in Development at `/openapi/v1.json`.

Most Steam and owner-scoped resources require an authenticated session. Steam proxy routes bind `steamId` to the logged-in account.

## Auth & account

See [[Authentication]] for details.

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/login` | Password login → cookie |
| `GET` | `/api/me` | Current user |
| `POST` | `/api/logout` | Clear session |
| `GET` | `/api/auth/steam` | Begin Steam OpenID |
| `GET` | `/api/auth/steam?link=true` | Link Steam (authenticated) |
| `GET` | `/api/auth/steam/callback` | OpenID callback |
| `POST` | `/api/auth/steam/exchange` | One-time code → cookie |
| `*` | `/api/register/*` | Registration + email verification |
| `*` | `/api/password-reset/*` | Password reset |

## Steam (authenticated)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/steam/players/{steamId}` | Player profile |
| `GET` | `/api/steam/games` | Owned library (paged) |
| `GET` | `/api/steam/games/recent` | Recently played (paged) |
| `GET` | `/api/steam/games/recent-achievements` | Recent achievement activity |
| `GET` | `/api/steam/games/{appId}` | Store / game details |
| `GET` | `/api/steam/games/{appId}/achievements` | Schema + player unlocks |
| `POST` | `/api/steam/games/sync` | Enqueue library sync |
| `POST` | `/api/steam/games/{appId}/sync-achievements` | Manual achievement sync |
| `GET` | `/api/steam/sync/status` | Sync status for current user |

## Goals

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/goals` | List goals |
| `GET` | `/api/goals/filter-games` | Filter games for goal UI |
| `GET` | `/api/goals/eligible-games` | Eligible games |
| `GET` | `/api/goals/completed-series` | Completed series |
| `GET` | `/api/goals/unacknowledged-completed` | Completed goals awaiting ack |
| `POST` | `/api/goals/acknowledge` | Acknowledge completed goals |
| `GET` | `/api/goals/by-game/{appId}` | Goals for a game |
| `GET` | `/api/goals/{id}` | Goal by id |
| `POST` | `/api/goals` | Create |
| `PUT` | `/api/goals/{id}` | Update |
| `GET` | `/api/goals/{id}/achievements` | Goal achievements |
| `POST` | `/api/goals/{id}/achievements` | Attach achievement |
| `PUT` | `/api/goals/{id}/achievements` | Replace achievement set |
| `DELETE` | `/api/goals/{id}/achievements/{achievementId}` | Detach |
| `POST` | `/api/goals/{id}/abandon` | Abandon |
| `POST` | `/api/goals/{id}/reopen` | Reopen |
| `DELETE` | `/api/goals/{id}` | Delete |

Goal statuses: `Active`, `Completed`, `Abandoned`.

## Stats

Under `/api/users/stats`:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/users/stats` | Summary stats |
| `GET` | `/api/users/stats/games/{appId}` | Per-game stats |
| `GET` | `/api/users/stats/achievements-by-month` | Monthly unlocks |
| `GET` | `/api/users/stats/achievements-by-month/{year}/{month}` | Day detail |
| `GET` | `/api/users/stats/games-percentage-bands` | Completion bands |
| `GET` | `/api/users/stats/games-percentage-band-games` | Games in a band |
| `GET` | `/api/users/stats/games-for-average` | Games for average calc |
| `GET` | `/api/users/stats/completed-games-by-year` | Completions by year |

## Persisted catalog / links

Owner-scoped or admin where noted:

| Prefix | Resource |
| --- | --- |
| `/api/users` | Users |
| `/api/games` | Games catalog |
| `/api/achievements` | Achievements catalog |
| `GET /api/achievements/{id}/details` | Authenticated, user-scoped achievement details (SPA modal) |
| `/api/users-games` | User ↔ game links |
| `/api/users-achievements` | User ↔ achievement unlocks |
| `/api/goal-achievements` | Goal ↔ achievement links |

Manual library / achievement sync endpoints are rate-limited outside Development — see [[Security]].
