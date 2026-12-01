# One request, several parts

**Status:** decided 2026-12-01. **What shipped that day** (§0) makes one post always one job. Requests with parts (§3 onwards) are the design for **when one post can mix professions**, which the app doesn't allow today. Not built.

## 0. What the data said, and what shipped (2026-12-01)

Posting is within **one profession**: step 2's skills come from the chosen profession, and the assistant resolves skills only within it (`job_intake._skills_for`). So a split could only happen inside a profession. Measured on the live catalogue (342 professions), picking all of a profession's skills split **25** of them:

| Combination | Professions | Fix shipped |
|---|---|---|
| Hourly + quoted (photographer, IT support, software developer…) | 11 | **A quote takes over hourly work too**: one quoted job |
| Hourly + per visit (digital marketer, doula, tattoo artist…) | 6 | **One hourly job, the per-visit skills added on top once**: "$40/hour × 2 hours + Profile setup $60 = $140" |
| Depended on the order the skills were picked in | — | **Merge pass** after grouping, the same on the server and in the app (checked on all 3,141 within-profession pairs: identical) |
| Either/or ways of booking (live-in or hourly nanny/caregiver, board & train or lessons, full-day or half-day day care, overnight sitting or check-ins) | 8 left | **The customer chooses one** ("How do you want to book this?"): only that one is posted; they can post the other afterwards |

Result: **one post is always one job**. No customer ever gets several jobs, payments or applicant lists from one post. The rest of this doc is kept for the day posting can mix professions (one problem, several trades).

**Catalogue note:** Senior Companion's "Check-in calls & visits" is priced by the day. It reads like a per-visit skill, and as one it would join the hourly ones. Worth fixing in the catalogue.

## 1. The problem

A customer describes one problem and picks (or the AI suggests) several skills. When those skills can't share one job, because they're priced differently or done in different places, the app posts **several jobs** (`app/domain/skill_groups.py`). The customer then sees two jobs, two applicant lists, two payments and two sets of notifications for what they think of as one thing. Customers won't accept that.

## 2. Decisions (2026-12-01)

1. **One request.** The customer posts, follows, pays for and cancels one thing: a *request*. Its pieces are *parts*.
2. **The best person per part.** When no single provider does every part, each part gets its own provider. When one provider does them all, they can take the whole request, and the customer deals with one person.
3. **One payment up front.** One checkout pays for every part together.

## 3. Words

| Word | Meaning | In code today |
|---|---|---|
| **Request** | What the customer posted: one problem, one title, one card | new: `job_requests` |
| **Part** | One piece with one price type and one place, done by one provider | today's `jobs` row, unchanged |
| **Single-part request** | Every request today | a job with `request_id` set and no siblings |

A part stays a full job: steps, codes, money, disputes, the guarantee, ratings, cancellations and reliability all keep working per part, per provider. The request only groups parts for the customer. That's why every money and trust rule survives unchanged.

## 4. When parts exist at all

The three situations behind a split each get their own answer:

| Situation | Example | Answer |
|---|---|---|
| **A. Same work, different units** | Overnight boarding (night) + full-day care (day) | **No split.** One job, priced in parts: "2 nights × $40 + 1 day × $30" (§9) |
| **B. Different trades** | Plumbing (quote) + cleaning (hour) | A request with two parts |
| **C. A skill the customer didn't mean** | The AI adds a skill nobody asked for | **No split.** The AI asks "Do you also need X?" before adding it (§9) |

After A and C, parts should only appear for real multi-trade problems.

## 5. What the customer sees

**Posting.** Unchanged up to the summary, which now says "Your request has 2 parts: Plumbing (quoted after a visit) · Cleaning (by the hour)" and has one **Post** button. Each part keeps its own "How should this be done?" answers, because they differ.

**My Jobs.** One card per request: its title, then a line per part with that part's state ("Plumbing: 2 applicants · Cleaning: 1 applicant").

**Choosing.** The request's applicants screen has a tab per part.
- A provider who applied for **every part** appears first, marked **Does all of it**. Choosing them picks them for every part at once.
- Otherwise the customer picks one applicant per part.

**Booking.** Once every part has a choice, **Book and pay**: one checkout showing each part's amount and one total, then one card confirmation (§7).

