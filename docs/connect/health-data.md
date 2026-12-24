# Health data from your phone, ring or Home Assistant

Health data arrives at your own server and nowhere else. Set it up in **Settings → Connections → Health and wearables**:

1. Press **Create secret** and copy it (it is shown once; only an encrypted copy is kept).
2. Scan the address QR code with your phone, or copy the address. It looks like `https://<your host>/api/proxy/webhooks/biometrics`.
3. Send data with the secret in an `X-Webhook-Secret` header (or `Authorization: Bearer <secret>`).

The card's **Last received** list shows when each source last sent data and the latest day it covered.

Use an HTTPS address (Tailscale, Cloudflare Tunnel or Caddy, see [Remote access](../remote-access.md)) whenever the phone is not on your home network.

## The canonical format

```json
{
  "source": "shortcuts",
  "days": [
    {
      "date": "2026-11-28",
      "sleepMinutes": 440,
      "deepSleepMinutes": 80,
      "remSleepMinutes": 95,
      "hrvMs": 51,
      "rhrBpm": 56,
      "steps": 0,
      "readinessScore": 78,
      "mood": 4,
      "energy": 3,
      "sleepOnsetIso": "2026-11-27T23:10:00+00:00"
    }
  ]
}
```

- Every field except `date` is optional. Send only what you have; earlier values for that day are kept.
- `0` is a real value (for example, zero steps) and is stored as such.
- Up to 31 days per request, so you can back-fill a month at once. Sending the same day again is harmless.
- A single day can also be sent without `days`: `{"source": "shortcuts", "date": "2026-11-28", "steps": 9100}`.
- Ranges match the manual check-in: sleep 0 to 1440 minutes, HRV 0 to 500 ms, resting heart rate 25 to 220 bpm, steps up to 150,000, readiness 0 to 100, mood and energy 1 to 5. Anything outside a range, an unknown field, or a future date is refused with a clear error.
- `source` is a short label of lowercase letters, digits, `-` and `_`.

## iPhone: Apple Shortcuts (no extra apps)

Create a personal automation in the Shortcuts app:

1. **Automation → Time of Day**, for example 09:00 daily, and turn on **Run Immediately**.
2. Add **Find Health Samples** actions: Sleep Analysis (asleep) for last night, and Step Count (sum), Resting Heart Rate and Heart Rate Variability for yesterday.
3. Add **Calculate Statistics** where needed (sum of steps, average HRV), and convert sleep to minutes.
4. Add **Get Contents of URL**:
   - URL: the address from Settings
   - Method: POST
   - Headers: `X-Webhook-Secret` = your secret
   - Request body: JSON, with `source` = `shortcuts` and a `days` array of two dictionaries: one with today's `date` (formatted `yyyy-MM-dd`) and `sleepMinutes`, as a night counts towards the day you wake up, and one with yesterday's `date` and the steps and heart figures.

Run it once by hand and check **Last received** in Settings.

## iPhone: JSON export apps

Some iPhone apps export Health data as JSON in the shape `{"data": {"metrics": [{"name": "...", "units": "...", "data": [{"date": "...", "qty": ...}]}]}}`. Point such an app's REST or webhook export at:

```
https://<your host>/api/proxy/webhooks/apple-health
```

with the same `X-Webhook-Secret` header. Multi-day exports are kept day by day, units are read from each metric (hours, minutes or seconds of sleep), and sleep-analysis entries contribute total, deep and REM sleep plus sleep start. Values outside the ranges are skipped and counted in the response as `skippedValues`.

## Android: Health Connect forwarding apps

Apps that forward Health Connect records as arrays (`steps[]` with `count` and `start_time`, `sleep[]` with `session_end_time`, `duration_seconds` and `stages[]`, `heart_rate_variability[]` with `rmssd_millis`, `resting_heart_rate[]` with `bpm`) can post to:

```
https://<your host>/api/proxy/webhooks/health-connect
```

with the `X-Webhook-Secret` header. Records are grouped into days in the payload's `timezone` (or yours): steps are summed, a night counts towards the day you wake up, awake time is excluded from sleep, deep and REM come from the stages, HRV is averaged and resting heart rate is the day's lowest. Sleep stages can be names (`deep`, `rem`, `awake`) or Health Connect's stage numbers (`1` awake, `4` light, `5` deep, `6` REM). A night sent without a start time starts at its first stage. The records are kept, so a day that arrives over several syncs (these apps send only what is new each time) adds up, a record sent again counts once, and a night edited on the phone replaces the one it overlaps. Steps sent as a running total for the day (midnight to now) count once: each longer total replaces the one before. A top-level summary (`date` with `rhr`, `hrv`, `sleep_minutes` and so on) fills in where there are no records of that kind: resting heart rate is the day's lowest across syncs, HRV the average, and sleep the latest sent.

