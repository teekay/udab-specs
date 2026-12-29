---
kind: notes
status: done
area: appointment-emails
updated: 2026-12-29
repos: [udab-server, udab-client]
summary: "Living reference: how the Appointment Calls queue works today (population, kinds, transcript state, export); specs are history."
---

# Appointment Calls queue — how it works today

## Appointments booked without a call — built, unmerged (2026-12-29, `hub-no-call-appointments` in both repos)

Spec: [hub-no-call-appointments.md](hub-no-call-appointments.md) (PROD
sizing, timings and rows read). No migration.

- **A Hub row is a call or an appointment.** A briefing draft with no
  matched Task and no Hub call on its contact around the booking is a row
  of kind `booking` with `row_type: "appointment"`, keyed
  `appt-<draft id>` client-side. Everything call-shaped is empty with a
  reason from `noCallInfo()`.
- **"No matched Task" is not "no call".** All time on PROD, 847 drafts have
  no Task but only 302 have no Hub call on the contact from 30 days before
  the booking to a day after. The `NOT EXISTS` guard is what stops double
  rows; do not drop it for speed. It only counts Tasks the Hub itself
  lists (population rules, account included).
- **Exports and "Download all" are calls only**: use the call count
  (`total - no_call_total`), never `total`, for anything about exports.
- **The lead source decides the wording.** LinkedIn, Blast Email, landing
  page and QR name the channel. Anything else (in practice "Cold Call")
  reads "No call found": Salesforce claims a call that is not on record.
  Inside `NO_CALL_SETTLE_HOURS` (24) of the booking it reads "No call yet",
  because Orum can deliver late; the row turns into a call row when the
  Task arrives.
- **`list_calls` is calls only; the Hub route uses `list_rows`.** The call
  analysis API builds on `list_calls`, so appointment rows must never
  reach it.
- **Row marks:** `rowMark(row)` in the client constants decides the mark
  at the row start for every non-default row (call or appointment) from
  `insightsState()`; a new state needs an entry in `MARK_BY_STATE` or it
  falls to the circle-minus.
- **Call-only filters switch the branch off** (`no_call_rows_apply`): kinds
  without `booking`, Recording = has, Salesmanship, the insight filters.
  Those requests run the call-only statements unchanged.
- **PROD charset trap:** `sp_appointment_email.flipped_by_id` is utf8mb4,
  the mirror ids latin1. Join it through `_booked_by` (a latin1 cast) or
  the `sf_user` lookup scans the table. Local is latin1 throughout, so
  only a rows-read check on the replica shows it.
- **Appointments whose call carries a non-appointment result stay out**
  (111 since November; Tomas: "if the result was Line busy nobody cares").
- **MediaJuice (the trigger) is a LinkedIn account**: every draft since
  September has lead source LinkedIn; five November/December bookings had
  no call in the mirror or in live Salesforce.

## Filter bar grouping — in client #462 (2026-12-28)

Tomas's idea, Anna approved and set the order. Front-end only.

- Four captioned groups on both tabs: **Account** (Account Status,
  Account, Industry), **Account team** (Owner, Team, Success Lead,
  Sales Manager), **Call** (Date Range, Call Result, Rep, Search),
  **Outcome and scoring** (Dev outcome, grade or the pitch AI filters,
  Salesmanship, Recording). The bar no longer follows the Talk Track
  Adherence order.
- "n changed" beside a caption counts that group's filters that differ
  from the default (`FILTER_GROUPS` / `changedIn` in the filter bar).
- **Parent Account filter removed** (Anna: not needed): not shown,
  stored or sent. The server still takes `parent_account_ids` and
  `/filters` still returns `parent_accounts`, so it can come back
  client-side only.
- The "Callback status" coming-soon placeholder is gone; no placeholder
  filters remain.

## Dev outcome filter on Appointments — PRs open (2026-12-28, server #986, client #462)

Client ask via Anna: the Dev outcome filter Pitches has, on Appointments
too, opening on "Appt A" only (appointments that still stand).

- **Opposite storage to Pitches.** Pitches stores what to leave out
  (`devOutcomesExcluded` → `dev_outcomes_exclude`, default `['Appt A']`).
  Appointments stores what is ticked (`devOutcomesIncluded` →
  `dev_outcomes`, default `['Appt A']`; empty = all, like Grade). "Only
  Appt A" as an exclusion would need every other outcome and would let
  a new Salesforce value through by default.
- Two separate saved selections, so neither tab's default follows the
  user to the other. A view saved before the filter opens on the
  default; an explicit `[]` is kept.
- Server: `dev_outcomes` (CSV, `__blank__` = no outcome) on the list
  route and the export request; both params can be combined. No
  migration. The contact + lead joins are now always on for the
  Appointments count and key queries by default. PROD replica,
  2026-12-28, warm, 3 runs each, default view (Active, this month,
  urgency sort): count 0.41 s → 0.44 s, page keys 0.39 s → 0.45 s;
  All time: count 0.89 s → 1.19 s, keys 0.99 s → 1.33 s. Both joins
  are `eq_ref` on `sf_id`; the cost grows with the rows in range.
- PROD, same day: "Appt A" keeps 3,412 of 3,986 appointment calls this
  month (86 %), 34,407 of 39,504 all time (87 %).
- Same picker and semantics as Pitches otherwise: the outcome as it
  stands now, options from `/filters`. "Select all" stores the listed
  values, so a later Salesforce value stays out until re-ticked;
  unticking everything is the true "all".
- Deploy the server first: without it the param is ignored and the tab
  shows every outcome.
- Local: watchmedo did not restart uvicorn on the edit; `docker restart
  udab-server` did. Local data has 3 Appt A among 41,008 appointment
  calls (All time).

## Appointments page: contact links — built, not merged (2026-12-07, `appt-email-contact-link` in both repos)

Client ask via Anna: on the appointment emails tab, link the contact to
Salesforce. This is the Appointments page (`pages/appointments`), not the
Hub, which has had the link since 2026-10-22.

- List item and detail carry `contact_sf_url`, built with the Hub's
  `sf_who_url()`; 270 of 1,720 local rows hold a Lead id in `contact_id`,
  and those link to the Lead page.
- The name links in the row (the click does not open the flyout) and in
  the flyout title. Same `contact-link` look as the Hub.

## MRM tab — merged 2026-12-07 (server #921, client #435; filters #927, #439)

Spec: [hub-mrm-tab.md](hub-mrm-tab.md). Third Hub tab: Gong Monthly Results
Meetings scored with Engage's 10-point prompt, rolled up per account.
Engage's side is documented in
[engage-mrm-scorecard-handoff.md](engage-mrm-scorecard-handoff.md).

- **The tab is not a call view.** `AppointmentCallsPage` keeps `view` on the
  call view and tracks the tab with `mrmOpen`; the call blocks are hidden with
  `v-show`, so returning needs no reload. The tab is not stored in view
  preferences.
- **Active Pipeline accounts only.** A meeting rolls up to every Active
  Pipeline Client account Gong linked at call level. Agency-only and unlinked
  meetings are never read (client decision 2026-11-25), and neither are
  meetings linked only to non-Active accounts (Tomas, same day). Status is
  taken when the meeting is scored, so a backfill skips accounts that have
  since cancelled.
- **`sp_gong_call_insight*` is not the source.** Those are the Revenue Hub's
  sales insights. MRM scores live in `sp_gong_mrm_score` and
  `sp_gong_mrm_score_account`.
- **`gong_call.call_type` cannot find MRMs on its own.** Calls on accounts
  that are no longer current clients are labelled `sales`, MRMs included; the
  title rule runs across both labels.
- **`gong_call_sf_object` needs a forced index.** A filter on
  `gong_call_party_id IS NULL` makes MySQL pick the party index and run for
  minutes on PROD; use `FORCE INDEX (ix_gong_call_sf_object_call)` (the
  scorer does, via `with_hint`).
