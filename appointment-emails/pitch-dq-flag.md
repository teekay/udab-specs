---
kind: spec
status: in-progress
area: appointment-emails
updated: 2026-10-26
repos: [udab-server, udab-client]
summary: "Pitches: Potential DQ column from the insights extraction checked against the CID qualifiers; filter, sort, no backfill."
---

# Account Management Hub — Potential DQ flag on Pitches

Status: IN PROGRESS 2026-10-26 — built the same day on `hub-insights-dq-flag`
in both repos, uncommitted, awaiting Tomas's review; the PoC prompt run
(see Rollout) is still to do. Analysis on local code, the local mirror and
the PROD reader (coverage checked from CANARO, see "PROD facts"). Deferred
by Tomas on 2026-10-22 to its own PR with a spec first ([NOTES.md](NOTES.md)).

Client ask (Anna, 2026-10-22 feedback doc, verbatim):

> Request for Pitches: Column for 'Potential DQ Flag'. If the analysis
> detects that something might have been referenced on the call that
> would disqualify it (based off of the qualifiers on the CID) we should
> flag it in the UI so that they can review those.

Anna, 2026-10-22: **no backfill until asked.**

Provenance: paragraphs tagged *[client]* restate the ask; everything else
is our inference and open to change.

## What "the qualifiers on the CID" are

The CID (Client Information Document) is the Salesforce object
`Qualified_Appointment_Sheet__c`, mirrored as `sf_qualified_appointment_sheet`,
linked to the account by `Account__c`, synced hourly by `sfdc-stream` and
daily by `sfdc-sync`. The qualifier text is **`Appointment_Qualifiers__c`**,
a mirror column holding the contract language, rich text:

> "Client agrees to meet with commercial or industrial businesses that
> have a minimum of 5,000 square feet or more or 60 full-time employees
> or more. In addition, qualifying businesses must have roofs that are
> three (3) or more years old…"; "10-200 users/workstations and
> interested in a conversation regarding IT managed services…"; "average
> monthly electricity expenditures of $35,000 or more"; "Must have a
> minimum of $3 million in annual revenue".

Titles ("President, Owner, C-level, Director of Facilities…"),
industries, size, and timing all sit inside that one paragraph.

### PROD facts (reader, 2026-10-26, Hub pitch population of the last 30 days)

| | |
|---|---|
| Pitch calls / accounts | 18,787 / 949 |
| Calls on an account with a live sheet | 18,500 (98.5 %), every one with qualifiers text |
| Calls whose sheet has `Appointment_Disqualifiers__c` or `Appointment_Qualifier_Value_1__c` | **0** |
| Sheets on those accounts | 958, one record type (`012G0000000qHOeIAM`, names like "Triple J Roofing LLC - CID") |
| Qualifiers length | avg 665 chars, max 3,028, 38 over 1,500; 860 of 958 carry HTML |
| Live sheets per account | 908 × 1, 22 × 2, 1 × 6; the newest always has qualifiers |
| Completed pitch insight rows | 21,586 in September, 16,720 in October so far (≈ 20k a month) |
| 5-star `Fits_Qualifiers_Score__c` | 0.0 on all 3,133 scored cards — the field is unused |

