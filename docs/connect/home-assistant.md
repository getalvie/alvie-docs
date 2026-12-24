# Home Assistant

All Home Assistant communication runs inside `services/api`; nothing else is needed.

## 1. Connecting Home Assistant safely

1. In **Settings -> Connections -> Home Assistant**, enter your **Home Assistant URL** and a **Long-Lived Access Token**.
2. **Linux Docker tip**: Use `http://host.docker.internal:8123` (or your LAN IP) rather than `homeassistant.local`, as `.local` mDNS does not resolve reliably inside bridge containers.
3. Outbound requests validate the configured Home Assistant host explicitly against Alvie's SSRF guard while blocking cloud metadata addresses.

## 2. Mapping sensors, and `<PREFIX>_Access` labels

- **Interactive slots**: Map indoor temperatures, presence (`person.*`), solar/grid energy (`sensor.*`), or custom repeatable trackers (`input_datetime.*`, `counter.*`) in Settings.
- **Label sync**: Tag entities in Home Assistant with the label defined in `brand.config.json` (`haAccessLabel`, e.g. `ALVIE_Access`), then click **Sync Label** in Settings. The API queries Home Assistant's `/api/template` (`label_entities(...)`) directly.
- **Missing-sensor omission**: Any entity currently reporting `unavailable` or `unknown` is omitted cleanly from `/api/environment` and daily briefings rather than breaking templates or polluting summaries.

## 3. Calendars, tasks and wearables through Home Assistant

- `calendar.*` and `todo.*` entity `supported_features` bitmasks are inspected automatically so read-only calendars never display broken edit buttons. Home Assistant to-do lists work both ways: their items appear in your tasks, and finishing one in Alvie finishes it in Home Assistant ([Tasks](tasks.md)). Add a Home Assistant calendar under Settings, Connections, Calendars ([Calendars](notes-bookmarks-and-calendars.md)).
- Map sensors that should get your attention (a leak sensor, smoke alarm, a door or window contact) with the category **Needs a look**: when one is on, the Now page shows it at the top. Map an outdoor temperature sensor and choose **Use for: Outside temperature** for the frosty-morning card.
- **Solar and battery card:** map your inverter's or solar integration's sensors with **Use for** set to the matching role: solar power now, solar energy made today, solar forecast for today and tomorrow (from Solcast or Forecast.Solar, for example), solar peak time, battery level (%), battery charging and discharging power, and home power use. Any one of solar power, energy today or battery level is enough for the card. Power can be in W or kW and energy in Wh or kWh. Enter your battery's usable size in kWh under the slot list to add a charge forecast ("Full charge likely today", "About 70% by the evening"); without it the card shows readings only. The card weighs most while you are generating 1.2 kW or more or charging at 0.6 kW or more, stays mid-stack in the day, and rises again in the evening if the battery is below 20%.
- Map wearable sensors (sleep, HRV, resting heart rate, steps) to slots with category `wearable`, or trigger `POST /api/biometrics/sync/home-assistant`.

## 4. The morning briefing when you wake up, and smart-speaker speech

In `Settings -> Your day -> Briefings`, set the morning briefing to **When I wake up**. You then choose two times:

- **Not before** (07:00 by default): a wake signal earlier than this waits, and the briefing goes at this time.
- **Send anyway at** (10:00 by default): if no wake signal comes, the briefing goes at this time.

Signals before 04:00 are always ignored, and the briefing is sent once a day at most. If you keep the morning briefing at a set time instead, a wake signal still sends it straight away (once).

### Home Assistant: a sensor Alvie watches (easiest)

With Home Assistant connected, open `Settings -> Your day -> Briefing when I wake up`, pick a sensor and the state that means you are up, and save. Alvie reads that sensor every minute in the morning and counts a change into that state as waking up. Nothing needs adding to Home Assistant, and no secret is needed.

The usual choice is your phone's charging sensor from the Home Assistant app: on Android, `binary_sensor.YOUR_PHONE_is_charging` becoming `off`; on an iPhone, `sensor.YOUR_PHONE_battery_state` becoming `Not Charging`. A bedroom motion sensor or a bedside lamp works too. Only a change counts, so a phone that was never on charge does not send the briefing at 04:00.

### Webhook (an iPhone Shortcut, or anything that can send a web request)

A webhook needs the **briefing trigger secret** (`briefing_webhook_secret`), set in `Settings -> Advanced -> Webhooks`. The shared `inbound_webhook_secret` is also accepted until the briefing trigger has a secret of its own. Your phone must be able to reach Alvie, for example on your home network or over Tailscale.

On an iPhone, without Home Assistant:

1. In the Shortcuts app, open **Automation** and tap **+**. Choose **Alarm**, then **Is Stopped** and your wake-up alarm; or **Charger**, then **Is Disconnected**. Choose **Run Immediately**.
2. Add the action **Get Contents of URL** with `http://YOUR_HOST:3000/api/proxy/webhooks/briefing/trigger` (use your own port if you changed `WEB_PORT`, or your HTTPS address).
3. Set **Method** to POST, add the header `X-Webhook-Secret` with your secret, and a JSON request body with `window` set to `morning` and `source` set to `shortcut`.

