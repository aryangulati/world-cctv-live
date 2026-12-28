# ConnectWorld

**See Earth live. Hear Earth live.** Five pages: 📹 Cameras (this page), 📻 [Radio](radio.html), 📺 [TV](tv.html), ✈️ [Flights](flights.html) and 🌦️ [Weather](weather.html) — every page has the real-Earth globe and is responsive on phone/tablet/desktop — live radio stations from all over the world via the Radio Browser directory, streams playing directly from each station.

**Live site:** https://aryangulati.github.io/world-cctv-live/

Every public CCTV we can legally show. One live wall.

Watch thousands of public traffic / city CCTV cameras that governments publish for everyone:

- **United Kingdom** — London TfL JamCams (~900 cameras, image + short video clip)
- **Canada** — DriveBC British Columbia (1,072 cameras; list snapshot in `cameras-canada.json`, images live from DriveBC). Ontario 511 now requires a developer key, so it is not included yet
- **USA** — Caltrans California (Bay Area, LA, San Diego, Sacramento districts), City of Austin (~800 cameras), New York Times Square live video
- **Finland** — Fintraffic / Digitraffic road weather cameras (~800 stations)
- **Hong Kong** — Transport Department traffic CCTV (~1,000 cameras, refreshed about every 2 minutes)
- **Singapore** — LTA traffic cameras via data.gov.sg
- **Australia** — Transport for NSW Live Traffic Cameras (253 cameras; list snapshot in `cameras-australia.json`, images live)
- **Canada (Calgary)** — City of Calgary traffic cameras open data
- **India** — verified live video to start (see India note below)

Public live cams exist in about 114–157 countries depending on the index; the goal is to expand pack by pack toward that, using only official public feeds.

## Features

- Search any place, road or camera
- Filter by network, favourites saved on your device
- **Live Wall** — up to 9 public cameras at once, auto-refreshing
- 🎲 Teleport to a random live camera
- Camera viewer with video clip where the authority provides one, map link and share
- Free, no sign-up, no card. One static page, no backend.

## Public only — by design

WorldCCTV only shows cameras that public authorities or broadcasters publish for public viewing. It does not scan for, unlock, or list private CCTV, and it does not control, record or store any camera. Frames refresh at each authority's own rate.

## Sources & credit

- London: Powered by TfL Open Data. Contains OS data © Crown copyright and database rights.
- Finland: Fintraffic / Digitraffic, CC BY 4.0.
- Hong Kong: Transport Department via DATA.GOV.HK.
- Canada: Ontario 511 (Open Government Licence – Ontario), DriveBC (Open Government Licence – British Columbia).
- USA: Caltrans CWWP2, City of Austin open data.
- Singapore: LTA via data.gov.sg (Singapore Open Data Licence).
- New York & India video: original YouTube broadcasters.

## Roadmap

- More US states, Taiwan, Ireland, Iceland and other open-data countries
- NYC DOT (needs its free developer agreement first)
- Suggest a public network in Issues

## India note

India has very large CCTV networks, but very few **public** live feeds: indexes list only about 8–49 public cameras, and no national open live-camera API was found (Bengaluru's Safe City release is a still-image dataset, not a live feed). India therefore starts with verified public live video and will grow as official public feeds are found.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

- **TV globe**: channel dots mapped by country on the real Earth; tap a dot or Teleport to watch.
- **Flights page** (`flights.html`): live ADS-B aircraft around 12 cities or your location via AvioADSB (CC BY-NC 4.0), plane dots on the globe, tap for flight details, ~30s refresh.
- **Weather Agent page** (`weather.html`): search millions of cities (Open-Meteo geocoding; only the searched city shows on the real-Earth globe), everything panel (current metrics, air quality, sunrise/sunset, 48h hourly, 16-day forecast), and a text agent — Finder Agent fetches live data, Memory Agent stores home/notes/units/history in browser localStorage, Judge LLM (free Pollinations, grounded in fetched facts) answers with a built-in rule judge fallback.
