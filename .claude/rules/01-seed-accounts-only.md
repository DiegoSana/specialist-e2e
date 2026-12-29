---
paths:
  - "tests/global-setup.ts"
  - "tests/helpers/config.ts"
  - "tests/*.spec.ts"
---

# Seed accounts only — never register new users

- This suite drives the three apps' real local dev instances (`specialist-be` :5000,
  `specialist-fe` :3001, `specialist-admin` :3000) and authenticates as the **fixed seed accounts**
  from `specialist-be/prisma/seed.ts` (`SEED_USERS` in `tests/helpers/config.ts`: `cliente1@test.com`
  / `plomero@test.com` / `admin@specialist.com`, all password `Test1234!`). A new spec should log in
  as one of these, not register a new user through the UI or API.
- `tests/global-setup.ts` logs each seed user in once via the real `/auth/login` API (no UI, no
  OAuth) and writes a Playwright `storageState` per role under `.auth/` (gitignored):
  `client.json`/`professional.json` (specialist-fe) and `admin.json` (specialist-admin — different
  origin, different localStorage key: `admin_token`, not `token`). A new spec should consume one of
  these via `test.use({ storageState: ... })`/project config rather than logging in itself, unless
  it deliberately needs an unauthenticated context (see `auth.spec.ts`, `password-reset.spec.ts`).
- `playwright.config.ts` sets `workers: 1` specifically because specs share this small, fixed set of
  accounts — serial execution avoids data races between specs that mutate the same account's state
  (e.g. one spec's Request affecting another's dashboard tab counts). Don't flip this to parallel
  without re-auditing every spec for that assumption.
- **One documented exception**: `password-reset.spec.ts` registers a single disposable,
  timestamped throwaway user via the UI instead of reusing a seed account — resetting a seed
  account's password would break every later spec in the same serial run that logs in as that
  account expecting its original password. It never touches a seed account's password. Follow this
  pattern (register-and-discard a timestamped user, never mutate a seed account's credentials) if a
  future spec also needs to exercise a credentials-mutating flow.
- Every Request a spec creates must go through `e2eTitle(scenario)` (`tests/helpers/config.ts`),
  which prefixes the title with `E2E_TITLE_PREFIX` (default `[E2E]`) and a timestamp — this is the
  only thing the cleanup endpoint can currently find (see the cleanup-and-known-gaps rule for why
  that matters and where it falls short).
