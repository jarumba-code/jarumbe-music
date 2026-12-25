# Jarumba Music

A mobile music-discovery and listening application with a FastAPI backend, Supabase authentication and data storage, and Jamendo as the currently implemented music catalogue provider.

## Current implementation

The repository contains an Expo / React Native mobile client and a Python API. The backend currently implements:

- Supabase JWT verification and authenticated user identity
- Music search through the Jamendo API
- User profiles
- Favorites
- Playlists and playlist tracks
- Recently played history
- Health and database health endpoints
- Request IDs, structured access logging, security headers, request-size limits, trusted-host checks and configurable CORS
- Shared rate limiting backed by Redis for deployed environments
- SQLAlchemy models and Alembic migrations, including Row Level Security policies

**Provider scope:** Jamendo is the active provider. Audiomack is deferred; do not describe it as implemented. The API returns provider metadata and licensing information; availability and playback permissions remain subject to Jamendo's current terms and each track's license.

**Deployment status:** Railway deployment is planned, not represented here as a verified live production deployment.

## Architecture

```text
apps/mobile/          Expo + React Native client
services/api/         FastAPI backend
services/api/app/
  api/routes/         Auth, music, favorites, playlists, profile, history
  middleware/         Request ID, security headers, body-size protection
  providers/          Jamendo provider integration
  services/            Auth, cache and rate limiting
  models/              SQLAlchemy data models
  alembic/             Database migrations and RLS policies
docs/                  Architecture, security, testing and deployment notes
```

The mobile app communicates with the API. The API validates Supabase access tokens, applies authorization and rate limits, stores user-owned application data in Supabase PostgreSQL, and calls Jamendo for music catalogue data. Redis is required for shared rate limiting in deployed environments.

## Requirements

- Node.js and npm compatible with the Expo SDK declared in `apps/mobile/package.json`
- Python 3.12 or newer (use the version supported by the pinned backend dependencies)
- PostgreSQL / Supabase project
- Redis for deployed multi-replica operation
- Jamendo API client ID
- Supabase project URL and anon key

## Configure environment

The repository includes a root `.env.example` for the API. Create the API environment file:

```bash
cd services/api
cp ../../.env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item ..\..\.env.example .env
```

Set the values in `services/api/.env`. Never commit this file, database credentials, JWT secrets, or provider secrets. The mobile client must use only public client configuration; never embed server-side credentials in the app.

For local single-process development, the API can use its explicitly documented in-memory rate-limit fallback. Deployed environments must configure Redis rather than silently relying on per-process counters.

## Run the API

```bash
cd services/api
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The interactive API documentation is available at `http://127.0.0.1:8000/docs`.

## Run the mobile app

```bash
cd apps/mobile
npm ci
npm start
```

Use the Expo development workflow for the target device. Configure the API base URL and public Supabase settings through the mobile app's supported environment configuration.

## Tests

Backend unit and mocked integration tests:

```bash
cd services/api
python -m pytest -q
```

The live Row Level Security verification suite is opt-in and must only be run against a database deliberately selected for controlled verification. It requires both `JARUMBA_RUN_LIVE_RLS=1` and `JARUMBA_LIVE_DATABASE_URL`; the ordinary test suite does not infer a live target from `DATABASE_URL`.

Mobile checks:

```bash
cd apps/mobile
npm test
npm run typecheck
```

See [Development](docs/development.md), [Testing](docs/testing.md), [Security](docs/security.md), and [Deployment](docs/deployment.md) for the detailed procedures.

## Security principles

- Keep all provider secrets and privileged credentials on the server.
- Use Supabase Auth and database Row Level Security for user-owned records.
- Do not run live RLS tests against production by accident.
- Configure Redis in deployed environments for shared rate limiting.
- Restrict allowed hosts and CORS origins to the actual deployment.
- Respect Jamendo's API terms and each track's license.

## Project status

This is an actively developed project. The codebase includes substantial backend hardening and automated tests, but deployment, store readiness, provider licensing checks and end-to-end device validation must be completed before calling it production-ready.
