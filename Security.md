# Security

## Session model

- Auth tokens live in an **HttpOnly** cookie (`__Host-achiev_hub_at` on HTTPS).
- The SPA does **not** store JWTs in JavaScript; it stores a non-secret profile and refreshes via `GET /api/me`.
- Logout clears the cookie and bumps `TokenVersion`.
- Steam routes bind `steamId` to the authenticated account (prevents IDOR on Steam proxies).

## Rate limits

ASP.NET rate limits (typical):

- Auth endpoints: **20/min**
- Steam endpoints: **60/min**

App-level **manual sync** limits (skipped in Development):

- Library sync: **10/day**, **30 minutes** between manual syncs
- Per-game achievement sync cooldown: **60 minutes**

## Security headers

`SecurityHeadersMiddleware` sets:

- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Frame-Options: DENY`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`
- `Cache-Control: no-store` on `/api` (and on authenticated non-API responses)
- **CSP only outside Development** (`style-src 'self' 'unsafe-inline'`; Steam image hosts `media.steampowered.com`, `shared.akamai.steamstatic.com`)

## Production checklist

- [ ] HTTPS so `__Host-` cookie attributes apply
- [ ] `SteamOpenId__PublicOrigin` set to the public origin
- [ ] `Jwt__Key` and `STEAM_API_KEY` only in secrets / env — not in tracked JSON
- [ ] `AllowedHosts` locked down
- [ ] RabbitMQ credentials not left as default `guest`/`guest` on public networks
- [ ] After key rotation, redeploy API and `steam-sync`

## Repo docs

| File | Role |
| --- | --- |
| `SECURITY_THREAT_MODEL.md` | Attack surface, queues, STRIDE notes for AchievHub + SteamSync |
| `SECURITY_AUDIT_REPORT.md` | Historical audit findings (pre-/post-remediation context) |

Treat the threat model as the living design note; re-verify audit items against current code before citing them as open issues.
