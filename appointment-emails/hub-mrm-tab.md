---
kind: spec
status: done
area: appointment-emails
updated: 2026-12-21
repos: [udab-server, udab-client]
summary: "Hub MRM tab: Gong MRMs scored with Engage's 10-point prompt, rolled up per Pipeline account. Merged; deploy steps open."
---

# Account Management Hub — MRM tab

Client brief: "MRM Tab" (Anna, 2026-11-23) plus `mrm-scoring-source.zip`, the
Engage code that scores MRMs today. Engage is the reference, not a template.
Built 2026-11-25 on `mrm_tab`; merged to master 2026-12-07 (udab-server #921,
udab-client #435). Filters followed 2026-12-09 (#927, #439).

Engage's own guide to its scorecard, dated 2026-12-15:
[engage-mrm-scorecard-handoff.md](engage-mrm-scorecard-handoff.md). It defines
how each Engage number is computed, which is what the pre-deploy comparison
below needs. Our prompt copy is from the 2026-11-23 zip; if Engage has bumped
`MRM.V` since, scores are no longer comparable.

## What it does

A third tab in the Hub, beside Appointments and Pitches, behind its own
permission. Per account it shows the most recent scored Monthly Results
Meeting; drilling in shows the account's MRM history; opening a meeting shows
the summary, the ten-item checklist, the coaching note, what the client
raised, wins, churn signals and a link to the Gong recording.

## Decisions

| Decision | Source |
|---|---|
| A meeting rolls up to every **Active Pipeline Client** account Gong linked to the call itself. No "one home" rule. | Anna 2026-11-25: "If associated to Pipeline in any way, we should have it roll up" |
| A meeting with no Pipeline Client account (Agency only, or no account) is discarded before the model is called. | Same message |
| Non-Active accounts are skipped too: a meeting linked only to them is never read, and they get no roll-up row. Status is taken when the meeting is scored. | Tomas 2026-11-25 (the tab only lists Active accounts, so a backfill would pay for meetings nobody sees) |
| No backfill at launch. The scheduled run starts at `SCOPE_START`; `--since` / `--until` run a backfill later. | Tomas's default |
| Level 1 lists the Hub's own accounts (Pipeline Client, Active), including ones with no MRM ("No MRM on record"). | Brief section 3 + Hub population |
| The tab needs the Hub permission **and** `MRM`. One permission shows everything; no per-person limits. | Brief section 2.5 |
| VP roll-up, person tables, floor tiles and CSV export are out of scope. | Brief section 4 |
| Sonnet on Bedrock, forced tool call; Engage's prompt body is kept character for character. | Engage uses Sonnet |

## Source data

The brief names `gong_call_insight*`. Those tables (`sp_gong_call_insight`,
`_item`, `_rep`) hold the Revenue Hub's sales-deal insights and contain only
sales calls. The scorer reads the raw Gong mirror instead:

| Needed | Where |
|---|---|
| Call id, title, start, length, recording link | `gong_call` |
| Participants, side, title | `gong_call_party` (`affiliation`) |
| Transcript by speaker | S3 `gong-transcripts/{gong_id}.json`, joined by `speaker_id` |
| Salesforce accounts | `gong_call_sf_object`, call-level rows (`gong_call_party_id IS NULL`), `object_type = 'Account'` |
| Pipeline or not | `sf_account.RecordTypeId = SfAccount.PIPELINE_CLIENT` (`012A0000000kZfwIAE`); Agency is `AgencyClient` |

## Which meetings are read

1. Not private, ended at least an hour ago, started on or after the scope start.
2. Title names an MRM (`\bMRM\b`, monthly results, results meeting, monthly
   review, monthly recap) **or** `gong_call.call_type = 'account_management'`.
3. Linked to at least one Hub account (Pipeline Client, Active), the same
   `account_population_filters()` the rest of the Hub uses.
4. Settled without the model: under 5 minutes (`too_short`), no transcript
   after 14 days (`no_transcript`), fewer than 3 client lines or no Abstrakt
   line (`one_sided`).
5. The model classifies the call. Only `mrm` is scored; the other six types
   keep a row with `scored = 0`, so they are never paid for twice.

`call_type` alone cannot find MRMs: 65% of MRM-titled calls on PROD are
labelled `sales`, because the label rule files calls on accounts that are no
longer current clients as sales. That is why the title rule runs across both
labels.

## Storage

- `sp_gong_mrm_score`: one row per call read, keyed by `gong_call_id`. Holds
  the cleaned fields the tab shows, the model's full reply (`reply`), the
  prompt version, model id, token counts and the claim/retry columns.
- `sp_gong_mrm_score_account`: one row per linked Active Pipeline Client account.

Migration `c7d2a94e1b36`.

## Job

`gong-mrm-score` (AWS Batch, same pattern as `gong-call-insights-generate`):

- `--since` / `--until`: US Central days; `--since` may go before the scope
  start, which is how a backfill runs.
- `--call-id`: named calls, whatever their date, title or call type.
- `--regrade`: redo completed rows on an older prompt version.
- `--dry-run`, `--limit` (50), `--concurrency` (4).

Newest meeting first. A failure counts an attempt and releases the claim; a
row parks after 5 attempts.

## API

`/account-mrms`, reader connection:

- `GET /accounts` — `search`, `state` (all | with | without, judged within the
  date range), `account_ids`, `account_owner_ids`, `success_lead_ids`,
  `date_from`, `date_to`, `sort` (account | last_mrm | score | churn), `dir`,
  paging.
- `GET /filters` — options for the account, owner and Success Lead pickers.
- `GET /accounts/{account_sf_id}/meetings` — every scored MRM, newest first.
- `GET /meetings/{id}` — one scored MRM in full.

Item, churn and PSS labels are sent with each meeting from
`app/constants/mrm.py`, so the client keeps no second copy of the scorecard.

## PROD numbers (read replica, 2026-11-25)

- `gong_call`: 75,345 calls from July 2023; about 98% have a transcript; none
  private, none internal.
- About 450 MRM-titled calls a month; November had 576 candidates under the
  rules above as of the 25th (319 titled, 257 untitled account-management),
  roughly $30 a month at Engage's $0.05 a meeting.
- Of 2,156 MRM-titled calls since July: 62% link to exactly one Active
  Pipeline account, 11% to two or more, 18% only to Pipeline accounts that are
  no longer Active (skipped), 9% to no Pipeline account (discarded).
- Candidate selection for a month runs in about 0.4 s.

## Before deploy

PROD read replica, 2026-12-21: the scorer is running (1,096 rows, calls from
2026-11-02 to 2026-12-21; 537 scored MRMs). No `sp_role` lists the `MRM`
permission yet. The comparison with Engage is not confirmed.

- `SCOPE_START` in `app/constants/mrm.py` is 2026-11-01 (Tomas, 2026-11-25): the first runs catch up from that day,
  50 meetings per run, newest first.
- Schedule `gong-mrm-score` in AWS Batch.
- Assign the `MRM` permission (role editor group: Account Management Hub).
- The prompt has only been run against a mocked model here; score a handful
  of real meetings with `--call-id` and compare with Engage before turning the
  schedule on.

## Open

- `Sapper Consulting` record-type accounts (82 MRM-titled calls since July, 17
  active accounts) are excluded, as on the rest of the Hub. Confirm with Anna.
