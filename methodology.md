# Methodology

## Environment
- Backend: `localhost:5000`
- Frontend: `localhost:5500`
- Database: a Neon test branch

## Tools
- Browser DevTools Console `fetch` scripts
- Node 24 one-liners using the global `fetch`
- Neon SQL Editor

## Test accounts
Test users with `userId` 1, 2 and 3. The browser's `localStorage` holds one token per origin, so cross-user tests used tokens hardcoded into the test scripts. Tokens are not included in this repository.

## Evidence handling
Screenshots are cropped to the relevant output. Thread IDs and a local Windows user path are redacted.

## Scope boundaries
- Local testing only. Production configuration, TLS, hosting and proxy behaviour were outside scope.
- This was a targeted manual test, not a full penetration test. The auditor is also the developer.
- LLM responses vary between runs, so one refusal does not guarantee the next.
- Some early script runs returned 404 instead of 401 for a tampered token. A retest that changed a middle signature character returned 401. The early result was probably caused by the way the token was altered.

## Ethics
Only my own application and test accounts were tested.