Consequences: the per-line `Appointment_Qualifier_Value_1..5__c` and
`Appointment_Disqualifiers__c` fields (raw JSON only, `sf__raw`; the
Engage adherence and the talk-track embed read them) are empty for this
population, so the loader reads **one mirror column and nothing from
`sf__raw`**. The second record type seen locally (`0124w000001Yw3ZAAS`,
1,207 sheets in CANARO's dump) does not occur on Hub pitch accounts;
the loader does not filter by record type, so it would be used if it
ever did. The cell will read "No qualifiers on CID" on ≈ 1.5 % of
pitch calls.

Local seed data cannot exercise this: 0 of 13,141 seeded pitch tasks of
the last 90 days sit on an account with a sheet. Dev needs a hand-made
sheet on a seed account (`SEEDVL` marker, as `seed_hub_feedback_fields.py`)
or the PROD sample path (`scripts/local/sync_sample_from_prod.py` does
not copy sheets today; add `sf_qualified_appointment_sheet` for the
sample accounts).

## Decision: one more field on the pitch extraction, no second model call

The ask is "the analysis detects" *[client]* — the analysis is the
existing call-insights extraction (`app/services/call_insight.py`,
Sonnet via Bedrock, one forced tool per transcript, stored once in
`sp_call_insight` and read by every consumer). The qualifiers become one
more block of the pitch prompt's user message and the payload gains one
list. Rejected: a second model call or sweeper per pitch (doubles the
spend and the state machine for ≈ 170 extra input tokens on average);
a rule engine over the qualifiers text (free-form contract prose, no
structure to parse).

Pitches only, as asked. The field goes on `PitchInsights`, not the
shared base, so appointment rows are untouched.

### What counts as a potential DQ

The model lists **qualifier concerns**: statements by the prospect
about their own business that contradict a qualifier on the CID. Each
concern cites the prospect's turn, the verbatim quote, the qualifier it
conflicts with, and one sentence of why. The flag is "the list is not
empty"; the count is the list length.

Not a concern (prompt text, not code): a qualifier the call never
touched; a number the rep proposed and the prospect merely agreed to
(the existing grounding rule); a fact about some other company; a
gatekeeper's inability to answer; a do-not-call request (its own badge
already); "not interested" (an objection, not a disqualifier); a
procedural line on the sheet ("must verify address", "PSM must review
calendar invites") — those bind the rep, not the prospect. Not fitting
the *title* qualifier is a concern only if the prospect states their
role on the call (the Salesforce title is context, not a finding —
consistent with the grounding rules).

When no qualifiers are on file the block is absent and the list must be
empty; the service records that nothing was checked (below) so the cell
never reads "No concern" for an unchecked call.

## Server (`udab-server`)

**Prompt** (`app/prompts/call_insights_pitch.py`, `call_insights_common.py`):
`PROMPT_VERSION = "r6"`. New model `QualifierConcern(turn: int, quote: str,
qualifier: str, concern: str)`; `PitchInsights.qualifier_concerns:
list[QualifierConcern]`. `build_user_message` takes `qualifiers:
str | None` and, when given, adds a `<client_qualifiers>` block between the
context and the transcript, introduced as the client's appointment
qualifiers from the CID, quoted as data. The SYSTEM text gains the field
definition and the exclusions above.

**Loader** (`call_insight.py`): `load_qualifiers(db, account_sf_id) ->
tuple[str | None, str | None]` (text, sheet sf_id): live sheets for the
account (`IsDeleted` false or null) ordered by `LastModifiedDate` desc,
first one with non-empty `Appointment_Qualifiers__c`; `strip_html` (from
`call_adherence.py`); a 6,000-character guard (PROD max 3,028, so it
never truncates). Called for pitch kind only, after the account lookup.
The sheet id and text length go into `validation_flags` as
`note:qualifiers from <sf_id>, N chars` (or `note:no qualifiers on file`)
so a reviewer can find the sheet the flag was judged against; nothing
else is snapshotted (the concern item carries the cited qualifier).

**Validation**: each concern through the existing `check_turn`
(speaker Prospect) and `check_quote`; findings stored as today
(`error:` / `warn:` flags, field kept). No deterministic post-processing.

**Storage** — one column, one item kind, one migration (raw SQL, parent =
current head):

- `sp_call_insight.dq_concern_count INT NULL` — null = not checked (no
  qualifiers on file at generation, or a pre-r6 row), 0 = checked and
  clean, N = flagged with N concerns. Same precedent as
  `close_attempt_count`: the count is what the filter and sort read.
- `sp_call_insight_item.kind = 'dq_concern'` (fits `String(20)`; comment
  updated): `position`, `turn`, `start_seconds` (as objections, so the
  flyout can list them as moments), `label` = qualifier, `text` =
  concern, `quote` = quote. `_items()` gains the loop; `SCALAR_FIELDS`
  unchanged (the count is set in `generate_insight` like the other
  counts: `len(list)` when a qualifiers block was fed, else `None`).

**API** (`appointment_calls.py`, `schemas/appointment_calls.py`):
`INSIGHT_SCALARS` += `dq_concern_count`; `INSIGHT_ITEM_LISTS` +=
`dq_concern → dq_concerns`; `AppointmentCallInsights` gains both. The
`prompt_version` already in the payload tells the client whether the row
predates the check.

**Filter** *[inferred: "so that they can review those" needs a way to
list them]*: `dq` = `flagged` (`dq_concern_count > 0`) | `clear`
(`= 0`); a Pitches filter like `heat` / `asks` (`JOIN_INSIGHT`,
`DQ_FILTER_TOKENS`, 422 on anything else). Unchecked rows match neither.

**Sort** *[inferred]*: `dq` on `CallInsight.dq_concern_count`, in
`NULLS_LAST_SORTS`, `JOIN_INSIGHT`; flagged first when descending.

**Sweeper** (`call_insights_generate.py`): no change. New pitch rows get
r6 from the deploy on. `--regrade` would reselect **every** completed row
behind r6, appointment rows included (it has no kind filter) — do not run
it (Anna). PROD produces ≈ 20k pitch insight rows a month, so a one-month
backfill is ≈ 20k Sonnet calls (≈ $0.025 each, ≈ $500); if it is ever
asked for, add `--kind pitch` and `--since` to `_select_work`'s retry
filter first.

**Tests**: `test_call_insight_service.py` (qualifier loading newest-first,
HTML stripped, concern validation through the turn and quote checks),
`test_call_insights_generate.py` (pitch call with a sheet → count and
items persisted; without a sheet → count null and the note; appointment
call → no qualifiers loaded), `test_appointment_calls.py`
(`dq=flagged|clear`, 422, sort nulls last, payload fields). Run only via
`TEST_DB=udab_test ./scripts/test.sh tests/...`.

## Client (`udab-client`)

- **Column** on Pitches, `{ key: 'dq', label: 'Potential DQ', sub: 'vs. CID
  qualifiers', insight: true, sortField: 'dq' }`, placed after "Meat on the
  bone" *[inferred: next to the other review-first signal]*; `firstSortDir`
  descending. Hideable like every column; not in `CLIENT_SAFE_HIDDEN_KEYS`
  (the switch is dormant in the template anyway; the flag is about the
  prospect, not rep coaching).
- **Cell** (`AppointmentCallInsightCell.vue`, `field === 'dq'`, in
  `EXPANDABLE_FIELDS`): count > 0 → warning badge "Potential DQ · N" with
  the concerns stacked beneath (quote, then the qualifier in the
  `insight-key` style; two shown, "+N more", click expands); count = 0 →
  muted "No concern"; count null and `prompt_version` ≥ r6 → muted "No
  qualifiers on CID" (tooltip: the account's CID has no qualifiers in
  Salesforce); null and an older version → muted "Not checked" (tooltip:
  generated before qualifier checks, October 2026). Other states use the
  existing placeholders (`insightsState`). Add the three empties to
  `EMPTY_TEXT` / a small `dqEmpty(row)` helper next to `talkShareEmpty`;
  a `DQ_SINCE_VERSION = 'r6'` constant with a numeric compare on the
  `r<N>` suffix is enough.