- **The 1-3 PSS scale is an outcome, not a score.** Renewing / not renewing /
  cancelling; never averaged or banded with the 1-5 scale.
- **Forward only.** `SCOPE_START` in `app/constants/mrm.py`; backfill with
  `gong-mrm-score --since ... --until ...`.
- **Tests fake Bedrock.** PROD has run `p1` on Sonnet since 2026-11-02.

## MRM grader fix (prompt p2) — PRs open 2026-12-22 (server #975, client #457)

Spec: [mrm-grader-fix.md](mrm-grader-fix.md).

- **The prompt is the client's, word for word.** `p1` was Engage's strict
  text (PROD average 6.00); `p2` is the client's fairer one. Any change bumps
  `PROMPT_VERSION`, and old rows stay on the old version until
  `gong-mrm-score --regrade --since ...` is run by hand.
- **Nothing in the tab or the Reporting view separates prompt versions.**
  Regrade before anyone compares averages.
- **`evidence` lives in `sp_gong_mrm_score.reply`**, not in a column.
  `item_evidence()` reads it; `p1` rows have none.
- **The card is the score.** Code does not check a true item against its quote.
- **Transcript lines start with `[mm:ss]`** from the turn's start time.
- **`--regrade` re-reads set-aside calls too** (completed, not an MRM), so a
  regrade costs every completed row, not only the scored ones.
- **A `--call-id` run cannot score a meeting whose accounts are no longer
  Active.** It is settled as `no_active_pipeline_account`.

## MRM role presets — PRs open (2026-12-23, server #980, client #459)

Spec: [hub-mrm-reporting.md](hub-mrm-reporting.md), "Role presets, as built".
Supersedes the restriction described in the next section.

- **`MRM` shows every MRM. There is no `All MRMs`.** The client asked for a
  default view, not silos (Anna 2026-12-23, modelled on the adherence page).
- **The tab opens filtered to the viewer's role on the account**: Account
  Owner, else Success Lead, else VP. A banner says so and "View all" clears
  it. The server only names the role; the client applies it.
- **"VP" is `Sales_Manager_Director__c`**, not `Director__c` (that is the
  Success Lead) and not the unmirrored `Vice_President__c`, which it matches
  on all but two PROD accounts.

## MRM reporting and views by role — merged 2026-12-22 (server #973, client #455)

Spec: [hub-mrm-reporting.md](hub-mrm-reporting.md).

- **`MRM` alone now means "only the meetings I ran".** Seeing everything
  needs `All MRMs` as well. Any role given `MRM` before this ships must get
  `All MRMs` too, or its users see an empty tab.
- **"Ran" is `sp_gong_mrm_score.am_sf_user_id` against the viewer's
  `sp_user.sfdc_id`.** A 15-character `sfdc_id` is resolved to the
  18-character `sf_user.sf_id` first; a login with no usable id sees nothing
  and is told why.
- **A meeting counts once in any group**, and once in the total, however many
  of its accounts fall in the group. Engage picks one account per meeting.
- **Roll-up is `Director__c` → `OwnerId` from the account**, never
  `sf_user.ManagerId`. No hardcoded VP list. "Captain Abstrakt" is a
  placeholder owner and shows as "No Account Owner".
- **The churn list includes calls that were not MRMs**, so it can be longer
  than the churn total, which counts scored MRMs only.
- **Salesforce id columns are case-insensitive** (`latin1_swedish_ci`), so a
  15-character prefix match must be confirmed in Python.
- **Not checked:** the Reporting view at phone width for sideways scroll.

## Parent Account and Success Lead filters — built, not merged (2026-11-16)

Client ask via Anna ("add parent account and Success Lead as filters to
Success Hub for Pitches and Appts"). No spec; working-tree edits in
udab-server and udab-client.

- **"Success Hub" is the client's name for the Account Management Hub**
  (inferred: the only page with Pitches / Appointments views; not
  confirmed with the client).
- **"Success Lead" is the Salesforce label of `Account.Director__c`**
  (User lookup; the model comment still says "Director"). Not to be
  confused with `Sales_Manager_Director__c`, labelled "Delivery Lead",
  or `Virtual_Marketing_Manager__c`, "Digital Success Manager".
- `Director__c` reaches the mirror only since the client-portal sync
  (2026-11-13, `PORTAL_ACCOUNT_FIELDS`); a local DB synced before that
  has it NULL everywhere, so the picker is empty locally until a
  re-sync. PROD replica 2026-11-16: 993 of 996 Hub accounts have one,
  7 distinct people (three hold 980 of them).
- Parent: `sf_account.ParentId`. PROD: 991 of 996 Hub accounts have a
  parent, 626 distinct parents, all mirrored; parents are their own
  record type ("Parent Account"), so never in the Hub population
  themselves. Most parents have one child; the filter earns its keep on
  the few big ones (largest: 180 children). The filter matches direct
  children only (the QAFull sandbox has 9 Active accounts two levels deep).
- Params `success_lead_ids`, `parent_account_ids`; options
  `success_leads`, `parent_accounts` from the same one-pass filter
  options query. No new join on the list path: both columns are on
  `sf_account`, already joined.
- Fixed on the way: `AppointmentCallExportRequest` had no `dq` field,
  so exports ignored the Potential DQ filter.

## Insights export round 2, 2026-11-10 — built, unmerged (`hub-insights-export-cols` in both repos)

Client: "the same columns that show up in the table", minus images.
Decided: the visible columns (the Columns menu now shapes the export
too), in table order, no Recording, no Salesmanship, times in Central.
The client sends `columns` (visible keys) on both export paths; the
server expands each key into CSV columns (`TABLE_COLUMNS`, keyed like
the client's column arrays — keep in step). Details in
[insights-export.md](insights-export.md) "Round 2". Server 103 in
`test_appointment_calls.py`, client whole suite green. Same day, round 3
tweaks on the same branches: file names scoped by the view's kinds
(`pitch-call-insights_…`, generic `call-…` for a mix, both formats), lead
column renamed `Call date (CT)`, Columns control moved from the header to
a strip above the table; "Select all within the filters" pending.

## Insights export, 2026-11-07 — shipped (udab-server, udab-client #410)

Spec: [insights-export.md](insights-export.md). The CEO/CMO's ask (via
Anna): the AI insights of the transcribed calls as a CSV, same scope as
the transcript export. `GET /appointment-calls/export` takes
`format=transcripts|insights` (default transcripts); `POST /exports`
takes `format` next to the filters and the job writes a `.csv` under the
same prefix, pre-signed with `text/csv`. One row per transcribed call:
identifiers, an `Insights` status cell (rows whose insights are pending
/ failed / not analysed stay in, blank), then the appointment section,
the pitch section (each present when the export holds a call of that
kind or a completed insight stored under it — re-dispositioned calls keep
their generated kind; the job decides from the `kinds` filter plus a
DISTINCT over the rows' stored kinds) and the shared section. Lists are
one cell with LF line breaks; the writer quotes them, puts CRLF between
records, a UTF-8 BOM up front, and a leading space before cells that
start with `=`, `+`, `-` or `@`. Client: "Export selected" and "Download
all" are split buttons (main part = transcripts as before, caret lists
both formats); the stored job carries `format`. Server-side labels
(`URGENCY_LABELS` …) duplicate `appointment-calls.js` — keep them in
step, as with `KIND_LABELS`. Fixed in passing:
`AppointmentCallExportRequest` was missing every filter added since
round 4, so "Download all" silently dropped them. Tests: server 97 in
`test_appointment_calls.py`, client whole suite 1,802.

## Client feedback round, 2026-10-22 — merged (server #839, client #389)

The client's Google Doc (11 items, three Loom videos; the intermediary
relays the asks and adds her own proposals). Built this round, both
repos on `hub-misc-feat`, tests green (server 86 in
`test_appointment_calls.py`, client 1,728 whole suite):

