# Job Shapes — supporting any situation without naming it

**Status:** phases 1–3 built 2026-10-09 (see §8) · **Owner:** founder · **Implements:** ROADMAP item 7 (breadth at launch)

## 1. Problem

Dodorez launches with a mix of categories (in person, errands, online). New situations keep appearing — a pet staying at the provider's home, house-sitting, a car left at a garage, weekly tutoring — and there will be many nobody has thought of yet.

Today the app knows three hard-coded situations:

| Today | Field | Assumption baked in |
|---|---|---|
| Work at the customer's address | `job_type = STANDARD`, `service_mode = ON_SITE` | The provider travels to the customer |
| Pickup and drop-off | `job_type = PICKUP_DROPOFF` | Something moves A → B |
| Online | `service_mode = REMOTE` | Nobody travels |

Each one is handled by `if job_type == ...` checks spread through `job_service.py` and `job_repo.py` (33 occurrences). Adding a situation means adding more of them, and the AI assistant refuses anything outside the skills catalogue ("Dodorez is a home services platform…").

**Goal:** a new situation should need *no new code* in the common case — only data (a skill, a rate) — while still getting the right matching, pricing and protections.

## 2. Core idea: describe the *shape* of a job, not its name

Every job is described by a small, fixed set of answers. The AI fills them in from the customer's own words; the server validates them; everything else (matching, pricing, protections, app screens) is derived from them.

```
JobShape
  venue         CUSTOMER_PLACE | PROVIDER_PLACE | ROUTE | ONLINE
  timing        ONCE | WINDOW | STAY | RECURRING
  custody       NONE | ITEM | LIVING_BEING | HOME
  pricing_unit  VISIT | HOUR | DAY | NIGHT | ITEM | FIXED | QUOTE | TRIP   (TRIP: a route only —
                base fare + per mile, MONEY_RULES_DESIGN.md §16)
  starts_at     datetime | null          (null = as soon as possible)
  ends_at       datetime | null          (required for WINDOW / STAY)
  recurrence    rule | null              (required for RECURRING, e.g. weekly on Mon/Thu)
  requirements  list[str]                free-form needs: "fenced yard", "speaks Spanish", "has a van"
  details       dict[str, str]           situation-specific answers the AI collected
```

*Who travels* is not stored — it is derived from `venue` (one source of truth):

| venue | Who travels |
|---|---|
| CUSTOMER_PLACE | Provider |
| PROVIDER_PLACE | Customer |
| ROUTE | Provider, carrying something |
| ONLINE | Nobody |

### Examples (none of these need a named feature)

| Customer says | venue | timing | custody | pricing |
|---|---|---|---|---|
| "My sink is leaking" | CUSTOMER_PLACE | ONCE | NONE | QUOTE |
| "Keep my dog at your place Fri–Mon" | PROVIDER_PLACE | STAY | LIVING_BEING | NIGHT |
| "Watch my house while I travel" | CUSTOMER_PLACE | STAY | HOME | DAY |
| "My car makes a noise" | PROVIDER_PLACE | ONCE | ITEM | QUOTE |
| "Walk my dog every weekday" | CUSTOMER_PLACE | RECURRING | LIVING_BEING | VISIT |
| "Pick up my parcel and bring it home" | ROUTE | ONCE | ITEM | TRIP |
| "Tutor my son weekly, online" | ONLINE | RECURRING | NONE | HOUR |
| "Fix my website" | ONLINE | ONCE | NONE | FIXED |

### Mapping from today's fields (no data loss)

| job_type | service_mode | → venue |
|---|---|---|
| STANDARD | ON_SITE | CUSTOMER_PLACE |
| PICKUP_DROPOFF | ON_SITE | ROUTE |
| any | REMOTE | ONLINE |

Existing jobs backfill to `timing = ONCE`, `custody = NONE`, `pricing_unit = QUOTE` — exactly today's behaviour.

## 3. Protections come from the shape, not the category

A single **policy** turns a shape into the ordered steps a job goes through and the trust bar a provider must meet. This is the part that makes unforeseen situations safe: a job nobody planned for still gets the right protections because its shape is known.

```
policy_for(shape) -> JobProtocol
  steps:          ordered list of Step
  provider_bar:   minimum checks the provider must have passed
  release_rule:   when escrowed money is released
```

