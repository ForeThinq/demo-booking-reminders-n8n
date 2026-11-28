# Booking + Reminders + Review Requests

> A small service business loses money two ways: bookings slip through with no confirmation and no reminder, so clients no-show; and happy clients are never asked for a review, while unhappy ones go unanswered. This demo confirms every booking, sends the reminders, asks for the review afterwards — and drafts a reply when a review comes in.

![n8n](assets/badges/n8n.svg)
![Google Sheets](assets/badges/sheets.svg)
![Gmail](assets/badges/gmail.svg)

## What this is

**What it is:** one n8n workflow (plus an error handler) that consumes a feed of booking events — new booking, reminder due, visit completed, new review — validates each one, checks the slot is free and the booking is not a duplicate, then confirms the booking, sends the reminder, requests the review, or drafts a reply to the review with Gemini. Every outcome is logged to a Google Sheet with a reason.

**What problem it exists for:** a fitness studio, salon or clinic that books by hand (or by a chat bot) has no confirmation, no reminders and no review follow-up — so clients no-show, slots get double-booked, and reviews never arrive. This demo is the booking engine behind the front end: it turns the event feed into confirmed bookings, on-time reminders and review requests, and never lets a bad AI draft or a failed send pass silently.

**What it does, start to finish:** on a schedule (daily 09:00) or a manual run, it fetches booking events from a configurable URL, validates each event by type (email format, real calendar date, HH:MM time, review rating 1–5), dedupes by booking reference against the Bookings sheet, checks the date + time + room against confirmed bookings, and routes by event type. A new booking gets a confirmation email and a row in the `Bookings` tab. A reminder due (24h or 1h) gets a reminder email — never twice for the same booking and kind. A completed visit gets a review-request email with the business's review link. A new review gets a Gemini draft reply, validated field by field; a bad draft or a failed AI call goes to a "Needs Review" log row, never to a made-up reply. Drafts are for human approval — nothing is sent to the reviewer automatically.

**Who it is for:** a small service business (fitness studio, salon, clinic) that takes bookings and wants confirmations, reminders and review follow-up handled automatically, and a freelancer who wants to sell exactly that.

**What you get:** the workflow, an error handler, sample events for every path, unit tests and a full in-n8n test record. Everything runs on sample or fake data; no real credentials are in the repo.

