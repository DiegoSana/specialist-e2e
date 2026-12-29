---
paths:
  - "tests/*.spec.ts"
  - "playwright.config.ts"
---

# Writing a new spec — real gotchas, not guesses

Every one of these cost a real debugging round (run → read the failure → fix → rerun) the first
time on this suite — skip that round next time.

- **Two `projects` in `playwright.config.ts`, by origin, not by feature**: `fe` (baseURL `:3001`,
  `testMatch` lists `auth|create-request-public|create-request-direct|job-board-interest|
  password-reset|match-notification`) and `admin` (baseURL `:3000`, `testMatch` lists
  `review-moderation|review-bidirectional|whatsapp-followup`). Adding a new spec file means adding
  its name to the right project's `testMatch` regex — a file that isn't matched by either silently
  never runs. A spec that needs both apps (like `review-moderation.spec.ts`) runs under whichever
  project is the one actually under test and reaches the other app via absolute
  `page.goto(process.env.E2E_FE_URL + ...)`/`E2E_ADMIN_URL` calls for its setup steps, instead of
  juggling per-block `test.use({ baseURL })` inside one file.
- **No `data-testid` anywhere** in `specialist-fe` or `specialist-admin`. Don't guess selector text
  from memory, docs, or "what it probably says" — write the spec, run it against the real stack,
  and when it fails, read `test-results/<test-name>/error-context.md` (the accessibility snapshot
  Playwright captures on failure) or the attached screenshot for the *actual* button text/roles.
  Concrete traps already hit: the review button is "Dejar mi reseña", not "Dejar reseña"; the
  star-rating widget is 5 plain unnamed `<button>`s, not `role="radio"`; the "force follow-up"
  admin panel's rule picker is a bare `<select>` with no label association.
- **Freshly-created requests don't show up where you'd expect.** The client dashboard
  (`/client/dashboard`) groups requests into tabs ("Te toca a vos" / "Esperando a la otra parte" /
  "Cerrados") — a brand-new request (nobody's acted on it yet) lands under "Esperando a la otra
  parte", not the default-selected tab. Don't assume `getByText(title)` finds it without checking
  tab visibility first (see any `create-request-*.spec.ts` for the pattern).
- **Prefer looking up a just-created entity's id via a direct API call**
  (`findRequestIdByTitle` in `tests/helpers/requests.ts`: `GET /requests`, filter by the unique
  `[E2E] ... <timestamp>` title) over racing the dashboard's tabbed UI for it. This matters more
  every run: with no working cleanup endpoint against every target backend (see the
  cleanup-known-gaps rule), E2E data accumulates run over run, and a loose URL-regex assertion like
  `/\/client\/(dashboard|requests)/` can false-positive-match the *still-open* `/client/requests/new`
  form (which contains the substring "requests" too) before any real navigation happened — require
  a UUID segment (`requests\/[0-9a-fA-F-]{8,}`) instead.
- **The direct-request provider picker selects by exact person name** ("Miguel Torres"), not trade
  text ("Plomero") — its search input's placeholder ("Ej: Electricista, Plomero, Juan García...")
  doesn't match a naive `/buscar|search/i` selector either, so a search-then-click flow can silently
  never filter and click the wrong (first-in-list) provider instead. Skip the search box, click the
  exact name directly. The admin reviews table has the same trap in reverse: it shows the provider
  by **name**, not trade — `getByRole('row', { name: /plomero/i })` won't match a row showing
  "Miguel Torres".
- **`canBeReviewed()` requires `CLOSED`, not `FINISHED`** (`specialist-be`'s `RequestEntity`) —
  after a request reaches `FINISHED` there's one more client-side "Confirmar" step (moves it to
  `CLOSED`) before the review UI appears at all.
- `tests/helpers/requests.ts` also has `providerAcceptsRequest` (the provider, not the client,
  `PATCH`es `SENT -> CONTACT_RELEASED` — the only status transition reachable by a direct `PATCH`),
  shared by `review-moderation.spec.ts` and `whatsapp-followup.spec.ts`. Reuse it for setup instead
  of re-deriving the transition.
- Run a single spec while iterating instead of the whole serial suite: `npx playwright test
  tests/<name>.spec.ts`. `npm run typecheck` is a separate gate from the test run itself — both are
  part of this repo's definition of done.