| Shape condition | Steps / rules added |
|---|---|
| venue = CUSTOMER_PLACE | `TRACK_EN_ROUTE` → `ARRIVAL_CODE` (customer's code + provider GPS at the job address) |
| venue = PROVIDER_PLACE | `CHECK_IN_CODE` (provider's code + customer GPS at the provider's address) — tracking is not needed, the customer travels |
| venue = ROUTE | `PICKUP_PROOF` (geofenced photo, as today) → `TRACK_EN_ROUTE`; when the item is in custody, `HANDBACK_CODE` at drop-off (the pickup proof already serves as the hand-over) |
| venue = ONLINE | Nothing before the price — quoted from the description, as today. A deliver → customer-approves step is a **pending decision** (§9) |
| pricing_unit = QUOTE | `INSPECT` (paid inspection, only when there's something physical to see) → `QUOTE` (invoice the customer accepts and pays into escrow) |
| any other pricing unit | `PAY_UPFRONT` — the price is known at booking (per night, fixed…) and paid into escrow |
| custody ≠ NONE | `HANDOVER_PHOTOS` at hand-over, `HANDBACK_CODE` at return |
| custody ∈ {LIVING_BEING, HOME} | `PERIODIC_UPDATES` (photo/check-in at a set interval); provider_bar requires identity **and** background check |
| timing = STAY / WINDOW | release_rule = after hand-back / end of window |
| timing = ONCE | release_rule = on completion (as today) |
| always | `COMPLETE` → `RATE_BOTH_WAYS` |

The policy is a **pure function** (no database, no I/O): easy to test exhaustively and to reason about.

### 3a. On-site steps wait for the arrival (built 2026-11-19)

Anything done **at a place** waits for "I'm here" recorded **at that place** —
checked within `JOB_START_MAX_DISTANCE_KM` (500 m; 150 m where it starts a
charged waiting clock). Before it, nothing there may happen or be revealed.
Server: `require_arrival` (`app/services/job_steps/geofence.py`), error
`ARRIVE_FIRST`; the provider app shows each step locked with what to tap.

| Shape | Waits for "I'm here" (arrived_at) | Waits for "I'm at the drop-off" (dropoff_arrived_at) |
|---|---|---|
| Route, from a store | the store's pickup code (not even sent before — `pickup_details_for`), the photo, confirming | — |
| Route, from a person | the photo, confirming, refusing the item | — |
| Route, the hand-over | — | the drop-off photo, then the drop-off code on the customer's screen |
| At the customer's (quoted) | asking for the arrival code | — |
| At the customer's (care) | asking for the check-in code | — |

At the provider's own place there's no arrival: they're home; the customer
comes. A code on the customer's screen ("Your order is here", "Give this
code to your provider") must never be asked for from somewhere else —
that's what this closes. A new on-site step uses `require_arrival` too.

### 3b. A booked visit's trip opens 2 hours before it (built 2026-12-16)

The Service Room opens at the hire, whenever the visit is: chat, call,
details and cancel are there from the start. But setting off ("on the way")
and "I'm here" wait until **2 hours before the start time**. Otherwise a
provider could say "on the way" on Monday for Wednesday, which tells the
customer the wrong thing and starts the trip's clocks days early.

- **Held back:** visits at the customer's place with a start time. Server:
  `app/domain/slot_window.py`, checked in `start_navigation`, `mark_arrived`
  and `arrive_nobody_home`. A refusal has its own error code,
  `TRIP_NOT_OPEN`. The job sends `trip_opens_at` and
  `navigation_started_at`.
- **A long drive opens it sooner:** for a provider far from the job, it opens
  their drive time plus 30 minutes before the start, measured from their last
  location. Rez's "Leave by" (the start minus the drive) therefore always
  falls after the trip opens.
- **Once they've set off:** "I'm here" and the nobody-home arrival are never
  held back, even if they get there sooner than planned.
- **Not held back:**
  - urgent work with a deadline, since any time before the deadline is right;
  - the provider's own place, online work, and trips (A to B), which have
    their own steps;
  - the customer's code, because handing it over in person is the
    customer's own OK to start.
- **Coming earlier needs the other side's yes** (migration 149,
  `app/services/early_start_service.py`). The provider's word alone used to
  be enough ("Start early", `early=true`); that's gone, and the server
  ignores the flag.
  - Either of them asks for an earlier time: `POST /jobs/{id}/early-start`.
    The other accepts or keeps the booked time: `.../early-start/answer`.
  - Once accepted, `jobs.early_start_at` is the time the trip opens from
    (the same 2 hours / long-drive rule). `scheduled_at` doesn't change, so
    the no-show timer still counts from the booked time.
  - Only one ask is open per job. Asking again replaces your own; the other
    side's must be answered first. Each side can ask 5 times per job.
  - An ask nobody answers by the time it asked for lapses. Setting off
    closes an open ask.
  - Either of them can call an agreed time off until the provider sets off.
  - The provider can't ask for or accept a time that clashes with another
    of their bookings, drive between included (`booking_clash.clashes`).
  - It belongs to the provider who agreed it. When the hired provider
    changes (a teammate takes over, the job reopens), `JobRepository.transition`
    clears the time and cancels any open ask.
  - Once agreed, it's the time everything else uses: the busy and clash
    checks (`bookings_for_providers`, `available_providers_due_on_a_job`),
    Rez's "Your day" and its chat drafts for the provider, and the
    customer's Rez when it tells the provider when they're expected.
  - Every ask and answer is kept in `job_early_starts` (history, RESTRICT)
    for support.
  - Not for "Nobody will be home", because nobody is there to agree. The
    customer's agent never answers one: the customer has to be home.
  - Pushes: `early_start_asked`, `early_start_answered`,
    `early_start_cancelled`. The job sends `early_start` (the open ask or
    the agreed time), and the change stamp includes the asks, so both
    screens update within seconds.
- **In the apps:**
  - Provider: a "Booked for …" card stands in for Navigate, "I'm here" and
    the code, says when they open, and they open by themselves at that time
    (`services/slot-window.ts`,
    `components/service-room/booked-slot-card.tsx`). The card has "Ask to
    come earlier", the customer's ask with Accept / Keep booked time, and
    the agreed time with "Call it off".
  - Customer: the tracking screen's `components/early-start-card.tsx` does
    the same from their side ("Want them earlier? Ask Sam").

## 4. Architecture (SOLID)

### 4.1 Components

```
app/domain/job_shape.py        JobShape value object + enums + validation   (no dependencies)
app/domain/job_policy.py       policy_for(shape) -> JobProtocol              (pure)
app/services/job_steps/        StepHandler per step (handlers.py), JobFlow (flow.py),
                               the shared location check (geofence.py)
app/services/matching.py       MatchingStrategy per venue
app/services/job_capability.py JobCapabilities: is a shape runnable today (all steps have handlers
                               AND its venue has matching AND its timing is built — repeating jobs
                               are refused until series exist) — the one answer job creation and
                               the voice assistant both use
app/services/job_intake.py     checks the voice assistant's job summary before posting (pure)
app/repositories/job_step_event_repo.py   job_step_events audit trail
app/services/pricing.py        estimate(shape, rate_card) -> PriceEstimate  (pure, phase 4)
```

### 4.2 Principles applied

- **Single responsibility.** `JobShape` only describes; `job_policy` only decides steps; each `StepHandler` only performs one step (e.g. verifying an arrival code); `JobService` stops branching on job types and delegates.
- **Open/closed.** A new kind of protection is a new `StepHandler` plus one rule in the policy; a new way of matching is a new `MatchingStrategy`. Existing handlers and `JobService` don't change.
- **Liskov.** Every `MatchingStrategy` returns the same result type (ranked candidate providers) and every `StepHandler` honours the same contract (`can_perform`, `perform`), so callers never special-case an implementation.
- **Interface segregation.** Step handlers get only what they need (a narrow `JobStepContext`: job id, actor, location, payload) — not the whole `JobService`.
- **Dependency inversion.** `JobService` depends on the `MatchingStrategy` / `StepHandler` abstractions, chosen by a registry keyed on venue / step type; concrete classes depend on repositories through constructor injection (as the codebase already does).

### 4.3 Matching strategies (by venue)

| Strategy | Venue | How |
|---|---|---|
| `NearCustomerStrategy` | CUSTOMER_PLACE | Today's `DistributionAgent.distribute` (radius widening 5 → 25 km → city) |
| `NearProviderBaseStrategy` | PROVIDER_PLACE | **New.** Providers whose *base address* is within reach of the customer, who accept hosting, with capacity free across the dates |
| `RouteStrategy` | ROUTE | Today's pickup/drop-off distribution |
| `OnlineStrategy` | ONLINE | Today's `distribute_remote` |

All strategies also filter on `requirements` (matched against provider profile tags) and on the policy's `provider_bar`.

### 4.4 Pricing

`pricing_unit` × quantity derived from timing (nights between `starts_at` and `ends_at`, hours in a window, occurrences of a recurrence) × the provider's rate for that unit. `QUOTE` keeps today's inspection-fee → invoice flow. Providers get a small **rate card** (per visit / hour / day / night / item) instead of only `visiting_fee` and `hourly_rate`.

**Long stays and day prices** (built 2026-10-28, `best_price` in `app/domain/rate_card.py`):
- The rate card can also carry a **per week** and a **per month** price for each skill.
- A job is never priced per week. The customer picks dates, and each provider's total is the cheapest their prices allow:
  - **Stays:** 7 nights or days can be one week and 30 can be one month, mixed with the rest ("1 week × $250 + 3 nights × $40"). A stay rounds up to a week when that's cheaper.
  - **A few hours** can use the day price when it's cheaper (a day of daycare).
- **What applicants show:** each applicant shows the breakdown under their total.
- **Stay length:** stays of items can run 365 days; pets and homes stay at 90.

### 4.4a What's left in care, and what a host takes in

Built 2026-10-28 (`app/domain/care_sheet.py`, migration 087).

- **Care sheet** (`jobs.care_sheet`), asked when the customer picks "A pet" or "An item":
  - **Pets:** for each pet (up to 6) the kind, name, breed, size (dogs), age, vaccinated, spayed/neutered, and how they are with dogs, cats and children; food (who brings it — the owner, or the host — what and when); medicines; walks; notes; the vet; an emergency contact. Required: kind, name, a dog's size, the vaccination answer, who brings the food.
  - **Items:** what, how many (up to 50), the size (bag / box / car trunk / van), the value, whether it's fragile.
  - Optional on the server: the AI assistant and older apps send none, and providers see the assistant's free-form notes instead.
  - Applicants see everything except the vet and the emergency contact (`care_sheet_for`).
- **Host preferences** (`providers.hosting_prefs`):
  - **Customers can come** at all, with a limit on bookings at once.
  - **Pets:** which kinds, the biggest dog, pets at once, whether they provide food.
  - **Items:** items at once, the biggest size.
  - Limits count animals and items, not bookings: three dogs take three places, and pets and items each have their own limit (`host_refusal`).
  - **Finding the place** (`app/domain/host_place.py`, migration 122): the customer gets the host's address and pin once booked and paid, until check-in — or, with something in care, until it is handed back. Never the provider's live position. A business's member working at its owner's place gets it too. Moving it with paid visits ahead tells them. These jobs need a time. A push an hour before the drop-off/visit and the pick-up (`remind_host_visits`) opens it, with Get directions.
  - **Directions in the app, both ways** (2026-11-30): the customer's Get directions opens `navigate-to-host` (customer app) — map, road, ETA — the mirror of the provider's `navigate-to-site`. While it's open, only inside the `place_told` window, and only from 3 hours before the drop-off, visit or pick-up (`push_due`; looking at the way the day before shares nothing and the screen says when sharing starts), it shares their position and what's left of the trip over the job socket (`location` / `trip` from a customer, `app/api/v1/ws.py` → `HostTripService`, `app/domain/host_trip.py`). Kept in Redis for 5 minutes, never in the database. Who sees it: the provider doing the job and, on a business's job, its owner (it's their place, `HostingRepository.job_host`), not dispatchers. They get one "on the way" push (`customer_on_way`), a card in the care panel while it's live, and `customer-coming` (provider app), which polls `GET /jobs/{id}/customer-trip`. On arrival it sends one last "0 min left", so the provider sees "has arrived" for 10 minutes. It stops at arrival, check-in, hand-back or cancel. Call and Chat on the provider's map are only for the provider doing the job. The phone's maps app is still offered; that shares nothing.
  - **What a skill looks after** (2026-11-30, migration 128): `skills.cares_for` (LIVING_BEING / HOME / ITEM), set by profession (`app/domain/skill_care.py` PROFESSION_CARES, kept by the catalogue loader): pet boarding and sitting, doggy day care, horse boarding and farm sitting are a pet or animal; house sitting is the home; a storage host an item. Childcare isn't set. Posting such a skill doesn't ask "Leaving anything in their care?": the answer is shown, not asked. Skills naming different things narrow the choice to those. The server fills "Nothing" (older apps) with the skill's answer and refuses a different one (`fit_custody`, in `create_job` and voice intake).
  - **Hosting switch** (App Settings): off in either app, jobs at the provider's place can't be posted, by form, voice or regular visit (`AppConfigRepository.hosting_open`). Jobs already booked carry on.
  - Matching skips hosts whose preferences rule a job out. Hosts who haven't set hosting up are still asked to.
  - **A drop-off with no pick-up time** (a half-day priced per visit) holds its place for 12 hours (`host_place.held_until`, `NO_PICKUP_HOLD`, 2026-12-02). Counted as lasting no time, it never took a place, and a host could be booked past their limit.
  - **Only the hand-back ends a stay** (2026-12-02): the customer can't mark a job complete while something is still in the provider's care (`JobService._still_in_care`), and the tracking screen doesn't offer it. Completing it early hid where their pet was and paid out for a stay just begun (a real job, 2026-11-30). A delivery can still be marked received early.
  - Empty preferences mean the old behaviour: a host takes anything up to `host_capacity` (`effective_prefs`).