- **DARTS is gone** (the client retired the card): column, flyout
  section, `darts` sort, the per-row DARTS subquery in `_base_select`,
  item fields `darts_score` / `scorecard`. `_scorecard_subquery`'s
  scored-beats-blank ordering is `Stars_Count__c > 0` only now.
- **Click to expand** (video 1): an insight cell with truncated text or
  a capped list expands in place on click, inside its column, and
  swallows the click so the row does not open the flyout; pills, counts
  and placeholders still open the row. `AppointmentCallInsightCell`
  `expandable` / `expanded`.
- **Columns menu** (video 2; the intermediary's proposal, modelled on
  Prospect Search): per-view hide/show, remembered per user in the view
  preferences as `hidden_columns: {appointments: [...], pitches: [...]}`.
  The client's own example, Meeting type, is folded under Meeting date
  (the `meeting_type` column and its sort are gone; no filter existed).
- **Contact links** (video 3): column "Prospect" → "Contact"; the name
  links to the Salesforce record in the row (the one row click that does
  not open the flyout) and in the flyout header; the task link reads
  "Call Task" instead of the id; the Links card gains "Contact in
  Salesforce". Server: `contact.sf_url` (`/lightning/r/Contact|Lead/{id}/view`
  by id prefix, `sf_who_url()`).
- **Default sort**: Appointments open on `urgency desc`
  (`DEFAULT_SORT_BY_VIEW`); a stored sort equal to the old page-wide
  default (`called_at desc`) opens on the view default too, any other
  stored sort is kept. Switching views resets the sort only when the
  other view has no column for it. Pitches stay on `called_at desc`
  (Anna, 2026-10-22: the urgency default is for Appointments only).
