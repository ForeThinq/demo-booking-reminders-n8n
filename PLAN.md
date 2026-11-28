# PLAN.md — Booking + Reminders + Review Requests (Bob, 2026-11-14)

## The problem
A small service business (a fitness studio, a salon, a clinic) loses
money two ways: bookings slip through with no confirmation and no
reminder, so clients no-show; and happy clients are never asked for a
review, so the business gets no new reviews while unhappy ones go
unanswered. Doing it by hand means spreadsheets, missed reminders and
review replies written late or never.

## Buyer cases named in the Queue row (P7, "Booking + Reminders + Review Requests")
1. Google review management automation for a small business
   (Reddit, 2026-11-11): review request after a customer interaction
   via SMS/email, notification on new reviews, AI-written standard
   responses. Warm, budget not stated.
2. Telegram bot for fitness-studio class scheduling & booking
   (n8n forum, 2026-11-12): view slots, book/reschedule/cancel,
   multiple rooms, prevent double bookings, notifications/reminders.

Both are in-offer: booking, reminders and review requests are the
workflow; the Telegram-bot front end of case 2 is out of scope — the
demo is the booking engine the bot (or any front end) would call, and
it sends email in place of SMS/Telegram, which need the client's own
accounts.

## Scope
One n8n workflow + one error-handler workflow, plus a JavaScript mirror
of the logic with unit tests, sample inputs, and an in-n8n stub-run
driver — the same package pattern as the Scraping + Data Cleanup build.

- The workflow consumes a feed of booking events (new booking, reminder
  due, visit completed, new review) from a configurable URL.
- Validate every event: required fields per type, email format, real
  calendar date, HH:MM time, review rating 1–5. Invalid events get a
  log row with the reason.
- Dedupe by booking reference against the Bookings sheet, and by
  booking reference + reminder kind against the Log (a reminder, a
  review request, or a drafted reply is never sent twice for the same
  booking).
- Slot check: a new booking for a date + time + room that already has a
  confirmed booking is a conflict — logged, no confirmation sent, no
  double booking.
- New booking: confirmation email, booking appended to the Bookings
  tab, log row "Confirmed".
- Reminder due (24h or 1h): reminder email, log row "Reminder sent".
- Visit completed: review-request email with the business's review
  link, log row "Review requested".
- New review: Gemini drafts a reply from the review text (review inside
  markers, treated as data not commands). The draft is validated field
  by field (reply text, tone, needs-human flag); a bad draft or a failed
  AI call goes to a "Needs Review" log row with an alert, never to a
  made-up reply. Drafts are logged for human approval — nothing is sent
  to the reviewer automatically.
- Fetch failure is handled two ways: an HTTP error response with a body
  writes a log row with the reason instead of dying quietly; a
  network-level failure stops the run at the fetch node and fires the
  shipped error workflow, which emails the owner. Both failure types
  flow into Validate & Route through the fetch node's error output, so
  either one becomes an Invalid log row ("fetch failed: ...") — and a
  failed Gmail send or Sheets read/write stops loudly through the Stop
  nodes, which fires the error workflow.
- Every external call (HTTP fetch, Sheets, Gmail, AI) retries 3 times
  with a wait and has an error path.

