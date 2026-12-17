# Business providers: companies with staff, alongside individuals

**Status:** built 2026-10-23 (migrations 077–080). Being switched on before
the lawyer's review (owner's decision, 2026-10-23). The lawyer's answers to
[LEGAL_QUESTIONS.md](LEGAL_QUESTIONS.md) §1 and §11 are pending and will be
applied when they come. `BUSINESS_ACCOUNTS_ENABLED=false` switches it off
again, and with it off nothing changes for anyone. Smoke-tested against a copy of the real database
(`scripts/smoke_business_providers.py`, 37 checks, rolled back).

**Not in this first version, on purpose:**
- **Calls.** The owner can't join or place a job's calls yet. The live job
  socket is strictly two-party and also carries call signalling.
- **Live chat for the owner.** The owner's job conversation view refreshes
  every few seconds rather than over the live socket.
- **Fixed fee plans for a business.** A business always pays Fair Cap.
- **Waiving the no-poaching rule.** A business can't waive it yet (§7).
- **Repeat bookings with a business.** These are refused for now, so a
  member can't take the business's customer on.
- **Direct requests.** These are always to a person, never to a business.
- **Business prices.** A business's prices (rate card, hosting, visiting fee)
  are its owner's. A business's work at "the provider's place" happens at the
  owner's place, and shares its capacity with the owner's own stays.

**Rules added on re-verification (2026-10-23):**
- **Licence:** a business needs an approved, in-date trade licence to be
  hired, as an individual does.
- **Background-check consent:** joining needs the member to authorise their
  background check (Fair Credit Reporting Act) unless they already have a
  clear one. This is recorded as `check_authorized_at`.
- **Renaming:** changing the name customers see after approval sends the
  business back for review.
- **Mid-job changes:** nobody is removed from a team, or leaves, while on the
  business's unfinished jobs.
- **Own team's jobs:** a business can't apply for a job its own team posted.
- **Paused members:** a paused member can't be given a job.

Today every provider is one person: an independent contractor with one login,
verified and paid as an individual (Stripe Connect `business_type="individual"`
in `PaymentService`). This adds **business providers**: a company such as "ABC
Plumbing LLC" that joins with its own staff. It keeps the C2C thesis in
[VISION.md](VISION.md). Individuals and businesses compete side by side, and
Dodorez still sets no prices.

## 1. The model

- **The business is the provider.** It applies, is hired, holds the reputation
  and is paid to its company bank account.
- **Team members do the work.** Each has their own login, ID check and
  background check, and a role:
  - owner: everything;
  - dispatcher: jobs and team, no money;
  - worker: only the jobs assigned to them, no money.
- **The customer sees** "ABC Plumbing · Mike is on the way", with business,
  licensed and insured badges.
- **One person, two hats** (decided 2026-10-23). A team member may also work
  on their own as an individual, if the business allows it. See §7.
- **Teams are of individual providers, never businesses** (decided
  2026-10-24), so there are no chains of businesses inside businesses.
  Someone who runs a business can't be invited to another one, or accept an
  invite. A member can't register a business while on a team, and is on one
  team at a time.
- **Leaving is on notice; the owner can't hold anyone** (decided 2026-10-24).
  A member asks to leave and goes `BUSINESS_LEAVE_NOTICE_DAYS` (7) days later,
  or sooner if the owner taps **Release now**. They can change their mind
  until then.
  - **During the notice:** they can only be given jobs that start before
    their last day.
  - **When they ask,** both sides are told how many of their team jobs fall
    after the leave date.
  - **On the leave date,** an hourly task (`finish_due_leaves`) completes the
    leave and turns their own jobs back on:
    - **A team job they're doing** (on their way or working) keeps them
      until it's done.
    - **One they haven't set off for** goes back to the owner, who gives it
      on (`JobService.hand_back_to_owner`). So no owner can hold someone by
      booking them past their notice.
    - **A disputed job** keeps nobody: Dodorez settles it without them.
  - **The owner removing someone** is still immediate.
  - **After leaving:** the 12-month no-poaching rule (§7) still applies.

## 2. US onboarding and verification

Dodorez never holds the tax number or owners' details: Stripe collects and
checks them, as it does for individuals today. Dodorez keeps the legal name,
the state and the insurance certificate.

