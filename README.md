# Jarumba Music

An Android music-discovery and library project combining an Expo/React Native client, a FastAPI service and Supabase-backed authentication/data services. The API integrates with the Jamendo provider for music discovery and playlist-related workflows.

> **Project status:** active development. Audio playback is not wired into the mobile app yet. Treat the current product as a discovery/library experience under development, not a finished streaming service.

## Project structure

- `apps/mobile/` — Expo SDK 57 Android client, authentication flow, navigation and app UI.
- `services/api/` — FastAPI backend, provider integrations, API routes, database models, migrations and tests.
- `docs/` — product requirements, architecture, privacy, security, testing and contribution notes.
- `docker-compose.yml` — local API, PostgreSQL and Redis development services.

## Technology

- React Native / Expo and TypeScript
- Python, FastAPI and Pydantic
- PostgreSQL and SQLAlchemy/Alembic
- Redis for shared caching and rate-limit support
- Supabase Auth (Google OAuth / PKCE)
- Jamendo provider integration
- Pytest for backend unit and API tests

## Features represented in the codebase

- Music discovery through the Jamendo provider.
- API-backed playlist and track workflows.
- Supabase-based identity and session handling.
- Listening-history and library-oriented product flows.
- Permission-aware download affordances in the mobile client.
- Request validation, rate limiting, security middleware and automated tests.

**Not yet implemented:** native audio playback in the mobile app. Do not advertise the app as a working offline music player until playback and offline media handling have been completed and tested.

## Local development

### Backend

Requirements: Python version supported by the pinned backend dependencies, Docker and Docker Compose.

From the repository root:

```bash
docker compose up -d postgres redis
cd services/api
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Copy the relevant backend environment template if present and configure Supabase, Jamendo, database, Redis, allowed-host and CORS settings. Never place production credentials in source control.

Run the API using the entry point defined by the service Dockerfile / application package. The Docker Compose service is the recommended reproducible local path:

```bash
cd ../..
docker compose up --build api
```

### Android client

```bash
cd apps/mobile
npm install
cp .env.example .env
npx expo start -c
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure only the public Supabase URL, public anon key and API base URL in the mobile environment. Supabase service-role keys, database passwords, Jamendo client secrets and deployment tokens must remain on the server.

For a local Android development build:

```bash
npx expo run:android
```

Release profiles and versioning instructions are documented in [apps/mobile/README.md](apps/mobile/README.md).

## Authentication and privacy

The mobile client uses Supabase Google OAuth with the PKCE authorization-code flow and stores session material using the platform secure-storage integration. The backend receives bearer access tokens. Do not log OAuth codes, access tokens, refresh tokens, authorization headers or provider secrets.

Review [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) before collecting real user data or preparing a public release.

## Tests

Backend unit tests are under `services/api/tests/unit/`. Install the test requirements from `services/api/requirements-test.txt` and run:

```bash
cd services/api
python -m pytest
```

The GitHub Actions workflow is the repository's automated CI gate. Check the latest workflow result before merging or publishing.

## Current limitations and next milestones

1. Complete audio playback and validate streaming lifecycle/background behavior.
2. Implement and test permission-aware offline downloads end to end.
3. Verify playlist and listening-history behavior against the deployed Supabase schema.
4. Run Android device tests for OAuth redirects, playback, network loss and download permissions.
5. Add screenshots and a short screen-recorded demo after the flows are genuinely functional.

## Contributing

Keep secrets out of Git, add regression tests for behavior changes, and update the relevant documentation when API contracts or mobile flows change. See [CONTRIBUTING.md](CONTRIBUTING.md).
