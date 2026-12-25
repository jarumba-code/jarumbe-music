# Jarumba Music — Product Requirements

## Product summary

Jarumba Music is an Android-focused music discovery and personal-library application. The current implementation combines an Expo/React Native client, a FastAPI backend, Supabase authentication/data services and a Jamendo provider integration.

## Problem and intended users

The product aims to make music discovery and personal organization accessible through a mobile-first experience. Intended users are listeners who want to discover tracks, organize playlists and retain useful library/listening context.

## Current implementation boundary

Implemented code paths include provider-backed discovery, API routes and models, authentication integration, and mobile UI workflows. Native audio playback is **not yet wired into the mobile app**. Offline media downloads must not be represented as complete until the client, provider permissions, storage lifecycle and playback have been tested together.

## Functional requirements

- Authenticate users through Supabase Google OAuth using PKCE.
- Keep privileged provider credentials and Supabase service-role credentials on the backend.
- Validate and normalize provider/API input and output.
- Expose discovery and playlist/library workflows through documented API contracts.
- Respect provider licensing and download permissions; only expose download actions when the API says they are permitted.
- Avoid logging access tokens, OAuth codes, private keys or authorization headers.

## Non-functional requirements

- Use bounded upstream concurrency, timeouts, caching and rate limits.
- Keep production secrets outside source control.
- Restrict CORS and trusted hosts to explicitly configured origins.
- Maintain automated tests for authentication, provider integration, API validation and security middleware.
- Provide clear error states for upstream failure, rate limiting and unavailable media.

## Privacy and security

- Store only the account data required for product functionality.
- Use Supabase's supported authentication flow; never collect Google passwords in the app.
- Keep provider secrets and database credentials server-side.
- Document data retention and deletion behavior before public launch.
- Test authorization and user-data isolation before handling real user accounts.

## Release acceptance criteria

A release must not be described as a complete music player until:
1. Audio playback works on supported physical Android devices.
2. Background/foreground, interruption and network-loss behavior are tested.
3. Download permission and offline storage behavior are verified against provider terms.
4. OAuth sign-in and sign-out are verified from an installed build.
5. Automated CI passes and a release artifact is smoke-tested.

## Success measures

Track verified activation, successful discovery requests, playlist actions, crash-free sessions and playback completion only after playback exists. Do not report aspirational load targets as achieved results.