- **Not yet:** a house-sitting sheet ("My home": keys, alarm, plants, pets in the home, mail). The description covers it for now.

### 4.4b The US catalogue

Loaded 2026-10-28 by `scripts/load_catalogue_v2.py` from `data/catalogue/`:
- **Size:** 1,418 skills in 341 professions and 32 categories (`skills.category`, migration 089). Each skill's customer phrases are stored as its description, and the AI's skill matching reads them.
- **Kept skills:** a skill with the same name as before is kept and updated, so providers' skills and past jobs carry on.
- **Hidden skills:** India-era skills the catalogue doesn't have are hidden (`is_active = false`), never deleted. "Personal Errands" stays, because the Pickup & Delivery switch uses it.
- **Carried providers:** a provider verified in a hidden skill's profession got its catalogue profession's skills, verified (`PROFESSION_MAP`). Every provider was a test or demo account then.
- **The pickers** filter by category.
- **The voice assistant** is given profession names only, by category. The model describes the task, and the server matches it to a skill of that profession.

### 4.5 The skills catalogue grows from demand

1. The AI maps each request to existing skills when it can.
2. If nothing fits, the job is still posted as **General help** — matched on trust score and requirements only — **but only for low-risk shapes** (custody NONE or ITEM). Anything with LIVING_BEING or HOME custody needs a real skill.
3. Every unmatched request is logged (`unmatched_requests`: text, shape, count, city).
4. When a need repeats, the admin portal proposes a new skill; an admin approves it and the existing AI test generator builds its skill test.

