---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-12-29
repos: [udab-server, udab-client]
summary: "Hub MVP: appointments booked without a call as Appointments rows, from briefing drafts. PRs open (#990, #465)."
---

# Account Management Hub — appointments booked without a call

Anna (2026-12-28): an account manager could not find MediaJuice's
appointments in the Hub. MediaJuice is a LinkedIn account; its five
November/December appointments were booked without a call, so no Task with
an appointment result exists (checked on the replica and in live
Salesforce). Anna's ask: show them "pretty similar to an appointment that
is missing the transcript", with a message that it was a LinkedIn or email
meeting and no call was found; pasted LinkedIn/email text later.

This is the design round before the build. Performance is the first
constraint: the Hub's list is tuned around one index range on `sf_task`
(see NOTES, "Hub query shape after the performance pass").

## Decisions (Tomas, 2026-12-29)

- **D1. The stored LinkedIn/email text shows in the flyout.**
- **D2. Appointments marked "Cold Call" with no call are included, and
  flagged** so nobody reads them as a call: the row says "No call found"
  where the others say "LinkedIn" or "Email", and the flyout spells out
  that Salesforce names a cold call as the source but no call is logged on
  the contact. Profile of the 21 such rows since November (replica,
  2026-12-29): 4 were booked the same day (the Task had not reached the
  mirror yet), 5 sit on the internal training account, 18 have no call at
  all on the contact in the 30 days before the booking, and the other 3
  have only No Operator or voicemail results.
- **D3. Appointments whose call carries a non-appointment result stay
  out** (111 since November). "If the result was Line busy nobody cares."

## Fresh bookings (Tomas, 2026-12-29)

No delay: a no-call row shows as soon as the draft exists. What changes
with age is the wording. Orum sometimes delivers the call later, so for
the first `NO_CALL_SETTLE_HOURS` (24, a constant in the service) after the
booking the row reads "No call yet", meaning one may still arrive; after
that it reads "No call found". The item carries `call_state`
(`awaiting` | `none`). When the call does arrive, the guard drops the
appointment row and the call row takes its place.

## Row source

`sp_appointment_email` already holds one row per booked appointment (an
`Appt A` flip in ContactHistory) for any channel, with account, contact,
booking time, lead source, the matched call if any, and for four lead
sources the prospect's own text (`origin`). No new table, no migration.

A draft becomes a Hub row when all of these hold:

- `kind = 'appointment'`, `sf_task_sf_id IS NULL`,
  `rescheduled_from_id IS NULL`
- `cancel_reason` is not `auto: accepted TOC` (455 since November: the
  TOC draft carries that appointment)
- its account passes the Hub's account rule (Pipeline Client, status filter)
- **no Hub call exists for the contact** from 30 days before the booking
  to 1 day after (`NOT EXISTS` on `ix_sf_task_who_deleted_disposition`).
  "Hub call" means a Task in the Hub's own population: appointment or
  pitch result, not deleted, on a Pipeline Client account in any Hub
  status, since the Hub's date floor. A Task with no account or on an
  account the Hub leaves out hides nothing (review, 2026-12-29).

The last rule is what keeps rows from doubling. A draft with no matched
Task is often an appointment whose call the matcher did not link: all
time, 847 drafts pass the first three rules and only 302 also pass the
fourth. Since 2026-11-01 that leaves 41 rows: LinkedIn 20, Cold Call 19,
Blast Email 1, no lead source 1.

History starts 2026-07-28 (briefing go-live); the Hub's calls go back to
2026-01-01. Not backfilled.

## Row identity

- A row is a call or an appointment. Item gains `row_type`
  (`call` | `appointment`) and `appointment_email_id`; `sf_task_sf_id` is
  null on appointment rows. Client row key: `sf_task_sf_id`, else
  `appt-<id>`.
- New route `GET /appointment-calls/appointments/{id}` for the flyout
  item. The transcript, salesmanship and download routes stay call-only.
- Appointment rows are kind `booking`, not a new kind: every saved view
  that selects Appointment shows them with no change to stored
  preferences. The item carries `channel` (the lead source) for the badge.

## Query design

The task branch must not change. Three rules follow from that.

