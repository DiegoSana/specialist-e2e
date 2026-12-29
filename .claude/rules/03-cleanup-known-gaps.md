---
paths:
  - "tests/global-teardown.ts"
  - "tests/helpers/config.ts"
  - "tests/password-reset.spec.ts"
---

# Cleanup endpoint — known limitation, don't assume it's complete

- `tests/global-teardown.ts` calls `DELETE {CLEANUP_ENDPOINT}?titlePrefix={TITLE_PREFIX}` on
  `specialist-be` (`CLEANUP_ENDPOINT` defaults to
  `http://localhost:5000/api/requests/test-utils/e2e-data`, `TITLE_PREFIX` defaults to `[E2E]`),
  wrapped in try/catch so a 404 (endpoint not deployed on the target backend) logs a warning instead
  of failing the run.
- **This endpoint only filters by Request title prefix — it does not filter by email.** It deletes
  `[E2E]`-tagged Requests (and whatever cascades from them), but has no way to find or delete a
  throwaway `User` row. `password-reset.spec.ts`'s disposable timestamped users (see the
  seed-accounts rule for why that spec registers one) are **not** cleaned up by this endpoint and
  currently leak in the target database. Don't assume a new spec's registered-then-discarded users
  get cleaned up just because it calls the same teardown — they only would if the endpoint is
  extended to also accept an email prefix, which hasn't happened yet (tracked in the root
  `TODO.md` at `/var/www/specialist/TODO.md`, Backend section). Don't try to fix this from within
  `specialist-e2e` — the fix belongs in `specialist-be`.
- `E2E_SKIP_CLEANUP=1`/`true` skips the teardown's delete call entirely, useful for inspecting a
  run's data afterward via the admin panel — don't rely on this as a substitute for the real
  cleanup endpoint existing; it's a debugging escape hatch, not a cleanup mechanism.
- When writing a new spec that creates data, give every created Request a title via `e2eTitle()`
  (never a hardcoded literal) so it's at least coverable by the existing title-prefix cleanup once
  the backend endpoint is reachable — even though, per the above, that still won't cover any `User`
  rows the spec might create.
