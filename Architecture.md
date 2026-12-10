# Architecture

```
Browser (Vue SPA)
    │  HttpOnly cookie session + same-origin /api
    ▼
achiev-hub.Server  ──► PostgreSQL
    │ enqueue sync jobs
    ▼
RabbitMQ  ──► steam-sync worker (×N)  ──► PostgreSQL
    │
    ├── Steam Web API / Store / OpenID
    ├── Postmark (email codes)
    └── ZeroBounce (email validation, when enabled)
```

AchievHub owns EF migrations and RabbitMQ topology declaration. The companion worker is a **schema and queue consumer** — it does not run migrations and does not declare queues.

## Project layout

```
achiev-hub.Server/     ASP.NET Core API (+ serves SPA)
  Api/                 Controllers, exception handling
  Application/         Services, DTOs, interfaces, domain exceptions
  Domain/              Entities, enums
  Infrastructure/      EF Core, auth, Steam HTTP, RabbitMQ, email, security
achiev-hub.client/     Vue 3 + Vite SPA
achiev-hub.Server.Tests/
achiev-hub.slnx
```

## Layers

Controllers call Application services. Infrastructure implements persistence, Steam HTTP, messaging, email, and auth cookie/JWT helpers. Domain holds entities such as `User`, `Game`, `Achievement`, `UsersGame`, `UsersAchievement`, `Goal`, and `GoalAchievement`.

## Sync boundary

When the API enqueues library or achievement work, `steam-sync` consumes JSON jobs from RabbitMQ and writes library / achievement data into the **shared** Postgres database. Job and queue contracts are mirrored between the two repos — keep shapes and queue names in sync when changing messages.

Queues include (among others): `steam_sync_jobs`, `first_sync`, `games_list_sync`, `user_achievements_sync_high`, `user_achievements_sync_low`, `sync_library`, `global_achievement_update`, each with a dead-letter topology.

Full queue and job reference: [steam-sync wiki — Queues and Jobs](https://github.com/ThiagoFragaK/steam-sync/wiki/Queues-and-Jobs).

## Startup sequence (API)

1. Health checks (database, then RabbitMQ)
2. Declare RabbitMQ topology
3. Apply EF migrations / Development seed
4. Serve API + SPA fallback (`/index.html`)

A hosted `AuthDataPurgeWorker` also runs inside the API process: **2 minute** startup delay, then every **6 hours**. It purges expired/consumed `AuthOneTimeToken` rows and stale `EmailVerification` / `PasswordReset` rows.
