# Hydra

Hydra was a web app for exploring Swiss hydrological data. It showed monitoring stations on a map and plotted water level, discharge, and temperature readings over time. Station charts could also show official danger thresholds where available. The interface was available in French and English.

**Project status:** Archived and no longer maintained. The setup below documents the original development workflow. Data imports and map tiles depend on external services.

I occasionally bring the [demo](https://hydra.stouder.io) online when I need it. It may be offline when you visit.

## How it worked

The TypeScript backend used AdonisJS 5 and stored station coordinates, measurements, and danger thresholds in PostgreSQL with PostGIS. A separate process fetched measurements from SwissHydroAPI, which relayed data from the Swiss Federal Office for the Environment (FOEN, or OFEV in French). The React and Vite frontend used Leaflet with OpenStreetMap tiles and Recharts for time series.

## Run locally

1. Use Node.js 18, the version used by the original Docker images. Create a PostgreSQL database and enable PostGIS in that database before running the migrations.

   ```sql
   CREATE EXTENSION IF NOT EXISTS postgis;
   ```

2. From the repository root, install the backend dependencies and create a local `.env` from [the example](.env.example). Set the `PG_*` values to match your database. If a local `.env` already exists, edit it directly.

   ```sh
   npm ci
   cp -n .env.example .env
   node ace generate:key
   node ace migration:run
   npm run dev
   ```

3. In a second terminal, start the frontend. Open the local URL printed by Vite. In development, the frontend calls the API at `http://localhost:3333/api`.

   ```sh
   cd ui
   npm ci
   npm run dev
   ```

4. In another terminal at the repository root, start the poller to populate the database. It runs immediately and targets a ten-minute polling interval.

   ```sh
   node ace fetch:ofev
   ```

   Once stations have been imported, you can run `node ace fetch:ofev:danger_levels` to import thresholds from the FOEN hydrological data site. This command clears the stored thresholds before fetching replacements.

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Check application health. |
| `GET /api/stations` | List stations. Supply both `lat` and `lon` to sort by distance. |
| `GET /api/stations/:id` | Get station details and danger thresholds. |
| `GET /api/stations/:id/measures` | Get historical readings. Accepts `from`, `to`, and `grouping`. |

## Deployment files

[Dockerfile.app](Dockerfile.app) builds the API and frontend into one image. The API serves the compiled frontend from its public directory. [Dockerfile.poller](Dockerfile.poller) builds the separate measurement poller. Both services use the same PostgreSQL database.