- **Flyout** Insights section: a "Potential DQ" card for pitch rows:
  badge or "No concern" / the two unchecked texts, then each concern as
  `mm:ss` (from `start_seconds`), the quote, the qualifier, the why.
  Visible in client-safe mode.
- **Filter bar**: "Potential DQ" select (Any / Flagged / Clear) in the
  Pitches group next to Appointment asks; `filters.dq` defaults to
  `'any'`, sent only on the Pitches view (`buildListParams`), stored and
  sanitised in the view preferences like `asks`.
- Tests: constants (`buildListParams`, `sanitizeViewPreferences`,
  `dqEmpty`), cell states, page column, flyout card. Run inside the
  container (`npx vitest` there).

## Built (2026-10-26, uncommitted)

Server, as specified above: prompt r6 (`QualifierConcern`,
`qualifier_concerns`, the `<client_qualifiers>` block), `load_qualifiers`
(+ `QUALIFIERS_MAX_CHARS`), validation, `dq_concern` items, the
`dq_concern_count` column (migration `c4d7e2a9f1b3`, parent `a6f8d9517203`),
`dq` filter and sort, `dq_concern_count` / `dq_concerns` on the item. Tests:
110 pass across the service, sweeper and Hub files (`TEST_DB=udab_test`).
Client: `DQ_OPTIONS`, `filters.dq`, `dqEmpty` / `promptRound`, the Pitches
column after Meat on the bone, the cell (badge + quote stack, three empty
texts), the flyout row under Objection handling, the filter select. Tests:
127 pass in the Hub files; whole suite run noted in NOTES.md. The local dev
DB is migrated; seed accounts carry no sheet, so a local pitch row only
shows "No qualifiers on CID" once regenerated.

