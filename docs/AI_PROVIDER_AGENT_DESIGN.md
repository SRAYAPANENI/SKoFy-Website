# The provider's agent

Status: phase 1 built 2026-12-14 (migration 143), suggest-only. Hands-off,
quotes, results and Team Rez built 2026-12-14 (migration 145, §7–§11) — acting
alone is behind `PROVIDER_AGENT_AUTONOMY_ENABLED` (on for testing, off for
launch until the lawyer clears it). Same agent as
the customer's (docs/AI_CUSTOMER_AGENT_DESIGN.md): called **Rez** until the
provider renames it, same model wrapper (`app/agents/model.py`), same decision
log (`agent_decisions`, `agent_name = 'provider_agent'`).

## 1. What it's for

A provider's day is spent on the road and on jobs, not in the app. Work goes
to whoever answers first, so a busy provider loses jobs while they're working.
The agent watches for them and gets things ready; the provider decides with
one tap.

It does four things in phase 1:

| | What it does | Who acts |
|---|---|---|
| **Job picks** | Looks at each new job that reaches them, checks it against their own rules, and says "worth applying" (with why, and a short note to the customer it wrote) or stays quiet | The provider taps *Apply with this note* (and can edit the note) |
| **Direct requests** | When a customer asks them directly (or books them again), says whether it fits their day and rules, and why | The provider taps *Accept* or *Decline* |
| **Reply drafts** | When a customer writes in a job's chat, drafts a reply from the job's facts and the provider's own notes | The provider taps the draft to put it in the box, edits, sends |
| **Your day** | Today's and tomorrow's jobs in order, the drive between them, when to leave, and which ones are too tight to make | Read only |

## 2. Rules the code keeps (the model never decides these)

- **Off unless they turn it on.** Settings: on/off, the name, things they want
  or won't do (in their own words, ≤ 500 chars), how far (km, default their
  preferred radius), least notice (hours), which of their skills it watches
  (empty = all), notes for replies (≤ 500 chars: tools they bring, parking,
  how they work).