1. **The appointment branch is switched off in Python** whenever a filter
   cannot match it: kinds without `booking` (the whole Pitches view),
   Recording = has, any insight filter (heat, asks, DQ), Salesmanship. In
   those requests `list_calls` runs today's statements (checked by diffing
   the compiled SQL before and after the build over ten filter sets and four
   sorts; a test pins that the mixed path is not entered).
2. **Keys are a `UNION ALL` of two sorted, limited branches**, each
   `ORDER BY … LIMIT offset + per_page`, with the outer query ordering and
   limiting again. The task branch keeps its plan
   (`ix_sf_task_disposition_created` range, filesort). Count is the sum of
   two counts, run alongside as now.
3. **Items load per source**: `_base_select` for the page's task ids as
   today, one small select for its appointment ids, merged in key order.

Filters and sorts are written once against an "anchor" (who, when, rep,
account), so the scorecard, dev-outcome and account criteria serve both
branches: Task → `WhoId`, `CreatedDate`, `OwnerId`; draft → `contact_id`,
`occurred_at`, `flipped_by_id`. Sort keys with no value on an appointment
(duration, insight columns, salesmanship) sort as NULL, which the existing
nulls-last rule already handles.

### Measured on the PROD reader (2026-12-29, the built statements)

The statements SQLAlchemy emits, old path against new, in one read-only
session: median of nine runs, VPN round trip (≈ 0.2 s) subtracted, plus
rows read per statement from `Handler_read%` (deterministic, unlike the
timings, which wander by ±100 ms over the VPN). Appointments view, Active
accounts, 50-row page.

| Statement | This month | Since 2026-01-01 |
|---|---|---|
| Count, call-only | 18–20 ms, 9,014 rows | 512–531 ms, 121,604 rows |
| Count, mixed | 29–38 ms, 35,743 rows | 524–634 ms, 158,977 rows |
| Keys + items, call-only (one statement), urgency sort | 238 ms | 1,145 ms |
| Keys, then items, mixed, urgency sort | 98 + 225 ms | 736 + 341 ms |
| Same, call date sort | 240 → 21 + 226 + 13 ms | 737 → 327 + 226 + 19 ms |

- The appointment branch costs a fixed ≈ 26,000 index-entry reads per
  statement whatever the date range: the planner intersects
  `ix_sp_appointment_email_sf_task_sf_id` with
  `ix_sp_appointment_email_rescheduled_from_id`, and nearly every draft has
  a NULL there. That is 10–20 ms today and grows with the table (21k rows,
  about 4.5k a month).
- The mixed page is two or three statements instead of one; inside the VPC
  the extra round trips are about a millisecond each.
- `/filters` (cached five minutes per process): 464,060 → 503,720 rows
  read. `EXPLAIN ANALYZE` puts the existing statement at 1.8 s on the
  server: 1.3 s ranging 286,068 population Tasks into 25,103 distinct
  (account, rep) pairs, the rest the joins. The 12 s first seen from this
  machine was 13,104 rows (3.3 MB) crossing the VPN. It grows with the
  population since 2026-01-01, as does the 0.5 s all-time count.

### Character sets (found by the rows-read count)

On PROD `sp_appointment_email.flipped_by_id` is utf8mb4 while every mirror
id is latin1 (`contact_id` and `account_id` on the draft are latin1 too).
Joined as is, the `sf_user` lookup scanned all 11,124 users per
appointment row: 11,151 rows read for a four-row item query. The local
schema has latin1 throughout, so no test can see this. The service casts
the column (`_booked_by`); after the cast the same query reads 28 rows.

Cause, checked 2026-12-30: no migration states a character set, so a new
column takes its table's default, and PROD's `sp_appointment_email`
defaults to utf8mb4 over latin1 original columns while the local table
defaults to latin1. The cast sits on the draft's value, not on the indexed
`sf_user.sf_id`, so it costs one 18-character conversion per row and is
what keeps the index usable. Tomas: no per-column fix; standardizing the
whole schema on utf8mb4 would be a project of its own. The cast stays
until then and is harmless afterwards (an indexed utf8mb4 column still
uses its index against a latin1 value).

### Growth

