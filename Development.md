# Development

## Client

```bash
cd achiev-hub.client
npm install
npm run dev      # or rely on Server SPA proxy
npm run build
npm run lint
npm run test     # Vitest
```

### SPA routes

| Path | Purpose |
| --- | --- |
| `/login`, `/register`, `/forgot-password` | Auth |
| `/` | Home / recent |
| `/games`, `/games/:id` | Library + detail |
| `/stats` | Stats |
| `/goals`, `/goals/new` | Goals |
| `/calculator` | Completion calculator |
| `/steam` | Steam-related UI |
| `/style-guide` | Internal style guide |

Session bootstrap lives in client helpers such as `session.js` and `http.js` (cookie-backed).

## Server

```bash
cd achiev-hub.Server
dotnet run
dotnet test ../achiev-hub.Server.Tests
```

Security-focused tests live under `achiev-hub.Server.Tests/Security`.

## CI

GitHub Actions (`.github/workflows/ci.yml`):

- Restore / build / test the .NET solution (.NET 10)
- Client: `npm ci`, lint, test, build (Node 22)

## Companion worker

For end-to-end sync locally:

1. `docker compose up postgres rabbitmq` (from AchievHub)
2. Run AchievHub API
3. Run [steam-sync](https://github.com/ThiagoFragaK/steam-sync) against the same Postgres (`6110`) and RabbitMQ

Contract changes (queue names, job JSON) must be updated in **both** repos.

## Notes on CHANGELOGs

`achiev-hub.Server/CHANGELOG.md` and `achiev-hub.client/CHANGELOG.md` are Visual Studio / scaffolding notes, not product release history.