**After booking.** One tracking screen for the request, with a section per part.
- **One provider for everything:** one chat and one call button.
- **Several providers:** a chat per provider, labelled by part.

Notifications are about the request ("Your plumber is on the way"), and tapping one opens the request on that part.

**Cancelling** (§8). "Cancel request" cancels every part, under each part's own terms. "Cancel this part" cancels one.

## 6. What providers see

- A part shows like any job. It also mentions the rest of the request ("Part of a bigger request: also cleaning"), so they know they may not be the only one there.
- A provider verified in **every** part's skills sees one card for the whole request, with **Apply for all**. That's one application per part, sent together and withdrawn together.
- Everything after hiring is unchanged: their part(s), their service room, their money.
- A provider hired for several parts of one request has one service room per part. Grouping those is a later polish item.

## 7. Money: one checkout

### 7.1 What the one payment covers

The **amount known at booking** for every part:

| Part priced | Paid in the checkout | Paid later |
|---|---|---|
| Up front (hour, day, night, visit, fixed, trip) | Its full booking amount | Added work, tips: per part, as today |
| By quote | Its visiting fee | Its invoice after the visit, per part, as today. Unavoidable: nobody knows the price yet. With a saved card it's one tap. |

The checkout says so plainly: "Plumbing is quoted after the visit; you'll approve that price separately."

### 7.2 How it's charged and held