The branch scales with drafts, not with calls. If it shows in timings, the
first fix is forcing the `sf_task_sf_id` index (1,690 rows today) in place
of the intersect; the second a nullable `hub_row` flag on the draft set by
the briefing sweeper, which also takes the guard off the request path.
The flag is a migration; neither is needed now.

## Columns, filters, exports

- **Filled from the draft and its joins:** date (booking time), account,
  owner, team, industry, contact, company, title, rep, meeting, dev
  outcome, grade (5-star / Pipeline card by contact and date, same rule as
  calls), briefing.
- **Empty with a reason** (the `noRecordingReason` pattern): duration,
  recording, transcript, summary, insights. Text: "Booked over LinkedIn;
  no call was logged" / "…over email…" / "No call was found for this
  appointment" for any other lead source.
- **Salesmanship:** not offered; the card needs a dialer call id.
- **Filters:** account-side filters apply as-is; Rep matches
  `flipped_by_id`; Date Range matches the booking time; Search matches
  account, contact and rep.
- **Filter options:** the account and rep lists also take the drafts'
  (account, rep) pairs, inside the same 5-minute cache.
- **Exports:** transcript ZIP and Download all skip appointment rows; the
  insights CSV is per transcribed call and skips them too. Row checkboxes
  are disabled on appointment rows.

## Flyout

Header and Meeting tab as for a call. In place of transcript and
recording: the reason line, then (D1) the stored text under the
briefing's own headings ("LinkedIn conversation", "Their reply"), with the
date it was written. Text exists for 22 of the 68 no-Task appointments
since November; the rest show the reason line only.

## Out of scope

- AI analysis of written conversations (needs an insight row keyed by the
  draft: migration, new prompt).
- A grading card for non-call appointments.
- Backfill before 2026-07-28.

## Built (2026-12-29, branch `hub-no-call-appointments` in both repos)

- Server: the branch lives in `app/services/appointment_calls.py` under
  "appointments booked without a call". The Hub route calls `list_rows`,
  which runs `_list_mixed` when `no_call_rows_apply(filters)` and
  `list_calls` otherwise. `list_calls` itself is unchanged and calls only:
  the call analysis API (`app/services/call_analysis_api.py`) reads it, and
  the first cut of this build would have fed it appointment rows. The list
  response carries `no_call_total`. New route
  `GET /appointment-calls/appointments/{id}`. Item fields `row_type`,
  `appointment_email_id`, `channel`, `call_state`, `origin`;
  `sf_task_sf_id` and `sf_task_url` are now optional.
- Client: `rowKey`, `isAppointmentRow`, `noCallInfo` in
  `src/constants/appointment-calls.js`; `noRecordingReason` answers for
  appointment rows, so every placeholder that leaned on it follows. The
  flyout shows Booking and Meeting only.
- Tests: `TestNoCallAppointments` on the server and the Hub client files;
  see the review round below for the final counts.
- Seen in a browser on the local stack with three hand-made drafts
  (`sf_history_id LIKE '017HUBDEMO%'` in the local dev DB).
- Count label: "41 calls · 3 appointments booked without a call"; the
  second half only when there are any.
- **Row marks** (`AppointmentCallRowMark.vue`, `rowMark()`): every row that
  is not a transcribed, analysed call carries one small SVG mark pinned to
  the top of the select cell, above the checkbox; a default row has none.
  Nine glyphs: LinkedIn logo, envelope, form, QR, struck phone (no call
  found), clock (anything still on its way: queued, transcribing, insights
  pending, "no recording yet", "no call yet"), muted microphone (no
  recording), warning triangle (failed), circle-minus (left out by design:
  not transcribed, too short, not analysed). The tooltip is the native
  `title`, like the rest of the Hub: label, then the reason the cells
  already give. The checkbox stays, disabled where nothing can be
  exported. Only "No call found" / "No call yet" also say so in words, in
  the Call Result cell.
- Decided with Tomas, 2026-12-29: marks on exceptions only; icons with
  tooltips and no legend yet (internal users on laptops with a mouse will
  learn them); a filter on this state comes later as its own commit (the
  transcript-state filter costs four subqueries per row, check first); no
  merging of repeated placeholder cells, to keep changes incremental.
