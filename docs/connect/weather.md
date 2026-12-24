# Weather

Weather appears on Now (`/`), Overview (`/overview`) and in morning and evening briefings ("Dry until 12:30, then rain likely until 15:00"). Set it up in **Settings → You → Location and weather**: find your home by town, city or postcode (or enter coordinates), then choose where weather comes from. A service that needs a key shows its one key field when you choose it.

The place search sends only the words you type: place names to Open-Meteo's free geocoding service (`geocoding-api.open-meteo.com`), and UK postcodes to postcodes.io. Neither needs a key or an account. **Use this device's location** needs a secure (HTTPS) address, as browsers only share location over one.

## Sources

| Source | Key needed | What is sent |
|---|---|---|
| **Open-Meteo** (default) | No | Your home latitude and longitude (to 4 decimal places) and timezone, to `api.open-meteo.com`. |
| **Home Assistant** `weather.*` entity | No (uses your HA token) | Nothing leaves your network; the forecast comes from Home Assistant's `weather.get_forecasts` service. |
| **OpenWeatherMap** | Yes | Coordinates and your key, to `api.openweathermap.org` (current weather and 3-hourly forecast). |
| **WeatherAPI.com** | Yes | Coordinates and your key, to `api.weatherapi.com`. |
| **Pirate Weather** | Yes | Coordinates and your key, to `api.pirateweather.net`. |

**Automatic** picks, in order: a chosen Home Assistant weather entity, a provider whose key you have added, then Open-Meteo. **Off** disables weather completely.

Keys are stored encrypted with your other integration secrets. Every request goes through the same outbound safety checks as the rest of the app, and error messages never include keys.

## Behaviour

- Reports are cached for up to 30 minutes; the last good report is shown during a short provider outage.
- A "wet" hour has at least a 40% chance of rain or 0.2 mm or more. Consecutive hours are grouped into the dry and wet windows shown on the card and used in briefings.
- Temperatures are stored in °C; choose °F in the same settings card.
- Without a home location (and no Home Assistant weather entity) the cards say so and nothing is fetched.
- Your home location is also used for sunrise and sunset. Clear both fields to remove it.
