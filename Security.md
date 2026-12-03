# Security

## Session model

- Auth tokens live in an **HttpOnly** cookie (`__Host-achiev_hub_at` on HTTPS).
- The SPA does **not** store JWTs in JavaScript; it stores a non-secret profile and refreshes via `GET /api/me`.
- Logout clears the cookie and bumps `TokenVersion`.
- Steam routes bind `steamId` to the authenticated account (prevents IDOR on Steam proxies).

## Rate limits

Typical limits (see code / threat model for current values):

- Auth endpoints: tighter (e.g. ~20/min)
- Steam endpoints: higher (e.g. ~60/min)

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
