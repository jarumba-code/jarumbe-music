# Testing

## Backend default suite

The default backend suite is hermetic: it uses in-memory SQLite and mocked authentication/provider transports. It should not connect to a live database or make external network calls.

```bash
cd services/api
python -m pip install -r requirements-test.txt
python -m pytest -q
```

The unit suite covers authentication, API resources, Jamendo provider behavior, middleware ordering, request validation, rate limiting, security middleware, database models, migrations and RLS policy expectations.

## Live Row Level Security verification

Live RLS checks are opt-in and must only target a database explicitly selected by a human for controlled verification.

Set both variables deliberately:

- `JARUMBA_RUN_LIVE_RLS=1`
- `JARUMBA_LIVE_DATABASE_URL=<explicit test database URL>`

Then run:

```bash
cd services/api
python -m pytest tests/integration/test_rls_live.py -q
```

Unset both variables after the run. The live suite is designed to roll back its test transaction. Never point it at a production database unless the operator has explicitly approved that verification.

## Mobile checks

```bash
cd apps/mobile
npm ci
npm test
npm run typecheck
```

## Reporting results

Record the exact command, runtime version, commit SHA, pass/fail counts and any skipped live tests. Do not describe a test suite as passing unless it was run against the commit being reported.