- **Dev phase on Pitches** (Anna confirmed the shape 2026-10-22): column
  "Dev phase · outcome" from the contact's or lead's `DevPhase__c` /
  `DevOutcome__c` **as they stand now**, not as they were on the call
  (that is the point: hide pitches on contacts that have since booked);
  sort `dev_outcome` (phase, then outcome, missing last). Filter
  `dev_outcomes_exclude` (CSV; `__blank__` = no outcome) names what to
  leave out, so a value Salesforce adds later shows up instead of
  vanishing from saved views; the client opens on `['Appt A']`, a view
  saved before the filter keeps that default, an explicit `[]` means
  everything. The picker lists outcomes under the phase they most often
  sit in (`/filters` → `dev_outcomes: [{value, phase}]`, over the
  population's people; "Appt A" is a "03 Lead" outcome), plus a Blank
  group; group toggles and "Select all" are the mass toggle. Costs the
  contact + lead joins on the Pitches count and key queries by default,
  the first always-on optional join on that path (same cost as Search).
  Export-all honours it like every other filter.
- **Filters**: `sales_manager_ids` (account `Inside_Sales_Manager__c`;
  PROD 2026-10-22: 984 of 987 active Pipeline Client accounts set, 19
  users, all resolve; `sf_user` has no active flag, so departed
  managers stay listed, as for Owner), `heat` (CSV 0–5, insight join),
  `asks` (`yes` = close attempts > 0, `no` = 0), `grade` (CSV of whole
  stars and/or `none`; `ROUND(grade_expr)`, and `_grade_payload` now
  rounds half-up to agree with MySQL). `/filters` gains
  `sales_managers`. Grade is an Appointments filter, heat and asks are
  Pitches filters (`buildListParams` sends each view's own). Only
  "Callback status" is still a coming-soon placeholder.
- **Salesmanship submit** stamps `Status__c = Closed`,
  `Completed_Date__c` (Central today) and `Completed_By1__c` on create
  and on update; a uDab user without `sfdc_id` gets a 409 naming the
  fix (admin sets the Salesforce user id) before any Salesforce call.

- **Local preview data:** the volume + enrich seeds (SEEDVL) cover
  everything here except the two Salesforce fields this round reads,
  which the volume seed leaves blank. `scripts/local/seed_hub_feedback_fields.py`
  (gitignored, add-on, idempotent, `--revert`) stamps
  `Inside_Sales_Manager__c` on seed accounts (12 seeded AMs, ~5 % blank)
  and `DevPhase__c`/`DevOutcome__c` on seed contacts and leads with the
  PROD value set (Appt A ≈ 22 %, ~10 % blank, ~18 % phase only). Re-run
  it after a reseed; restart fastapi so the 5-min filter-options cache
  drops. Ran 2026-10-22 on this WSL stack.
- **Browser QA, 2026-10-22 (Chrome DevTools agent on the local stack,
  seed data, "All time" range):** items 1–8 and the 409 path pass. Fixed
  from its findings the same evening: (a) switching views now restores
  the sort each view was last used with in the visit (Pitches → Appointments
  used to carry `called_at desc` over because Appointments has that
  column too); (b) the Dev outcome control uses `collapsible-groups`
  (group checkboxes with partial state, +/- expanders, groups start
  collapsed, search expands) and reads "None" when nothing is selected;
  (c) the Columns menu wraps long labels instead of scrolling sideways;
  (d) the flyout record-line "Call Task" link is underlined like the
  contact link. Not in this round: `GET …/building-image` answers 500
  (Google Static Maps 403 on the local key, unhandled `HTTPStatusError`;
  the cell degrades to "N/A", the browser logs it as a CORS failure).

Deferred by Tomas (2026-10-22), each to its own PR with a spec first:
**multiple Salesmanship cards per appointment** (Anna: yes, several
people score the same call and all scores must show; open: who may
score — account manager, sales manager —, how the table shows several,
whether anything on our side needs a migration; built 2026-10-26 on
`allow-multiple-salesmanship-scorers`, see
[salesmanship-multiple-scorers.md](salesmanship-multiple-scorers.md):
no migration, one card per scorer, the column shows every card, no
average) and the
**Potential DQ flag** (new AI extraction against the CID qualifiers; Anna: no
backfill until asked; built 2026-10-26 on `hub-insights-dq-flag` in both
repos, uncommitted, see [pitch-dq-flag.md](pitch-dq-flag.md) — one more
list on the pitch prompt (r6), `dq_concern_count` + `dq_concern` items,
Pitches column/filter/sort,
PROD 2026-10-26: 98.5 % of Hub pitch calls sit on an account with a
qualifiers paragraph, the CID's disqualifier / qualifier-value fields are
empty on all of them, ≈ 20k pitch insight rows a month).

## Client feedback round, 2026-10-13 — built, unmerged (udab-client `hub-renames`, udab-server `hub-5star-scorecard` working tree)

The client's written list plus the Loom. Built client-side except the
export header; the 5-star Opportunity grade is a separate commit.

- **Wording:** filter and column "Kind" → "Call Result"; kinds read
  Appointment / Confirmation / Appointment Follow Up / Reschedule and
  Pitch / Pitch Follow Up (`KINDS` client-side, `KIND_LABELS` server-side
  for the export header, whose label column widened to 13). "Call" column
  → "Call Duration", the saved/vendor source hint under the time is gone.
- **Default Call Result per view** (`DEFAULT_KINDS_BY_VIEW`): Appointments
  opens on Appointment + Confirmation + Reschedule, Pitches on Pitch;
  follow-ups are one click away. An empty selection still means every
  kind in the view ("All"); a stored view with no kinds (every preference
  saved before this) opens on the default, so nobody keeps the old "All".
  The trigger lists the selected labels up to three (`list-up-to` on
  `CheckboxMultiSelect`, opt-in) instead of "3 Selections".
- **Declutter:** Transcript, Summary and Briefing columns left both
  tables. The flyout keeps all three (transcript state badge, summary
  section, briefing button) and gained the Download button the transcript
  column used to carry. No transcript-state filter exists; the Recording
  filter is the proxy, and a `transcript_state` filter would be the
  four-subquery sort cost per population row (see the performance pass).
- **Why no recording** (`noRecordingReason`): under an hour after the
  call the cell says "No recording yet" (dialer stamp / SF batch / hourly
  mirror sync); after that "The dialer delivered no recording for this
  call, so there is nothing to transcribe". Nothing on the Task says which
  dialer or why: on the local mirror every no-URL row has a `Call_ID__c`
  and no CloudCall session id, Orum list name or `[Orum]` subject, same
  as the rows with a URL. Shown on the play button, insight and summary
  placeholders, and the flyout's transcript / summary / recording panes.
- **Verified on the PROD reader later that night** (skill
  `.claude/skills/prod-readonly-db.md`; queries in
  `udab-server/scripts/local/hub_feedback_prod_checks.py`, gitignored,
  also on CANARO), Hub population, last 30 days:
  - *"Follow-ups are not transcribed"* is true in effect, for want of a
    recording, not a pipeline gap: every call with a recording URL is
    transcribed (3 stale of 24k). But 416 of 552 follow-ups, 433 of 486
    confirmations and 154 of 156 pitch follow-ups have no URL, and those
    are **CloudCall** calls (`synety__Call_Session_Id__c` set, no
    campaign name): CloudCall confirmation / follow-up calls came with a
    recording 6 + 4 + 0 times out of 433 + 413 + 153. The same
    dispositions placed through Orum (list name set) always have one
    (46 / 123 / 1 of as many). Bookings and pitches lack a URL on < 1 %.
    So the question for the client is why CloudCall does not record (or
    stamp) confirmation and follow-up calls. No no-URL row was under an
    hour old; 50 of 1,190 were under a day.
  - The item now carries `dialer` (URL host, else CloudCall session id,
    else Orum list name) so the no-recording text names CloudCall / Orum.
  - *"Company looks like an address on some rows"*: it is Contact
    `Company__c` (no lead-linked Hub task in 30 days; 7 blank of 22,835
    contacts). 73 values start with a street number or carry one, all of
    them company names such as "4312 NORTH PALAFOX INC" or "76 Joint
    Venture". The address the client saw is the Building column.
  - "Confirmation" = `Appointment Confirmation` (486 in 30 days; the
    `Appointment Confirmed` spelling did not occur).

## 5-star Opportunity grade — built 2026-10-13, unmerged (separate commit)

The client: "I checked the sf_quality_scorecard table and looks like
we're getting entries". PROD reader, 2026-10-13:

- `Record_Type_Developer_Name__c = 'X5_Star_Scorecard'`: 1,653 cards
  since 2026-09-16 (2 + 1 + 734 + 755 + 161 per ISO week), 7 deleted,
  every one with `X5_Star_Score__c` (a percent) and `Stars_Count__c`
  (= percent / 20, so **0–5 with decimals**, e.g. 3.44; whole-star
  buckets 0: 20, 1: 96, 2: 433, 3: 828, 4: 269). `Opportunity_Score__c`
  is null on all, `Call_ID__c` on all; `Contact__c` and `Appt_Date__c`
  on all. The criteria columns that vary: `Clear_reason_to_meet_Score__c`,
  `Fits_Qualifiers_Score__c`, `Accuracy_of_Notes_Score__c`,
  `Is_the_Appt_set_with_the_KDM_Influencer__c`, `Quality_of_Meeting_Score__c`.
- **`Appt_Date__c` on a 5-star card is the booking call's day** (1,726
  of 1,780 matches at 0 days, the rest a reschedule or a later call on
  the contact), and the card is created the same or the next day (1,136
  + 483 of 1,646). The 60-day window the Pipeline and DARTS cards use is
  therefore a superset; kept for one code path. 47 contacts have two
  cards; newest scored wins, as for the other cards.
- Coverage: of 3,873 booking calls since 2026-09-16, 1,538 have a 5-star
  card (1,532 scored > 0 %) and 1,598 a Pipeline card with stars
  (**Pipeline `Stars_Count__c` is a fraction of one, max 0.8 seen** —
  the two cards use different scales).
- Built: `SCORECARD_TYPE_FIVE_STAR`, a third scorecard subquery
  (`X5_Star_Score__c > 0` = scored, as `Stars_Count__c > 0` is for the
  Pipeline card), the grade prefers the 5-star card and falls back to
  the Pipeline card (the only source before 2026-09-16); payload gains
  `stars_exact` and `score_pct`, `source` is `five_star` | `pipeline`.
  The grade sort is `COALESCE(5-star stars, Pipeline stars × 5)`: two
  correlated subqueries per population row instead of one, both on
  `ix_sf_quality_scorecard_contact_type_date`. Client: the stars cell
  shows the rounded glyphs plus "3.4", tooltip "3.4 of 5 stars (69%) on
  the 5-star scorecard for …"; the column sub-label and the empty-cell
  tooltips say 5-star.
- Not done: a Grade filter (still the "Coming soon" placeholder), and
  per-criterion display of the 5-star card (the client has not asked).

## Hub vs auto-transcriber population delta — draft for the client (2026-10-08)

Spec: [hub-vs-transcriber-delta.md](hub-vs-transcriber-delta.md). The
poller (udab-server #774, 2026-09-26) transcribes wider than the Hub
shows: conversation calls, sales-enablement owners' calls on
non-Active accounts, and calls whose account later left Active. ≈ 2,000
transcribed-but-invisible calls per 14 days on PROD; Hub → transcriber
has no gap. The insights sweeper has no account rule, so the invisible
appointment/pitch ones still get Bedrock insights. Questions for the
client are in the spec; nothing decided.
**Corrected 2026-10-20:** Hub → transcriber does have a gap. CloudCall
confirmation / follow-up calls get their URL days later than the
poller's 24 h window and are never picked up (≈ 1,250 since
2026-09-01, ≈ 7 % of that class transcribed). Separately, every
pre-rollout call with a URL (created before 2026-08-24, ≈ 110,000
Hub rows since January, Orum and CloudCall alike) is `transcript_state
= pending`, which the AI cells render as "Transcribing…"
(`insightsState()` folds `pending` into `transcribing`). Client asked
on 2026-10-20 for honest wording for both: "not yet retroactively
transcribed" for pre-rollout calls. The "no recording URL" case already
shows "No recording" with the dialer named (shipped with the empty-cells
work). Spec: [../transcription/late-url-sweep.md](../transcription/late-url-sweep.md) (daily sweep + `queued` / `not_transcribed` states). Nothing built yet.

## Salesmanship scorecard — ready to merge (built 2026-10-08, rebased 2026-10-12)

Spec: [salesmanship-scorecard.md](salesmanship-scorecard.md) (branch `salesmanship-scorecard` in both repos, rebased onto upstream master 2026-10-12; the client's trigger change is live in all three orgs since 2026-10-08 and the client confirmed on 2026-10-12 that no other SF automation changes, so Caller stays the contact owner). AM fills
a five-criterion card in the flyout, written to Salesforce and upserted
into the mirror in the same request. Facts verified on the production
org and replica that outlive the spec:

- `Quality_Scorecard__c` record types are the "scorecards"; new ones
  arrive as record types (26 now; `Salesmanship_Scorecard` 2026-09-25,
  `X5_Star_Scorecard` 2026-09-15). Record type ids differ per org —
  resolve by `DeveloperName`, never hard-code for the sandbox.
- **Scorecards reach the mirror once a day (`sfdc-sync` ≈ 10:00 UTC)**;
  the hourly `sfdc-stream` skips `quality_scorecard`. A Hub write must
  upsert the mirror itself.
- **Exact card↔call link exists:** card `Call_ID__c` = `Task.Call_ID__c`
  (dialer id, on every 2026 call task). The Apex trigger overwrites
  `Caller__c`/`Account__c`/owner/managers from the Contact on insert
  and stamps `Task.Abstrakt_Scorecard_ID__c` (one slot, last writer
  wins) for any non-"Client*" card with a `Call_ID__c`. The Hub never
  reads that slot.
- PROD collation: `sf_task.Call_ID__c` is latin1, the scorecard's
  `Call_ID__c` is utf8mb4_0900_ai_ci, and **that is fine**: the Hub
  probes the scorecard index with the task's value, MySQL converts the
  narrower latin1 value to utf8mb4, and the covering lookup on
  `ix_sf_quality_scorecard_type_call_id` happens as-is (replicated
  PROD's charsets locally 2026-10-12; plans and timings identical to
  the matched case). The index-side column must be the wider charset
  or the same collation; the `Contact__c` trap is the reverse
  direction (indexed latin1 column vs utf8mb4 task column) and a
  same-charset, different-collation pair errors ("illegal mix").
  The first draft of migration `a1c3e5f7b9d2` converted the column
  to latin1; dropped on review, no PROD DDL beyond the columns and
  the index.
- **Planner trap, "newest card" subqueries:** `ORDER BY id DESC LIMIT 1`
  (or `CreatedDate DESC`) inside a dependent scalar subquery makes MySQL
  walk that ordering index backwards for every call without a card —
  minutes on the all-time population. The Salesmanship lookup is
  `MAX(id)` over the `(type, Call_ID__c)` index plus a PK lookup, with
  the aggregate on its own alias and `.correlate(SfTask)` (the plain
  model auto-correlates to the outer subquery's row). Local, 91k rows:
  filters ≈ 0.5 s (= default page), sort ≈ 1.7 s. The DARTS subquery
  survives because its index covers the `Appt_Date__c` range.
- Form copy (2026-10-19, proposed): the rubric on the form is no longer
  the Salesforce help text verbatim; it is a one-line summary plus a
  right/wrong example per criterion, in the client constants only. Keep
  the examples in the client's HVAC talk-track voice when editing.
- Writes go through `app/services/salesmanship_scorecard.py` and the
  sync's own upsert; record type ids are resolved by developer name
  (per-org ids). `vue-cli-service lint --fix <file>` lints the whole
  project despite the file argument — run it with `--no-fix` or
  revert the strays.
- Local Salesforce creds (sandbox in `sp_setting`, `SF_*` in `/.env`)
  were both dead on 2026-10-07; prod integration creds live in PROD
  `sp_setting` (`sfdc-prod-*`). Read-only use agreed by Tomas for
  schema inspection only. Sandbox login works again since 2026-10-08.
- **Re-parenting a migration without losing local data:** back up the
  table (`mysqldump` from `udab-db`), `alembic stamp <old parent>`,
  `alembic upgrade <new parent>`, `alembic stamp <ours>`; the columns
  our migration adds stay in place. Prove the chain from scratch with
  `FRESH=1 ./scripts/test.sh`.
- **`scripts/test.sh` defaults `TEST_DB` to `udab_test_001`**, but 216
  upstream tests assert the database is `udab_test` or `test_db` and
  error out otherwise (upstream mismatch, seen 2026-10-12). Run the
  full suite as `TEST_DB=udab_test FRESH=1 ./scripts/test.sh`.

## Empty cells: what a dash means — shipped (udab-server #796, udab-client #356; 2026-10-06)

Spec: [hub-empty-cells.md](hub-empty-cells.md). Client wants "—"
replaced by a reason. Five classes of empty (not on the call / not yet
/ never / blank in SF / a bug), counted on PROD; one word per cause.
**Shipped to PROD 2026-10-06.** Rule: "N/A" only where the column cannot apply to the
row (briefing columns on non-booking kinds, talk share before
2026-09-15); everything else names what is missing. Adherence column
hidden on the Pitches view. New item field `review_window_open`.

- **Bug, fixed (#796):** transcribed calls under `MIN_CALL_SECONDS` (20) never
  get an `sp_call_insight` row (`_select_work` filters them out), and
  the client reads "transcribed, no row" as Pending — 404 calls on
  PROD show "Pending" forever. Fix in the sweeper, not the API.
- **Sweeper leak, fixed (#796):** `_select_work` selects every disposition in
  `CALL_DISPOSITION_MAP` (Gatekeeper, Contact, Left Live Message
  included); `kind_for()` rejects them as `unsupported_disposition`.
  610 wasted rows, ~300/month.
- Model nulls are findings: every prompt field says "Null if none was
  stated", so "Not stated" is the truthful cell text; on PROD Budget
  is null on 84 % of completed appointment insights, Competition 61 %.
- Scorecards: a Pipeline card exists at booking but gets stars after
  the meeting; this month 618 of 934 appointment calls have a card and
  0 have stars. "Not scored yet" vs "Not scored" must split on the
  60-day window (`SCORECARD_WINDOW_DAYS`); DARTS is scored on only
  19–25 % of cards even when old.
- **Talk Tracks are on hold (client, 2026-10-06): archive all,
  redesign later.** `sp_call_adherence` has no row since 2026-09-25
  and none will come; the Hub's adherence column has no source.
  Proposed: hide it until the redesign.

## Hub sorting on every column but Callback — shipped 2026-10-07

Spec: [hub-sorting.md](hub-sorting.md) (PROD timings per candidate,
scorecard index A/B). Branch `hub-sorting` in both repos.

- **Sorting needs no index on the sorted column here.** The key select
  ranges `sf_task` on `ix_sf_task_disposition_created`, joins or
  subqueries the sort value per population row and filesorts; the sort
  column always lives on another table, so only the lookup index into
  that table matters, and every candidate had one. Cost is the lookup's
  rows per task × the (period-bounded) population.
- **Callback is the one column that cannot sort cheaply**: no row stores
  "next call on this contact", it is a self-join on `sf_task` that
  walks ≈ 24 tasks per contact (PROD: 2.9 s for a month of pitches,
  26 s all time). Showing it costs ≈ 50 ms per 200-row page because the
  item subqueries run per page row only. Sort it only after
  materialising `next_call_at` on the task (sweeper).
- **Scorecard sorts** (grade, DARTS) walk the contact's scorecards per
  task; `ix_sf_quality_scorecard_contact_type_date` (migration
  `c7e2a9d4f153`) cuts the rows read from ≈ 24 to < 1 on PROD data
  (PROD after deploy: all time 3.8–4.0 s → 0.83–0.86 s, month 0.5 s →
  0.11 s).
- **Migrations on deploy:** on 2026-10-07 a deploy left
  `alembic_version` behind and DevOps ran it by hand. udab-server #799
  (merged 2026-10-09) now gates prod like stage: a k8s Job runs
  `alembic upgrade head` and retags the image `prod-migrated-<sha>`
  before Argo deploys it. Still check the reader's `alembic_version`
  after every deploy that carries one.
- **Key select carries the sort value** (`sort_N` labels) so the outer
  page orders by `page_keys.sort_N` and never re-evaluates a subquery or
  needs the sort's join. Ordering by a select-list alias is
  plan-neutral on MySQL 8 (timed).
- **Nulls last in both directions** for insight, scorecard, email and
  adherence sorts (`NULLS_LAST_SORTS`): most rows have no value.
  Picklists (agreement to meet, objection handling) rank by meaning via
  a `CASE`, not alphabetically; keep `AGREEMENT_ORDER` /
  `OBJECTION_HANDLING_ORDER` in step with the client badge sets.
- Client: score and date columns open descending (`firstSortDir`),
  names ascending.
- Not built, noted: column hiding (Excel-style, per user) as its own
  feature — the client's "can't get everything in one view" ask.

## Hub query shape after the performance pass — shipped (udab-server #792, udab-client #352; 2026-10-01)

Spec: [hub-performance.md](hub-performance.md) (PROD measurements, the
rewrites timed on the replica, the covering-index A/B). No migration.

- **Default period is "This month"** (client ask, 2026-10-02):
  `DEFAULT_PERIOD` in `src/constants/appointment-calls.js`;
  `defaultFilters(today)` resolves its dates, so Clear filters and a
  first visit are bounded. A stored view with no period and no dates
  (including the pre-preset shape) falls back to it; only an explicit
  `period: "all_time"` is unbounded. The API is unchanged: no date
  params still means all time. This is the biggest first-load win —
  PROD default-view SQL ≈ 0.84 s → ≈ 0.14 s (appointments), ≈ 2.3 s →
  ≈ 0.38 s (pitches).
- **Count runs alongside the page query.** The list route takes a
  second reader session (`Depends(get_async_readonly_db,
  use_cache=False)`) and `list_calls(..., count_db=)` gathers the two
  statements; with one session (tests, other callers) it stays
  sequential. Wait = max(count, page) instead of the sum; matters on
  wide ranges. Each list request holds two pooled reader connections
  for its duration.

- **Page = keys first, items second.** `list_calls` sorts and limits a
  slim id select (`_population_select`, only the joins the filters and
  the sort reference, see `ListFilters.joins()` / `sort_joins()`), then
  `_base_select(keys)` joins the item columns and the seven correlated
  subqueries onto that page of ids. Any sort other than `called_at`
  used to evaluate every subquery for the whole population before
  sorting (PROD: 8–57 s); now ≈ 0.5–2 s.
- **Count takes only the joins its criteria need.** MySQL never drops
  an unused outer join; `teams` needs the account owner, `search` the
  owner/contact/lead, everything else none. −40–45 % on PROD counts.
- **`/filters` is one pass + a 5-minute per-process cache**
  (`FILTER_OPTIONS_TTL_SECONDS`): distinct `(AccountId, OwnerId)` pairs
  over the task side of the population, then the account rule and name
  lookups on that small set; the five lists are sorted in Python with a
  casefold key (the collation is case-insensitive). Tests call
  `reset_filter_options_cache()` between cases. PROD: 19 s → ≈ 1.2 s
  uncached.
- **GET routes use `get_async_readonly_db`** (reader endpoint, pool
  20 + 30); the export `POST` stays on the writer. The test harness
  overrides both dependencies.
- `population_filters()` is now `task_population_filters() +
  account_population_filters()`, so a task-only pass can be built.
- Local data: `scripts/local/seed_appointment_calls_enrich.py` adds
  scorecards, adherence and insights to the volume seed so the per-row
  subqueries have rows to hit; `explain_appointment_calls.py` compiles
  the new statements (including the one-pass `/filters`).
- Not done, by decision: the `sf_task` covering index (≈ 1.5 GB on
  PROD for another ≈ 2× on counts and an uncached `/filters`).
- **What this pass does not change: first paint of the default view.**
  The default `called_at` sort was already "sort first, subqueries for
  one page"; the branch saves only the count's unused joins there
  (local, last month, 200/page: 503 ms → 455 ms server). First paint is
  dominated by things outside SQL — see "First paint, measured" in the
  spec.
- **Local gotcha — collation drift.** PROD's `sf_task.WhoId` is
  `latin1_swedish_ci`, matching the scorecard model's `Contact__c`; the
  local `sf_task` is `utf8mb4_general_ci`. With mismatched collations
  the scorecard subqueries cannot use `ix_sf_quality_scorecard_contact`
  and the local page costs 3–4 s instead of 0.5 s. The enrich seed
  now aligns the local scorecard column to `sf_task.WhoId`'s collation,
  and gives local `sf_task.Call_ID__c` PROD's latin1 definition (a
  utf8mb4_general_ci task column against the scorecard's
  utf8mb4_0900_ai_ci errors with "illegal mix of collations", seen
  2026-10-12); PROD needs nothing. On Tomas's dev DB the drift is gone
  since 2026-10-12: the 19 Hub tables (and the FK columns pointing at
  them from other tables) were converted column by column to PROD's
  exact charset and collation after a byte-level check that no value
  would lose characters; both seed align steps are now no-ops there.
  Recipe: [infra/local-db-collation-align.md](../infra/local-db-collation-align.md). Bulk inserts also leave InnoDB stats stale for a
  while (the seed runs `ANALYZE TABLE`).
- Follow-up candidate: the `transcript_state` sort still runs its four
  job-task subqueries per population row inside the id select (PROD
  1.25 s, local 2 s); a LEFT JOIN to a "latest job task per Task"
  derived table would drop that to the default sort's cost.

## Filter bar aligned with Talk Track Adherence — shipped (udab-client c35a0d1; 2026-09-30)

Client asked that a filter over the same data look and work the same on
every page. The Hub's filter bar now uses the Adherence chrome; the
Adherence page changed only by extraction (no functional change).
Client-only; no server or data change. (Header corrected 2026-10-06:
this and the sections below were still labelled "unmerged" after they
shipped; the Pipeline-scorecard grade shipped as udab-server #787 /
udab-client #347.)

- **Shared pieces** (`udab-client/src/components/reports/`):
  `report-theme.css` (the `--report-*` palette, light + dark, on
  `.report-theme`), `ReportFilterPanel.vue` (card, heading, optional
  `actions` slot, `row g-3` body — controls go in `col-md-3`, a
  `.filter-break` div forces a new row), `ReportSelect.vue` (native
  select wrapper with the caret), `ReportDateRange.vue` (the popover,
  formerly `AdherenceDateRange`; `id-prefix` names its elements,
  `all-time-unbounded` makes "All time" clear both dates, emits `change`
  once on close when something moved). `useReportPeriod` (composable)
  holds the preset ↔ dates logic and the once-a-minute Central-day
  re-resolve; `onApply` fires when the tick moved the dates.
- **Hub filter state**: `dateRange` → `period` / `startDate` / `endDate`
  (default was `all_time`; **`this_month` since 2026-10-02**, see the
  performance pass above). Stored preferences are migrated on
  read (legacy pair → custom range; a stored preset is re-resolved
  against today, so "This month" follows the calendar).
- **Day bounds are Central now.** The list and export send
  `date_from` / `date_to` as UTC instants of Central midnight and
  23:59:59.999 (`centralDayStart` / `centralDayEnd` in
  `report-periods.js`); the server's `parse_date_bound` already takes
  the inclusive datetime path for these. Before, bare dates were read
  as UTC days while the column said CST.
- **Deliberately kept from the Hub, not Adherence**: commit on dropdown
  close, debounced search, Clear filters, per-user persistence,
  population-wide options (Adherence scopes options to the range).
- **Not aligned (decisions pending)**: Team stays the account owner's
  team over raw picklist values (Adherence: rep's team, active teams
  only, cascading rep roster); custom "To" is not clamped to today.
- Placement: the panel sits inside the Hub card under the view pills
  (title "Filters"); Adherence keeps its own card. Might move later.
- Order mirrors Adherence: call attributes first (Called, Kind,
  Recording, Search), then identities (Team, Rep, Account, Account
  owner, Industry), then the "Coming soon" placeholders.

## Call insights (AI extraction) — shipped (udab-server #778 + #783, udab-client #335; 2026-09-25)

Spec: [call-insights.md](call-insights.md) (its Implemented section is the
code map). Adherence-pattern feature: `sp_call_insight` (+ `_item`),
`call-insights-generate` sweeper, Sonnet via `app/services/bedrock.py`,
console item gains `insights`; client renders it in the table
(`AppointmentCallInsightCell.vue`), a flyout Insights tab, and a
client-safe switch that hides coaching and flags.

- **No local real-model path.** Local boto3 carries MinIO credentials, so
  the sweeper cannot reach Bedrock from the dev stack. A provider switch
  to the Anthropic API was built and dropped (dependency churn; see the
  spec). Prompt iteration happens in `udab-call-insights-poc/`; the
  server is tested against mocks. If the switch is ever revived: the SDK
  needs typing_extensions>=4.14, anyio>=4.10, idna>=3.18, h11>=0.16 with
  httpcore>=1.0.9, and Brotli>=1.2.0.
- **Kind comes from the disposition map**, not from the transcript row's
  `context_kind` (which means "appointment-email draft exists").
- **Deterministic corrections live in code, not the prompt**: swapped
  speaker labels are repaired before prompting (46+ calls in the booking
  corpus have them), asks after the agreement turn are dropped, stray
  quotation marks stripped. The model's own `speaker_labels_suspect` is
  kept as a secondary signal.
- **Local sample from production**: after `load_sample_calls.py`, run
  `scripts/local/sync_sample_from_prod.py` (host, VPN up, venv python) to
  copy the rows that surround the sample calls from the prod read replica:
  real contacts (company, email, mailing address; the sample tasks are
  re-pointed at them), later calls on those contacts, quality scorecards,
  adherence rows, Dani's summaries and highlights, and briefings with their
  images. Everything on the console then renders from production data
  except talk share (transcript JSON lives in S3, unreachable locally).
- **Local sample**: `scripts/local/load_sample_calls.py --tier core|wide|all`
  loads the PoC eval sets (real transcripts) as SF mirror rows; `--clean`
  removes them (marker `SMPL` in synthetic account/user/contact ids; task
  ids are the real SF ids). The volume seed's 14k fake transcripts are
  also eligible for the sweeper — always pass `--sf-task-id` locally.
- Gotcha: `.txt`-only transcripts (pre-JSON era and the local sample) give
  no `end` offsets, so `rep_talk_share_pct` is null for them.
- **Console columns that need no model** (2026-09-29): Company =
  contact `Company__c` (lead `Company`); DARTS = newest
  `sf_quality_scorecard` for the contact with `Appt_Date__c` within 60
  days after the call (scorecards never reference the Task; ~5 reviewer
  rows per appointment); Talk track adherence = completed
  `sp_call_adherence.adherence_pct`; Callback = first later `Call` task
  on the same contact (Salesforce follow-up tasks are essentially never
  logged: 1 open future task across 26k recent pitch contacts). All
  scalar subqueries on the list query.
- **Prompt r5** (supersedes r4 before merge): attendees (items), heat 0–5,
  objection handling, coaching note on bookings, timestamped moments
  (`start_seconds` on items, `agreement` item kind) — one migration
  `b8d4f0a1c2e3`; regrade after deploy. Scorecard components exposed as
  `scorecard` on the console item (no per-letter DARTS in Salesforce).
- **Building satellite fallback**: contact mailing address → Static Maps →
  S3 `building-images/{task}/{addr-hash}.png`; 7-day lifecycle rule on the
  prefix is the only invalidation (deploy checklist).
- Local dev API **does auto-reload**: the container runs
  `watchmedo auto-restart --pattern='*.py' -- uvicorn …`, so any `.py`
  change under `/app` (an edit, a branch switch) restarts the server
  process within a second or two. No `docker compose restart` needed.
  The container's own uptime does not change on a reload, so it says
  nothing about which code is loaded; check `docker logs` for
  "Started server process". (Corrected 2026-10-02: this note used to
  claim there was no reload. In-process state such as the `/filters`
  cache is lost on every reload.)

## Round 5 (Sales Enablement tab) — draft, questions with the client (2026-09-23)

Spec: [call-queue-sales-enablement.md](call-queue-sales-enablement.md).
The client asked for 16 Sales Enablement reps "under Reps"; prod shows
their calls are all on Prospect-status accounts or bare Leads, so the
`Active` rule drops every one. Proposed: a third tab over a second
population (`population=sales_enablement`, rep `Department`), not a
relaxed rule. Tab, department rule, Lead-only calls, same permission,
columns and export decided by Tomas 2026-09-23; open with the client
2026-09-24: whether an SE "Appointment" is an appointment booked for
an Abstrakt AE (decides if the Kind labels apply). Nothing built.

## Round 4 ("Download all") — shipped (udab-server d987f75, udab-client cb937b1; 2026-09-22)

Spec: [call-queue-download-all.md](call-queue-download-all.md). A
dedicated permission (`Download All Appointment Calls`) shows a button
that zips **every transcribed call matching the current filters** in
an AWS Batch job (`appointment-calls-export`), no table: the `POST`
pre-signs the 7-day download URL up front, the job writes a status
JSON next to the ZIP under `exports/appointment-calls/`, the page
polls and keeps the job in localStorage. The selected-rows export and
the job share one pipeline (`ExportArchive`, `iter_export_batches`,
`run_export`); `EXPORT_S3_CONCURRENCY` is 10 (boto3's pool size).
Merge checklist in the spec's "Follow-ups at PR time".

**Queue (2026-11-22):** the job runs on the dedicated `udab-exports-prod`
Batch queue (`queue="exports"` in `launch_job()`, name hard-coded in
`app/services/aws.py` like the `data` queue), no longer on shared
`main`. It is the only job there so far; `search-export`,
`smartlead-export` and `export-contacts` still submit to `main`.
## Round 3b — mockup-shaped presentation — shipped (udab-client #320; 2026-09-16)

Client-demo requirement: the page must *read* as the mockups taking
shape. Client-side only, on top of round 3:

- **Appointments | Pitches view switch** (nav pills) on the one page,
  mirroring the mockups' two consoles. Each view scopes the kinds
  bucket (the request now always sends `kinds`), restricts the Kind
  filter's options, and persists in view preferences (`view`).
- **Columns reordered/relabeled to the mockups** per view; built
  columns show real data, unbuilt ones a dashed **"Coming soon"**
  chip whose tooltip says what's pending (scorecard / AI phase /
  SF source). Mockup filters not built yet render as disabled
  "Coming soon" controls (grade; callback status / meat on the
  bone / asks).
- Our own columns (Kind, Transcript, Summary, Briefing) trail after
  the mockup set; selection/export unchanged. Header is no longer
  sticky — the mockup-wide table always horizontal-scrolls, and
  sticky can't survive an overflow wrapper.
- "Rep and owner" is one column (rep main; account owner · team
  sub), sorted by rep; account-owner sort still available via API.
  "Meeting date" sorts by call date until meeting-date sort lands
  (tooltip says so).

## Round 3 (consoles) — shipped (udab-server 07983d7, udab-client #320; 2026-09-15)

The Bucket-1 slice of consoles-mockup-analysis.md:

- **Account owner**: column (sortable, `account_owner_name`), filter
  (`account_owner_ids` over `SfAccount.OwnerId`), `/filters` gains
  `account_owners`. The join and item field already existed.
- **Meeting column + flyout Meeting tab**: the item's
  `appointment_email` payload gains `occurred_at`, `meeting_type`
  (contact snapshot `phone_in_person`), `address` (`resolve_address`
  over the snapshots) and `has_building_image`. Rendered as
  wall-clock — `appt_scheduled_at` is a local snapshot; the client
  formats the string (`formatMeetingTime`) instead of `new Date()`,
  which would shift it into the viewer's zone.
- **Building image**: `GET /appointment-calls/{id}/building-image`
  streams the stored `sp_appointment_email_image` bytes (property
  kind first, map fallback; population-gated, same permission). The
  client fetches it as an authed blob → object URL. No Google call,
  no key exposure.
- **Utterance end times**: `build_transcript_result()` now keeps
  `end` on every utterance in the stored result JSON — feeds future
  talk-share metrics; not backfillable, so shipped ahead of need.
- **Seed**: `seed_appointment_calls_volume.py` now writes
  `contact_snapshot` (meeting type + address) on seeded emails and a
  placeholder SVG building image for ~70% of them.
- Deliberately NOT built yet: meeting-date sort/filter (needs the
  email join in the access path — perf question), client-safe
  toggle (nothing to hide yet), highlight timestamps (prompt/QA).
- **Meeting type source — no meeting entity exists (verified on the
  PROD replica 2026-09-15).** The SF org models a booked appointment
  as mutable fields ON the person (`Appt_Scheduled_*` +
  `Phone_In_Person__c` on Contact; `Appt_*` also on Lead), one
  current appointment per person, overwritten on reschedule — hence
  the email pipeline's ContactHistory trigger + snapshot. SF Events
  (`sf_event`, 250k rows mirrored) are pitch-activity records
  (`Type='Pitch'`), not booked meetings, and carry no meeting-type
  field. `sf_contact` does not sync `Phone_In_Person__c`; the
  briefing `contact_snapshot` is the only local copy. PROD values
  over 5,391 emails: In Person 2,160 / Phone 1,693 / **Virtual 476**
  (not in the mockups) / null 1,062. Per-client default lives on
  `sf_qualified_appointment_sheet.Appointment_Process_Phone_or_In_Person__c`
  (3,096 of 8,565 filled).
  **Consequence:** `sp_appointment_email` is the de-facto meeting
  entity (one immutable row per booking flip). A meeting-type filter
  should promote `meeting_type` to a real indexed column on that
  table — stamped at creation, backfilled locally from existing
  snapshots (thousands of rows, one UPDATE, no SF re-sync). Do NOT
  add it to the `sf_contact` mirror: wrong grain (mutable per-person
  current value) and backfill would need an 11.4M-row contact
  re-sync. Meeting-date sort/filter rides the same join work
  (`appt_scheduled_at` is already a real column).
- Meeting data only exists for calls matched to a briefing; pitch
  rows show a dash by design.

Living doc. Update it when a decision or gotcha lands; the specs in this
folder are history. Paths are `udab-server/` unless stated. Verified
against the code on 2026-09-11 (branch `call-queue-2`). The appointment
*email* generation itself is Dani's surface and is not described here.

## Shape

One read view: `app/services/appointment_calls.py` + `app/routes/appointment_calls.py`
(server), `udab-client/src/pages/appointment-calls/*` + `src/constants/appointment-calls.js`
(client). Permission `VIEW_APPOINTMENT_CALLS` gates every route. No
work-state, no lifecycle, no writes — filters persisted per user via
`/view-preferences/appointment-calls`.

- **Population** (`population_filters()`): `sf_task` rows with
  `TaskSubtype = Call`, not deleted, `CallDisposition IN` the
  appointment **and pitch** buckets of `CALL_DISPOSITION_MAP`, on a
  Pipeline Client / Active account, `CreatedDate >= 2026-01-01 UTC`
  (`APPOINTMENT_CALLS_SINCE`; was the 2026-08-25 13:35 poller go-live
  until 2026-09-23, when per-account backfills of older calls proved
  possible — CloudCall URLs re-mint by call id, Orum audio from March
  still fetched — and the client asked to see them here. Prod
  population at the change: ~26k rows since go-live, ~176k since
  2026-01-01, ~406k with no floor; 2025 and earlier have zero
  transcripts, so the floor stays at 2026). Served by
  `ix_sf_task_disposition_created (CallDisposition, CreatedDate)`.
- **Kinds** — `booking | confirmation | follow_up | reschedule | pitch |
  pitch_follow_up`. Derived once at import from the fixed disposition
  lists (`KIND_BY_DISPOSITION` / `DISPOSITIONS_BY_KIND`); the kinds
  filter is a plain `IN` over the selected kinds' variants and the
  kind sort is a `CASE` over the same lists. **No `LIKE` in the access
  path** — data volume rules it out. A new disposition spelling needs
  a code change to `CALL_DISPOSITION_MAP` (and lands in a kind via the
  confirm/follow/resched chain, or pitch/pitch-follow-up for the pitch
  bucket). Pitch bucket is classified first because its strings contain
  "follow".
- **Transcript state** (`transcript_state()`): a `sp_call_transcript`
  row wins → `transcribed`; else the newest `sp_transcription_job_task`
  (highest id): completed/skipped **with** a key → `transcribed`,
  pending/transcribing → `transcribing`, failed or skipped-without-key
  → `failed` (unsupported vendor, permanent); else `pending` with a
  recording URL, `no_recording` without. Transcripts never regress.
- **Playback**: our saved copy (`audio_s3_key`, presigned 7 d) beats
  the vendor URL (may have expired). Saved audio is retained by an S3
  lifecycle rule; see call-queue.md.
- **Transcript key resolution** (flyout, download, export): newest job
  task with a non-null `transcript_s3_key`, else the conventional
  `sf-task-transcripts/{sf_task_sf_id}.txt`.

## Export (round 2)

- `GET /appointment-calls/{id}/transcript/download` → one `.txt`;
  `GET /appointment-calls/export?ids=a,b,c` → ZIP of the same `.txt`s
  (≤ 200 ids after de-dup, else 422; nothing exportable → **204**,
  the client's `api.download()` returns `false` and the page toasts).
  Ids outside the population or without a transcript are silently
  skipped — the population is authoritative.
- File = header block (Account, Contact, Rep, Team, Industry, Kind,
  Called in UTC, Duration m:ss, SF Task link; missing → `—`, lines
  never dropped), a 70-dash separator, then the transcript. Names:
  `<YYYY-MM-DD_HHMM>_<account-slug>_<sf_task_sf_id>.txt`;
  `appointment-call-transcripts_<YYYY-MM-DD>.zip` (since 2026-11-10 the
  stem follows the kinds: `pitch-call-…`, `call-…` for a mix). No manifest.
- Client selection: **only `transcribed` rows are checkable** (the
  header checkbox selects the page's transcribed rows); the Set
  survives sort/paging and clears when filters change; cap 200 with a
  toast. Rationale and the rejected "all rows checkable" lean:
  call-queue-round-2.md.
- `KIND_LABELS` in the service duplicates the client's kind labels for
  the header — keep them in step.

## Local testing

- **Volume seed:** `docker exec udab-server python /scripts/local/seed_appointment_calls_volume.py`
  (`--clean` to remove; `--calls-per-day`, `--since`, `--accounts` to
  resize). Marker `SEEDVL`; deterministic. Defaults give ~445k `sf_task`
  rows, ~14k population rows with the full transcript-state mix, real
  transcript `.txt` objects and small WAVs in MinIO, summaries,
  highlights, appointment emails, seed AMs with teams and seed reps.
  Grants the "Appointment Calls" permission to every `sp_role`. The
  round-1 scenario seed (`seed_appointment_calls.py`, marker `SEEDAC`,
  8 hand-picked rows) is independent and can coexist.
- **Query plans:** `docker exec udab-server python /scripts/local/explain_appointment_calls.py`
  runs `EXPLAIN ANALYZE` on the routes' real statements. On the seeded
  DB (2026-09-11) every query uses `ix_sf_task_disposition_created`;
  the cost that remains is proportional to the population, not to
  `sf_task`: default page ~70 ms, count ~200 ms, `kind` sort ~80 ms,
  `account_name` sort ~360 ms, `transcript_state` sort ~470 ms
  (correlated job-task subqueries per population row), `/filters`
  ~850 ms (four DISTINCT passes over the population). The population
  grows ~1,200 rows/workday, so count, non-date sorts and `/filters`
  scale with it — the first candidates for a fast follow (cache
  `/filters`, or a materialised kind/state column) rather than a new
  index.
- **API without the UI:** the JWT middleware compares first/last name,
  email, superadmin and the *computed* permission list against the DB
  user, so a hand-minted token must be built from the `sp_user` +
  `sp_role` rows (and PyJWT here returns bytes — decode it).

## Gotchas

- Long-running read jobs (the "download all" export, anything chunked
  over the reader session): `commit()` between chunks. SQLAlchemy
  autobegins a REPEATABLE READ transaction on the first query and
  keeps it until the session closes; on Aurora a read view held open
  on a reader pins undo purge on the writer. Read-only, so commit is
  free.
- Route order matters: `/export` and `/filters` are registered before
  `/{sf_task_sf_id}`.
- `transcript_text()` is `load_transcripts()` for one id — don't loop
  it for batches (it runs the full joined query each time).
- Tests must run through `scripts/test.sh` (ephemeral DB); the fixture
  prefixes (`00TACQ`, …) keep purges away from other tests' rows.
- The item shape's `kind` is a free `str` in the schema; the client
  falls back to rendering the raw value for unknown kinds.