| Check | How | Who reviews |
|---|---|---|
| Legal name, entity type, EIN, owners with 25% or more, representative | Stripe Connect onboarding with `business_type="company"` (KYB; the EIN is matched with the IRS) | Stripe |
| State registration | The Secretary of State record (manual lookup at first; a vendor such as Middesk later) | Portal |
| Trade licences | The existing per-skill licence review, held by the company | Portal |
| Insurance | Certificate of insurance upload: carrier, policy, limits, expiry. **At least $1M general liability** for work at a home or on site (decided 2026-10-23); not required for online-only work. Workers' comp where the state requires it for their staff | Portal |
| Each team member | ID verification and a background check (Checkr), as for individuals | Existing flows |

- **Insurance lapses** are handled by a daily task. It reminds the business
  30 days before expiry, and on expiry pauses it from new jobs until a new
  certificate is approved.
- **Tax forms:** the 1099-K goes to the company's EIN (Stripe files it).

## 3. Jobs: apply, hire, assign

- **Matching** reaches the business by its members' verified skills and
  locations, as it does for individuals (`DistributionAgent`). One business
  appears once per job, not once per member.
- **The team is told.** The first time a new job reaches anyone on the team,
  the owner and dispatchers get "A new job for your team" (`TeamJobAlerts`).
  It's sent once per job per business, and never for direct requests or the
  team's own jobs.
- **The business applies.** Rates and hosting work per business, as on the
  individual rate card ([JOB_SHAPE_DESIGN.md](JOB_SHAPE_DESIGN.md) phase 4).
- **Someone already booked** (2026-11-23, `booking_clash.py`): can't be named
  when applying, nor given a job, that overlaps one they're hired for — the
  team's or their own. Jobs at other times are fine. The picker marks them
  "Already booked then" (`GET /businesses/me/jobs/{id}/busy`), never with what.
  One job at a time, online work included: a session (a set time, with an end
  or by the hour) takes its own time, other online work until it's finished
  (or a day passes with no price agreed and paid);
  the same customer at the same address is one visit. A hire tells the other
  customers they're waiting on (their list shows "Booked on another job", Hire
  off: `ApplicantSummary.unavailable`) and asks the business for someone else.
- **Change person** (2026-11-23): the owner or a dispatcher can name another
  member on a waiting application (`POST /businesses/me/jobs/{id}/change-person`),
  with every check the first faced. The price stays; the customer's list updates
  at once and they're told. Atomic against a hire (`change_applicant`, and a
  hire checks the application still names who the customer saw). The board
  marks "Booked since" / "Left your team"; a hire refused for it tells the
  dispatchers (once in 10 min). At most 3 by choice per application
  (`BUSINESS_PERSON_CHANGES_MAX`, `person_changes`, migration 120), the number
  left shown; a change they have to make isn't counted. A hire carries who the
  customer saw (`HireRequest.provider_id`): anyone else is refused.
- **Withdrawing** (2026-11-05): the owner or a dispatcher can take back the
  business's application while the customer hasn't chosen (Team jobs →
  Withdraw). It's final, as for an individual: the business can't apply for
  that job again, naming anyone. A
  member can't withdraw an application their business made naming them.
  (2026-11-23) A withdrawn job leaves the business's lists and counts (job
  details still says the business withdrew), and the member it named stops
  seeing it as applied. Their response time (HCI) stays when they first
  responded: a distribution's `responded_at` is never moved by a later change. It leaves the customer's open applicants list at once
  (`applicants_changed` on `/ws/jobs/{id}`). A withdrawal and a hire at the
  same instant: exactly one happens (`settle_pending_application`), and the
  other is told why.
- **Assigning.** Once hired, an owner or dispatcher assigns a member who has
  the skill and a clear background check. That member does every step:
  - setting off, arrival, check-in and hand-back codes;
  - photos and updates;
  - completion.

  The step audit (`job_step_events`) records the member as the actor.
