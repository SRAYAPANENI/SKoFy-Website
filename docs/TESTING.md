# Testing

Five layers, from cheapest to closest to real. The first four live in `skofy-backend/`; UI tests live with each app and the portal.

| Layer | What it proves | Where | Run |
|---|---|---|---|
| Unit | One service's rules, with repositories mocked | `tests/` (~3,670 tests) | `.venv/Scripts/python.exe -m pytest -q -p no:cacheprovider` |
| End to end | Whole flows through the real API, SQL and migrations, on a throwaway PostGIS database | `tests_e2e/` | see below |
| Smoke | A deployed server is up and its main screens load. Read-only, safe on the live server | `scripts/smoke_test.py` | see below |
| Load | Many people at once: where answers slow down or fail. A throwaway copy of the whole stack on this machine, never the live server | `scripts/load_test.py` | see below |
| UI | What a person sees: the portal in a real browser, both apps on the Android emulator, against a backend on this machine | portal `e2e/`, each app's `ui-tests/` | see below |

## End-to-end tests (`tests_e2e/`)

```
.venv/Scripts/python.exe scripts/e2e_db.py up      # once, and after every new migration
.venv/Scripts/python.exe -m pytest -c tests_e2e/pytest.ini tests_e2e -q -p no:cacheprovider
```

- **The database** is a separate Postgres cluster (port 55433, its own folder,
  local connections only). `up` builds a template from empty by running every
  migration, so the tests also check that the migrations still run. Each test run
  starts from a fresh copy of that template.
- **What's real:** every route, service, query and constraint. People sign up
  through the real OTP flow (the fixed test code).
- **What's faked, on purpose** (`tests_e2e/conftest.py`):
  - Redis is fakeredis.
  - Celery tasks are recorded, not run (`world.tasks`).
  - Stripe is an in-memory fake (`support/fake_stripe.py`) that keeps every
    intent, hold, refund and payout, so tests assert on the money itself.
  - Every other outside service is switched off by blanking its key.
  - A socket guard refuses any connection that isn't to this machine.
- **Each test gets its own `world`:** its own patch of map, ~100 km from every
  other test's, so tests never see each other's jobs.
- **Open product questions** are `xfail(strict=True)` tests written to the design
  doc. They flip to failing once the code is changed to match the doc, so the
  test gets updated then. The first one, the customer's $15 cap per payment
  rather than per job, was decided on 2026-12-24 (whole job) and fixed. Open
  now: a dispute decided for the customer *after* the job was paid out
  refunds nothing automatically. The admin is told to refund by hand in
  Stripe (`test_money_after_the_work.py`).
- **The money paths** (built 2026-12-25) check where every cent went, read
  from the fake Stripe:
  - `test_money_cancellations.py`: §3 cancellations at each stage (free, on
    the way, arrived, customer not there, provider late, provider backs out
    or gives up on an unpaid fee). It checks that the cancel screen promised
    exactly what happened, and that Dodorez keeps nothing, on the books too.
  - `test_money_after_the_work.py`: Fair Cap's $119 job cap and the 2% past
    the $249 monthly cap; added work counted as part of the whole job for
    both fees; tips paid in full; disputes decided either way, once, by an
    admin only.
  - `test_money_protections.py`: §12 the guarantee (refunded from Dodorez's
    balance, the provider keeps their pay, capped at what was paid, decided
    once); chargebacks (held money just returns; Dodorez bears it when the
    customer confirmed the work; support's recovery comes out of the next
    payout, never more than that payment paid). Also §14 bookings paid up
    front (paid in full and held, free 48 hours ahead, one hour inside 48,
    all back when the provider backs out).
  - `test_money_trips.py`: §16 Pickup & Delivery. The fare is base + per mile
    × the miles measured at posting, held on the card and captured at the
    drop-off code. Cancelled before the provider sets off it's free; after,
    they keep the base fare.
  - Every rule was broken on purpose once, to confirm a test fails on it.
    That found a real bug (fixed 2026-12-25): once support put a chargeback
    on a provider, every later payout to them failed in SQL, and their
    money stayed held.
