# Notifications that stay — countdowns, Stop / Undo, job trackers

Built 2026-12-22 (migration 154). Android and iOS, customer and provider apps.

## The problem

- "Clear all" took away notifications that still mattered: Rez working on a job, a hire the customer could still undo.
- When Rez was about to act alone (apply, send a quote, swap who goes, accept someone to the team), the person often had to open the app and find the right screen to stop it in time.
- The provider had no notification for the job they were doing; the customer did.

## The model

Two kinds of notification stay until what they're about is over:

| Kind | What | Ends when |
|---|---|---|
| **Countdown** | Rez is about to do something unless stopped — or the customer can still undo Rez's hire. Shows the time left and **one button: Stop** (Undo for the hire). | Stopped, done, or its time passes |
| **Tracker** | A hired job, step by step (Hired → On the way → … → Done, by the job's shape) | Done, cancelled or disputed (the last update can then be swiped away) |

Plus Rez's quiet status lines (provider: `rezBoard.ts`; customer: `agentBoard.ts`), pinned while they show.

### Every countdown

| Kind (`app/domain/countdowns.py`) | Who sees it | Window | Stop calls |
|---|---|---|---|
| `OWN_PICK` | provider | 2 min | `ProviderAgentService.stop` — applying, or taking a direct request |
| `TEAM_PICK` | owner + dispatchers | 2 min | `BusinessAgentService.stop` |
| `QUOTE` | provider (and a team's dispatchers) | 2 min | `ProviderAgentAutopilot.stop_quote` |
| `SWAP` | owner + dispatchers | 2 min | `BusinessAgentService.stop_swap` |
| `TEAM_JOIN` | owner | 1 h (never ends overnight) | `BusinessAgentService.stop_hiring` |
| `TEAM_HOURS` | owner | 10 min | `BusinessAgentService.stop_hiring` |
| `HIRE_UNDO` | customer | 0/5/10/30 min, their choice | `AgentAutopilot.undo` |

Not countdowns: the customer's Rez accepting a quote or paying for added work, and the provider's Rez answering a counter-offer. Those happen straight away, by decision (2026-12-22: no undo window for quotes); their notifications are ordinary.

## One truth: the server's list

`GET /providers/me/countdowns` and `GET /customers/me/countdowns` (`CountdownService.for_user`) read the same rows as the Rez screens. Each item: `key` (`cd:<KIND>:<ref>`), title, body, `act_at`, the screen to open, the button word, and a **stop token**.

Each push that starts a countdown carries `cd_kind`, `cd_ref`, `cd_at` and `cd_route`, so the phone draws it with no network. The push task adds the person's stop token (`cd_token`, needs their session). The apps read the list again when they come to the front, when a Rez push arrives, and after any write that could change it (`onWrite` in `services/queries/invalidate.ts`).

### The stop token

It's a signed JWT (`type: countdown_stop`) that can stop only that one thing, for that one person, until 5 minutes after its time. Signing out, or signing in on another phone, ends it (it carries the session version). `POST /countdowns/stop {token}` needs no login. This is deliberate: the iPhone card's button runs outside the app and can't reach its login. It's rate-limited per IP, and it goes through the same service calls as the app's own Stop buttons, which check ownership and that the item is still waiting.

## Android

- **Countdown** (`services/countdowns.ts` in each app): one notification per countdown. It's pinned (`ongoing`), so "Clear all" leaves it. The system chronometer counts down with the app closed. `timeoutAfter` removes it 5 s after its time. **Stop/Undo** runs in the background (awaited in `onBackgroundEvent`, so Android keeps the app's task alive until the server answers) and shows "Stopped" / "Couldn't stop it" for 8 s. An Undo also takes down the job's tracker: nobody's coming. Any other push about a job whose Undo is showing makes the customer app read the list again, because the provider setting off ends the window.
- **Provider tracker** (`services/jobTracker.ts`, new): drawn from the push's `track_*` fields (`track_for: provider`). After the provider's own step (any write to `/jobs/<id>/…`) it's redrawn from `GET /jobs/{id}/progress`, because nobody is pushed about their own step. Tapping it opens the Service Room. Two channels: a push about the job (the customer cancelled, approved a quote) alerts on `my_job_progress_v2` (HIGH), while the redraw after their own step moves quietly on `my_job_progress_quiet_v1` (LOW).
- **Customer tracker**: unchanged, but now ignores `track_for: provider`, for a person with both apps.
- Rez's status line no longer has its own Stop: each item has its own line.

## iOS

iOS has no notification that "Clear all" leaves. Two layers make up for it:

1. **Stop/Undo on the push itself.** Countdown pushes carry the category `DODOREZ_STOP` / `DODOREZ_UNDO`, registered by the apps. Firebase's notification handler never reports which button was pressed, so a **Notification Service Extension** (`targets/NotificationService`, Notifee's helper) hands pushes marked with `notifee_options` to Notifee. Notifee then delivers the press to the same handler as on Android.
2. **Live Activities**: lock screen and Dynamic Island cards that "Clear" doesn't reach.
   - **Countdown card**: ticks down by itself. Its **Stop/Undo button** (iOS 17+, a `LiveActivityIntent` in `targets/widget/_shared`) posts the stop token and ends the card. Before iOS 17, the button opens the app.
   - **Job card**: the steps, for the customer and for the provider.
   - The server starts them by push (iOS 17.2+), moves them on, and ends them (`LiveActivities` in `app/services/live_activity_service.py`, APNs push type `liveactivity`, sent to Apple directly, not via FCM). An end check runs 90 s after each countdown's time, after every push to the person, and after any stop. On older iOS, or when a push never came, the app starts them itself while open (`services/liveActivities.ts`). A countdown push that arrives with the app open starts its card at once.
   - The morning summary of picks held through quiet hours (`agent_picks`) carries no countdown of its own: the server starts a card for each one counting down.
   - Start pushes carry an `alert` (Apple asks for one) with no sound, because the ordinary push beside it already sounds. Updates and ends carry none.
   - A job card ends when the job is no longer theirs to follow: a push about the job that comes with no steps for them (reopened, the provider let go), and the customer's undo of Rez's hire (`end_job_cards`). Back in the app, every job card is checked against `GET /jobs/{id}/progress` (at most once a minute): moved on, or ended.
   - One card per key: if two pushes start the same card before the server has its token, the module ends the older one. It reports a card's end to the server only when no other card for that key still shows.
   - Tokens: `live_activity_tokens` (migration 154). START is per phone and per card type; ACTIVITY is per card. They're cleared with the app's push tokens at sign-in, CASCADE with the account, and deleted when Apple refuses them.
   - Native pieces per app: `modules/dodorez-live-activity` (local Expo module, Swift: keys and start/end), `targets/widget` (SwiftUI cards), `targets/NotificationService`. They're built by `@bacons/apple-targets` at prebuild. **The card fields must stay the same in the module, the widget and the server.**

### Before an iOS build

Neither app has been built for iOS yet. These are needed first, whatever this feature needs:

- `ios.bundleIdentifier` in each `app.json`
- `GoogleService-Info.plist` for each app
- An Apple Developer team, with App Groups not needed; `ios.appleTeamId` in each `app.json` (`@bacons/apple-targets` signs the extra targets with it)
- The APNs key set on the server (`APNS_KEY_PATH`, `APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_*_TOPIC` as `<bundle id>.voip`)
- `PUBLIC_BASE_URL`, so the card's button knows where to send its token

The Swift code hasn't been compiled yet: it needs a Mac or an EAS iOS build.