- **Their controls** (migration 144, 2026-12-14), like the customer's agent:
  - *Find jobs for you* and *Draft chat replies*, each on or off under the
    main switch (`picks_on`, `drafts_on`). *Your day* is always there.
  - *Quiet hours* (Off, 9pm–7am, 10pm–7am, 11pm–8am, in their own time zone,
    `app/domain/agent_quiet.py` shared with the customer's agent): a pick
    found then is kept with `tell_at` instead of pushed; the sweep
    `provider_agent_tasks.tell_held_picks` (every 5 min) sends one push per
    provider when the quiet ends — the pick itself, or "While you were off:
    Rez found 3 jobs" to the Picks tab (`agent_picks`) — only for picks still
    open. The direct request's own push is never held.
  - *Pause for today* on the Rez card (`PUT /providers/me/agent/pause`,
    until their midnight, at most 36 h ahead; null resumes): no looks, no
    drafts meanwhile; picks already found stay.
  - The switches and quiet hours save as they're tapped
    (`PUT /providers/me/agent/controls`, only what's given changes), apart
    from the settings form and its Save; the form keeps unsaved edits when
    they do. An older app that leaves them out of a settings save keeps them.
  - Switched off or paused since: a held push is dropped, not sent later.
- **Code filters first, the model second.** A job is skipped by code — no
  model call — when it's for a skill they don't want watched, further than
  their distance, sooner than their notice, or can't be fitted around a job
  they're already hired for (`app/domain/booking_clash.py`: the very rule
  hiring them would be refused by). Before those, every check applying itself
  makes (`JobService.apply_blocker`, sharing `_checks_before_applying` with
  `_apply`: verified skills, identity, paused, payouts/background/licence,
  it reached them, already applied, vehicle, rate card, buying) — Rez never
  suggests a job the Apply button would refuse. Only what passes goes to the model, which
  reads their wishes and the job's words. A direct request the code rules out
  is still told to them, with the reason — they have to answer it — and that
  costs no model call (kept with `model = 'rules'`, not counted in the cap).
- **No prices.** Applying never proposes a fee (the price is set after the
  inspection, MONEY_RULES_DESIGN.md). A note with an amount, a phone number,
  an email, or a way to pay outside the app is dropped (`app/domain/off_app.py`,
  plus a currency check) — the pick still shows, without a note.
- **A cap on model calls** per provider per rolling 24 hours (`PROVIDER_AGENT_DAILY_LOOKS`,
  default 60; reply drafts `PROVIDER_AGENT_DAILY_DRAFTS`, default 100). Past
  it, picks wait for the provider to look themselves.
- **Suggest only.** Nothing is sent without the provider's tap. A note or a
  reply the provider sends is theirs — they read and could change it.
- **Never** applies, accepts, declines, quotes, starts or completes a job by
  itself in phase 1; never reads or asks for a job's codes; never rates.

## 3. How it runs

- `DistributionAgent.distribute` / `distribute_remote` and a direct request
  (`JobService._advance_or_broadcast`, `create_job`) queue
  `provider_agent_tasks.look_for_providers(job_id, provider_ids)` on its own
  `provider_agent` queue (worker `celery_provider_agent`, so a busy area's
  looks never hold up the customer's agent on `ai_now`). It keeps only
  providers whose agent is on and fans out one `look_one` task each.
- One look: facts → code filters → model (`PICK_PROMPT`) → checked answer →
  `provider_agent_picks` row (one per job and provider) → a push only when it
  adds something: "Rez found a job that fits", or for a direct request (which
  already pushed) only when Rez has a concern ("this direct request may not
  suit you").
- **Catching up (2026-12-14).** A job is looked at as it reaches them, so one
  that came while Rez was off, picks were off, it was paused or they were
  offline would never be. Turning Rez on, picks on, resuming, saving the
  settings (a wider distance, more skills) or going online queues
  `catch_up_looks(provider_id)`: the open jobs in their feed or asked of them
  directly in the last 3 days (`CATCH_UP_WITHIN`), not started, not applied
  to, with no pick yet — newest first, at most 15 (`CATCH_UP_MAX`) — each
  gets an ordinary `look_one`, so every check and the daily look cap apply.
  A job added to their feed late (`DistributionAgent.catch_up`: came online,
  into range, passed a skill) is looked at too, and reaches their team's Rez
  if it's the first to reach the team. A pause that simply runs out at
  midnight doesn't catch up.
- When the customer edits an open job, picks nobody acted on are removed and
  those providers' agents look again (`forget_unacted`); applied or declined
  ones stay.
- A direct request that moves on (declined, skipped by the customer, timed
  out) leaves the provider's list in the same commit (`_advance_or_broadcast`):
  declined is kept as declined; skipped or timed out is forgotten, so if the
  job later reaches them as an ordinary one Rez looks again. The list and the
  job page show a direct pick only while the request is still theirs.
- A pick closes when they apply, dismiss it, or the job is no longer open
  (the list hides those; they're kept as history).
- A customer's chat message to the provider queues
  `provider_agent_tasks.draft_reply(job_id, message_id)` (on `ai_now`: one
  quick call). Only on the provider's own jobs, never a business's job (the
  business's words aren't theirs to draft). The draft is kept per
  message (`provider_agent_drafts`) and sent to the open chat over the socket
  (`agent_draft`). Only the latest unanswered customer message gets one; it
  goes as soon as anyone writes after it. "Use" puts it in the box.
- *Your day* is code only (`app/domain/provider_day.py`): jobs in time order,
  the drive from the last stop (booking_clash's estimate, the apps' own:
  straight line × 1.35 at 22 km/h, plus 10 min to park), "leave by", and a
  *tight* flag when the gap is shorter than the drive. Online sessions have no
  drive. The app sends the start of the provider's own day with its offset.
- A look is queued 10 s after the job reaches them (`LOOK_DELAY_SECONDS`), so
  the job is committed before it's read. Applying or declining any way closes
  the pick (`JobService._close_agent_pick`).

## 4. Where the provider sees it

- **Rez screen** (`app/agent.tsx` in the provider app): the agent card with
  Turn on / Turn off, *Picks* (apply / not for me), *Your day*, *Settings*.
- **Home**: a round Rez button floating just above the rates button
  (`RezFab`, `components/agent/agent-home-card.tsx`). Rez's face is the
  customer agent's animated robot (`components/agent/agent-orb.tsx`, a copy of
  the customer app's — keep the two alike): it blinks, scans with pulse rings
  while about to act (a queued pick), glows green with jobs waiting, greys out
  off or paused. It's on everything Rez says or does: the button, both heroes,
  picks, Results, the job page, chat drafts and messages it sent, the apply
  note, the report and the quote.
  When it first shows and whenever they switch between Myself and the
  business view, it bounces and opens into "Your Rez" / "Team Rez" for a
  moment, then folds back; Team Rez also wears a small team mark. Dark with
  a bright face when on, white with a grey one when off (a tap offers Turn on), a small pause mark
  when paused for today, a yellow count when picks are waiting. In the
  business view the same button opens Team Rez (shown to the owner while
  it's off, to set it up). It used to be a card above the jobs (2026-12-14:
  moved, it pushed the list down); the header has no room on a narrow phone.
- **Notification shade (Android)**: one quiet, ongoing line while Rez runs
  (`services/rezBoard.ts`), and one for Team Rez when they run a team's —
  like the customer's hiring agent. It says what Rez is doing: watching, the
  jobs it picked, or "about to act for you" with the system's countdown to
  `act_at` and a **Stop** button that works without opening the app. Gone
  while Rez is off, paused, its picks are off, or the provider is offline.
  Redrawn from the server when home or a Rez screen comes into view, a Rez
  push arrives (pushes are data-only, so also in the background), Stop is
  pressed, or availability changes. A switch in Rez's settings hides it on
  that phone. iOS can't keep such a line: there the pushes and the Rez
  screen do it.
- **Saving settings**: like the customer app, one bar pinned at the bottom
  ("Your changes aren't saved yet · Undo · Save") the moment anything changes
  (`components/agent/save-dock.tsx`) — it saves every changed section (Rez's
  settings, then hands-off) and stops at the first refused. Team Rez's
  screen has the same bar for the owner. Switches, quiet hours and pause
  still save on tap. "Skills it watches" has a search box past 6 skills,
  chosen ones first, 12 shown until "Show all", and "Watch all".
- **Job details**: Rez's view of that job, and *Apply with this note*. Accepting
  a direct request this way hires them at once and opens the Service Room.
- **Chat**: the draft above the message box.
- **Customer app**: an applicant's note shows on their applicant card, with
  contact details hidden by the server (any note, not only the agent's: the
  plain application route took a message unchecked).

## 5. Added beyond the first ask (designed, not built in phase 1)

1. **Quote helper** — built, §8.
2. **Do it for me** — built, §7.
3. **Missed-work coach** — weekly: jobs they were sent but missed (unavailable,
   too far, slow to apply), and what would have caught them.
4. **Paperwork watch** — licence, insurance or ID close to expiry, payouts
   not set up: reminders before jobs are lost to it.
5. **Repeat customers** — when a regular's usual interval comes round, a draft
   "want me again?" message for the provider to send.
6. **Morning summary** — one push at the start of their day: the plan, and
   anything tight.

## 6. Open questions

- May the agent apply on its own (5.2) — and is an AI-written note on an
  application a disclosure issue? (LEGAL_QUESTIONS.md §20)
- For team members of a business: does the owner see or control their agent?
  Answered by §10: a team's jobs are Team Rez's (the business's agent); a
  member's own Rez works only their own jobs.

## 7. Hands-off: acting alone (built 2026-12-14, migration 145)

Behind `PROVIDER_AGENT_AUTONOMY_ENABLED` and the provider's own switch
(`provider_agent_settings.hands_off`). The code keeps every limit
(`app/domain/provider_agent_autonomy.py`); the model only judges fit and writes.

- **It waits, then acts.** A pick it may act on is saved `QUEUED` with
  `act_at = now + 2 min` (`UNDO`); the push says "in 2 min unless you stop
  it". Stop (`POST /providers/me/agent/picks/{job}/stop`) turns it back into
  an ordinary suggestion. Waiting first, not undoing after: a customer's agent
  may hire the moment an application lands.
- **The beat task** `act_on_due` (every minute) claims due picks with
  `FOR UPDATE SKIP LOCKED` and applies through `JobService.bid` — the same call
  and checks as a tap, with Rez's note. Refused: back to a suggestion, and the
  reason is pushed (`agent_pick`). Done: `agent_acted`; applying closes the
  pick as `APPLIED` (`JobService._close_agent_pick` / `_close_team_pick`, by
  hand or by Rez). Each due item is acted on alone: one's error never stops
  the rest.
- **What it may do alone** (`may_apply_alone`): apply for jobs that fit
  (`auto_apply`), up to `daily_applies` (1–30, a rolling 24 h); take a direct
  request (`auto_accept_direct`) only when nothing clashes — never in quiet
  hours, and never for a team. In quiet hours an application waits for the
  end of them + 2 min, so they can still stop it.
- **Routine replies** (`auto_reply`): the reply model also says whether a
  reply is routine (time, directions, what to bring); routine ones are sent,
  marked "Sam's Rez (AI)" to the customer and "Sent for you by …" to the
  provider. Anything else stays a draft. No prices or contact details, ever.
  A message the customer's own agent wrote is only ever drafted for: two AIs
  never talk to each other unattended (the customer's agent ignores AI
  messages too).

## 8. Quotes, counter-offers and the report (built 2026-12-14)

- **Quote.** A report with result `QUOTE` queues `draft_quote` (after the
  report is saved and the inspection completed). The model prices from the
  report, their own past prices for the skill (365 days) and what jobs come
  to within 40 km (`agent_quote_drafts`). It is sent alone only if hands-off
  is on, the amount is inside their `quote_min`–`quote_max`, and not above
  the local high × `HIGH_MARGIN`; then after 2 minutes, through
  `JobService.raise_invoice` — after checking their range again, in case
  they changed it in the window (no longer fits: kept for them, with why).
  Otherwise it's a draft that prefills the quote
  form, with why it waited. No range set: it always asks. Changing a queued
  quote in the form stops it (it's theirs to send), as the push promises. Their own quote
  marks Rez's `USED` (never sent twice); the customer saying the inspection
  isn't finished marks it `DISCARDED`, and the next report drafts afresh.
- **Counter-offers.** Accepted at or above max(quote × `counter_floor_percent`,
  `quote_min`); declined below it — the original quote stays on offer.
- **"Tidy with Rez"** on the report form: their rough notes written up (only
  what they wrote), returned to them — never sent by Rez.
- **The suggested range** (`GET …/hands-off` → `suggested`) comes from their
  own prices, else local ones. It is offered, never saved by itself.

## 9. Why applications worked or didn't (built 2026-12-14)

`GET /providers/me/agent/outcomes` (and `/businesses/me/agent/outcomes`):
the last 30 days of applications, each with what happened (hired, someone
else hired, turned down, withdrawn, nobody hired, waiting), whether Rez
suggested or sent it and why, and — when someone else was hired — where they
were ahead on what the customer saw: applied sooner, lower visiting fee or
price, higher rating, many more jobs, a note, closer, a profile photo. Only
the direction, never the other provider's figures
(`app/domain/agent_outcomes.py`). A quote turned down above the local range
is said too. Reasons that come up twice or more become tips. The app's
Results tab shows it.

## 10. Team Rez — a business's agent (built 2026-12-14)

Behind `BUSINESS_ACCOUNTS_ENABLED` and `PROVIDER_AGENT_ENABLED`.
`business_agent_settings` (one per business), `business_agent_picks`.

- The owner turns it on and sets it up; the owner and dispatchers use it.
  Members never do.
- When a job reaches the team (`TeamJobAlerts.tell` → `queue_team_looks`),
  it finds the active member verified for the skill whom every apply check
  allows (`JobService.apply_blocker(job, member, business)`, up to 6 tried),
  **sharing the work fairly** (2026-12-15, `BusinessAgentRepository.candidates`):
  fewest of the team's jobs lately first — its jobs assigned to them in the last
  7 days plus its applications naming them still open — with every 10 km away
  (`FAIR_KM_PER_JOB`) counting like one more job, so nobody is sent across town
  to even it out (a member whose whereabouts aren't known comes last for work
  at a place); then the better rated. Then it asks the model whether the job
  fits the team's wishes. Nobody
  could: a rules skip, no model call. The pick names the member ("Sam is free
  then, 3 km away"); a dispatcher applies (`BusinessJobService.apply`) or
  swaps the member.
- Hands-off works the same as §7, for the team (`apply_for_business`), told
  to the owner and dispatchers. If the member it chose can't be named when
  the window passes (booked meanwhile, applied for themselves), it names the
  next fair choice (up to 3 tried, `NAME_ANOTHER_TRIES`) and says who; the
  note goes along only if it doesn't name the first, and the reason kept on
  the pick (now the new member's) names only them — deleting an account
  clears reasons by the pick's worker. Only then "Team Rez
  couldn't apply". **Never a direct request** — those are the
  person's.
- On a team's job, quotes, counters and replies use the team's settings and
  are marked "ABC Plumbing's Rez (AI)".
- **Who goes (swaps, `business_agent_swaps`, one row per job).** For a hired
  team job that hasn't started, the member named on it may no longer be able
  to go: left the team, leaving before it, outside their hours, no longer
  verified, paused past its start, or booked elsewhere then
  (`JobService.assignee_cant`). A beat sweep every 15 minutes looks 7 days
  ahead, and a member leaving checks their jobs at once. Team Rez tries the
  other members with the same checks a dispatcher's reassign runs
  (`teammate_blocker`, rolled back — it changes nothing) and says "Send Ana
  instead of Sam?". A dispatcher taps Send or Leave it; with hands-off on it
  swaps after the 2-minute stop window via `reassign_for_business`, which
  tells the new member and the customer. Nobody free: it says so and the
  dispatcher chooses. A row only stays live while the job is still ACCEPTED,
  the same member is on it and nobody has set off. If the member can go
  after all (unpaused, the other booking gone), the suggestion closes; a
  queued swap re-checks before acting ("No swap needed"). A swap that fails
  when due looks again (someone else, or nobody). A job handed back to the
  owner when its member left is worded "Send Ana?" — the owner only holds it.
- **Team quote range.** A team's suggested range (shown in Use recommended
  and the hands-off form) comes from the team's own completed jobs, else
  local prices near the owner for their profession. Rez's quote drafts on a
  team job price from the team's past jobs, not the member's.
- **The owner: one agent per job (2026-12-15).** An owner has no work hours,
  so both hats are always theirs, and both agents used to look at every job
  reaching them — their Rez applying as them while Team Rez applied as the
  business naming someone else (competing with their own business), or both
  naming them. Now, while their business is APPROVED and its Team Rez is on,
  their own Rez leaves the jobs reaching them to Team Rez (`look` returns
  "team"; a pick queued before is dropped when its window passes) and keeps
  to requests sent to them by name. They can still apply as themselves by
  hand — and then Team Rez stays out of that job (`owner_applied_self`, at
  its look and again when its window passes), so the team never applies
  against them. Their Rez screen says so (`OwnerRezAndTeam`, from the settings'
  `team_takes`). Turning Team Rez on looks at the jobs that reached the team
  in the last 3 days with no team pick or application (`team_catch_up_looks`,
  as §3's catch-up) — nobody else would; turning it off has the owner's own
  Rez look at the jobs reaching them again. Pushes about a team's job say
  "Team Rez", as its screens do. A team job's quote push opens the Service
  Room for the member doing it; the owner or a dispatcher who taps it lands
  on the job's page (the room sends anyone else there).
- **Their own Rez and Team Rez never share a job.** The job's own work time
  picks the side (EMPLOYER_PARTNERS_DESIGN.md): inside a member's agreed
  hours it goes through the business — Team Rez may name them, their own Rez
  is refused by the same apply check (`ensure_may_take_for_self`); at any
  other time it's theirs — their own Rez may act, and naming them for the
  business is refused (`ensure_worker`). Requests sent to them by name are
  always theirs; customers they served for the business stay the
  business's for a year. Both screens say so in a collapsible card
  (`components/agent/rez-and-team.tsx`): a member's Rez screen names the
  business and their hours; Team Rez's screen explains it for the owner.
  Hands-off's form opens with "How it works" (suggest-only vs act, told
  first, 2 minutes to stop).

## 11. "Use recommended" (built 2026-12-14)

For providers (and owners) who won't set everything: one tap opens a review
sheet with the whole set-up filled in — Rez on, picks and drafts on, quiet
hours 10pm–7am, least notice 2 h, and hands-off (when offered) with applying
and direct requests on, 10 a day, the quote range from their own or local
prices (left empty if there aren't enough — then it always asks), counter
floor 90%. Every line can be changed on the sheet; nothing is saved until
Save. The customer app has the same (AI_CUSTOMER_AGENT_DESIGN.md §22).

## 12. Team Rez builds the team (built 2026-12-21, migrations 152–153)

Two things waited on the owner every time: someone asking to join
(BUSINESS_DISCOVERY_DESIGN.md §2) and a member asking for other hours
(EMPLOYER_PARTNERS_DESIGN.md §2). Team Rez now checks both against what the
owner said is fine, and can accept what fits.

**Fixed rules decide, never a model.** Nobody is scored, ranked or compared
(`app/domain/team_hiring.py`). **It never declines anyone**: whoever doesn't fit
waits for the owner, with every reason ("Rated 4.2. You asked for 4.5.").

| | Asking to join | A member's new hours |
|---|---|---|
| The owner sets | trades (a verified skill in one), lowest rating (4.5), jobs done (5), days and times that work, least hours a week (20) | the same days, times and least hours |
| Always asked | ID verified, background check clear (so accepting never starts a paid one), not paused, no no-shows or late cancels in 90 days, on no other team | not leaving; no booked job in the way |
| Window to stop it | 1 hour; one that would end between 9pm and 9am ends at 9am, in the time zone of the owner's hours | 10 minutes |
| Limit | 2 people in 30 days | none |

- **Four switches, all off to begin with**: check each kind, and accept each
  kind alone. Accepting alone also needs `PROVIDER_AGENT_AUTONOMY_ENABLED`, and
  doesn't depend on the Hands-off switch, which is about jobs. All of it only
  while Team Rez is on. "Use recommended" (§11) turns on checking, never
  accepting alone.
- **Only the owner** is told, sees it and stops it, as only they can answer.
- One notification, not two: what the rules say is added to the push about the
  request itself (`TeamHiring.line_for`). A sweep every 15 minutes, and one when
  the owner saves, looks again at what's waiting (a check cleared, a rating
  rose) and tells the owner only about what newly fits.
- **Accepting** (`team_hiring_act`, every minute) looks at everything afresh,
  then calls `BusinessTeamService.answer_hours`, the owner's own Accept, so all
  its checks run. The row, the business's rules and the member's offer are
  locked until it's saved, so it happens once, for the offer that was looked
  at, within the limit. Sending other hours is a new offer, looked at afresh.
  Stopped or refused, it's the owner's (`LEFT`) and never retried.
- **The owner's own answer stands** (migration 153,
  `business_members.owner_answered_at`): once they've declined or removed
  someone, offered other hours or pressed Stop, what that person sends next is
  the owner's to decide. For joining, however long ago; for hours, 30 days.
  Agreeing, or the owner inviting them, clears it.
- Switched off (the owner's switch, Team Rez, or the flag for everyone),
  anything counting down goes back to a suggestion; on again, it gets a whole
  new window. At the month's limit, the request says so.
- Hours sent back on the owner's own invite are left alone: they chose that person.
- Hours in different time zones are compared as real moments, this week and
  half a year on (clock changes).
- Data: `business_agent_hiring` (the rules), `business_agent_answers` (what the
  rules said and what was done, one per offer, kept as history).
- App: Team Rez → Settings → "Building your team"; the answer and Stop on the
  request's page and on the Business team list.

Not built: Team Rez inviting people itself, or going back and forth on hours.
Before launch: LEGAL_QUESTIONS.md §21.
