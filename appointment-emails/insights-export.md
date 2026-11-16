---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-11-10
repos: [udab-server, udab-client]
summary: "Hub: CSV per transcribed call with the table's visible columns (call facts + AI insights), selected rows or a job."
---

# Call insights export (CSV)

Ask (Anna, relayed by Tomas, 2026-11-07): the client's CEO/CMO want to
export the AI insights of the transcribed calls out of the Account
Management Hub. Same scope as the transcript export ([NOTES.md](NOTES.md)
"Export (round 2)" and [call-queue-download-all.md](call-queue-download-all.md)):
the checked rows, and every row matching the filters in the background.
Only the basic call identifiers, then the insights. Built 2026-11-07 on
`hub-insights-export` in both repos.

## Shape

- **One CSV, one row per transcribed call**, the same rows the transcript
  export covers (ids outside the population or without a transcript are
  skipped; `transcribed` is the checkbox rule). A transcribed call whose
  insights are not completed keeps its row with the identifier columns
  filled, an `Insights` status cell (Pending / Failed / Call too short /
  No transcript / Not analysed) and blank insight cells, so nobody
  wonders where a call went.
- **Columns**: identifiers (SF Task ID, Called UTC, Call Result, Account,
  Contact, Rep, SF Task link), status (Insights, Insights generated UTC),
  then the appointment section, the pitch section and the section both
  views share. A section is present when the export holds a call of that
  kind **or a completed insight row generated under that kind** (the
  sweeper stamps the kind at generation time and never regenerates a
  completed row, so a pitch re-dispositioned to a booking keeps pitch
  insights, and the flyout renders by the stored kind). The views scope
  kinds, so in practice an Appointments export has no pitch columns and
  vice versa; "Download all" decides from the `kinds` filter (none =
  every kind) plus one DISTINCT over the matching rows' stored kinds.
  Review 2026-11-08 (Codex) caught the stored-kind case and a talk-share
  rounding mismatch (now half-up like the flyout's `Math.round`). Graded fields read like the flyout ("4 of 5 — Decision
  window stated"); lists are one cell with one line per item; booleans
  are Yes/No; a fact the model did not find is blank. Coaching notes and
  flags are included: the audience is the client's executives, not the
  client's prospects (the client-safe view hides them for screen shares).
  Generation metadata (model, prompt version, validation notes) stays out.
- **CSV mechanics** (the multi-line fields are the point of the exercise):
  RFC 4180 through Python's `csv` module, `\r\n` between records, newlines
  inside a cell normalised to `\n` and the cell quoted; a UTF-8 BOM so
  Excel reads em-dashes and curly quotes; a cell starting with `=`, `+`,
  `-` or `@` gets a leading space so no spreadsheet evaluates it. Excel,
  Numbers and Google Sheets open the result with the line breaks inside
  the cell.
- **Endpoints**: `GET /appointment-calls/export?ids=…&format=insights`
  (≤ 200 ids, 204 when nothing is exportable; `format=transcripts` is the
  default and unchanged). `POST /appointment-calls/exports` takes
  `format` next to the filters; the job uploads `.csv` instead of `.zip`
  and the pre-signed URL names `appointment-call-insights_<date>.csv`
  with `text/csv` (scoped by view since round 3, below). Same status
  object, same permission
  (`Download All Appointment Calls`), same 7-day TTL. No table, no
  migration, no new permission.
- **Client**: the "Export selected" and "Download all" buttons become
  split buttons; the main part keeps today's transcript action, the caret
  lists Transcripts (ZIP) and AI insights (CSV). The job pill and the
  ready button carry the format; the confirmation names it.

## Round 2 — the table's columns (client ask, 2026-11-10; built on `hub-insights-export-cols` in both repos)

Anna, verbatim: "It should have basically the same columns that show up
in the table. Unless, an image or something that would break the
export." Decisions (Tomas, 2026-11-10): the **visible** columns, not the
view's full set (the Columns menu keeps shaping the table and now shapes
the export with it); **no Recording** column (expiring links); **no
Salesmanship** for now; call times **in Central**; CSV column order =
table order.

- The client sends `columns` = the keys of the visible columns in table
  order (`exportColumnKeys`: every active column except `export: false`,
  which marks Salesmanship on both views and the Pitches recording
  player) on the GET and in the job request; the job gets `--columns`.
- The server expands each key into one or more CSV columns
  (`TABLE_COLUMNS`, keyed like the client's `APPOINTMENT_COLUMNS` /
  `PITCH_COLUMNS` — keep in step): Rep and owner → Rep, Account owner,
  Team; Meeting date → Meeting date (the briefing's wall-clock snapshot),
  Meeting type; Building → Building address; Opportunity grade →
  Opportunity grade ("3 of 5"), Grade source (5-star / Pipeline card);
  Dev phase → Dev phase, Dev outcome; Duration → Call duration, Rep talk
  share %; Callback → Next call (CT), Next call result; Urgency,
  Decision maker, Agreement, Meat on the bone → value + evidence/quote;
  Close attempts → count, quotes, Prospect offered the meeting;
  Objections → count, details; Flags → Flags, Do-not-call requested,
  Wrong contact. `call_date` adds nothing (Called is always on),
  `salesmanship` adds nothing. A header appears once when two keys share
  it (`duration` and `talk_share`).
- Always on: `SF Task ID`, `Call date (CT)` first (named like the Pitches
  column; the Appointments table shows the same time under Meeting date);
  `Insights`, `Insights generated (CT)`, `SF Task` last. Unknown keys → 422 (GET and POST) or a
  failed job, so client/server drift is loud.
- Without `columns` (API callers) the sheet is every table column of the
  views present, kinds decided as in round 1 (call kinds ∪ stored
  insight kinds; the job runs the DISTINCT only on this path).
- Gone from round 1's sheet because the table does not show them:
  Meeting format, Meeting agreed.

## Round 3 — tweaks (Anna, 2026-11-10; same branches)

- **File name per view.** Anna: "when you export the pitches, it exports
  as appointment call insights. can we just make sure it's call insights
  or something generic". The kinds decide the stem, both formats, both
  paths (`export_scope`): all appointment kinds →
  `appointment-call-insights_<date>.csv`, all pitch kinds →
  `pitch-call-insights_<date>.csv`, a mix or no kinds → `call-insights_…`
  (likewise `…-call-transcripts_<date>.zip`). Selected rows read the kinds
  off the exported items; the job's pre-signed URL reads the `kinds`
  filter at POST time (the client always sends the view's kinds).
- **Columns control moved** from the page header to a strip between the
  filter bar and the table, with the call count; the header keeps views
  and exports only. Makes room for "Select all" next to Export selected.
- **Select all within the filters**, with a ceiling: pending.

## Fixed in passing

`AppointmentCallExportRequest` lacked the filters added since round 4
(`salesmanship`, `sales_manager_ids`, `heat`, `asks`, `grade`,
`dev_outcomes_exclude`), so "Download all" silently ignored them
(Pydantic drops unknown fields). They are on the schema now and reach
the job.

## Not built

- xlsx output. CSV was asked for; if the executives' tooling mangles
  the multi-line cells, an `.xlsx` writer is the fallback (openpyxl is
  not a dependency today).
- The Potential DQ flag column: its branch (`hub-insights-dq-flag`) is
  unmerged; it slots into `TABLE_COLUMNS` under its table key when it lands.
