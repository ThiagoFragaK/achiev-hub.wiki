# Setup

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) 20.19+ or 22.12+
- PostgreSQL (default local database name: `achievhub`)
- RabbitMQ (required for sync enqueue)
- A [Steam Web API key](https://steamcommunity.com/dev/apikey)

## Local install

1. Clone the repo and restore the frontend:

   ```bash
   cd achiev-hub.client
   npm install
   ```

2. Start PostgreSQL and RabbitMQ (or `docker compose up postgres rabbitmq`). Migrations and Development seed users apply automatically when the API starts. To apply migrations manually:

   ```bash
   cd achiev-hub.Server
   dotnet ef database update
   ```

   Optional local overrides: copy `appsettings.Development.local.json.example` to `appsettings.Development.local.json` (gitignored).

3. Put secrets in [user secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets) — do not commit them. Tracked `appsettings*.json` files must not contain live API keys:

   ```bash
   cd achiev-hub.Server
   dotnet user-secrets set "SteamApi:ApiKey" "YOUR_KEY"
   # Optional override if you do not use appsettings.Development.json Jwt:Key:
   # dotnet user-secrets set "Jwt:Key" "a-long-random-secret-at-least-32-bytes"
   ```

   Docker Compose reads `STEAM_API_KEY` / `Jwt__Key` from the environment (see `.env.example`). Optional: `RabbitMQ__HeartbeatSeconds` (default `120` in appsettings). Postmark/ZeroBounce are listed in `.env.example` but are not injected by Compose unless you wire them — see [[Configuration]].

   After rotating keys, regenerate the Steam Web API key and replace `Jwt__Key` with a new 32+ byte secret, then redeploy the API **and** the `steam-sync` worker so all instances share the new values. OpenID `PublicOrigin` is empty in tracked appsettings (request host); Docker dev overlay uses `https://localhost:8080` — see [[Authentication]].

## Run

From Visual Studio, start the **achiev-hub.Server** project (HTTPS profile). The SPA proxy starts Vite automatically.

From the CLI:

```bash
cd achiev-hub.Server
dotnet run
```

| Service | URL |
| --- | --- |
| API | `https://localhost:7254` or `http://localhost:5067` |
| Vue (SPA proxy) | `https://localhost:9100` |
| OpenAPI (Development) | `/openapi/v1.json` |

## Development seed users

Empty password-hash placeholders in `DbSeeder` — prefer OpenID or register for local use:

| Steam ID | Email | Role |
| --- | --- | --- |
| `76561198000000001` | `user@example.com` | user |
| `76561198000000002` | `admin@example.com` | admin |

## Docker

Production-oriented Compose (`docker-compose.yml`) builds the API image and runs Postgres + RabbitMQ + API. Dev overlay (`docker-compose.dev.yml`) sets `ASPNETCORE_ENVIRONMENT=Development` and the local OpenID origin.

```bash
cp .env.example .env

# Production-like
docker compose up --build

# Local Development overlay
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

| Service | Port |
| --- | --- |
| App | `http://localhost:8080` |
| Postgres | `localhost:6110` |
| RabbitMQ management | `localhost:15672` |

EF Core migrations run on API startup. For infrastructure only:

```bash
docker compose up postgres rabbitmq
```

Run [steam-sync](https://github.com/ThiagoFragaK/steam-sync) separately against the same Postgres and RabbitMQ — see that repo’s README or [wiki](https://github.com/ThiagoFragaK/steam-sync/wiki).
