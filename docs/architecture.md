# Jarumba Music Architecture

## Current system overview

Jarumba Music is a mobile application backed by a Python FastAPI service. The mobile app communicates with the API; the API verifies Supabase access tokens, enforces authorization and rate limits, reads and writes user-owned application data in PostgreSQL, and retrieves catalogue metadata from Jamendo.

```text
Expo / React Native mobile app
          |
          | HTTPS + Supabase access token
          v
FastAPI service
  |       |          |
  |       |          +--> Redis (shared rate-limit counters)
  |       |
  |       +--> Jamendo API (catalogue search / metadata)
  |
  +--> Supabase PostgreSQL
       +--> SQLAlchemy models
       +--> Alembic migrations
       +--> Row Level Security policies
```

## Implemented components

### Mobile application

The client is built with Expo and React Native. Its package manifest includes navigation, Supabase client integration, secure storage, audio, linking and authentication-session libraries. The mobile application is the primary user interface.

### API

The FastAPI application is in `services/api/app`. Implemented route modules include:

- `auth` — authenticated user identity
- `music` — music search
- `profile` — profile operations
- `favorites` — favorite tracks
- `playlists` and `playlist_tracks` — playlist management
- `recently_played` — listening history

The application also exposes health endpoints and applies request-ID logging, security headers, request-body limits, trusted-host validation, explicit CORS configuration and rate limiting.

### Authentication and authorization

Supabase Auth issues the access token. The API validates the token and derives the authenticated user identity before processing protected operations. User-owned records are stored in Supabase PostgreSQL and protected with database Row Level Security policies. The mobile app must not contain a Supabase service-role key or other server-side secrets.

### Persistence

SQLAlchemy models define application data. Alembic migrations are checked into `services/api/alembic`; the migrations include schema and RLS policy changes. Review migrations and RLS behavior before changing ownership boundaries.

### Music provider

Jamendo is the currently active music provider. Provider-specific code is isolated under `services/api/app/providers`. The provider integration preserves licensing metadata where available. A track's availability and permitted uses depend on its current provider terms and its individual license.

Audiomack support is deferred and must not be described as an implemented provider.

### Rate limiting

Redis is the shared rate-limit backend for deployed, multi-replica environments. The in-memory fallback is intended only for local development and controlled tests. A deployed environment must configure Redis or explicitly opt into the documented fallback for a deliberate non-production reason.

## Planned work, not current capability

- Audiomack provider integration
- Verified Railway deployment
- Release and store-readiness validation
- Production monitoring and operational runbooks

Do not describe planned work as completed until the implementation and deployment evidence exist.

## Source of truth

The running application code and tests take precedence over older architecture notes. Keep this document synchronized with changes to the API, mobile app, provider support, persistence model and deployment topology.