- **Reassigning** is allowed before the member sets off, for example if
  someone is sick. The customer is told who's coming instead.
  - **A stay at the owner's place** (2026-12-02, `in_care_at_business_place`)
    can also change hands while it's under way: nobody travels and the pet or
    item stays put, so a member off sick halfway through a week's boarding is
    replaced without ending it. The job stays in progress; the updates and the
    hand-back become the new member's, and the customer is told who's looking
    after it now. Same checks as any reassignment, made for now (their hours
    with the business, their leave date) rather than the long-past drop-off. After set-off,
  the existing cancel and no-show rules apply to the business: its owner or a
  dispatcher can give the job up (Team jobs → Give up) until the work starts;
  it counts for the **business** (`business_lapses`, migration 126), never for
  the member or whoever decided, whose own work a pause would stop. 3 in 30
  days, or one per active member if that's more, pause the business from
  applying — 24 hours the first time, then 3 days, then 7 (stepped up like a
  provider's, docs/MONEY_RULES_DESIGN.md §3); support can lift it. The member is told, and can't
  give it up themselves.
- **No-shows and lapses** count against the business, and against the member
  inside the business (§6). Since 2026-12-02 (migration 129) a member's
  no-show, lateness, backing out or fault found in a dispute on the business's
  job is recorded on the business too (`business_lapses.reason`, from
  `CancellationPolicy.record_lapse`) — before, only on the member, so a
  business whose people kept missing jobs was never paused. Together with jobs
  given up they pause it, at the same limit; the owner's notice and the portal
  say which each was.
- **The visiting fee a customer sees** for a business's applicant is the one
  the hire charges — its owner's (`ApplicantSummary.visiting_fee`,
  2026-12-02). The applicant's profile is its member's, and used to show the
  member's own fee and rates, which aren't what's paid; it now shows the
  business's fee and says the business sets the prices.
- **Reaching the team with trips** (2026-12-02): who a delivery reaches is
  checked against rate cards — buying for customers, a car-trunk or van size.
  For a team member their business's card (its owner's) counts too
  (`rate_holders_sql`, `can_carry_sql(via_business=True)`); it used to be only
  their own, so a member with no prices of their own never brought their team a
  buy-for-me or large trip. The vehicle is always the member's own. Their own
  feed still reads their own card, and a job reached only through the
  business's card isn't pushed to them when it's theirs (outside their hours).
- **Added work paid** on a business's job tells its owner and dispatchers, as a
  tip does: it's the business's money.