- **Security** (built 2026-12-25) checks who may call what. The route list is
  read from the app itself (`support/routes.py`): the guard of each route
  comes from its own dependencies, and a body that passes validation is built
  from its OpenAPI schema. A new route is covered the day it's added.
  - `test_security_access.py`: every route is guarded or listed in `PUBLIC`
    with why, and every admin route checks a permission (or is in
    `ANY_ADMIN`). Every guarded route refuses (401) no token, junk, another
    key's signature, `alg: none`, an expired token, a refresh token and a
    logged-out token. Every route refuses (403) the wrong kind of person, and
    an admin without the permission. Each public route's own lock is tested:
    the call server's key, Stripe's and Twilio's signatures, stop tokens, the
    web deletion code.
  - `test_security_ownership.py`: a stranger customer and a stranger provider
    call every job route (about 70 each) with a real job, both hired and
    finished. No answer may hold the job's words (a marker is planted), the
    job and every row pointing at it must not change, and the answer must be
    a refusal. A 200 is fine only in `OWN_STATE` (the caller's own state for
    that id). A 400/409/422 proves nothing and must be in `NOT_REACHED` with why.
  - `test_security_owned_things.py`: addresses, support tickets, provider
    hours and documents, rejecting an applicant through your own job.
    Public profiles never show phones or the ID document.
  - `test_security_sockets.py`: the live sockets, driven over ASGI in the
    test's own loop. 4401 without a valid token, 4403 when it isn't yours.
  - Every guard was broken once on purpose (13 in all) to confirm a test
    fails on it. No security bug was found.
- **Rez and business accounts** (2026-12-26):
  - The agents' model is scripted (`support/fake_model.py` replaces
    `GroqJsonModel.complete_json`). Everything around it is real: the code's
    checks before the model, what it does with an answer it can't use, the
    limits, the saved card, undo, and the stop windows.
  - Hands-off is off in production. The hands-off tests switch it on for
    themselves only, so it's proven before anyone turns it on. With it off,
    the server refuses "Book for me" and the provider's hands-off, and
    anything already set up only suggests.
  - `test_rez_customer.py`: Rez suggests and never hires. An answer naming
    no shown applicant, with no reason, or with no answer at all changes
    nothing. Off for a profession or paused on a job, it never asks the
    model. Hands-off: it hires and pays the visit from the saved card, and
    asks instead when over the per-job or monthly limit or with no card. Two
    jobs can't both spend the last of the month. Undo frees the provider,
    gives every cent back, and it only suggests on that job after.
  - `test_rez_provider.py`: picks come with a note and the provider applies.
    Too far or too soon is skipped by the code before any model call, and so
    is someone already on a job. A note with a phone, email or price is
    dropped and can't be sent. Hands-off: it applies only after the 2-minute
    window and never once stopped, keeps to the daily count, and sends a
    quote alone only inside the provider's range.
  - `test_business_accounts.py`: set up, documents and approval by a
    reviewer. A business not approved can't apply. The business applies
    naming a member, and the customer sees the business. The member does the
    job and every payout goes to the company. A worker can't apply for the
    business; nobody can name someone outside their team. Work hours pick
    the hat: inside them the member works only through the business, outside
    them only for themselves. The switch off stops all of it.
  - 13 rules were broken on purpose (4 customer Rez, 5 provider Rez, 4
    business) and each was caught. The monthly check at payment is backed by
    a spending cap at hire, so it only fails a test when both are broken.
    No product bug was found.
- **Never run two end-to-end runs at once.** Each run starts by recreating
  the test database, so a second run wipes it under the first.
  - `world.admin()` makes a Super Admin with the real `create_admin` script.

## Smoke test (`scripts/smoke_test.py`)

- `smoke_test.py http --base-url <URL>`, from anywhere:
  - health and deep health
  - signed-out and forged-token calls are refused
  - with `SMOKE_CUSTOMER_PHONE` / `SMOKE_PROVIDER_PHONE` set: both sign in and
    their main screens load. Sign-in uses purpose `login`, so it never creates an
    account.
