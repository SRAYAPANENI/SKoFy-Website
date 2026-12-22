# Error handling

How errors are shown, recorded and reported across the backend, both apps and the admin portal. Built 2026-12-22.

## What people see

- **One error shape from the API**: `{success: false, error_code, message, details?, request_id}`. `message` is written for people and shown as is by every client.
- **Unexpected errors (500)** never show internals. The message reads "Something went wrong on our end…", and the apps and the portal add **"(Ref: 1a2b3c4d)"**: the first 8 characters of the request ID, which is in the server's logs and in the `X-Request-ID` header.
- **No connection, a timeout, a proxy's error page**: friendly messages from the apps' `services/api.ts` and the portal's `lib/apiClient.ts`, with codes `NETWORK_ERROR`, `TIMEOUT`, `INVALID_RESPONSE`. A failed read is retried once; a write never is.
- **Screens branch on `error_code`, never on the message's wording** (wording changes; codes don't).
- **A screen that crashes** shows the crash screen (`components/crash-screen.tsx` in each app, the root layout's `ErrorBoundary`) with **Try again** and **Go to home**, instead of the app closing. In the portal, a crashed page shows its own error inside the layout (`components/ErrorBoundary.tsx`); the menu stays, and going to another page clears it. A second boundary wraps the whole portal.

## What's recorded

- **Server logs**: structlog. On any server (`DEBUG=false`) each event is one JSON line, with `request_id`, method and path on every line of a request, and tracebacks inside the line. A developer's machine (`DEBUG=true`) gets coloured text. Phone numbers are masked in logs.
- **Every request** is logged once with its status and duration, 500s included (they used to skip the request-ID middleware).
- **CORS is the outermost middleware**, so a 500 (and a 413 for an oversized body) carries CORS headers. Without them, the portal's browser couldn't read the error and showed "couldn't reach the server" instead of the message and its Ref.
- **Celery workers and beat** log the same way (`setup_logging` in `app/tasks/celery_app.py`). Before this, their app logs bypassed Python's logging and could reach nothing but stdout.
- **Container logs** are capped at 5 × 20 MB each (`x-logging` in `deploy/docker-compose.prod.yml`).

## What's reported

All in `app/core/error_reporting.py`. Each part is **off until its setting is filled in**, and none of them ever gets in the way of the work that failed.

| Piece | Setting | What it does |
|---|---|---|
| Sentry | `SENTRY_DSN` | Every ERROR log line from the API, workers and beat, tagged by component. A structlog processor (`sentry_processor`) sends it while the exception is still in hand, **so it arrives with its stack trace**: structlog never puts the exception on the stdlib record, so Sentry's own logging events had none, and it never saw the 500s the middleware answers. Lines with no exception are grouped by event and error. Sentry's logging integration only adds breadcrumbs. Request bodies, cookies, auth headers and the user are dropped (`_before_send`). Phone numbers (10–15 digits, standing alone, so IDs, dates and amounts are kept), emails and tokens are masked. Sentry's own errors never feed back into it. If the image lacks `sentry-sdk`, the server starts without it and logs a warning. |
| Ops alerts | `OPS_ALERT_WEBHOOK_URL` (Slack or Discord incoming webhook), `OPS_ALERT_EVERY_SECONDS` (default 600) | Anything logged at ERROR becomes a short message, via a handler on the root logger, so no call site has to remember to raise one. That covers an unhandled 500 (one kind per path), a failed refund, a crashed task, an app crash. Throttled per kind of error, with IDs taken out of the kind (`/v1/jobs/:id`, `Task x[:id]`): once a minute per process before queueing, and once per window across all servers (Redis `SET NX`). Sent by the `send_ops_alert` task, so a slow webhook holds nothing up. |
| App and portal crashes | none (always on) | `POST /v1/client-errors`. No login needed; the person's ID is attached when signed in. Rate-limited to 30 per IP per 10 minutes, fields capped and scrubbed. The server logs it at ERROR as `client_crash` / `client_error`, so it reaches Sentry and the alerts like any server error. |

What the apps send (`services/errorReporting.ts`, installed in `app/_layout.tsx`):
- a screen that crashed (from the crash screen);
- an error nothing caught: the global handler waits up to 2 s for the report, then hands over to React Native's own handler as before;
- in release builds, promises still unhandled 2 s after failing (a `.catch` added a moment later is fine). Server answers (`ApiError`) are never reported: the server already knows its own errors;
- the screen it happened on, the app version, platform and OS version.

The same error is sent at most once a minute. The portal (`lib/errorReporting.ts`) sends the same: crashed pages, `window` errors and unhandled rejections (not `ApiError`s), using `keepalive` so a report survives a closing tab. It ignores browser extensions' scripts, other sites' "Script error." and the browser's harmless ResizeObserver notice.

## The Errors page (admin portal)

Built 2026-12-22 (migration 155). **Errors** in the portal's menu, for admins with `errors.view` (Super Admin has it; give it to other roles in Roles & Permissions). A badge counts open errors seen in the last 24 hours. Needs no account and is on by default (`ERROR_LOG_ENABLED`).

- **What's in it**: every line logged at ERROR, from the API, workers, beat and the apps' crash reports. Each kind of error is one row (a *group*): how many times, how many signed-in people, first and last seen. Its page has a 14-day bar chart, the stack trace, and the latest 50 reports. Each report shows its **Ref**, the path or screen, the app version and platform, the user's ID (to copy), and the line's other fields.
- **Search** by words in the error, or by a **Ref** (`Ref: 1a2b3c4d` or just `1a2b3c4d`): what a person reads out from "Something went wrong (Ref: …)". A Ref search ignores the status filter: a Ref is one request, found whether its error is open, resolved or muted. Filters (Open, Resolved, Muted, All; where it came from) live in the URL, so a filtered view can be shared as a link.
- **Statuses** (`errors.manage`): **Resolve** once a fix is out, and it **opens again by itself if it happens again** (marked "Came back"). **Mute** something known and harmless: it keeps counting, stays muted and stays out of the badge. **Reopen** either one. Who changed it and when is shown.
- **Same error = same group**: source, event, exception type, the message with IDs, numbers and quoted data taken out, and the deepest frame of our own code (`app/domain/error_log.py`). So "job 3f2b… for 'Sam Lee'" from two jobs is one row. Quoted names from code are kept: `'price'` vs `'fee'`, or "Cannot read property `'name'`" vs `'id'`, are different bugs. Library frames don't count as ours even with an `app/` folder (`celery/app/`).
- **How it's captured** (`app/core/error_log_capture.py`): a structlog processor next to Sentry's builds a scrubbed report and queues `record_error` (`app/tasks/ops_tasks.py`), which saves it. Logging never writes to the database or waits. With the broker down it gives up at once (`retry=False`). A burst of the same error is one report per 10 s per process, carrying how many it stands for, so a flood costs one task and the count stays right. The saving task records nothing it logs itself, and its own failures are warnings, so a broken database can't report itself in a loop. Broker and Sentry log lines are never recorded. uvicorn's own loggers are passed through ours (`configure_logging`); before this, an exception in a websocket handler (which the HTTP middleware never sees) came out as plain text and reached neither Sentry, the alerts, nor this page.
- **Kept**: reports 30 days (`ERROR_LOG_KEEP_DAYS`); past the 14 days the page charts, at most 200 per group (`ERROR_LOG_REPORTS_PER_GROUP`), so the 24-hour and daily counts stay exact. "People" counts the reports still kept (30 days). A group not seen for 90 days (`ERROR_LOG_GROUP_KEEP_DAYS`) is deleted. Purged daily at 05:40 by `purge_error_log`. `user_id` is a plain ID, not a foreign key: a log line never holds back an account's deletion, and it's gone within 30 days anyway.
- **Layers**: rules in `app/domain/error_log.py`, SQL in `app/repositories/error_log_repo.py`, use-cases in `app/services/error_log_service.py`, routes in `app/api/v1/admin_errors.py` (`GET /admin/errors`, `GET /admin/errors/{id}`, `PUT /admin/errors/{id}/status`). Portal: `src/lib/errorLog.ts` (types, calls, labels), `src/pages/Errors.tsx`, `src/pages/ErrorDetail.tsx`.

**On deploy**: run migration 155. Admins' permissions are cached for up to an hour, so Super Admins see **Errors** within the hour. To see it at once, delete the `admin_permissions:*` keys in Redis, then sign out and back in.

Anyone can post to `POST /v1/client-errors` without signing in (a crash can happen before login), so made-up reports are possible. They're limited to 30 per IP per 10 minutes, shown as an app's, and gone after 90 days unseen.

It complements Sentry and doesn't replace it. Sentry adds release tracking, breadcrumbs and email. This page needs no outside account, and it's where support looks up a Ref.

**No new native library** was added to the apps: reports go through our own server, so the APK needs no rebuild for Sentry and no third party receives data from phones directly.

## Rules for new code

- Raise a `SkoFyException` subclass with a human message for anything the person can act on. Let anything else become a 500.
- `log.error` (or `log.exception`) only for something a person should look at: it alerts. Expected, recoverable trouble is `log.warning`.
- A best-effort `except Exception: pass` (a cache, a websocket send) is fine. Anything that hides a failed action (money, a queued task, a message the person expects) logs at least a warning. Never write the error that alert reporting raises itself back at ERROR (it would alert about the alert).
- In the apps: `.catch(() => {})` only where failing silently is the right outcome. Branch on `error_code`. When a person's action fails, show `errorText(err, 'fallback')` (`services/api.ts`): the server's own reason when it gave one ("You have a booked job with this skill"), never a fixed "Something went wrong" that hides it.
- Background tasks: periodic sweeps re-run on their own schedule, and their failures alert. One-off tasks that pay or apply are **not** auto-retried, because a retry could do it twice: they log at ERROR, which alerts.

## Still to do (needs an account or a decision)

- Create a Sentry project and set `SENTRY_DSN`; create a Slack/Discord webhook and set `OPS_ALERT_WEBHOOK_URL`.
- An outside uptime check on `https://<API_DOMAIN>/v1/health` (e.g. UptimeRobot, free): the server can't report itself being down.
- Phones' native crashes (a crash below JavaScript, e.g. in a native module) aren't reported. That needs a native SDK (`@sentry/react-native`) and an APK rebuild.
