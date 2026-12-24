# Support

## 1. What your purchase includes

Alvie is paid, source-available, self-hosted software, sold as a one-time purchase under [LICENSE](LICENSE). There is no subscription.

| Edition | Price (one-time) | Who it covers |
|---|---|---|
| Launch | $49 until 31 January 2027 | One person (the Personal edition at the launch price) |
| Personal | $59 | One person |
| Household | $99 | Up to six people in one household |

- **What you're buying**: a complete v1.0 of the assistant I run at home every day, with the full source code and the documentation in `docs/`. I build Alvie for my own setup and share updates as I make them. Every v1.x release I publish is free to existing buyers, but there's no roadmap, and no particular update, feature or timetable is promised.
- **Support**: best-effort, by email to `support@getalvie.com`. I aim to reply within three working days. Bug reports with clear steps to reproduce are welcome and feed into future v1.x releases.
- **Not included**: one-to-one installation help, administering your server or network, debugging third-party services (Home Assistant, your identity provider, calendar servers, AI providers), or a service level agreement.
- **Refunds**: if Alvie isn't for you, email `support@getalvie.com` within 14 days of buying and I'll refund you in full, no questions asked. Polar, which handles the payment, sends the money back to the card or account you paid with. A refund ends your licence, so please delete your copy.
- **Your legal rights**: none of this affects your statutory rights as a consumer, including your rights if digital content is faulty or not as described.
- **Before asking for help**, run `./setup.sh --check` in your Alvie folder, read [Troubleshooting](docs/troubleshooting.md), and send the output of `./setup.sh --check`, `docker compose ps` and `docker compose logs --tail 100 api web` with your question (check it for anything private first).

---

## 2. Quick checks after installing

- **Cannot reach `http://localhost:3000` after `setup.sh`**: Check `BIND_HOST` in `.env` (`127.0.0.1` is local/tunnel-only; `0.0.0.0` exposes your LAN IP) and inspect `docker compose logs -f api web`.
- **Lost bootstrap code**: Look in `./data/config/bootstrap_code.txt` before `/setup` is completed. Once `/setup` finishes, the bootstrap file is deleted automatically and `/setup` locks.
- **Web Push or voice mic button unavailable**: Browsers require HTTPS (`isSecureContext === true`) outside `localhost`. Enable `--profile tailscale`, `--profile cloudflare`, or `--profile caddy`.

---

## 3. Checkout and the 14-day cancellation right

The download is available straight after you pay, so Polar's checkout asks you to confirm that you want immediate access and that this ends the statutory 14-day right to cancel a digital purchase. The 14-day no-questions refund in section 1 still applies.