### 4.6 Fixed boundaries (never accepted, whatever the shape)

**Decided:** illegal work; sexual/adult services; transporting people (ride-hailing — out of scope). Refused by the assistant (prompt + safety model). Server-side, every posted job must map to a skill in the catalogue, so anything with no profession can't be posted however the request is crafted — the catalogue itself is the enforced boundary.

**Pending (§9 #1):** care of people and licensed medical work. The live catalogue currently *includes* both — Caretaker (elder companion care, baby care, child supervision, post-hospitalization care) and Physiotherapist — so they are accepted today. Blocking them means removing/deactivating those professions, not a prompt change.

## 5. AI assistant changes

- Reword from "US home-services marketplace" to "skilled help, in person or online".
- The completion payload (`DONE:`) gains `shape`, `requirements`, `details`. The assistant asks shape questions **only when the answer isn't obvious** (e.g. "at your place or theirs?", "drop-off and pick-up dates?").
- Before posting, the assistant reads back a one-line summary derived from the shape ("Your dog stays at the sitter's home Fri 6pm – Mon 9am; you'll get daily photos") — this is the customer's confirmation step.
- The server **never trusts the AI's shape blindly**: it validates the enums and dates, recomputes the policy itself, and rejects contradictions (e.g. ONLINE + LIVING_BEING).

## 6. App changes

The server returns a job's protocol (`steps`, current step, `next_actions`). Both apps render **generic step components** — "show my code", "enter the customer's code", "take hand-over photos", "post an update", "approve delivered work" — instead of per-category screens. A new situation reuses existing components.

Provider app additions: base address, "I can host at my place" with capacity, rate card, requirement tags (e.g. "fenced yard", "has a van").

## 7. Data model changes

`jobs`: `venue`, `timing`, `custody`, `pricing_unit` (strings, like `job_type` today), `ends_at`, `recurrence` (JSONB), `requirements` (JSONB), `details` (JSONB), `series_id` (recurring jobs).
`providers`: `base_location` (geography), `base_address`, `hosts_at_base` (bool), `hosting_capacity` (int), `tags` (JSONB).
`provider_rates`: provider × pricing_unit → amount.
`job_step_events`: job × step × actor × time × evidence (photos, codes verified) — the audit trail every step writes.
`unmatched_requests`.

`job_type` and `service_mode` stay during migration and are kept in sync; they are removed only after every reader uses the shape.

Recurring jobs: a `series` row plus one ordinary `Job` per occurrence, so every existing feature (payment, rating, disputes) works per occurrence unchanged.

## 8. Delivery plan

Each phase ships with tests, keeps today's behaviour for existing jobs, and updates `IMPLEMENTATION_STATUS.md`.

| Phase | Scope | Behaviour change |
|---|---|---|
| **1 · Foundation** ✅ | `JobShape` + `policy_for` + migration 045 with backfill; `create_job` stores the shape; responses return `shape` + `steps`; policy covers today's in-person and pickup flows, proven by parity tests | None |
| **2 · Step engine** ✅ | `StepHandler`s for today's steps; `JobFlow` enforces step order and refuses shapes whose steps aren't built; `JobService` delegates (no job-type branching left); `MatchingStrategy` per venue; one shared location check; `job_step_events` audit (migration 046) | None — online jobs keep today's quote flow; arrival-code/inspection/pickup actions on a job that doesn't have that step are now refused (apps never call them) |
| **3 · AI shapes** ✅ | Prompt widened ("in person or online"); `DONE:` carries shape/requirements/details; server checks it (`app/services/job_intake.py`) and has the assistant follow up in the customer's language when it's incomplete or not runnable yet; `UNAVAILABLE:` marker; demand log (`unmatched_requests`, migration 047); plain-language summary on the confirm card; customer app posts the shape, trusts the server's verdict (its stale 14-profession list removed) and hands pickups to the Pickup & Drop flow; 10 online professions / 50 skills added to the seed | Assistant takes online work and refuses gracefully what Dodorez can't run yet |
| **4 · Provider's place + stays** ✅ (2026-10-22, migration 075) | Base address, hosting, capacity, rate card (`app/domain/rate_card.py`, `RateCardService`); `HostMatching` (near the provider's base, hosts only); `PAY_UPFRONT` / check-in code / hand-over photos / periodic updates / hand-back code steps; per-hour/day/night pricing counted in the customer's time zone; cancel terms for bookings paid up front (`app/domain/upfront_terms.py`, MONEY_RULES_DESIGN.md §14). Apps: three plain questions when posting (where / how long / leaving anything), each applicant's total, Book and pay, the check-in and hand-back codes, photos and updates; provider Rates & hosting and a step-by-step care panel | Pet boarding, pet sitting, house-sitting, hourly help. One-off FIXED/VISIT/ITEM jobs from the AI still become quotes. A visit priced by a quote can't also leave something in care or be at the provider's place (`QUOTE_WITH_CARE` in `job_capability.py`) — the quote and care steps aren't joined up, so that work is booked for a set time instead |
| **5 · Recurring** ✅ (as a series of visits — MONEY_RULES_DESIGN.md §13) | Series + occurrences; recurring pricing | Weekly tutoring, dog walking |
| **6 · Catalogue growth** | Admin review of unmatched requests → new skills + generated tests | Catalogue follows demand |
| **7 · Apps** | Generic step components in both apps driven by the server's protocol | New situations need no app release |

## 9. Decisions needed from founders/partners

1. **Care of people and licensed medical work**: the catalogue has Caretaker (elder/child care, post-hospital care) and Physiotherapist today, so they're accepted. Childcare, elder care and physiotherapy are licensed in many US states — recommendation: deactivate those skills for launch, revisit with legal advice.
2. **Stays:** deposit at booking vs. full amount in escrow; cancellation rules for multi-day bookings.
3. **Periodic updates:** default interval for living beings / homes (proposal: every 24 h, at least one photo).
4. **General help:** allowed for low-risk shapes at launch, or only catalogue skills?
5. **Insurance** for custody jobs (pets, homes, vehicles) before launch.
6. **Online work: deliver → approve?** Today an online job is quoted, paid and completed like any other. Option: the provider submits the work and the customer approves it before payment is released (Upwork/Fiverr style).