- **One Stripe PaymentIntent** for the total, captured at once (as most job payments are today). It belongs to a new `payment_checkouts` row.
- One **`payments` row per part**, as today, pointing at the checkout. Each row's amount, fee (Fair Cap), provider share and status are the part's own.
- **Releasing a part** pays its provider from that part's row, as today.
- **Refunding a part** is a partial refund on the shared PaymentIntent, recorded on that part's row. Stripe allows several partial refunds on one captured payment.
- **Card holds stay separate.** A held payment can only be captured once, so a part that needs a hold (a delivery's goods hold) isn't paid through the shared checkout and keeps its own flow. Such parts are rare.
- **Credits and offer codes** apply once, across the checkout. They're shared out over the parts in proportion to their amounts, so a part's later refund gives back its share.
- The customer's **processing fee** is shown once, and recorded per part in proportion (as `stripe_fee_amount` is today).

### 7.3 Hiring happens at payment

Today a job is hired first, then paid before a deadline, or the provider is released (`UnpaidBookingService`). With several parts, hiring part 1 and making that provider wait while part 2 gets applicants would block them for nothing. So:

- **Choosing is soft.** A chosen applicant is *selected*, not hired. They're told "You've been chosen; the booking is confirmed once the customer pays", and stay free to take other work meanwhile.
- **Paying hires everyone at once.** The checkout re-checks each selected provider (still free, not paused, still verified) and hires all of them in one transaction, then charges. If anyone became unavailable, the customer is asked to choose again for that part before paying.
- **The existing payment deadline** then applies to the request as a whole. Not paid in time: every part is released together.

### 7.4 A part nobody takes

After the usual wait (the expanding search), the customer is asked:
- keep waiting for it;
- **book the rest now** (the missing part comes out of the checkout, stays posted, and is paid on its own when someone takes it); or
- drop the part.

Booking the rest means a second payment later, but only by the customer's choice, and it's said up front.

## 8. Cancellations, disputes, the guarantee

Per part, under today's rules. The request adds only:

- **Cancel request:** cancels each part under its own terms, with one confirmation listing what each part costs to cancel (today's `cancel-preview`, per part, summed).
- **A provider cancels:** only their parts reopen. For a provider who had every part, all of them reopen to the other applicants, and the request says so once.
- **Disputes and guarantee claims** are raised on a part. The request shows them on that part.
- **Reliability, strikes and ratings** stay per part and per provider. A customer rates each provider once per request, not once per part.

## 9. The two things that stop splits

**A: one job, priced in parts (stays).** Skills priced per night and per day together (boarding plus day care) become one job. Its price is the sum of each skill's own units over the dates ("2 nights × $40 + 1 day × $30"), using `rate_card` with the cheapest-unit rule per skill. `skill_groups.py` allows NIGHT + DAY in one group, and `rate_card.combine` sums across units, not "highest of". Customer and provider see the breakdown. Matching still needs a provider who does both.

**C: the AI asks first.** The voice and text assistant adds a second skill only if the customer said so, or after asking "Do you also need [skill]?". Suggested skills appear as "Also needed?" chips, not pre-selected.

## 10. Data model

| Table | Change | Notes |
|---|---|---|
| `job_requests` | **new**: id, customer_id, title, description, created_at, cancelled_at | The request. Its state comes from its parts, so nothing is stored twice. |
| `jobs` | `request_id` → `job_requests` | Every new job gets one. **ON DELETE RESTRICT** (history: [ACCOUNT_DELETION_DESIGN.md](ACCOUNT_DELETION_DESIGN.md)) |
| `job_applications` | `selected_at`, `request_application_id` | Soft choice before payment (§7.3); "Apply for all" groups a provider's applications |
| `payment_checkouts` | **new**: id, request_id, customer_id, stripe_payment_intent_id (unique), amount, status, credits and offer used | One per checkout |
| `payments` | `checkout_id` → `payment_checkouts`; `stripe_payment_intent_id` nullable | A part paid in a checkout has the checkout's intent through its checkout. A CHECK keeps exactly one of the two. |

Existing jobs are backfilled with a single-part request each, so every screen can treat everything as a request.

## 11. API (outline)

- `POST /requests` with parts → one request, its jobs, matched as today. It replaces the app posting several jobs. `POST /jobs` stays, making a single-part request.
- `GET /requests/{id}`: the request with each part (status, applicants, chosen provider, price).
- `POST /requests/{id}/select` `{part_id, application_id}` and `POST /requests/{id}/select-all` `{provider_id}`.
- `POST /requests/{id}/checkout` → re-check, hire, one PaymentIntent; then `/checkout/confirm`.
- `GET /requests/{id}/cancel-preview` and `POST /requests/{id}/cancel`.
- Provider: `POST /requests/{id}/apply-all`.
- Notifications carry `request_id` and `job_id`; apps open the request at that part.

## 12. Apps

**Customer**
- Summary posts once.
- My Jobs card per request.
- Applicants with a tab per part and "Does all of it".
- One checkout sheet.
- Tracking per request with a section per part.
- Chat per provider.
- Request-level cancel.

**Provider**
- "Part of a bigger request" line.
- "Apply for all" card.
- "You've been chosen" state before payment.

**Portal**
- The job page shows its request and sibling parts.
- Payments show the checkout.

## 13. Rollout

Each phase ships on its own, behind `MULTI_PART_REQUESTS_ENABLED` from phase 2:

1. **Stop most splits:** §9 (stays priced in parts; the AI asks first). Small; no new tables.
2. **Requests:** tables, backfill, `POST /requests`, one card per request, the applicants tab per part. Payment still per part. Hiring is still per part until phase 3, while the "chosen" state is already shown.
3. **One checkout:** `payment_checkouts`, choosing before paying, hire-at-payment, partial refunds per part, credits shared out. Real money: Stripe test mode first, then the lawyer (§14).
4. **One provider for everything:** "Apply for all", "Does all of it", one chat when it's one person.

Until phase 3, a multi-part request shows "Paid per part for now" on its checkout, so nothing promises one payment before it exists.

## 14. Open questions

1. **Lawyer:** one charge covering several providers' work. Is the receipt and statement wording fine, and does a refund of one part need its own notice? Add to [LEGAL_QUESTIONS.md](LEGAL_QUESTIONS.md) before phase 3.
2. How long to wait for a missing part before asking (§7.4)? Proposal: the same window as the search expanding to its widest.
3. A provider chosen for several parts: one combined fee cap per request, or per part as today? Proposal: per part, the same as everyone.
4. Should "Does all of it" rank above a better-rated pair of specialists? Proposal: show both. "Does all of it" goes first with its combined price, and the specialists' combined price sits beside it.

## 15. Testing

- **Unit:** grouping (A merges, B splits), checkout amounts with credits and offers shared out, per-part partial refunds summing to the whole, hire-at-payment re-checks.
- **Database copy** (as in the 2026-11-30 end-to-end run):
  - two parts by two providers, paid once, one part cancelled;
  - one provider for both parts, who then cancels;
  - a part nobody takes, booked without it, paid later;
  - a dispute on one part.
- **Stripe test mode:** one intent, two releases, a partial refund.
