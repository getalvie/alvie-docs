# Remote access: Tailscale, Cloudflare and HTTPS

Browsers require a secure HTTPS origin (`window.isSecureContext === true`) for **VAPID Web Push notifications** and **microphone recording** outside `localhost`. Choose whichever profile matches your setup:

## Option 1: Tailscale Serve or Headscale (`--profile tailscale`)

Alvie appears on your tailnet as `https://alvie.<your-tailnet>.ts.net`, with a real certificate, and only devices on your tailnet can reach it. It is never put on the public internet (Funnel stays off).

1. In the Tailscale admin console, make sure **HTTPS certificates** are enabled (DNS page; the console warns that device names go into a public certificate log) and create an auth key (Settings, Keys). It is only used the first time, so it can be single-use and expire after a day.
2. In `.env`, set `BIND_HOST=127.0.0.1`, `TS_AUTHKEY=<your key>`, `COMPOSE_PROFILES=tailscale`, and optionally `TS_HOSTNAME` (default `alvie`). For Headscale, also set `TS_EXTRA_ARGS=--login-server=https://headscale.example.com`. `COMPOSE_PROFILES` makes every plain `docker compose` command, upgrades and `docker compose down` included, take the Tailscale container along; without it, an upgrade can leave it cut off from Alvie.
3. Start with `docker compose up -d`. The serve settings are in `deploy/tailscale/serve.json`; you don't need to edit them.
4. If your tailnet needs new devices approved, approve **alvie** under Machines in the admin console. Until then it waits.
5. Open `https://alvie.<your-tailnet>.ts.net`. The first visit can take half a minute while the certificate is issued.
6. Tailscale makes devices log in again when their key expires (after 180 days unless you changed it). To keep Alvie on your tailnet, choose **Disable key expiry** in the alvie machine's menu, or set a new `TS_AUTHKEY` when it expires.
7. To sign in automatically via Tailscale identity headers, set `AUTH_MODE=tailscale_serve` and list who may sign in with `TAILSCALE_ALLOWED_USERS=you@example.com` (comma-separated Tailscale logins). The list is required: when it is empty no Tailscale login is accepted, and password sign-in keeps working.

   How the identity is trusted: Tailscale Serve runs in the web container's network namespace and connects over loopback. The web server records the real TCP peer of every request (`apps/web/peer-address.cjs`) and only passes the `Tailscale-User-Login` header on when that peer is loopback. Requests from other containers, the host's published port or the LAN can never assert a Tailscale identity. `ALLOW_TAILSCALE_HEADER=true` disables that check; only use it when the web server is reachable solely through Tailscale Serve.

## Option 2: Cloudflare Tunnel + Access (`--profile cloudflare`)

1. In the Cloudflare dashboard, open **Networking, Tunnels** and create a tunnel (as of December 2026; it used to be under Zero Trust, Networks). On the next screen pick **Docker**: the command shown ends `--token` and then the token, which is hidden on screen; the copy button copies the whole command, and only the part after `--token ` goes in `.env`.
2. Set `BIND_HOST=127.0.0.1`, `CLOUDFLARE_TUNNEL_TOKEN=<token>` and `COMPOSE_PROFILES=cloudflare` in `.env` (with Tailscale too, `COMPOSE_PROFILES=tailscale,cloudflare`), then start with `docker compose up -d`. Once the tunnel shows as connected, continue in the dashboard.
3. In the tunnel, **Add route, Published application**: pick your domain, a subdomain such as `alvie`, and the service URL `http://web:3000` (the tunnel runs beside Alvie, so it reaches the web container by name). Cloudflare creates the DNS record.
4. To put a login in front, add an Access application for that hostname (Zero Trust, Access controls, Applications) with a policy that allows only your email. Then you can also enable `AUTH_MODE=cloudflare_access` with `CF_ACCESS_TEAM_DOMAIN` and `CF_ACCESS_AUD`. The backend cryptographically verifies the `Cf-Access-Jwt-Assertion` RS256 signature against Cloudflare's JWKS endpoint.
5. **Important** if anything sends Alvie webhooks: add a Cloudflare Access **Bypass** policy for `/api/proxy/webhooks/*` (the public webhook paths) so external services (Home Assistant, Health Connect, Telegram, WhatsApp Cloud) can deliver signed webhook events.

The client address used for login rate limiting is the Cloudflare-reported address only when the request carries a valid Access JWT, so a client that bypasses Cloudflare cannot pick its own rate-limit key.

## Option 3: Pangolin or self-hosted reverse proxy

Point Pangolin, Nginx, or Traefik at `127.0.0.1:${WEB_PORT:-3000}` over HTTPS, keeping `services/api` unexposed on the host network.

## Option 4: Caddy (`--profile caddy`)

Caddy gives Alvie HTTPS on your home network or on a server with its own domain. Its settings are in `deploy/caddy/Caddyfile`; you set them from `.env`:

- `CADDY_SITE`: the address you open Alvie on. On a home network use a name your router or DNS resolves to this computer, such as `alvie.home.arpa`. On a server, use your domain, such as `alvie.example.com`.
- `CADDY_TLS`: leave it as `internal` (the default) on a home network. Caddy then makes its own certificate, and each device needs to trust Caddy's root certificate once (it is in the `caddy_data` volume at `/data/caddy/pki/authorities/local/root.crt`). For a public domain, set it to your email address to get a free public certificate; the domain must point at this computer with ports 80 and 443 open.
- `CADDY_HTTP_PORT` and `CADDY_HTTPS_PORT` (default 80 and 443) if those ports are taken, for example on a NAS.

