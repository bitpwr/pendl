# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Pendl is a transit timetable web app (Next.js 16 App Router, React 19, Tailwind 4 + shadcn/ui) for Swedish public transport. It combines static GTFS schedules (PostgreSQL + PostGIS) with GTFS-realtime data (Redis). The UI is in Swedish and the code is in English. Times are 24-hour, in Europe/Stockholm.

## Commands

```sh
./scripts/dc-dev.sh up -d     # start Postgres + Redis (docker compose, dev file, .env.development)
npm run gtfs:import           # import static GTFS into Postgres (reuses the latest zip in data/gtfs)
npm run dev                   # Next.js dev server

npm run test:run              # all tests once (npm test = watch mode)
npx vitest run src/lib/gtfs/service-day.test.ts   # single file
npx vitest run -t "name of test"                   # single test by name
npm run lint
npm run format                # prettier on src/ and scripts/ (format:check in CI/preversion)
npm run build
```

- Env vars come from `.env.development` (template: `.env.example`). When running `tsx` scripts directly, pass `--env-file=.env.development`.
- The import script also accepts `--force` / `-f` to re-download the GTFS zip.
- `./scripts/call-sql.sh` runs SQL against the dev database.
- Release: `npm run release:patch|minor|major`. Its `preversion` hook runs format:check, build, lint, tests, and the Docker image build, and `version` regenerates `CHANGELOG.md`.

## Architecture

### Data flow

1. **Static import** (`scripts/import-gtfs-streaming.ts` → `src/lib/gtfs/{download,parser,importer}.ts`): downloads the GTFS zip and streams one file at a time into Postgres to keep memory bounded (see `docs/GTFS_IMPORT_MEMORY.md`). Each import TRUNCATEs all GTFS tables and reloads them, then refreshes the materialized views (`shape_lines`, `stop_route_types`, `area_route_types`, `area_locations`, `area_agencies`). The refresh must run after `COMMIT`, outside the import transaction. A new materialized view needs adding to both the import script and `refresh_gtfs_views()` in `init-db.sql`. In prod this runs as the `gtfs-import` compose service on a weekly cron.
2. **Realtime polling** (`src/lib/realtime/background-worker.ts`): there is no separate worker process. Polling loops start lazily inside the Next.js server process the first time an API route calls `triggerVehiclePositions` / `triggerTripUpdates` / `triggerServiceAlerts`. Worker state lives on `globalThis` so it survives HMR. Each tick only fetches agencies with recent consumer activity (within 2× the interval) or an open SSE subscriber, so polling stops when nobody is watching.
3. **Storage**: protobuf feeds (`src/lib/gtfs/realtime-client.ts`, `realtime-proto.ts`) are decoded and written to Redis via `src/lib/redis/realtime.ts`.
4. **Serving**: departure routes query scheduled stop_times from Postgres for the active service IDs, then overlay Redis trip updates (scheduled + delay = predicted; no realtime → fall back to the schedule; cancelled trips are marked). The vehicle map uses SSE (`/api/vehicles/stream`): the worker builds a per-agency snapshot, diffs it (`vehicle-delta.ts`), and fans it out in-process via `broadcast.ts`, so the cost doesn't grow with client count.

### Domain concepts

- **Areas**: users search and view *areas* (station groupings from GTFS `areas`/`stop_areas`), not individual stops. Pages and APIs are keyed by `areaId`, and `area_locations` gives each area a PostGIS centroid for nearby search.
- **Agencies**: `src/lib/config/agencies.ts` is the single source of truth for which agencies are imported and selectable (SL, UL, …), keyed by `tag` (used in realtime feed URLs and Redis keys). `subAgencyIds` (e.g. SL pendeltåg) are imported and merged into the parent's data but not shown in the UI. Use `getAgencyIdsWithSubAgencies()` when filtering by agency.
- **Service days**: GTFS times can exceed `24:00:00` for after-midnight trips. Use `src/lib/gtfs/service-day.ts` and `time-utils.ts` rather than plain Date math.
- **Route colors**: SL GTFS has no `route_color`. Colors come from `routeTypeColor(routeType)` in `src/types/gtfs.ts`.

### Database

- The schema lives in `scripts/init-db.sql`, which the Postgres container runs on first init only. Schema changes require recreating the DB volume (data is re-importable) and keeping `importer.ts` column lists in sync.
- `stops.parent_station` deliberately has no FK (GTFS has orphaned references).
- `stops.geom` is a `STORED` generated column. Keep `STORED`: Postgres 18 defaults to virtual, which can't hold PostGIS types or GIST indexes.
- Full-text search uses the `'swedish'` config for `search_vector`.
- Queries are raw parameterized SQL via `pg` (`src/lib/db/index.ts`: `query`, `queryOne`), organized in `src/lib/db/queries/`. There is no ORM.
- Prod uses `postgis/postgis:18-3.7` (amd64 only). Dev uses `imresamu/postgis:18-3.6` for native arm64. Volumes mount at `/var/lib/postgresql` (the PG18+ layout).

### Testing

Vitest with jsdom. Tests live beside their sources as `*.test.ts(x)` under `src/`. `server-only` is aliased to a stub in `vitest.config.ts`, so server modules can be imported in tests.

### Deployment

`next.config.ts` uses `output: "standalone"`. The single `bitpwr/pendl` image (built by `scripts/build-docker.sh`) serves the app and also runs the import. `entrypoint.sh` installs production deps into a cached volume only when the command is `tsx`.
