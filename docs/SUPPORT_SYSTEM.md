# Support system — tickets, teams, levels

Code-verified 2026-10-19. How a support request reaches the right person and moves between people. Calls on tickets are in [CALLING_SYSTEM.md](CALLING_SYSTEM.md); recordings in [CALL_RECORDING_DESIGN.md](CALL_RECORDING_DESIGN.md).

## The two questions: which team, how senior

Every ticket has a **department** (what kind of problem) and a **level** (how senior). They're independent:

| | Decided by | Configured in the portal |
|---|---|---|
| Department | The topic the person taps when raising it | Support Departments |
| Level | Starts at 1 (front line); moves by escalation | Support Levels |

An agent's **scope** (`SupportScope`, `app/domain/support_departments.py`) says which departments they cover and their level in each. It's built from their roles by `admin_scope()`, resolved in one place (`SupportScopeService`), and every support check uses it:

- **See** a ticket (read it, add private notes, hear its call recordings): its department is covered.
- **Handle** it (reply, close, take, escalate, send back, move, call): also their level *in that department* is at or above the ticket's.

Levels are per department: senior in Payments and front line in Jobs doesn't make someone senior in Jobs.

## Roles

A role has a support level (or none: front line if it has ticket permissions) and departments (none = every department). Super admins (`roles.manage`) see and handle everything. A person with several roles gets, per department, the highest level of the roles covering it.

## Topics → departments

The apps send a fixed topic code (`payment`, `job`, `behaviour`, `account`, `other` — `TOPICS`); older builds send only the label, mapped by `topic_from_subject()`. Each department takes some topics; one department is the **fallback** (topics nobody takes, "Something else"). Launch set: Payments & Payouts, Jobs & Bookings, Trust & Safety, Account & Tech, General.

**No empty queues:** each department's **coverage** is the highest level any active admin works at there (`coverage()` over `staffing()`; super admins don't count for routing — a department only they watch has no front line — but they do handle every escalated level). A ticket for a department nobody works in goes to the fallback; the Departments page flags such departments and shows each one's coverage ("Up to Senior support").

## Moving a ticket

| Move | Who | What happens |
|---|---|---|
| Escalate | Agent who can handle it | One level up, same department, with a reason; unassigned; the person is told a senior is looking (first time only). Above the department's coverage it still goes (super admins handle every level); the agent is told it's with the super admins |
| Send back | Agent at its level | One level down, to whoever escalated it — only if that was since its last department move |
| Move to another department | Agent who can handle it | Same level, new department, unassigned, private note; the person sees "We've passed this to our X team" |
| Safety words | Automatic | To the safety level, and to the safety department if anyone works there (else it stays with a staffed team) |
| No reply in N hours | Automatic, hourly | One level up (per level's setting) — also where only super admins work at that level; a move resets the clock |

Every move is one row in `ticket_escalations` (department moves have `from_department`/`to_department`), shown as the ticket's history.

## Changing departments safely

- A department with **open** tickets can't be removed (move them first).
- A department that is some role's **only** department can't be removed (the role would silently become "all departments").
- Removing one moves its closed tickets to the fallback first, then deletes it (tickets reference departments).

## Photos and PDFs in the chat

- **The person** taps the paperclip in either app: camera or gallery, one photo, with whatever is typed as its caption. No ticket yet → one is opened first (automatic note "Started with a photo"), then the photo goes on it.
- **The agent** attaches a photo or PDF to a reply in the portal (not to private notes); the push says "Sent a photo" / "Sent a PDF" when there's no caption.
- JPEG, PNG, WEBP or PDF, under 25MB, content checked against the claimed type (`media_upload.upload_support_attachment`). Stored as `support_ticket_messages.attachment_url`; the message text is the caption and may be empty.
- No photo on a finished ticket (see below), checked before anything is stored. Anonymising an account removes its attachments (the link and the file).
- Photos open full screen (app: tap; portal: the image viewer, paging through every photo in the ticket); PDFs open in the browser.

## A finished ticket is read-only (2026-11-28)

Resolved (help article or person) and Closed (agent, or 3 days without a reply) are final for everyone: no messages, photos or calls from the person or the agent (`TicketClosedError`, error code `TICKET_CLOSED`; `support_calls.why_no_call`). It used to reopen when the person wrote. Agents can still add private notes. The apps swap the message box for "This request is closed" and a **Start a new request** button. The portal shows a lock line.

Calls with support show the Dodorez logo, never the agent's photo: in the apps' call screen (`fromDodorez`) and, through the push's `caller_image` (`static/brand/dodorez-support.png`, needs `PUBLIC_BASE_URL`), on the phone's own incoming-call screen.

## Live: typing and new messages

- The person's chat (`/ws/support/{ticket}`) and the portal (`/ws/admin`) carry "typing" both ways and a `support_message` nudge when a reply is saved; each side then fetches the ticket (no text travels on the line). Polling (apps 8 s, portal 5 s) is the fallback.
- The portal says which ticket it has open (`ticket_open`/`ticket_close`) and gets only that one's events: seeing needs the same access as reading the ticket, typing the same as replying (`support_live.agent_may`). Private notes never send typing.
- Typing is never stored. Senders repeat every 3 s; the other side drops it after 6 s without one. Job chats do the same over `/ws/jobs/{job}` (`typing_service.py`, only while the chat is open); a business owner writing from their job view has no socket, so shows no typing.

## Code map

| Layer | Files |
|---|---|
| Rules (pure) | `app/domain/support_departments.py`, `app/domain/ticket_escalation.py` |
| SQL | `support_department_repo.py`, `support_level_repo.py`, `support_ticket_repo.py` |
| Decisions | `support_ticket_service.py`, `support_department_service.py`, `support_scope_service.py`, `support_level_service.py` |
| API | `/support-tickets/admin/*` (incl. `/transfer`, `/attachments`), `/support-tickets/{id}/attachments`, `/support-departments`, `/support-levels` |
| Portal | `pages/SupportDepartments.tsx`, `pages/SupportLevels.tsx`, `pages/SupportTickets.tsx`, `pages/SupportTicketDetail.tsx`, `components/ticket/*` |
| Apps | `app/support-chat.tsx` (`CATEGORY_TOPICS`) in both apps |
| Migrations | 057–058 (levels), 059 (calls), 061 (departments), 095 (attachments) |
