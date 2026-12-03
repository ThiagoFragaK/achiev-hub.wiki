# AchievHub

Track Steam games and achievements, store a personal library, and set completion goals.

The ASP.NET Core API talks to the Steam Web API and persists users, games, achievements, and goals in PostgreSQL. Library and achievement sync run asynchronously via RabbitMQ and the companion [steam-sync](https://github.com/ThiagoFragaK/steam-sync) worker. The Vue 3 SPA is served through the same host.

## Stack

| Layer | Tech |
| --- | --- |
| API | ASP.NET Core 10 |
| UI | Vue 3 + Vite |
| Database | PostgreSQL + EF Core |
| Messaging | RabbitMQ → `steam-sync` worker |
| Steam | Web API + OpenID 2.0 + Store app details |

## Quick links

- [[Setup]] — prerequisites, secrets, local run, Docker
- [[Architecture]] — layers, data flow, sync boundary
- [[Authentication]] — cookies, OpenID, password login
- [[API]] — endpoint reference
- [[Configuration]] — env / appsettings names
- [[Security]] — session model, rate limits, production checklist
- [[Development]] — CI, tests, SPA routes

Companion worker wiki: [steam-sync wiki](https://github.com/ThiagoFragaK/steam-sync/wiki)

## What you can do in the app

- Steam OpenID or Steam ID + password login, plus email registration
- Home / recent games, library, game detail + achievements
- Goals (create, track, abandon / reopen, acknowledge completed)
- Stats and completion calculator
- Manual library / achievement sync (jobs processed by `steam-sync`)
