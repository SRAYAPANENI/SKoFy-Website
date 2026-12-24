# Testing

Three layers, from cheapest to closest to real. All of them live in `skofy-backend/`.

| Layer | What it proves | Where | Run |
|---|---|---|---|
| Unit | One service's rules, with repositories mocked | `tests/` (~3,660 tests) | `.venv/Scripts/python.exe -m pytest -q -p no:cacheprovider` |
| End to end | Whole flows through the real API, SQL and migrations, on a throwaway PostGIS database | `tests_e2e/` | see below |
| Smoke | A deployed server is up and its main screens load. Read-only, safe on the live server | `scripts/smoke_test.py` | see below |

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

Not built yet: load tests (k6, on a separate test server, never the live one),
app UI tests (Maestro, Playwright) and CI.
