---
kind: spec
status: draft
area: appointment-emails
updated: 2026-12-29
repos: [udab-server, udab-client]
summary: "Hub MVP: appointments booked without a call as Appointments rows, from briefing drafts. Timed on PROD; no migration."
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
  to 1 day after (`NOT EXISTS` on `ix_sf_task_who_deleted_disposition`)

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
   those requests the SQL is byte-identical to today's; a golden-SQL test
   pins that.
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

### Timings (PROD reader, 2026-12-29, three runs, 200-row page, urgency sort)

Round trip over the VPN is about 0.2 s, included in every figure.

| Query | This month | Since 2026-01-01 |
|---|---|---|
| Task keys, today | 0.20–0.31 s | 0.85–0.93 s |
| Union keys | 0.23–0.30 s | 0.86–1.00 s |
| Task count, today | 0.20–0.24 s | 0.73–0.75 s |
| Appointment count (added) | 0.17–0.18 s | 0.21–0.22 s |

The union is within run-to-run noise of today's key query. The added
count is at the round-trip floor and runs in parallel with the others.
The appointment branch reads about 845 rows by index merge
(`sf_task_sf_id` ∩ `rescheduled_from_id`), then one index lookup per
surviving row for the guard.

Hand-written SQL was timed, not the SQLAlchemy output; re-time the real
statements on the replica before the PR.

### Growth

The branch scales with drafts that have no Task (1,690 in five months),
not with calls. If it ever shows in timings, the fix is a nullable
`hub_row` flag on the draft set by the briefing sweeper, which removes the
guard from the request path. That is a migration; not needed now.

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

## Test plan

- Golden SQL: with the branch off, list and count statements equal
  today's.
- Branch on: paging across the seam between sources is stable for
  `called_at` and a nulls-last sort, both directions.
- Guard: a draft with an unlinked Hub call on the contact yields no row.
- Count equals rows over all pages for a mixed account.
- Client: row key, disabled checkbox, reason texts, flyout without
  transcript tabs.