- **End-to-end checks:** `scripts/smoke_business_jobs.py` (a quoted job start
  to finish, hourly, online, and each way a job ends early),
  `scripts/smoke_business_delivery.py` (a trip bought with the member's own
  money and with the business's card, tips, added work) and
  `scripts/smoke_business_hosting.py` (stays at the owner's place), against a
  database built from the migrations, rolled back.

## 4. The owner's view, end to end

What the owner (and a dispatcher) can follow:

- **Jobs board:** every job and its stage (applied, hired, assigned, on the
  way, arrived, in progress, completed, disputed), and who's on it.
- **Job timeline:** each step with its time and evidence, from
  `job_step_events`. That covers:
  - set-off;
  - arrival with GPS;
  - codes;
  - inspection report and photos;
  - quote and payment;
  - hand-over and care updates;
  - completion and rating.
- **Not chosen (2026-12-14, migration 146):** applicants not hired hear it
  only once the job is over for good — never at the hire, because they stay
  in line if that hire falls through (they hear "You're back in the
  running" then). Over: another provider did it (completed or disputed:
  "Not chosen this time"), it was called off ("Job called off"), or it
  expired and stayed that way APPLICATION_ENDED_AFTER_EXPIRY_DAYS (7):
  "Job closed" — an expired job can still hire from its applicants, or be
  reposted with them (a repost clears who was told). A sweep every 15
  minutes marks `job_applications.outcome_told_at` (only the sweep that
  marks a row tells it, so nobody hears twice), told in the daytime where
  the job was (9am–8pm, like rating reminders; at night they wait unmarked).
  Every other application on an ended job (the one hired, withdrawn, let
  go) is marked quietly, so the partial index of unmarked rows stays small.
  Jobs over before the migration count as told. A business hears once for
  the team (owner and dispatchers), not the member it named; a provider who
  applied for themselves gets the same push. Never who was hired or the
  price. Wording: `app/domain/application_notices.py`.
- **Live location** of members on a job (§5), on one map of the whole team.
- **Chat and calls:** the owner can read and join a job's chat, and call the
  customer. The customer is told "ABC Plumbing's team can see this chat".
  Recorded calls follow [CALL_RECORDING_DESIGN.md](CALL_RECORDING_DESIGN.md)
  consent.
- **Alerts:**
  - a member late or not set off;
  - a customer not there;
  - a dispute or guarantee claim;
  - an update due on a pet in care;
  - insurance expiring.
- **Money:** earnings per job and per member, fees against the cap or the
  fixed plan, and payouts. Owner only.

**Where it shows in the provider app.** The business sits on the home screen,
not only under Profile; `hooks/use-my-business.ts` feeds all of it.
- **Owner or dispatcher of an approved business:** a **Myself | [business]**
  switch (`workspace-switch.tsx`), remembered between visits. The Team side
  swaps the job feed for `team-panel.tsx`:
  - open jobs, each with **Assign**;
  - jobs under way, with their stage;
  - shortcuts to Team jobs, Map and Business;
  - a warning if the team can't be hired.
- **Everyone else with a business tie** gets a one-line row
  (`business-home-card.tsx`):
  - **Owner, not yet approved:** what's still needed.
  - **Worker:** whose team they're on.
  - **Someone invited:** the invite.

Jobs the team can take carry a "For your team" badge in the feed. On job
details they show **Apply as [business]**, which opens Team jobs with that
job's member picker, beside **Apply for myself**. The personal button is
hidden for someone who takes jobs only through the business. A team-job
alert opens the same picker.

## 5. Live location: what's tracked, and when

The owner sees the same live location the customer already gets: the provider
app sends it (`PATCH /providers/me/location`) and it's relayed to the job's
screens.

| Rule | Why |
|---|---|
| **Only while on a job:** from "Set off" until arrival, and while a job is in progress away from home. Never off duty, never between jobs | Tracking employees off duty is a legal risk in several states, and it's the line workers accept |
| **Only for jobs the member travels to** (2026-11-23, `member_travels`): never online work or work at their own place, where they never set off. The map counts people, not jobs | The notice says "from when you set off" |
| **The app follows a trip only from set-off** (2026-11-23) — for individuals too: before it, the customer sees "Booked" and no position (`track_job` `set_off`). Two jobs under way: the one set off for last | Hired isn't on the way |
| **The map shows everyone working:** one pin per person (however many jobs), people too close gathered in a numbered bubble, those at one spot fanned out (`services/team-map.ts`); online or at their own place: listed, no location | A team can be any size |
| **Written notice and acknowledgement** when a member joins a team, and again if the rules change | New York requires written notice of electronic monitoring, acknowledged by the employee; Connecticut and Delaware require notice. Doing it everywhere is simplest |
| **Always visible to the worker:** "Sharing location with ABC Plumbing" shows while it's on (the trip notification names the customer and the business), and they can see what the owner sees | Trust, and California's notice-at-collection rules for employee data |
| **History kept as job evidence only:** the GPS points on steps (set-off, arrival, codes), not a breadcrumb trail of every minute | Collect the minimum. A full trail can be added if the lawyer is comfortable |
| **The individual hat isn't shared** (§7): a member's own jobs are never visible to the business | They aren't the business's work |

## 6. Reputation

- **The business has its own score** from its jobs, and that is what
  customers see first.
- **Each member has a personal score** from every job they did, in either
  hat. It stays theirs and goes with them if they leave (the portable-score
  thesis).
- **On the business profile,** customers see the team size, how long members
  have been there, and the share of members with clear checks. Members aren't
  ranked publicly.

## 7. One person, two hats (decided)

| | Working for the business | Working for themselves |
|---|---|---|
| Who's hired | The business | The person |
| Paid to | The company's Connect account | Their own individual Connect account |
| Reputation | The business's score and theirs | Theirs only |
| Insured badge | Yes, the business's insurance | Only with their own certificate |
| Background check | One check, reused | Same check |
| Visible to the business | Yes (§4) | No |

**Which hat, when (2026-11-05): agreed work hours.** The hat is picked by
the clock, never by a switch ([EMPLOYER_PARTNERS_DESIGN.md](EMPLOYER_PARTNERS_DESIGN.md)).
- **How the hours are agreed:** a member agrees days and hours with the
  business. The invite offers them, and the person accepts or sends their
  own back. Later changes need both sides.
- **Inside the hours:** a job whose work time falls there reaches the
  business, which applies and assigns.
- **Outside them:** it's the member's own.
- **What it replaced:** the earlier switches (the business's "all members",
  the per-member allowance and the member's "Myself" switch, migrations
  080–081). Migration 097 removed them.
- **Where it's checked:** when applying, at hire, and when the business
  hands a job on (`ensure_may_take_for_self`, `ensure_worker`).

**No poaching, whoever they work for (2026-10-24).** A person can be on one
team at a time, and can't register a business while on one. The 12-month
rule follows the **person doing the work**, not who they work for. Someone
who served a customer for ABC can't serve that customer for 12 months in any
of these ways:
- for themselves;
- through a business they start after leaving;
- through another team.

This is checked when a business applies, when it is hired, and when it hands
a job to another member (`BusinessHiring.ensure_not_poaching`). Serving the
same business's customers again is fine. The customer is always free to book
anyone else.
`scripts/smoke_member_own_work.py` was run against a copy of the database.

Guardrails:
1. **One calendar per person,** so no double-booking across both hats (the
   availability and no-show checks are per person).
2. **No poaching:** for 12 months a member can't take a private booking from a
   customer they served for the business, unless the business allows it. The
   same idea as the off-app rule (MONEY_RULES_DESIGN.md §10).
3. **The business decides** whether its members may work for themselves at
   all. That's between employer and employee.

### How a member works their own jobs

- **Outside their hours, their feed is their own:**
  - jobs come exactly as an individual's do;
  - they're matched, applied for, hired, run step by step and paid to them;
  - the business never sees them.
- **Inside their hours,** jobs come through the business, and the empty
  feed says so.
- **The Business screen** shows which hat is on right now, the agreed
  hours, and any change waiting.
- **The one shared thing is time:**
  - one calendar per person, so they can't be double-booked across the hats;
  - while they're booked on their own job, the business can't assign them
    over it.

**Data:** one login (`users`) can hold an individual provider profile and
memberships in businesses. Build this from the start; the second hat is
switched on with teams (§9, step 3).

## 8. Money

- **Charges and payouts:** the customer is charged as today, and payouts go to
  the business's Connect account. Stripe Connect is still to be enabled on
  the account.
- **Fees:** Fair Cap, or the fixed monthly plan (MONEY_RULES_DESIGN.md: for
  "businesses that know they'll hit the cap"). Each member has their own
  monthly cap for the work they do for the business, so the business's cap is
  one cap per member who earned (decided 2026-10-24, MONEY_RULES_DESIGN.md §1).
- **Tips** go to the business. Passing them on to the member is the
  business's duty under US tip law, and the terms must say so.
- **Chargebacks, the guarantee and recoveries** are taken from the
  business's payouts.
- **Background checks** (decided 2026-10-23). Dodorez orders every check, so
  there's one consistent process under the Fair Credit Reporting Act
  (disclosure, signed authorisation, adverse-action notices).
  - The first 3 member checks per business are free.
  - After that, the cost (about $30–$50) is deducted from the business's
    payouts, shown as "Background check — <name> — $35".
  - A failed check isn't charged.
  - A check belongs to the person, so it's reused across hats and businesses
    and nobody pays twice.
  - Individuals later: the same, deducted from their first payout.

## 9. Order

1. **Decisions and the lawyer:** §10, plus the business terms of service and
   the insurance minimums.
2. **Teams, as the first release** (decided 2026-10-23: a one-person company
   is just a team of one; a business without staff adds little over an
   individual). Built in this order:
   1. The business account: company onboarding and Stripe company payouts,
      licences, insurance, badges, and the portal review queue.
   2. Invites and roles, with an ID check and background check per member.
   3. Assigning and reassigning jobs.
   4. The owner's view and live location (§4–5).
   5. Two hats (§7).
3. **Polish:** business analytics, multiple locations, and a vendor for
   Secretary of State checks.

## 10. Architecture

Chosen so the existing system doesn't bend: a provider **is** a person
(`providers.id = users.id`), and every job step, location update, code,
payout, fee, lapse and score is keyed on that person. A business is added
*around* the person, never as a fake person.

| Concern | How |
|---|---|
| The company | New tables: `businesses` (the account, review status, Stripe company account, settings) and `business_documents` (insurance and licences, each reviewed, with expiry) |
| The team | `business_members`: a provider (person) in a business, with a role (owner, dispatcher or worker) and status. One active membership per person |
| Who does the work | Unchanged: `jobs.assigned_provider_id` is the person. Step handlers, tracking, codes and the step audit need no change |
| Business work | `jobs.business_id` (and on the application) marks a job done for a business. Two hats are separated by this column alone: the business sees only rows with its id |
| Money | One routing point, `payee_for(payment)`, which returns the Stripe account and the fee subject (business or person). `PaymentService` asks it instead of reading the provider's account in four places. The fee cap counts per fee subject |
| Stripe onboarding | One `ConnectGateway` for Express accounts, individual or company, used by both `PaymentService` (individuals) and `BusinessPayoutService` |
| Readiness | Pure `app/domain/business.py`: `readiness(business, documents, today)` returns ready or what's missing. Approved, Stripe complete, and in-date $1M general liability for on-site work |
| Review | The portal's Businesses page, behind the existing `providers.verify` permission |
| Switched off | `BUSINESS_ACCOUNTS_ENABLED` (off by default) until the lawyer confirms §11 of LEGAL_QUESTIONS.md |

Each step (§9) ships with its own migration, tests, and app and portal
screens.

## 11. Open decisions

1. ~~Teams first, or single-person businesses first?~~ **Decided: teams.**
2. ~~Insurance minimum.~~ **Decided: $1M general liability** for work at a
   home or on site; not required for online work (§2).
3. ~~Who pays for background checks?~~ **Decided: Dodorez orders, the
   business pays from its earnings** (§8).
4. Whether the owner can read the job chat by default, or only when a
   member asks for help. *Suggested: by default, with the customer told.*
5. ~~A member buying a customer's shopping on the business's job — who's
   paid back?~~ **Decided 2026-11-15: whoever paid.** At pickup the member
   says "my own money" (paid back to them, with the shopping fee, in their
   own earnings — they need their own payouts) or "the business's card" (to
   the business). The fare stays the business's. Whether the business buys
   for customers at all is the owner's rate card (`TRIP_BUY`). Given to
   another member before buying (reassigned, or handed back when someone
   leaves): the customer's shopping hold moves with the job
   (`move_open_business_payments`), so it isn't refunded or placed again.
   After buying it can't change hands (they've set off). Details:
   MONEY_RULES_DESIGN.md §16, "Once the shopping is bought".

## 12. Closing a business (2026-10-25)

The owner closes it in the provider app: Business → **Close business**.

- **Blocked while anything is open,** each reason shown:
  - a team job not finished;
  - a dispute;
  - money held;
  - an open guarantee claim;
  - money owed to Dodorez (recoveries, background-check charges);
  - a member's background check still running (it would be charged to the business).
- **Confirming:** the owner types the business's name.
- **Then, at once:**
  - status `CLOSED` (migration 084, `closed_at`);
  - pending applications withdrawn;
  - every member released without notice, back on their own;
  - invites withdrawn;
  - the owner off it too;
  - its Stripe account closed (best effort; Stripe refuses while a balance remains, and support finishes it).
- **Kept:** its jobs, payments, insurance and licences, because liability
  claims can come years later. No more certificate-expiry reminders.
- **Afterwards,** the owner can delete their own account
  ([ACCOUNT_DELETION_DESIGN.md](ACCOUNT_DELETION_DESIGN.md)).

Code: `BusinessClosureService`, `BusinessTeamService.release_everyone`,
`ConnectGateway.close_account`, `components/business/close-business.tsx`.

## Applying again (built 2026-11-25, migration 124)

`app/domain/reapply.py` (SQL twin: `can_reapply_sql`). Why an application closed is kept (`closed_reason`):

| Closed because | Who can reopen it |
|---|---|
| Withdrew while waiting (themselves, or the business) | Them, once the job's time changes or it's reposted. In their feed again, one alert; not if paused, and if the new time is in their business hours it's the business's |
| Customer rejected | Only the customer ("Undo" on the applicants screen). If the time changed since, they're asked to apply afresh — their price was for the old time |
| Someone else was hired | Waiting again if that hire falls through — never those rejected by hand |
| Hired, then cancelled or let go | Nobody |

- A rejected business can't apply with another member; a member it never named can apply for themselves. One application per business per job: applying again moves its slot (`free_business_slot`).
- Search, repost and catch-up skip anyone who has applied (`not_applied_sql`), so nobody who can't apply is alerted. Someone waiting keeps the job through a repost.
- Applying twice (a double tap) is one application and one alert.
