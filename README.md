# OctoDave

Dave's own dashboard for Octopus Energy's **Agile Octopus** tariff, in two versions that share the same features and look:

| | Mac | iPhone |
|---|---|---|
| Lives in | `mac/OctoDave.app` | `docs/` (served by GitHub Pages) |
| Runs as | A small Python server on 127.0.0.1:8765, opened in the browser | A single web page added to the Home Screen |
| API key kept in | macOS Keychain | The page's local storage on the phone |
| Talks to Octopus | From Python | Directly from the page |

## What it shows

- **Right now**: live watts from the Octopus Home Mini, the current Agile price, cost per hour, and **today so far** (today's Home Mini half-hours priced at each half-hour's Agile rate, plus today's standing charge; refreshed every 5 minutes).
- **Prices ahead**: the published Agile prices from now on, plus the cheapest 1, 2 or 3-hour window. Under the live reading: the price now and its band, when it changes and what to, and today's lowest, highest and spread.
- **This billing month** (from the billing day, 15th by default): cost so far against the same point last month, a forecast for the month (actual so far + 28-day average daily energy cost + standing charge for each day left), adjusted for the weather forecast once your readings show that colder days use more (it uses the outward half of your postcode, e.g. "AL10", to get local temperatures from Open-Meteo; nothing else is sent), a cumulative chart and the workings, plus an optional monthly **budget** showing spent so far, the even pace and the forecast against it.
- **Bill check**: fetches your recent Octopus statements and checks each against your half-hourly readings at your Agile prices, shows your balance, direct debit and the billing address Octopus holds, and warns if electricity hasn't been billed for a while.
- **Price bands**: each half-hour counted as Low, Mid or High rate by its price (under 10p, 10–25p, 25p and over by default; change them in the app). Shows kWh, cost and share for each band, how much of your use was at High rate, and daily use stacked by band. Prices ahead uses the same colours.
- **History** (7, 30 or 90 days, up to now: half-hours since Octopus's last settled reading come from the Home Mini and are marked as estimates): usage, cost, average price, the 4–7pm peak, a "shift your peak use" savings slider, a day view (click or tap a day for its half-hours, prices and band mix), the most expensive evenings, a half-hourly heatmap, insights (your always-on use and what it costs, and your busiest hour of the day), and what the same usage would have cost on Flexible, Tracker and a 12-month fix (tick a box to add tariffs that need extra equipment, such as Cosy for heat pumps or Snug for storage heaters, each labelled with what it needs).
- CSV export of the half-hourly history.

## Gas (1.25)

If the account has a gas meter at the same address as the electricity meter, a **Gas** panel appears (above the 4–7pm peak). With no gas it doesn't appear and nothing else changes. Nothing extra to enter: the gas meter is found from the account number.
- Today's gas unit price, tomorrow's when it's out (Tracker changes daily), and the standing charge.
- This billing month so far, the last 7, 30 or 90 days (cost incl. standing charge, kWh, average price) and a daily kWh chart (tap a bar for that day).
- The same gas on Flexible, Tracker and a 12-month fix.
- Gas readings arrive a day or two late, so there's no live gas figure; the Home Mini doesn't show gas.
- Many smart gas meters report cubic metres, some report kWh, and Octopus doesn't say which. OctoDave works it out (no home boiler burns 2 m³ in half an hour, so a larger half-hour means kWh), and the setting under "How gas is worked out" overrides it. Cubic metres are converted with m³ × 1.02264 × 39.5 ÷ 3.6; bills use the actual calorific value, so totals can differ a little.
- Gas isn't in the billing-month forecast, budget, bill check or CSV export yet.

## Other tariffs (1.24)

It also works for Octopus customers on other single-rate tariffs; a friend of Dave's with an electric car (Go or Intelligent Go) uses the iPhone version. Costs, history, today so far and live readings always use the tariff on the account. The app works out the type:
- **Agile**: everything above.
- **Time of use** (Go, Intelligent Go, Cosy and the like, where the price changes during the day): everything except the Agile-only wording. Agile is added to the comparison.
- **Flat** (Flexible, fixes, Tracker): Prices ahead, price bands and the move-your-use estimate are hidden, the price line says the rate is the same all day, and Agile is added to the comparison.
- **Two-rate meters** (Economy 7) aren't supported yet and get a message saying so.
- Intelligent Octopus Go's extra smart-charging slots outside the fixed off-peak hours are charged at the off-peak rate by Octopus, but OctoDave doesn't know about them yet, so those half-hours are priced at the normal rate.

## Setup details needed

From the Octopus account, under Personal details › API access: the API key (`sk_live_…`), the electricity MPAN, the meter serial number and the account number (`A-1234ABCD`). The Home Mini device ID is optional; it's found from the account automatically.

**None of these go in this repository.** They're entered in the app and stored on the device.

## Mac app

Build the zip and install:

```sh
./mac/build.sh            # writes dist/OctoDave-mac.zip
```

Unzip, drag **OctoDave** to Applications, quit the old copy first (Quit button at the bottom of its page). macOS asks for approval once per new build: System Settings › Privacy & Security › Open Anyway. Needs Python 3.8+ (python.org or Homebrew). Logs: `~/.agile-dashboard/app.log`.

Run without building: `python3 mac/OctoDave.app/Contents/Resources/agile_dashboard.py`

## iPhone app

`docs/` is a static site. With GitHub Pages set to deploy from the `main` branch, `/docs` folder, it's served at `https://privster.github.io/octodave/`. On the iPhone: open that address in Safari › Share › **Add to Home Screen**. Open OctoDave from the Home Screen icon, then enter the details. (A Home Screen web app has its own storage, separate from Safari, so set it up from the icon, not in a Safari tab.)

Updates: push to `main`; the phone picks up the new page next time it's opened (sometimes after a second open).

## Price alert (phone)

`.github/workflows/agile-alert.yml` runs `alerts/agile_alert.py` on GitHub every day at 16:35 and 18:35 UTC. It checks tomorrow's Agile unit rates (public API, no key) and, if any half-hour is negative or under 5p, sends one push notification through [ntfy](https://ntfy.sh) to the topic in the `NTFY_TOPIC` repo secret. It's silent when nothing is cheap. The second run only acts if the first couldn't, and if tomorrow's prices still aren't out, or Octopus can't be reached, it says so. A message already sent for a day (ntfy tag `dYYYYMMDD`) isn't repeated. Each run also re-enables the workflow, so GitHub's 60-day pause for repos without commits shouldn't kick in. Run it by hand from the Actions tab with a threshold of 100 to send a test alert.

The topic name works like a password: anyone who knows it can read and send to it. Keep it only in the secret, never in the repo.

## Security notes

- The repository is public (free GitHub Pages needs that). It contains code only, no keys or meter details.
- The page has a strict Content-Security-Policy: it can only talk to `api.octopus.energy` (and the `api.oegb-kraken.energy` fallback) and loads no third-party scripts.
- On the phone the key is in local storage for the `privster.github.io` origin. Every GitHub Pages site under the PrivSter account shares that origin, so any other Pages site published from this account could read it. Keep this the only Pages site on the account, or move it to its own domain later.
- An Octopus API key reads account and usage data. If it's ever exposed, regenerate it on the Octopus API access page and re-enter it in both apps.

## Octopus API notes

- REST: `https://api.octopus.energy/v1/` with the key as the HTTP Basic username. Half-hourly consumption arrives about a day late.
- Live data: GraphQL at `/v1/graphql/`. Get a token with `obtainKrakenToken(input: {APIKey})`, send it as the `Authorization` header. `smartMeterTelemetry(deviceId, start, end, grouping)` returns `readAt`, `consumption` (running total, Wh), `consumptionDelta` (Wh), `demand` (W), `costDelta`, `costDeltaWithTax`. Groupings: `TEN_SECONDS`, `ONE_MINUTE`, `FIVE_MINUTES`, `HALF_HOURLY`, `HOURLY`.
- Octopus rate-limits live data (error codes `KT-CT-1199`, `KT-CT-1188`). The apps poll live readings once a minute and today's total every 5 minutes, and pause live updates if limited.
- The API allows calls from web pages on other sites (CORS), which is what lets the iPhone version work without a server.