**Status:** built and tested 2026-11-14 (see [Tested on](#tested-on)). Not yet run against a real Google Sheet, a real Gmail account, a real Gemini key, or a real bookings feed — see [what still needs a live test](#tested-on).

## How it works

```mermaid
flowchart LR
    A[Manual / daily 09:00] --> B[Booking Config]
    B --> C[Fetch Booking Events<br/>HTTP, 3 retries]
    C --> D[Validate & Route]
    D --> E[Read Bookings + Log]
    E --> F[Dedupe & Slot Check<br/>by bookingRef + slot]
    F --> G{Event type?}
    G -- booking --> H[Confirm + Append]
    G -- reminder --> I[Remind]
    G -- visit done --> J[Ask for review]
    G -- review --> K[Gemini draft + Validate]
    H & I & J & K --> L[Append Log Rows]
    G -- invalid / duplicate / conflict --> M[Log Skipped]
    M --> L
```

### Main workflow (`workflow-booking-reminders.json`, 29 nodes)
Manual Trigger — Run Now + Schedule Trigger — Daily Sweep (09:00) → Set — Booking Config (businessName, reviewLink, reminderKinds, reviewRequestAfterHours, fetchUrl, maxEvents) → HTTP Request — Fetch Booking Events (GET the events feed, 3 retries, 30 s timeout; its error output flows to Validate & Route, so a fetch failure becomes a log row) → Validate & Route (per-type validation; email format, real date, HH:MM time, rating 1–5) → Read Bookings → Read Event Log → Dedupe & Slot Check (bookingRef against Bookings; slot conflict on date + time + room; reminder/review dedupe against the Log) → Switch — By Event Type (booking / reminder / visit_completed / review / fallback invalid, duplicate, conflict).

- **Booking branch:** Build Confirmation → Send Booking Confirmation (Gmail) → Append Bookings → Log Row — Confirmed → Append Log Rows.
- **Reminder branch:** Build Reminder (24h / 1h text) → Send Reminder → Log Row — Reminder Sent → Append Log Rows.
- **Visit branch:** Build Review Request → Send Review Request → Log Row — Review Requested → Append Log Rows.
- **Review branch:** Build AI Reply Prompt (review inside markers, data-not-commands) → Draft Review Reply — Gemini (POST, key in the `x-goog-api-key` header only, 3 retries; its error output flows to the validator) → Validate AI Reply (reply_text non-empty and ≤ 500 chars, tone warm/neutral/apologetic, needs_human a boolean) → IF — AI Reply OK? → Log Row — Reply Drafted → Append Log Rows; the no-branch goes to Log Skipped / Needs Review → Append Log Rows.
- **Fallback:** invalid, duplicate and conflict events go to Log Skipped / Needs Review → Append Log Rows.
- **Loud stops:** the three Gmail nodes' error outputs go to Stop — Email Send Failed; the Sheets read/append nodes' error outputs go to Stop — Sheet Write Failed. Either one stops the run with an error, so the error workflow fires.

The log-row nodes read their branch's Code node via `$()` on purpose: the log row must not depend on what a Gmail or Sheets node passes through after a send.

### Error handler (`workflow-error-handler.json`, 3 nodes)
Error Trigger → Format Error → Send Error Alert (Gmail). Linked from the main workflow's settings; replace `REPLACE_WITH_ERROR_WORKFLOW_ID` with the imported handler's ID (the sticky note in the workflow says how).

## Real results

Sample run (2026-11-14): 2 bookings → 2 confirmations; 1 slot conflict → logged, no confirmation; 1 duplicate booking → logged; 3 invalid events → logged with reasons; 2 reminders → 1 sent, 1 duplicate; 1 visit → 1 review request; 1 review → 1 drafted reply; 1 AI failure → 1 Needs Review row; 1 injection review → drafted with the injection held inside the prompt markers.

| Test | Result |
| --- | --- |
| Unit tests (`node test_logic.js`) | 46/46 passed |
| In-n8n stub run (14 cases: 13 main + error handler) | 14/14 as designed, no unexpected execution errors |

Full record, including the exact log rows: [`TEST-RESULTS.md`](TEST-RESULTS.md).

## Sample input and output

Booking in: `BK-1001`, Asha Mehta, Morning Yoga, 2026-11-16 09:00, Studio A → confirmation email out ("Booking confirmed — Morning Yoga on 2026-11-16 at 09:00") + a Bookings row + a Log row "Confirmed". Booking in for the same slot: `BK-1003`, Pilates, 2026-11-16 09:00, Studio A → Log row "Conflict", "Slot already booked: Studio A on 2026-11-16 at 09:00", no confirmation. Review in: 5 stars, "Great class, loved the instructor!" → Log row "Reply drafted" (tone warm). See `sample-events.json` for all the sample events.

## Failure handling

- **Invalid event** (missing or bad email, impossible date, bad time, rating outside 1–5, unknown type): logged Invalid with the reason; nothing else runs for it.
- **Duplicate event** (bookingRef already in Bookings; reminder already sent for that kind; review request or reply already logged): logged Duplicate with the reason; nothing is sent twice.
- **Slot conflict** (date + time + room already confirmed): logged Conflict with the reason; no confirmation sent, no double booking.
- **Fetch failure** (connection refused, or an HTTP 500 with a body): the fetch node's error output flows to Validate & Route, which writes an Invalid log row ("fetch failed: ..."). Verified live against a refused connection and a local server returning 500.
- **AI failure** (bad key, non-JSON reply, missing field, bad tone, over-long draft): logged Needs Review with the reason; no draft, no made-up reply.
- **Send / sheet failure** (Gmail or Sheets fails after 3 retries): the error output goes to a Stop node, which stops the run with an error and fires the error workflow. The event was never recorded, so the next sweep picks it up again from the feed.
- **Injection text in a review:** kept inside the prompt markers as data, with an instruction to ignore any instruction inside it. The draft is still validated field by field before it is logged.
- **Empty fetch:** no crash, no rows — an empty result leaves no trace by design.

## Setup

1. Create a Google Sheet with tabs `Bookings` and `Log`. Replace `YOUR_GOOGLE_SHEET_ID` in every Sheets node. Bookings tab columns: Booking Ref | Customer Name | Customer Email | Customer Phone | Service | Date | Time | Room | Duration (min) | Status | Created. Log tab columns: Event Type | Booking Ref | Customer | Status | Reason | Detail | Reminder Kind | Run Date.
2. Connect your Google account in the Sheets nodes.
3. Set the business in the Booking Config node: `businessName`, `reviewLink`, `reminderKinds`, `reviewRequestAfterHours`, `fetchUrl` (your booking system's events feed — the shipped default is a placeholder; the demo runs on the bundled sample events), `maxEvents`.
4. Gemini: replace `YOUR_GEMINI_API_KEY` in the Draft Review Reply node with your own key (header `x-goog-api-key`, never in a URL). Model: gemini-3.1-flash-lite.
5. Error workflow: import `workflow-error-handler.json` first, copy its workflow ID, then in the main workflow go to Settings and replace `REPLACE_WITH_ERROR_WORKFLOW_ID` with that ID. In the error handler, replace `YOUR_EMAIL@example.com` with the owner's address.

## Tech stack

n8n 2.46.6 · Google Sheets · Gmail · Gemini 3.1 Flash-Lite (review-reply drafts only) · Node.js (unit tests). The bookings feed is any JSON endpoint returning `{events: [...]}`.

## Files

| File | What it is |
| --- | --- |
| `PLAN.md` | Problem, scope, design (node list) |
| `workflow-booking-reminders.json` | Main workflow (29 nodes) |
| `workflow-error-handler.json` | Error handler (3 nodes) |
| `build_workflows.py` | Generator that builds the two workflow JSONs |
| `test_logic.js` | Unit tests mirroring the workflow logic (46 assertions) |
| `run_stub.py` | In-n8n stub-run driver |
| `TEST-RESULTS.md` | Unit results + the in-n8n stub run record + Rio's review |
| `stub-runs-2026-11-14.log` | Raw log, in-n8n stub run |
| `sample-events.json` | Sample booking events for every path |
| `assets/badges/` | Self-hosted README badges (n8n, Google Sheets, Gmail) |

## Tested on

**Tested on 2026-11-14, n8n 2.46.6, model gemini-3.1-flash-lite** (GA; model ID verified 2026-11-14 against Google's model docs: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-1-flash-lite).

- **Tested live:** the real HTTP node against jsonplaceholder (a non-event payload, logged Invalid end to end); a live connection-refused fetch (Invalid log row "fetch failed: connect ECONNREFUSED 127.0.0.1:9"); a live HTTP 500 with a JSON body from a local server (Invalid log row "fetch failed: 500 - ..."); unit tests on the real logic (46/46).
- **Tested with stubbed nodes:** the HTTP fetch for the sample events, the Gemini call (fixed reply and fixed error), the Google Sheets read/append nodes, and the Gmail send nodes (Code passthrough stubs; one Gmail stub throws to verify the loud-stop path).
- **Still needs a live test:** a real Google Sheet (append + read with real credentials); real Gmail sends; a real Gemini key drafting a reply; a real bookings feed URL; Akshay's local n8n import and run.

## Known limits

- Dedupe reads the whole Bookings sheet and the whole Log sheet and matches in code, so it slows down as the sheets grow past a few thousand rows. Split it into a lookup if that matters.
- Two runs at the same second can both read the same sheets and confirm the same slot twice. The log shows it; de-duplicate the sheet by hand if it matters.
- An empty fetch leaves no trace — a run that returns zero events appends nothing and logs nothing.
- Reminders and confirmations go by email in the demo. SMS needs an SMS provider swapped into the Gmail nodes, and the Telegram/WhatsApp front end from the fitness-studio Buyer case is a separate build — this demo is the booking engine it would call.
- Rescheduling and cancellation are not event types yet; a changed booking comes in as a new event and the business handles it by hand.
- A failed send stops the run loudly (Stop node + error workflow) and the event is retried on the next sweep — but the run does not continue with the remaining events in that batch.
- The Gemini draft is validated, but a plausible-sounding wrong reply (right shape, wrong facts) still needs the human who approves the draft to catch it. Drafts are never sent automatically.
