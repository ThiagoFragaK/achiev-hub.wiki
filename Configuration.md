# Configuration

Names only — never commit live secrets. Prefer user-secrets locally and environment variables / Compose `.env` for containers.

## Compose / `.env.example`

| Variable | Purpose |
| --- | --- |
| `STEAM_API_KEY` | Steam Web API key |
| `Jwt__Key` | JWT signing key (32+ bytes) |
| `Postmark__ServerToken` / `Postmark__FromEmail` | Transactional email |
| `ZeroBounce__ApiKey` | Optional email validation |
| `SteamOpenId__PublicOrigin` | Public HTTPS origin for OpenID callbacks |
| `ALLOWED_HOSTS` | Host filtering |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` / `POSTGRES_PORT` | Database |
| `RABBITMQ_USER` / `RABBITMQ_PASSWORD` / `RABBITMQ_PORT` / `RABBITMQ_MANAGEMENT_PORT` | Broker |
| `API_PORT` | Published API port |

Container GC tuning (e.g. Railway): `DOTNET_gcServer`, `DOTNET_GCHeapHardLimitPercent`, `DOTNET_GCConserveMemory`.

## Appsettings sections

Use `:` in JSON / user-secrets and `__` in environment variables.

| Section | Notable keys |
| --- | --- |
| `ConnectionStrings` | `DefaultConnection` |
| `Jwt` | `Key`, `Issuer`, `Audience`, `ExpiryMinutes` |
| `SteamApi` | `ApiKey` |
| `SteamOpenId` | `PublicOrigin`, `ReturnTo`, `Realm`, `OpEndpoint`, `ClaimedIdPrefix`, `FrontendSuccessPath`, `FrontendErrorPath` |
| `Auth` | `RequireEmailVerification` |
| `Postmark` | `ServerToken`, `FromEmail`, `FromName` |
| `ZeroBounce` | `ApiKey`, `BaseUrl` |
| `RabbitMQ` | `Host`, `Port`, `Username`, `Password`, `VirtualHost` |
| `StartupHealthChecks` | `MaxAttempts`, `DelaySeconds`, `TimeoutSeconds` |

Also: `AllowedHosts`, `ASPNETCORE_ENVIRONMENT`, `ASPNETCORE_HTTP_PORTS`.

## Key rotation

1. Regenerate the Steam Web API key and update `SteamApi__ApiKey` / `STEAM_API_KEY` on API **and** worker.
2. Replace `Jwt__Key` with a new 32+ byte secret and redeploy all API instances.
3. Existing sessions become invalid after logout / `TokenVersion` bump or JWT expiry depending on path.