Tested with the open-source **Health Connect Webhook** app on a Pixel (6 December 2026):

1. In the app, turn on **Steps**, **Sleep**, **Heart rate variability** and **Resting heart rate**, and grant those in Health Connect. Leave **Heart Rate** off: Alvie doesn't use continuous heart rate, and a sample every few seconds makes each send many times bigger.
2. Add a webhook with the address above and a custom header named `X-Webhook-Secret` holding your secret.
3. Press **Sync now** and check **Last received** in Settings.

While you sleep, the app also sends a running total for the night with each sync, and the night itself in pieces: part of it during the night, the whole of it only once your watch has passed it on, sometimes later in the morning. Until the whole night is in (the nights received cover the running total, and the night didn't end more than an hour before your earliest morning time), the morning briefing and the Now page say "not in yet" instead of a partial figure, today's partial night isn't used in wellbeing trends, and sleep arriving doesn't count as you waking up. Once the finished night reaches Alvie, the morning briefing shows your sleep alongside its start and end times, updates itself on the web, and edits its Telegram message in place without sending a new ping (until the evening briefing goes). From midnight until the new night reaches it, the app keeps sending the night before's totals under the new date: Alvie doesn't count those as the new night, so a briefing sent before any phone send arrives has no sleep line.

The step count is the forwarding app's own total, so it can be higher than the Health Connect screen shows: Health Connect removes steps counted twice by a phone and a watch, and the app may not. Normal syncs send only what is new; after changing settings, or to fill in a missed day, run a sync over a chosen time range.

On your home Wi-Fi a plain address, `http://<this computer's address>:3000/api/proxy/webhooks/health-connect`, also works. A single send can be up to 32 MB; anything bigger is refused with a message saying to turn off Heart Rate or send fewer days.

## Android: Tasker, or Home Assistant `rest_command`

Any tool that can make an HTTP POST works with the canonical format. A Home Assistant `rest_command`:

```yaml
rest_command:
  send_health_day:
    url: "https://<your host>/api/proxy/webhooks/biometrics"
    method: POST
    headers:
      X-Webhook-Secret: !secret health_webhook_secret
      Content-Type: application/json
    payload: >
      {"source": "home-assistant", "date": "{{ now().strftime('%Y-%m-%d') }}",
       "steps": {{ states('sensor.phone_steps') | int(0) }}}
```

## Home Assistant wearable sensors (no webhook)

If wearable values already reach Home Assistant, map them in **Settings → Connections → Home Assistant** with the type **Wearable (health)** and press **Update now** on the Wellbeing page. The slot key or label decides the field:

| Key or label contains | Field |
|---|---|
| `hrv` | HRV (ms) |
| `resting` or `rhr` | Resting heart rate |
| `step` | Steps |
| `deep` | Deep sleep |
| `rem` | REM sleep |
| `sleep` | Total sleep (the entity's unit, hours or minutes, is respected) |
| `readiness` | Readiness score |

Values are stored for today in your own timezone.

## Oura (experimental)

Alvie signs in to Oura the same way as Google Calendar: you make your own Oura API application and paste a code back. Built to Oura's published sign-in steps (checked 30 Nov 2026) but not yet tested with a real ring, so it stays labelled experimental.

1. At Oura's developer site, open **My Applications** and create an application. Add a redirect address, for example `http://localhost` (it must match exactly).
2. In Alvie, **Settings, Connections, Health and wearables**: paste the application's client ID and client secret and save.
3. Check the redirect address matches, then **Sign in at Oura**. Allow access in the new tab. Your browser then goes to the redirect address; the page may not load, which is fine. Copy the whole address from the address bar, paste it into Alvie and press **Finish signing in**.

Alvie keeps the sign-in fresh by itself (Oura's refresh tokens work once each, so every new one is saved straight away). **Sign out of Oura** forgets it. A personal access token (Oura has deprecated these) still works as a fallback: add it under **Oura token** on the same page.

**Update now** on the Wellbeing page (and a daily automatic sync) imports the last two weeks of sleep (total, deep, REM, average HRV, lowest heart rate, bedtime) and daily readiness.

## Testing with curl

```bash
curl -sS -X POST "https://<your host>/api/proxy/webhooks/biometrics" \
  -H "X-Webhook-Secret: <your secret>" -H "Content-Type: application/json" \
  -d '{"source":"curl","date":"2026-11-28","steps":4200,"sleepMinutes":430}'
```

A successful reply looks like `{"ingested": 1, "dates": ["2026-11-28"], "source": "curl"}`.

## Journal and calibration

Mood and energy from journal entries count towards the same 14-day personal baseline, so daily journalling alone unlocks calibrated insights. Deleting a journal entry recalculates mood and energy for days that came only from the journal.