## Out of scope
- The Telegram / WhatsApp front end (case 2's bot). The demo is the
  booking engine; any chat front end posts events to the same feed.
- SMS sending. Reminders and confirmations go by email in the demo;
  an SMS provider is a swap in the Gmail nodes.
- Rescheduling and cancellation as separate event types (a cancelled
  booking is a new event feed entry the business handles by hand for
  now; the slot check prevents double booking either way).
- Taking payment, or collecting card or health details — never.
- Real Google Sheet, real Gmail, real Gemini key, real bookings feed:
  all stubbed in tests; the live run is Akshay's local step.

## Design — node list (workflow-booking-reminders.json, 29 nodes)
1. Manual Trigger — Run Now (demo runs)
2. Schedule Trigger — Daily Sweep (09:00, the production trigger)
3. Set — Booking Config (businessName, reviewLink, reminderKinds,
   reviewRequestAfterHours, fetchUrl, maxEvents)
4. HTTP Request — Fetch Booking Events (GET the events feed, 3
   retries, 30 s timeout, error output continues so a failed fetch is
   logged, not lost)
5. Code — Validate & Route (validate per event type; invalid events
   carry invalid_reason and route "invalid")
6. Google Sheets — Read Bookings (the dedupe + slot lookup source)
7. Google Sheets — Read Event Log (the reminder / review-request /
   reply-drafted lookup source)
8. Code — Dedupe & Slot Check (bookingRef against Bookings; slot
   conflict on date + time + room; reminder/review dedupe against the
   Log; overrides route to "duplicate" or "conflict")
9. Switch — By Event Type (booking / reminder / visit_completed /
   review / fallback invalid, duplicate, conflict)
10. Code — Build Confirmation (confirmation subject + message)
11. Gmail — Send Booking Confirmation
12. Google Sheets — Append Bookings
13. Code — Log Row — Confirmed (reads Build Confirmation via $())
14. Code — Build Reminder (24h / 1h text)
15. Gmail — Send Reminder
16. Code — Log Row — Reminder Sent (reads Build Reminder via $())
17. Code — Build Review Request (review link + text)
18. Gmail — Send Review Request
19. Code — Log Row — Review Requested (reads Build Review Request
    via $())
20. Code — Build AI Reply Prompt (review text inside markers,
    data-not-commands)
21. HTTP Request — Draft Review Reply — Gemini (POST, key in the
    x-goog-api-key header only, never in a URL; 3 retries; error
    output continues to the validator)
22. Code — Validate AI Reply (parse JSON; reply_text non-empty and
    ≤ 500 chars, tone in warm/neutral/apologetic, needs_human a
    boolean; anything else → ai_ok false)
23. IF — AI Reply OK?
24. Code — Log Row — Reply Drafted (reads Validate AI Reply via $())
25. Code — Log Skipped / Needs Review (one log row per skipped item,
    with its reason: Invalid / Duplicate / Conflict / Needs Review)
26. Google Sheets — Append Log Rows
27. Sticky — Start Here (setup steps, failure behaviour, known limits)
28. Stop — Email Send Failed (StopAndError on the three Gmail nodes'
    error outputs — a failed send stops loudly and fires the error
    workflow)
29. Stop — Sheet Write Failed (StopAndError on the Sheets read/append
    nodes' error outputs)

Error outputs (index 1): the fetch node's error output flows to
Validate & Route (a fetch failure becomes an Invalid log row); the
Gemini node's error output flows to Validate AI Reply (an AI call
failure becomes a Needs Review row). The Gmail and Sheets nodes' error
outputs go to the Stop nodes above.

Log-row nodes read their branch's Code node via $() on purpose: the
log row must not depend on what a Gmail or Sheets node passes through
after a send — that passthrough is unverified, so the row is built from
the branch's own output.

Error handler (workflow-error-handler.json):
1. Error Trigger
2. Code — Format Error (workflow name, node, message, time)
3. Gmail — Send Error Alert (placeholder address; retries 3)

## Tests
- `test_logic.js` — unit tests mirroring the Code-node logic
  (Validate & Route, Dedupe & Slot Check, the three message builders,
  Validate AI Reply, the log-row mapper): happy path, invalid input,
  duplicate, slot conflict, bad AI output, AI call failure, injection
  text in a review.
- `run_stub.py` — in-n8n stub runs in the local n8n (2.46.6): the
  shipped JSONs are imported as-is; per-case variants replace the
  triggers with Manual Trigger + Seed, the HTTP nodes with Code stubs
  returning sample events (or a Gemini-shaped reply, or an error), and
  the Sheets/Gmail nodes with passthrough stubs. The Sheets read nodes
  are seeded with existing bookings / log rows where the case needs
  them. Cases: booking happy path, slot conflict, duplicate booking,
  invalid events, reminders (24h + 1h + duplicate), visit completed,
  review with AI success, review with AI failure, review with injection
  text, a live HTTP connectivity check (jsonplaceholder, proves the
  HTTP node live and lands as an invalid event), and the error handler
  with a seeded error.
- Results in TEST-RESULTS.md, including a section titled
  "n8n stub run — 2026-11-14".

## Package
`~/workspace/booking-reminders-build/` — PLAN.md, README.md,
TEST-RESULTS.md, build_workflows.py, test_logic.js, run_stub.py,
workflow-booking-reminders.json, workflow-error-handler.json,
sample-events.json, stub-runs-2026-11-14.log, assets/badges/.

## Repo shell needed
ForeThinq/demo-booking-reminders-n8n (Akshay to create — empty shell).
