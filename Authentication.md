# Authentication

Login supports **Steam OpenID** and **Steam ID + password**. Successful auth sets an **HttpOnly** session cookie:

| Mode | Cookie name |
| --- | --- |
| HTTPS | `__Host-achiev_hub_at` |
| HTTP | `achiev_hub_at` |

The SPA keeps a non-secret user profile in `localStorage` and hydrates it from `GET /api/me`. JWTs are **not** stored in JavaScript.

Protected APIs require a valid cookie (or `Authorization: Bearer` when present). Steam proxy endpoints bind `steamId` to the authenticated account.

## OpenID

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/auth/steam` | Begin Steam OpenID |
| `GET` | `/api/auth/steam?link=true` | Link Steam to an existing session (requires login) |
| `GET` | `/api/auth/steam/callback` | Steam return URL |
| `POST` | `/api/auth/steam/exchange` | Exchange one-time code → sets auth cookie |

OpenID callback URLs are derived from `SteamOpenId:PublicOrigin` when set, otherwise from the incoming request host (forwarded headers enabled for proxies).

- Tracked `appsettings*.json` leave `PublicOrigin` empty; local HTTPS profile typically resolves to `https://localhost:7254` via the request host
- Docker Compose dev overlay sets `SteamOpenId__PublicOrigin=https://localhost:8080`
- Production: set `SteamOpenId__PublicOrigin` to your public HTTPS origin if the request host is unreliable

During OpenID, the API sets an HttpOnly state cookie `achiev_hub_oid_state` (~10 minutes). Frontend success / error paths are configured under `SteamOpenId` (`FrontendSuccessPath`, `FrontendErrorPath`).

## Password session

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/login` | `{ steamId, password }` → sets auth cookie |
| `GET` | `/api/me` | Current user (cookie session) |
| `POST` | `/api/logout` | Clear cookie + bump `TokenVersion` |

Logout bumps `TokenVersion` so older tokens stop working (short-TTL memory cache aids revocation).

## Registration

Routes under `/api/register`:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/register/options` | Registration options |
| `POST` | `/api/register/validate-steam` | Validate Steam identity |
| `GET` | `/api/register/status` | Registration / verification status |
| `POST` | `/api/register/send-verification` | Send email verification code |
| `POST` | `/api/register/confirm-code` | Confirm verification code |
| `POST` | `/api/register` | Complete registration (may enqueue first sync) |

Email verification uses Postmark. Address validation can use ZeroBounce when configured. `Auth:RequireEmailVerification` controls whether verification is mandatory (typically `true` outside Development).

## Password reset

Routes under `/api/password-reset`:

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/password-reset/send-code` | Send reset code |
| `POST` | `/api/password-reset/confirm-code` | Confirm code |
| `POST` | `/api/password-reset/reset` | Set new password |

SPA pages: `/login`, `/register`, `/forgot-password`.
