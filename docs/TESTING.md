# Testing

Four layers, from cheapest to closest to real. All of them live in `skofy-backend/`.

| Layer | What it proves | Where | Run |
|---|---|---|---|
| Unit | One service's rules, with repositories mocked | `tests/` (~3,670 tests) | `.venv/Scripts/python.exe -m pytest -q -p no:cacheprovider` |
| End to end | Whole flows through the real API, SQL and migrations, on a throwaway PostGIS database | `tests_e2e/` | see below |
| Smoke | A deployed server is up and its main screens load. Read-only, safe on the live server | `scripts/smoke_test.py` | see below |
| Load | Many people at once: where answers slow down or fail. A throwaway copy of the whole stack on this machine, never the live server | `scripts/load_test.py` | see below |

## End-to-end tests (`tests_e2e/`)

```
.venv/Scripts/python.exe scripts/e2e_db.py up      # once, and after every new migration
.venv/Scripts/python.exe -m pytest -c tests_e2e/pytest.ini tests_e2e -q -p no:cacheprovider
```

- **The database** is a separate Postgres cluster (port 55432, its own folder,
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
  test gets updated then. None are open right now. The first one, the
  customer's $15 cap per payment rather than per job, was decided on 2026-12-24
  (whole job) and fixed.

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

Two Claude Code agents use these (local, in `.claude/agents/`, not in any repo):

- **qa-engineer** writes and runs e2e tests for a flow. It proves each new test can
  fail by breaking the behaviour for a moment, and reports bugs separately from
  test problems.
- **smoke-runner** runs the smoke test after a deploy and reports pass or fail.
- **load-tester** runs load tests and reports per endpoint, with the cause of
  anything slow (the query and the file) kept apart from the numbers.

Not built yet: a separate test server to load-test the real server's machine
(it costs money: not decided), app UI tests (Maestro, Playwright) and CI.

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