Also set `BIND_HOST=127.0.0.1` so the plain web port is only reachable through Caddy, and `TRUST_FORWARDED_HEADERS=true` so sign-in limits see each visitor's real address. Add `COMPOSE_PROFILES=caddy` to `.env` too (with others, separate them with commas, such as `caddy,tailscale`), so upgrades and `docker compose down` include Caddy. Then run `docker compose up -d` and open `https://<CADDY_SITE>`.

## Firewalls on Linux

Docker opens published ports itself, ahead of ufw and firewalld, so [a ufw rule does not close them](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw). (Checked on Ubuntu 24.04 on 11 Dec 2026: with ufw denying incoming, a port published on `0.0.0.0` still answered another computer.) With `BIND_HOST=127.0.0.1` (the default) nothing is published to your network, so there is nothing to close. With `BIND_HOST=0.0.0.0`, rely on your router to keep the port off the internet, not on ufw. Caddy's ports 80 and 443 are published the same way.

## Client addresses and rate limiting

Failed sign-ins are limited per client address (10 in 5 minutes) with a global ceiling (60 in 5 minutes). An address that has signed in successfully before keeps its own allowance even when the global ceiling trips, so a flood of failures from elsewhere cannot lock you out.

- By default the address is the TCP peer seen by the web server.
- Behind a reverse proxy you control (Caddy, Nginx, Traefik, Pangolin), set `TRUST_FORWARDED_HEADERS=true`. The right-most `X-Forwarded-For` entry, the one your proxy added, is then used. Leave it `false` whenever the web port is reachable without going through that proxy, because clients could otherwise choose their own address.

## Single sign-on with OpenID Connect (Pocket ID, Authentik, Authelia, Keycloak)

Sign in with your own identity provider instead of (or as well as) the password. First-run setup still uses the bootstrap code and creates the password; single sign-on works once setup is complete.

1. In your provider, create an OIDC client (often called an application):
   - Redirect / callback URI: `https://<your host>/api/auth/oidc/callback`
   - Grant: authorisation code, with PKCE (S256). A confidential client with a secret is recommended; public clients without a secret also work.
   - Scopes: `openid email profile`
2. Add to `.env` and restart:

   ```bash
   OIDC_ISSUER=https://id.example.com          # the provider's issuer (a trailing slash makes no difference)
   OIDC_CLIENT_ID=<client id>
   OIDC_CLIENT_SECRET=<client secret>          # leave empty for a public client
   OIDC_REDIRECT_URI=https://<your host>/api/auth/oidc/callback
   OIDC_PROVIDER_NAME=Pocket ID                # button label: "Sign in with Pocket ID"
   OIDC_ALLOWED_EMAILS=you@example.com         # who may sign in
   ```

3. Open the login page and choose **Sign in with …**. Once it works you can set `OIDC_DISABLE_PASSWORD_LOGIN=true` to hide the password form and refuse password sign-in. Keep a way back in: removing that line restores password sign-in.

Provider notes:

| Provider | Issuer to use | Notes |
|---|---|---|
| Pocket ID | Your Pocket ID address, for example `https://id.example.com` | Create the client under **OIDC Clients**. Pocket ID marks a new user's email as not verified, so the email allowlist refuses it: mark the email verified on the user in Pocket ID, or allow the account with `OIDC_ALLOWED_SUBJECTS` (see below for finding its ID). Tested 12 Dec 2026 with Pocket ID 3.0.0. |
| Authentik | `https://authentik.example.com/application/o/<application slug>/` | Use an OAuth2/OpenID provider with the *authorization code* flow. Authentik reports emails as not verified unless you change its email scope mapping, so allow your account with `OIDC_ALLOWED_SUBJECTS` (see below for finding its ID). Tested 12 Dec 2026 with Authentik 2026.11.0. |
| Authelia | Your Authelia address, for example `https://auth.example.com` | Set `require_pkce: true` and `pkce_challenge_method: S256` on the client, with `openid`, `email` and `profile` in its scopes. Authelia gives the email from its userinfo endpoint rather than the ID token, and Alvie reads it there. Tested 12 Dec 2026 with Authelia 4.39.28. |
| Keycloak | `https://keycloak.example.com/realms/<realm>` | Client authentication on, standard flow on. Optionally set **PKCE Method** to S256 under the client's **Advanced** tab, so Keycloak insists on what Alvie already sends. Tested 11 Dec 2026 with Keycloak 26.8.2. |

How it is protected:

- **Allowlist, fail closed.** A login is accepted only when the account's subject is in `OIDC_ALLOWED_SUBJECTS`, or its email is in `OIDC_ALLOWED_EMAILS` and the provider says the email is verified. With both lists empty, nobody can sign in this way. Set `OIDC_REQUIRE_VERIFIED_EMAIL=false` only for a provider where you control every account. A refused sign-in is logged with the account's subject and email: sign in once, run `docker compose logs api | grep "sign-on refused"`, and copy the subject into `OIDC_ALLOWED_SUBJECTS`.
- **PKCE, state and nonce.** Every login uses a fresh PKCE verifier, a single-use state that expires after five minutes and is bound to the browser that started it, and a nonce checked in the ID token.
- **Verified ID token.** The signature is checked against the provider's published keys (asymmetric algorithms only), along with issuer, audience, expiry and nonce. The provider's discovery document must name exactly the configured issuer.
- **Reachable providers.** The provider may be on your LAN or tailnet. Only the hosts named by your issuer's discovery document are contacted, and cloud metadata addresses stay blocked.
