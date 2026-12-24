# Security

Alvie is built for one owner on hardware they control. This page explains what protects it and what you are responsible for.

## What is exposed

- Only the **web** container publishes a port, and by default only on `127.0.0.1`. The API container is reachable only on the private Docker network and refuses any request without the internal token.
- To reach Alvie from other devices, put it behind Tailscale, Cloudflare Tunnel or a reverse proxy with HTTPS ([Networking guide](../remote-access.md)) rather than opening the port to the internet.
- Every API route needs a signed-in user, except sign-in itself, the health check and webhooks (which need their own secrets).

## Signing in

| Mode | How it works | Notes |
|---|---|---|
| Password (`native`) | Argon2id password hash, 30-day session cookie (HTTP-only, same-site) | Failed attempts are limited per client address, and an address you have signed in from before cannot be locked out by attacks from elsewhere |
| Tailscale (`tailscale_serve`) | Tailscale Serve vouches for the user | Trusted only from Tailscale Serve itself and only for `TAILSCALE_ALLOWED_USERS` |
| Cloudflare Access (`cloudflare_access`) | Cloudflare's signed token, checked against Cloudflare's keys, audience and issuer | |
| Single sign-on (OpenID Connect) | Your identity provider, with PKCE, a single-use state bound to your browser, and a verified ID token | Only `OIDC_ALLOWED_EMAILS` or `OIDC_ALLOWED_SUBJECTS` |

`Settings -> You -> Password and sign-in` lets you change your password (which signs out every other session) and sign out everywhere.

## Secrets

- Integration keys are encrypted at rest with Fernet, using a key derived from `SECRET_KEY`. The app only ever shows a masked hint; passwords and short secrets show no characters at all.
- `SECRET_KEY`, the setup code and the master key file stay in the API container. The web container never sees them.
- Google sign-in uses Alvie's own Google client unless you save one of yours. Every copy of Alvie carries that client, as desktop apps do, so it is not treated as a secret: each sign-in also uses PKCE and a single-use state, and the token Google gives your copy is encrypted at rest and never leaves your computer except to Google.
- Webhook secrets are compared in constant time, and every webhook refuses all requests until its secret is set.

## AI and tools

- **Spending limit.** Every cloud AI call reserves its worst-case cost first and is refused if it would go over today's limit; long tool sequences check again before each step. Background work has its own smaller limit. Local AI (Ollama or another local AI app) is never limited.
- **Prompt injection.** Text from outside (notes, web pages, email subjects, calendar descriptions, tool results) is marked as data for the model. Anything that reaches outside, such as saving a link or running a third-party tool, asks you first, and images in replies are never loaded, so a hidden instruction cannot quietly send your data anywhere.
- **External MCP tools** start switched off, need approval unless you mark them read-only, and lose that trust if the server changes their description.

## Outbound requests

Every request Alvie makes goes through one client that resolves the address once, refuses cloud metadata addresses, private addresses (unless you configured that host), Alvie's own API and Docker or Kubernetes control ports, and never follows redirects. Responses are size-limited. Calendar recurrence rules and PDFs are processed with time limits so a hostile file cannot stall the server.

The WhatsApp linked-device bridge (only if you start it with `--profile whatsapp`) is a separate container: it talks to WhatsApp's servers as a linked device, and each time it connects it asks GitHub (`raw.githubusercontent.com`) which WhatsApp Web version is current, because WhatsApp refuses old ones. That request carries nothing about you.

## The web app

- Pages carry a strict content security policy with a fresh script nonce on every request; images load only from Alvie itself.
- Requests that change data must come from the same origin.
- The page cannot be framed by another site.

## What you are responsible for

- Keep `.env` (especially `SECRET_KEY` and `INTERNAL_API_TOKEN`) private, and back it up separately from your data. On Windows the Unix permissions `setup.sh` sets do not apply, so keep the Alvie folder inside your own user folder, whose access Windows already limits to you.
- Use HTTPS for any access beyond your own computer.
- Keep the host and Docker updated, and update Alvie when releases come out.
- Only install custom modules and connect MCP servers you trust: they act with Alvie's access.
- Set allowlists (`TAILSCALE_ALLOWED_USERS`, `OIDC_ALLOWED_EMAILS`, the Telegram chat ID, WhatsApp numbers) to exactly the people who should get in.

## Reporting a security problem

Report it privately to the address on [getalvie.com](https://getalvie.com) rather than in a public place, with steps to reproduce. Reports are considered for v1.x releases; as with all bug reports, a fix is not guaranteed.