- Exports keep the transcribed-only rule (Tomas, 2026-12-29, "for now").
  Open thought: the insights CSV is meant to mirror the table, so
  no-call appointments (and un-transcribed calls) are missing from it.
- Not done: the contact-name sort puts a row whose contact is missing from
  the mirror first ascending, as it does for calls.

## Review round (Codex, 2026-12-29) — all points resolved

PRs open 2026-12-29: server #990, client #465, three commits each (the
feature; the review fixes; the building image for appointment rows on
its own, so it can be dropped: without it these rows show the meeting
address and the map link only). Verified by the reviewer
on a fresh test DB (130 server tests) and in the Vue container (2,146
client tests, lint).

- Download all counts and offers calls only (`callTotal`); an account
  with nothing but no-call bookings cannot start an empty job.
- Search matches the draft's own `contact_name` when the contact is not in
  the mirror, since that is the name the row shows.
- Building image for appointment rows:
  `GET /appointment-calls/appointments/{id}/building-image` (the
  briefing's stored shot, else a satellite shot cached in S3 under
  `appt-<id>`); flyout and table thumbnail use it.
- Dev outcome options count the contacts of eligible drafts too.
- Duration sorts nulls last in the mixed list
  (`MIXED_NULLS_LAST_SORTS`); both branches and the merge share
  `_mixed_ordering`. A call with no duration therefore sorts last
  ascending in the mixed list and first in the call-only list.
- A flyout refresh that gets a 404 for an appointment closes the flyout,
  says so neutrally and reloads the list, stepping back from a page the
  row was alone on. The row may be gone because its call arrived or
  because it stopped qualifying.
- Email replies show their own time each; `origin_on` is shown for notes
  only. No origin card when there is no text. New time labels say CT (the
  older "Called … CST" on call rows is wrong in summer and untouched).
- Wording everywhere: "no matching call was found for this appointment",
  never "no call is logged on the contact" (the contact may have other
  calls, and `noted_call` can hold a recording without a Task).
- The mark and the checkbox are a three-slot stack in the select cell
  (mark, box, equal spacer), so they cannot overlap in one-line rows and
  the boxes stay aligned.
- Re-timed on the PROD reader with the tightened guard: mixed count 51 ms
  this month (35,940 rows read), 648 ms since January (159,689); in line
  with the earlier figures.
- Known and accepted: the Opportunity grade shows in the table but not in
  an appointment's flyout, which has Booking and Meeting only.

## Status filter — postponed (Tomas, 2026-12-29)

Assessed, not built. It would sit in the filter bar's "Call" group, renamed
for the wider scope ("Call or booking" proposed), as a multi-select
"Status" over the meanings the row marks show: Analysed, In progress, No
recording, Failed, Left out, No call (optionally split by channel).

- Cost on the PROD reader (Appointments view, Active accounts; count
  statements, round trip subtracted): no state filter 38 ms this month /
  516 ms since January; `failed` 54 / 653 ms; `no recording` 39–49 /
  about 345 ms; `analysed` 75 / 1,373 ms. Only the default state is dear,
  because it needs the insight join on every row, as the insight filters
  do. The older note that a transcript-state filter costs "four
  subqueries per population row" overstates it.
- Mix this month: 4,050 of 4,164 calls are analysed (97%); 79 too short,
  23 insights failed, 7 no recording, 1 transcript failed, 4 otherwise
  not analysed; plus about 24 no-call appointments.
- The client derives the state today, with three time rules (recording
  expected within an hour, call within `NO_CALL_SETTLE_HOURS`, the
  transcription window). A server filter must repeat them; move the
  derivation to the server and send the state on the item so the mark and
  the filter cannot disagree.
- Only no-call values selected: skip the call branch. Only call values:
  skip the appointment branch.

## Test plan

- With the branch off, `list_calls` does not enter the mixed path.
- Branch on: paging across the seam between sources is stable for
  `called_at` and a nulls-last sort, both directions.
- Guard: a draft with an unlinked Hub call on the contact yields no row.
- Count equals rows over all pages for a mixed account.
- Client: row key, disabled checkbox, reason texts, flyout without
  transcript tabs.
