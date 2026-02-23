# NSM Resources Map

An interactive web map for the Philadelphia area that displays congregation locations and the community resources they offer — including food, clothing, and home articles. Data is collected via KoboToolbox and automatically updated monthly.

## What It Does

- Plots congregations on an interactive map centered on Philadelphia
- Shows each congregation's available resources (food, clothing, home articles, etc.) in a popup when clicked
- Lets users search for their address and see nearby congregations sorted by distance
- Provides filter toggles to narrow the map by language or resource type

## Project Structure

```
resources-map/
├── index.html          # Frontend — map UI, filters, address search, popups
├── data.json           # Congregation data exported from KoboToolbox
├── server.js           # Express proxy server (for local dev with live API)
├── package.json
└── .github/
    └── workflows/
        └── main.yml    # GitHub Action that refreshes data.json monthly
```

## How It Works

### Data

Congregation data lives in `data.json`, which is a snapshot from a KoboToolbox survey form. Each record includes:

- Congregation name, address, phone number
- Languages spoken
- Resources offered (`food`, `clothing`, `home_articles`, `other`)
- Schedules for each resource type (days, hours, season, notes)
- GPS coordinates (`_geolocation`)

The GitHub Action in `.github/workflows/main.yml` runs on the 1st of every month to pull a fresh copy from the KoboToolbox API and commit it to the repo.

### Frontend (`index.html`)

Built with [MapLibre GL](https://maplibre.gl/) and OpenStreetMap tiles — no API key required. On load, it reads `data.json` and plots all records that have valid coordinates as blue circle markers.

**Left sidebar** — Address search: enter any address in the Philadelphia area to find and sort nearby congregations by distance. Uses the Nominatim geocoding API (OpenStreetMap), constrained to a ~50-mile bounding box around Philadelphia.

**Right sidebar** — Filter toggles: filter the map by language (English, Spanish, Creole, French, other) or resource type. Only one filter per category can be active at a time. A "Clear All" button resets all filters.

**Popups** — Clicking a marker shows the congregation's name, address, phone, languages, and available resources. Clicking a resource tag expands its schedule details (type, days, hours, notes).

### Backend (`server.js`)

A lightweight Express proxy used during local development to fetch live data directly from the KoboToolbox API, bypassing CORS restrictions. It is **not needed** when running against the static `data.json` file.

## Running Locally

**Option 1 — Static file (simplest):**

Open `index.html` directly in a browser or serve it with any static file server:

```bash
npx serve .
```

**Option 2 — With the Express proxy (for live API access):**

```bash
npm install
node server.js
```

Then open `http://localhost:3000`. You'll need a KoboToolbox API token passed as an `Authorization` header from the frontend (or set manually in the server).