## Rollout and cost

- Migration on deploy (the k8s Job runs it; check the reader's
  `alembic_version` after).
- No regrade, no backfill *[client]*. Pre-deploy pitch rows read "Not
  checked"; the Hub's default "This month" window fills with checked
  rows within weeks.
- Spend: ≈ 170 input tokens per pitch call on average (665 chars), ≈ 750
  at the longest sheet, on top of ≈ 3.6k today; ≈ 3.4M extra input tokens
  a month at 20k pitch rows, ≈ $10 a month on Sonnet.
- Prompt check before the PR: the PoC harness now lives at
  `udab-call-insights-poc/` in this workspace (fetched from CANARO
  2026-10-26, prompts synced to r6, `--qualifiers` sidecar added, fake
  transport smoke-tested; the Software Advice export it samples is at
  `~/Downloads/Abstrakt/software-advice-2026-call-transcripts_2026-09-17.zip`).
  Judge: no concern without a prospect quote, no concern on an untouched
  qualifier, the "rep proposed, prospect agreed" trap avoided, no
  concern raised from a procedural line.
  - Run 1 (2026-10-26, `out/pitch_core_r6`, Sonnet over the Anthropic
    API, 12 core calls, qualifiers for 11 of their 12 accounts pulled
    from the reader into `sample/qualifiers.csv`; one account has no
    sheet and correctly reads "not checked"): 9 concerns on 7 calls.
    All 9 cite a prospect turn with a verbatim quote (one fuzzy match);
    the "Required Probing Question" lines were never used as a
    qualifier; the rep-proposed trap did not arise. Failure: the
    Software Advice sheet says "interested in Software Advice services",
    so "no need", "not solving a problem I have" and "I'm not gonna
    schedule" were flagged as qualifier conflicts although the prompt
    sends objections elsewhere (3 of 9); two more were inferences ("new
    in the role may mean no authority"; an office manager who defers to
    the pastor, though the sheet accepts an influencer). Clean hits: a
    software implementation finished in February against the 12-month
    decision window; a prospect who consults on ERP software himself.
  - Prompt wording tightened after run 1 (still r6, nothing deployed):
    interest, need or willingness to meet is never a concern even when
    the block asks for an interested prospect; the quote itself must
    establish the conflict ("may"/"suggests" does not count; a role,
    tenure or referral to a colleague is not a conflict; meeting any
    alternative the qualifier allows is not a concern). Harness prompts
    re-synced. `sample/qualifiers.csv` now covers all 32 sample calls
    (28 of 31 accounts have a sheet).
  - Run 2 (`out/pitch_all_r6b`, all 32 sample calls, 28 checked, 4
    accounts without a sheet; ≈ $0.78): every run-1 failure gone. 12
    flagged; 7 defensible (three fresh multi-year contracts, "two to
    three years", a CFO wanting a full year, an office manager naming
    the real decider, the ERP consultant), 5 not: a concern on the
    absence of a statement ("I do. How can I help you?"), an invented
    fit qualifier (inventory size), "not a priority" as a KDM concern,
    "could be outside 12 months" with no timeline given, and a quote
    read backwards (the owner delegating makes the prospect the decider).
  - Wording tightened again (still r6): the absence of a statement is
    never a concern; a timing qualifier is conflicted only by a stated
    date, duration or commitment outside its window, "no plans" / "not
    a priority" / an unspecified trigger is an objection; only
    qualifiers written in the block count, never a fit judgement.
  - Run 3 (`out/pitch_all_r6c`, same 32 calls, ≈ $0.78): 6 flagged of
    28 checked, all five run-2 false positives gone. Five are timing
    conflicts on a verbatim prospect statement ("two to three years",
    "if that's ten years we keep with them", a three-year MaintainX
    renewal, TriNet until next year same time, a CFO wanting a full
    year); one is still the owner-delegates quote, now hedged. Lost
    against run 2: the February implementation and the consultant (no
    stated timeline / not a qualifier) and the office manager deferring
    to the named decider (the sheet accepts an influencer): consistent
    with the rules, the account manager still sees them as objections
    and in reason_to_call_back. One unrelated strict-model failure
    (`competition` returned as an object) and one unrelated
    close-attempt quote miss: model noise the server already treats as
    a failed row / validator error. Verdict: the wording in the branch
    is what ships with r6. Server call-insight tests re-run after the
    wording change: 110 pass.

  - Run 4, the real population (2026-10-26/27, `out/week_2026-10-27_r6c`,
    run 3 wording): Tomas's Hub "Download all" of last week's Pitches
    view, 328 calls over 52 accounts, every account with a live sheet,
    46 distinct sheets, 36 with a number (5,000 sq ft, 40 employees,
    $5M revenue, 10 properties, 10-200 workstations, "no public
    bidding"). Sidecar keyed by task id via
    `scripts/fetch_qualifiers.py sample/week_2026-10-27_ids.txt`. Finished:
    326 of 328 judged (3 strict-model failures, none on the DQ field),
    77 flagged, 86 concerns, 24% of calls, 10 concerns hedged with
    may/suggest/could; $7.14 at list price (2.1M input tokens). Strong hits on the concrete sheets ($1.5M vs
    $5M, "just this property" vs 10, secretary vs titled roles,
    all-volunteer vs 10-200 workstations, contract to 2028 vs 6
    months, "we bid out every project" vs the public-bidding
    exclusion, tenant whose landlord decides vs KDM). Recurring
    misses, each seen at least twice, for the next wording pass:
    (a) self-cancelling concerns whose own text says the qualifier is
    met ("24/7 confirms the hours qualifier", "a dozen workstations is
    inside 10-200", "later confirmed being an influencer"); (b) the
    procedural "first attempt to schedule within 3 business days" line
    used as a timing qualifier; (c) "may"/"suggesting" hedges still
    present; (d) "we paint in house" / "I do it myself" / "no painting
    at a manufacturing facility" raised against "interested in
    Commercial Painting": partly a fact about the business, partly the
    interest objection. (d) is a product question for Anna, not a
    prompt fix: is "this business has nothing to paint" a DQ fact for
    review or an objection? Decide before touching the wording.
    Side finding, not DQ-specific: three quotes were flagged "joins
    fragments with an ellipsis" although they are verbatim, because
    Deepgram writes pauses as "..." into the turn itself. The server's
    `check_quote` has the same rule; the flag is only recorded on the
    row (`validation_flags`), the concern is still stored, so it is a
    cosmetic false alarm. Fix when convenient: skip the ellipsis rule
    when the cited turn itself contains the ellipsis.

## PROD probe

`udab-server/scripts/local/pitch_dq_flag_prod_checks.sql` (gitignored,
also on CANARO): seven read-only statements over the Hub pitch
population of the last 30 days — coverage of sheets and of the three
qualifier fields, length distribution, sheets per account, record types,
ten sample sheets, pitch insight rows per month, the 5-star fit field.
Ran 2026-10-26 from CANARO (VPN up, reader by IP `10.211.61.221`: with
the VPN up CANARO resolves no DNS). Results are the table above.

## Not built, by decision

- Appointments view: the shared `InsightsBase` would carry the field to
  bookings in one line. Not asked. (The 5-star card's
  `Fits_Qualifiers_Score__c` is 0 on every scored card, so there is no
  human grade to defer to either.)
- A fit verdict (`fits` / `concern` / `unknown`) from the model: derived
  from the list instead.
- A snapshot of the qualifiers text per row: the cited qualifier on each
  concern plus the sheet id note is what a reviewer needs.
- Reading `Appointment_Disqualifiers__c` / `Appointment_Qualifier_Value_N__c`:
  empty on every Hub pitch account on PROD. Add them to the loader if the
  client starts filling them.
- Export: the transcript ZIP export carries no insight fields today; no
  change.

## Open questions for Anna

- Does a flagged pitch need an action beyond review (e.g. a DQ outcome on
  the contact, as `DevOutcome__c = 'Appt Disqualified'` exists)? The Hub
  writes nothing to Salesforce for this in v1.
- Explicit disqualifiers: the CID's disqualifier fields are empty on
  every Hub pitch account. If the client has disqualifying rules that are
  not in the qualifiers paragraph, where do they live?