From Home Assistant itself you can still call the same address with a `rest_command` and an automation, if you prefer that to the sensor above. Put the secret in Home Assistant's `secrets.yaml` as `alvie_briefing_secret`, then:

```yaml
rest_command:
  alvie_wake:
    url: "http://YOUR_HOST:3000/api/proxy/webhooks/briefing/trigger"
    method: POST
    headers:
      X-Webhook-Secret: !secret alvie_briefing_secret
    content_type: "application/json"
    payload: '{"window": "morning", "source": "ha_wake"}'
    timeout: 60
```

Call `rest_command.alvie_wake` from any automation, such as one that runs when your bedroom lamp turns on.

### Sleep data

If your phone or watch sends last night's sleep to Alvie (see [Health data](health-data.md)), tick **Count last night's sleep data arriving as waking up**. It is only as prompt as the app that sends it, and most send on a schedule, so treat it as a backup to one of the above. Only a finished night counts as waking up: running totals while you sleep, partial sessions, and sleep that ended more than an hour before your earliest time wait for a later sign, or your latest time.

### Read aloud on a smart speaker

Alvie gives the briefing as plain speech for Home Assistant's text-to-speech: no markers, bold or symbols, and units such as `°C`, `kW` and `%` written out as words. There are two ways to hand it to a speaker:

**Pull from Home Assistant on demand.** Home Assistant fetches `/api/webhooks/briefing/speech` (through the web container at `/api/proxy/webhooks/briefing/speech`) with the **briefing trigger secret** (the shared webhook secret isn't accepted here, because this address reads your day out), then hands it to a speaker. With `alvie_briefing_secret` in `secrets.yaml`, add:

```yaml
rest_command:
  alvie_briefing_speech:
    url: "http://YOUR_HOST:3000/api/proxy/webhooks/briefing/speech?window=morning"
    method: GET
    headers:
      X-Webhook-Secret: !secret alvie_briefing_secret
    timeout: 60

script:
  read_alvie_briefing:
    alias: Read Alvie's briefing aloud
    sequence:
      - action: rest_command.alvie_briefing_speech
        response_variable: briefing
      - action: tts.speak
        target:
          entity_id: tts.YOUR_SPEECH_ENGINE
        data:
          media_player_entity_id: media_player.YOUR_SPEAKER
          message: "{{ briefing.content.plainSpeech }}"
```

Run the script from an automation, for example when you first walk into the kitchen in the morning. `window` can be `morning`, `afternoon`, `wrapup` or `evening`, or `auto` for the one that fits the time of day. If that briefing hasn't been written yet, Alvie writes it first, which is why the timeout is a minute. Signed in to Alvie, the same speech is at `/api/proxy/brief/speech`.

**Push from Alvie automatically.** Set `outbound_webhook_url` in `Settings -> Advanced -> Webhooks` to a Home Assistant webhook trigger URL (for example `http://YOUR_HA_HOST:8123/api/webhook/alvie_briefing`) and tick **Outbound webhook** under **Send to** in `Settings -> Your day -> Briefings`. Alvie posts JSON containing `event: "briefing"` and `plainSpeech`, so a Home Assistant webhook automation can pass `{{ trigger.json.plainSpeech }}` straight to `tts.speak` (tested 13 Dec 2026 with Home Assistant `2026.12.2` in Docker).

## Using Alvie from Home Assistant over MCP

Home Assistant `2026.12.2` includes an MCP client integration (`mcp_client`). At the protocol level, Alvie's `/mcp` endpoint works with it when given a bearer token (`Authorization: Bearer mcp_...`), listing all tools and running them. However, Home Assistant's manual UI setup only accepts unauthenticated or OAuth 2.0 MCP servers and stops on a static bearer token (`missing_credentials`). See [Extensions](../reference/extensions.md#use-alvie-from-other-ai-apps) for MCP clients that accept static bearer tokens today.

## Control your home from chat and messages

In chat, Telegram or WhatsApp you can ask the assistant to do things in Home Assistant: "turn off the kitchen lights", "close the garage door", "pause the music in the lounge". It can control lights (on, off, brightness), switches, fans, media players, covers (garage doors, blinds), locks, alarms, heating (set a temperature), scenes and scripts, and only devices Home Assistant actually has. Ask "what can you control?" for the list.

**It asks for your yes before every action** (with Yes and No buttons on Telegram and the WhatsApp Cloud API). In Settings, Connections, Home Assistant, **Home control**, you can let it do basic control without asking: lights, switches, fans and media players. Locks, alarms, garage doors and blinds, heating, scenes and scripts always ask, whatever that switch says. You can also flip the switch by message: "always check with me before touching the house" turns the asking back on straight away; "you don't need to ask before switching lights" asks you to confirm with Yes first, so text the assistant reads elsewhere (a note, an email) can never turn the check off on its own.