- `smoke_test.py inside`, in the server's api container: the database is at the
  latest migration, every worker queue answers a ping, and no scheduled task is
  overdue.
- It exits 1 on any failure. `tests_e2e/test_smoke_script.py` tests the script
  itself, including that it writes nothing.

## Agents

Claude Code agents use these (local, in `.claude/agents/`, not in any repo):

- **qa-engineer** writes and runs e2e tests for a flow. It proves each new test can
  fail by breaking the behaviour for a moment, and reports bugs separately from
  test problems.
- **smoke-runner** runs the smoke test after a deploy and reports pass or fail.
- **load-tester** runs load tests and reports per endpoint, with the cause of
  anything slow (the query and the file) kept apart from the numbers.
- **ui-tester** runs and writes the UI tests (portal and both apps) and reports
  what a person would see go wrong.

Not built yet: a separate test server to load-test the real server's machine
(it costs money: not decided) and iOS UI tests (no iOS build yet).

## Automatic runs (CI, GitHub Actions)

Every push to `main` and every pull request runs, in each repo's
`.github/workflows/`:

| Repo | What runs |
|---|---|
| `skofy-backend` | Unit tests, and the end-to-end tests on a `postgis/postgis:16-3.4` service (the server's image), side by side. `E2E_DATABASE_URL` points `scripts/e2e_db.py` at it, so it builds the template there and never starts a cluster |
| both apps | `tsc --noEmit`, then `expo export --platform android` (the bundle check). No APK, no secrets: the Firebase files aren't in git and the bundle doesn't need them |
| `dodorez-admin-portal` | lint, `npm run build` (type check and build), `npm test` (vitest) |

Smoke, load and UI tests stay manual: smoke needs a deployed server, load and
UI need the local stack and the emulator. Settings in CI are fakes, never
secrets; the e2e suite blanks the rest and refuses outside connections.

The unit tests never reach a broker: `tests/conftest.py`'s `_no_broker` puts
every queued task into a mock. Before it, a task a test forgot to mock went
into the developer's local Redis and failed in CI. To check a change the way
CI will, run the suites from a clean copy (`git archive HEAD`) with no `.env`.

## Load test (`scripts/load_test.py`)

```
.venv/Scripts/python.exe scripts/e2e_db.py up       # the template it copies
.venv/Scripts/python.exe scripts/load_test.py local --scenario mix --users 10,25,50 --duration 60
.venv/Scripts/python.exe scripts/load_test.py local --users 25,50,100 --duration 20 --think 0   # the ceiling
```

- **`local`** is the whole stack on this machine: a new copy of the migrated
  database (`dodorez_load_test`), Redis database 15 emptied first, and the API
  started on 127.0.0.1:8100 as production runs it (one process), with every
  outside service off and the network blocked. It seeds customers and providers
  through the real sign-up, runs the load, then stops the API.
- **Scenarios** are what people do in the apps, with a person's pauses between
  screens: `browse` (customer screens), `shift` (providers online: location,
  New Jobs, Ongoing), `post` (customers post, providers apply), `sign_in`, and
  `mix` (45/35/15/5). `--think 0` removes the pauses to find the ceiling.
- **Steps** (`--users 10,25,50`) each run for `--duration` seconds. A step fails
  if more than 1% of requests fail (5xx or no answer) or an endpoint's p95 is
  over 500 ms (reads) or 1000 ms (writes). Refusals (4xx) are counted, not
  failures. The run also prints the background tasks queued, by name, and the
  API's error lines. `--json` writes the report.
- **`run`** points the same load at a server already running, with an accounts
  file seeded there. It refuses any host but this machine unless the host is
  named both with `--allow-host` and in `LOAD_TEST_ALLOWED_HOSTS`. It is meant
  for a separate test server; it must never point at the live server.
- **What it can't tell you** is production capacity: the load and the API share
  this PC, there's no Caddy, and no Celery workers run (tasks only queue).

First results (2026-12-24, this PC): at a person's pace, 50 people at once
pass easily (p95 under 50 ms for every screen, posting a job about 190 ms).
With no pauses, one API process peaks around 95 requests a second; at 50
non-stop users p95 passes 500 ms and a few connections drop. Each new job
queues a push for every matching provider nearby (8,525 pushes from about 80
jobs with 100 providers), so the push worker is the first thing to watch as
providers grow.

## UI tests

All of them run against the backend on this machine, never the live server:

```
python scripts/e2e_db.py up          # the template (skofy-backend/)
python scripts/local_stack.py up     # new database, seeded, API on 127.0.0.1:8200 in the background
python scripts/local_stack.py status # and: down
```

`local_stack.py up` seeds the skills catalogue and three accounts: a customer
(+1 202-555-0121), a provider who is checked, online and next to the
emulator's default location (+1 202-555-0122), and a Super Admin
(+1 202-555-0123) whose password is in `UI_ACCOUNTS` in the script. Outside
services are off, the network is blocked, and sign-in codes are 123456.

**Admin portal** (Playwright, in `dodorez-admin-portal/`): `npm run test:ui`.
It serves the portal on 127.0.0.1:5175 against that API (the config refuses
any other API). `e2e/pages.spec.ts` opens every page in the menu as a Super
Admin and fails on the crash screen, a console error, or an API call that
fails; `e2e/sign-in.spec.ts` covers signing in, a wrong password and signing
out. Failures keep a screenshot and a trace in `e2e-results/`.

**Both apps** (Maestro on the Android emulator, in each app's `ui-tests/`):

- `node ui-tests/build-apk.js` builds a separate **UI test APK**: the release
  app, except the API is `http://10.0.2.2:8200/v1` (the emulator's name for
  this PC), it may use plain http to it, and it carries x86_64 code for the
  emulator. It comes from a third build type, `uitest`
  (`plugins/with-ui-test-build.js`), with its own output folder, so the real
  `app-release.apk` is never touched. The app only accepts a test API on this
  PC (`EXPO_PUBLIC_UI_TEST_API_URL`); the script checks the APK holds it, and
  clears Metro's cache before and after so a real build never picks it up.
  The first build compiles all the native code for x86_64 and is slow.
- `node ui-tests/run.js` checks the backend and the emulator, installs the
  test APK, sets the emulator's location, and runs `ui-tests/flows/` (shared
  steps in `flows/shared/`). Results go to `ui-tests/results/`.
- This PC has 7.7 GB of memory: build first, then start the emulator
  (`-memory 3072`). Both together run it out of memory.
- Flows that need a job at some stage start with a `# scene: <stage>` line.
  `run.js` then runs `skofy-backend/scripts/ui_scene.py <stage>` first: a new
  database (`local_stack.py up` again, so no earlier job books the provider),
  then the job made through the API the way the apps make it, and passes
  `${JOB_ID}` and `${JOB_TITLE}` to the flow. Stages: `fresh` (no job; the
  customer has a saved home address), `applied`, `hired` (visiting fee paid
  with the test card), `working` (visited, quoted $120, accepted and paid),
  `done` (finished). The UI stack runs with a fake Stripe (the e2e one), so
  "Use test card" works with no network.
- A flow checks the server agrees at its end with `flows/shared/api.js`
  (signs in as the customer or the provider and calls one endpoint; the
  answer is in `output.api`). Signing in there ends that role's session in
  the app, so a flow calls it for its own role only as its last step.
- Customer flows: sign in, My Jobs, a wrong code, **post a job** (without the
  AI, which isn't set up locally: the app must let her go on), **hire and pay
  the visiting fee**, **chat**, **rate**. Provider flows: sign in, a new job
  and apply, **arrive and start the visit with the customer's code**
  (`setLocation` puts the emulator at the job), **read and answer the
  customer's chat**, **rate the customer**. The inspection report and the
  rest of the job need a camera photo, which the emulator can't take; those
  steps are covered by the e2e tests.
- Each flow's final server check was proved able to fail (its expected value
  changed, the flow then failed). A flow takes 3–5 minutes; much longer means
  the PC is short of memory (close other programs, or restart the emulator).
