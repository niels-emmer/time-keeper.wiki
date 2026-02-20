# Integration — Authentication

## Architecture

```
Browser
  └── Nginx Proxy Manager (SSL termination + forward auth)
        └── Authentik embedded outpost (validates session)
              └── (authenticated) → frontend nginx :38521
                                         └── /api/* → backend :3001
                                                          └── reads X-authentik-email
```

Auth lives entirely outside the application. NPM delegates to Authentik's outpost, which injects identity headers. The app contains no auth logic — it only reads one header.

No OIDC client ID, client secret, or token handling is needed in this codebase.

## Headers the backend reads

| Header | Value | Used as |
|--------|-------|---------|
| `X-authentik-email` | User's email address | `userId` — stored on every DB record |
| `X-authentik-username` | Username | Forwarded, not used |
| `X-authentik-uid` | OIDC `sub` (UUID) | Forwarded, not used |

## Using a different identity provider

The app reads one header: **`X-authentik-email`**. Any IdP that can make a trusted proxy set this header will work.

| Setup | Proxy header | nginx mapping |
|-------|-------------|---------------|
| Authentik (embedded outpost) | `X-authentik-email` | Default |
| Authelia | `Remote-Email` | `proxy_set_header X-authentik-email $http_remote_email;` |
| Keycloak + oauth2-proxy | `X-Auth-Request-Email` | `proxy_set_header X-authentik-email $http_x_auth_request_email;` |
| Cloudflare Access | `Cf-Access-Authenticated-User-Email` | `proxy_set_header X-authentik-email $http_cf_access_authenticated_user_email;` |

The header name can also be changed in `packages/backend/src/middleware/auth.ts` (one line).

## Authentik setup

### 1. Create a Proxy Provider

1. Authentik Admin → **Applications → Providers → Create**
2. Choose **Proxy Provider**
3. Settings:
   - **Name:** `time-keeper`
   - **Authorization flow:** your default implicit-consent flow
   - **Mode:** Forward auth (single application)
   - **External host:** `https://timekeeper.yourdomain.com`
4. Save

### 2. Create an Application

1. **Applications → Applications → Create**
2. Settings:
   - **Name:** `Time Keeper`
   - **Slug:** `time-keeper`
   - **Provider:** `time-keeper`
3. Save

### 3. Add to your outpost

1. **Applications → Outposts** → edit your proxy outpost
2. Add *Time Keeper* to selected applications
3. Save — outpost reconfigures within seconds

## Nginx Proxy Manager setup

### Proxy host

| Field | Value |
|-------|-------|
| Domain | `timekeeper.yourdomain.com` |
| Scheme | `http` |
| Forward Host/IP | Server LAN IP (e.g. `192.168.1.10`) — **not** `127.0.0.1` |
| Forward Port | `38521` |
| Websockets | On |
| SSL | Enabled, force HTTPS |

### Advanced config

Paste the standard Authentik NPM forward auth template in the Advanced tab. The critical lines that set the identity header:

```nginx
auth_request_set $authentik_email $upstream_http_x_authentik_email;
proxy_set_header X-authentik-email $authentik_email;
```

Copy the full template from an existing protected proxy host in your NPM, replacing the outpost `proxy_pass` URL with your Authentik instance.

## Development (no auth)

Auth is skipped in dev mode. Set `DEV_USER_ID` to bypass Authentik entirely:

```bash
DEV_USER_ID=you@example.com yarn workspace @time-keeper/backend dev
```

## Troubleshooting

**401 after successful login** — `X-authentik-email` isn't reaching the backend. Check:
1. NPM Advanced config sets `proxy_set_header X-authentik-email $authentik_email`
2. `packages/frontend/nginx.conf` forwards it: `proxy_set_header X-authentik-email $http_x_authentik_email`
3. Authentik Admin → Outposts → outpost status is healthy

**Redirect loop after login** — Proxy Provider's *External host* doesn't exactly match the NPM domain (must include `https://`, no trailing slash).

**500 on first load** — Outpost hasn't been assigned the application, or the outpost `proxy_pass` URL in NPM is wrong.

> See also [[Operations - Runbooks]] — RB-003 for the redirect loop fix.
